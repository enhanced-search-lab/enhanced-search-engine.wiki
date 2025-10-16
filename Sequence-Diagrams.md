# **Make search**

```mermaid
sequenceDiagram
    title Proxima – Unified Search (Abstract + Keywords)

    participant U as User
    participant UI as Browser (Search UI)
    participant API as Backend API (/search)
    participant EMB as Embedding Service
    participant VEC as Vector Index (ANN)
    participant OAX as OpenAlex API
    participant C as Cache (Query/Results)

    %% 1) Input & Submit
    U->>UI: Enter multiple Abstracts & Keywords\nClick "Search"
    UI->>UI: Validate input, dedupe keywords\n(build query payload)
    UI->>API: POST /search {abstracts[], keywords[], topK, page}

    %% 2) Cache Check
    API->>API: Compute queryHash (abstracts+keywords+params)
    API->>C: GET results(queryHash, page)
    alt Cache HIT
        C-->>API: Cached results + metadata
        API-->>UI: 200 OK (ranked papers + pagination)
        UI-->>U: Render cards (title, authors, year, OA badge, rel%)
    else Cache MISS
        %% 3) Embedding & Retrieval
        API->>EMB: Embed abstracts & keywords (unified vector)
        EMB-->>API: queryEmbedding

        API->>VEC: ANN search(queryEmbedding, topK')
        VEC-->>API: candidateIDs + approx scores

        %% 4) Metadata Enrichment
        API->>OAX: GET /works?ids=candidateIDs
        OAX-->>API: works metadata (title, authors, year, OA, DOI, citations)

        %% 5) Re-ranking & Paging
        API->>API: Compute exact cosine similarity\nre-rank, paginate
        API->>C: PUT results(queryHash, page) (TTL)
        API-->>UI: 200 OK (ranked papers + pagination)
        UI-->>U: Render cards (title, authors, year, OA badge, rel%)
    end

    %% 6) Optional UI actions
    U->>UI: Toggle "Show more/less" (abstract preview)
    U->>UI: (If logged-in) Mark/Unmark Good Match (client state)
    UI->>API: (Optional) POST /good-match {workId, marked}
    API-->>UI: 200 OK (persist user flag)
```

```mermaid

sequenceDiagram
    title Proxima – Make Search (Conceptual Flow)

    participant User
    participant Interface as Proxima UI
    participant System as Search Engine
    participant Source as OpenAlex API

    User->>Interface: Enter Abstract(s) and Keyword(s)
    Interface->>Interface: Validate input, prevent duplicates
    Interface->>System: Send search request (combined query)
    System->>System: Process text → generate embeddings
    System->>Source: Retrieve related papers metadata
    Source-->>System: Return papers (title, authors, year, abstract)
    System-->>Interface: Return ranked list by similarity
    Interface-->>User: Display search results (titles, abstracts, relevance)
    User->>Interface: Mark "Good Match" papers manually
    Interface->>System: Save Good Match state (optional)
```