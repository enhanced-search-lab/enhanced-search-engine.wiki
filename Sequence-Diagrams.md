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
# **Subscribe**

```mermaid


sequenceDiagram
    title Proxima – Subscribe to Query (Conceptual Flow)

    participant User
    participant UI as Proxima Interface
    participant Backend as Subscription Service
    participant Mail as Email System

    User->>UI: Click “Subscribe to this query”
    UI->>UI: Open modal (email + name + confirmation checkbox)
    User->>UI: Enter name & email, check consent box
    UI->>Backend: POST /subscribe {queryData, name, email}

    Backend->>Backend: Store subscription as “pending confirmation”
    Backend->>Mail: Send confirmation email (double opt-in link)

    Mail-->>User: Deliver confirmation email
    User->>Mail: Click “Confirm Subscription” link
    Mail->>Backend: GET /confirm?token=xyz
    Backend->>Backend: Verify token → activate subscription

    Backend-->>UI: Return success message
    UI-->>User: Show confirmation alert (“Subscription activated!”)
```


# **Good Match**

```mermaid
sequenceDiagram
    title Proxima – Good Match (Search Results: Auth + Mark)

    participant U as User
    participant UI as Search Results UI
    participant BE as Backend (Auth + API)
    participant LS as LocalStorage

    %% ── On page load / first interaction: determine user type & initial state ──
    U->>UI: Open Search Results / First Button Hover/Click
    UI->>BE: GET /session (whoAmI? includes subscription status)
    alt Logged in & subscription active
        BE-->>UI: 200 OK { userId, subscribed:true }
        UI->>BE: GET /good-match?workId
        BE-->>UI: 200 OK { marked: true|false }
        UI-->>U: Render button based on server state
    else Guest (not verified) or No active subscription
        BE-->>UI: 200 OK { subscribed:false } or 401 (unauthenticated)
        UI->>LS: Read goodMatch(workId)
        LS-->>UI: true|false (or null)
        UI-->>U: Render button based on local state
    end

    %% ── Primary action: Mark as Good Match ──
    U->>UI: Click "Mark as Good Match"
    alt Guest (subscribed:false)
        UI->>LS: Save goodMatch(workId)=true
        UI-->>U: Update button → "Good Match ✓"
    else Subscriber (subscribed:true)
        UI->>BE: POST /good-match { workId, marked:true }
        BE-->>UI: 200 OK
        UI-->>U: Update button → "Good Match ✓"
    end


```
# **Good Match (Subscribed Search: Two-step Removal)**

```mermaid
sequenceDiagram
    title Proxima – Good Match (Subscribed Search: Two-step Removal)

    participant U as User
    participant UI as Subscriptions UI
    participant MOD as Confirm Modal
    participant BE as Backend
    participant DB as Store

    U->>UI: Open "Subscribed Search" details
    UI-->>U: Show list of Good Matches

    U->>UI: Click "Remove Good Match"
    UI->>MOD: Open two-step confirm (Are you sure?)
    alt Cancel
        MOD-->>UI: Dismiss
        UI-->>U: No changes
    else Confirm
        MOD-->>UI: Confirmed
        UI->>BE: POST /good-match/remove {queryId, workId}
        BE->>DB: Delete user-flag (goodMatch=false)
        DB-->>BE: OK
        BE-->>UI: 200 OK
        UI-->>U: Remove item from list + success toast
    end
```

# **Double Opt-In (Mail Instructions)**

```mermaid
sequenceDiagram
    title Proxima – Double Opt-In (Happy Path + One Error Example)

    participant User
    participant UI as Proxima UI
    participant SUB as Subscription Service
    participant MAIL as Mailer
    participant TOK as Token Store

    User->>UI: Submit Subscribe (name, email, query)
    UI->>SUB: POST /subscribe
    SUB->>TOK: Create confirm token
    TOK-->>SUB: OK
    SUB->>MAIL: Send confirmation email
    MAIL-->>User: Deliver "Confirm your subscription" email

    User->>MAIL: Click "Confirm Subscription"
    MAIL->>SUB: GET /confirm?token=...
    SUB->>TOK: Validate token

    alt Token expired (example error)
        TOK-->>SUB: Expired
        SUB-->>UI: 302 /confirm/error?reason=expired
        UI-->>User: Show "Link expired" and "Resend" option
    else Token valid
        TOK-->>SUB: OK
        SUB-->>UI: 302 /subscribed
        UI-->>User: Show "Subscription activated"
        SUB->>TOK: Mark token used
    end

```

# **Weekly Recommendation Email**
```mermaid
sequenceDiagram
    title Proxima – Weekly Recommendation Email

    participant CRON as Scheduler (Sun 08:00 UTC)
    participant REC as Recommendation Engine
    participant OAX as OpenAlex API
    participant TMP as Email Template Renderer
    participant MAIL as Mailer (ESP)
    participant User

    CRON->>REC: Trigger weekly job
    REC->>REC: For each Subscribed Query
    REC->>OAX: Fetch candidate papers (new + archive)
    OAX-->>REC: Works metadata (title, authors, year, OA, DOI)
    REC->>REC: Compute similarity, rank top N
    REC->>TMP: Build email payload (abstracts, keywords, good matches, top papers)
    TMP-->>REC: HTML email (responsive)
    REC->>MAIL: Send email(batch)
    MAIL-->>User: Deliver "Weekly Papers for <Query Name>"

```

# **Email Links**
```mermaid
sequenceDiagram
    title Proxima – Email Links (View Online & DOI)

    participant User
    participant MAIL as Email Client
    participant TRK as Link Tracker (optional)
    participant WEB as Proxima Web
    participant DOI as DOI Resolver

    User->>MAIL: Open weekly email
    User->>MAIL: Click "View online"
    MAIL->>TRK: GET /t/view?eid=E123&uid=U456
    TRK->>WEB: 302 Redirect → /subscriptions/S1
    WEB-->>User: Render "Subscribed Search" page

    User->>MAIL: Click "Open via DOI" (paper link)
    MAIL->>TRK: GET /t/doi?pid=W2143
    TRK->>DOI: 302 Redirect → https://doi.org/...
    DOI-->>User: Resolve to publisher/hosted page
```

# **Unsubscribe from Email Footer**
```mermaid
sequenceDiagram
    title Proxima – Unsubscribe from Email Footer

    participant User
    participant MAIL as Email Client
    participant TRK as Link Tracker (optional)
    participant SUB as Subscription Service
    participant DB as Store

    User->>MAIL: Click "Unsubscribe"
    MAIL->>TRK: GET /t/unsub?sid=S1&uid=U456
    TRK->>SUB: 302 Redirect → /unsubscribe?sid=S1
    SUB-->>User: Show confirm modal/page

    User->>SUB: Confirm Unsubscribe
    SUB->>DB: Set subscription status = removed
    DB-->>SUB: OK
    SUB-->>User: Show "Subscription removed" success alert
```

# **Subscribe via Confirmation Email (Double Opt-in)**

```mermaid
sequenceDiagram
    title Proxima – Subscribe via Confirmation Email (Double Opt-in)

    participant U as User
    participant UI as Proxima UI
    participant SUB as Subscription Service
    participant AUTH as Auth Service
    participant MAIL as Email System
    participant DB as Store

    U->>UI: Open "Subscribe to this query" modal
    U->>UI: Enter name + email + consent ✓
    UI->>SUB: POST /subscribe {queryData, name, email}

    SUB->>DB: Create subscription status = PENDING
    SUB->>MAIL: Send confirmation email (confirm link with token)
    MAIL-->>U: Deliver "Confirm your subscription"

    U->>MAIL: Click "Confirm Subscription"
    MAIL->>SUB: GET /confirm?token=...
    SUB->>DB: Validate token & set status = ACTIVE

    %% Login entegrasyonu
    SUB->>AUTH: Ensure session for email (create/login)
    AUTH-->>SUB: Session OK

    SUB-->>UI: 302 Redirect → /subscriptions (activated)
    UI-->>U: Show success ("Subscription activated")

```
# **Unsubscribe (Soft State) and Reactivation**

```mermaid
sequenceDiagram
    title Proxima – Unsubscribe (Soft State) and Reactivation

    participant U as User
    participant UI as Subscriptions UI
    participant SUB as Subscription Service
    participant DB as Store

    %% Mevcut abonelik listesi
    U->>UI: Open "My Subscribed Searches"
    UI->>SUB: GET /subscriptions
    SUB->>DB: Fetch all (ACTIVE + INACTIVE)
    DB-->>SUB: List
    SUB-->>UI: Return list (status flags)
    UI-->>U: Render ACTIVE and INACTIVE sections

    %% Unsubscribe akışı (soft)
    U->>UI: Click "Unsubscribe" on a query
    UI->>SUB: POST /subscriptions/{id}/unsubscribe
    SUB->>DB: Set status = INACTIVE, keep history (abstracts, keywords, good matches)
    DB-->>SUB: OK
    SUB-->>UI: 200 OK
    UI-->>U: Show "Subscription removed" alert (still visible under INACTIVE)

    %% Reactivation
    U->>UI: Click "Reactivate" on an INACTIVE query
    UI->>SUB: POST /subscriptions/{id}/reactivate
    SUB->>DB: Set status = ACTIVE (preserve prior settings)
    DB-->>SUB: OK
    SUB-->>UI: 200 OK
    UI-->>U: Show success ("Subscription reactivated")

```





