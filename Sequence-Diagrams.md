# **Make search**

```mermaid
sequenceDiagram
    title Proxima – Make Search 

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

    %% Error Handling
    alt API Timeout or Network Error
        System-->>Interface: 504 Gateway Timeout
        Interface-->>User: Display “Search temporarily unavailable”
    else No Results Found
        System-->>Interface: Empty list
        Interface-->>User: Show “No matching papers found.”
    end
```
# **Subscribe**

```mermaid

sequenceDiagram
    title Proxima – Subscribe to Query 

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
    User->>Mail: Click “Confirm Subscription”
    Mail->>Backend: GET /confirm?token=xyz
    Backend->>Backend: Verify token → activate subscription

    Backend-->>UI: Return success message
    UI-->>User: Show confirmation alert (“Subscription activated!”)

    %% Error Handling
    alt Invalid Email or Missing Consent
        UI-->>User: Show “Please enter valid email and confirm consent.”
    else Token Expired
        Backend-->>User: Show “Your confirmation link has expired.”
    end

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

    U->>UI: Open “Subscribed Search”
    UI-->>U: Display list of Good Matches
    U->>UI: Click “Remove Good Match”
    UI->>MOD: Open confirm modal
    alt Cancel
        MOD-->>UI: Dismiss modal
    else Confirm
        MOD-->>UI: Confirmed
        UI->>BE: POST /good-match/remove {queryId, workId}
        BE->>DB: Delete user flag
        DB-->>BE: OK
        BE-->>UI: 200 OK
        UI-->>U: Remove item + success toast
    end

    %% Error Handling
    alt Database Error
        BE-->>UI: 500 Internal Error
        UI-->>U: “Could not remove. Please retry.”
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

    participant CRON as Scheduler
    participant REC as Recommendation Engine
    participant OAX as OpenAlex API
    participant TMP as Template Renderer
    participant MAIL as Mailer
    participant User

    CRON->>REC: Trigger weekly job
    REC->>OAX: Fetch candidate papers
    OAX-->>REC: Works metadata
    REC->>REC: Compute similarity & rank
    REC->>TMP: Build email
    TMP-->>REC: Return HTML email
    REC->>MAIL: Send batch
    MAIL-->>User: Deliver weekly email

    %% Error Handling
    alt API unavailable
        REC-->>MAIL: Skip batch
    else Email delivery failure
        MAIL-->>REC: Log bounce
    end

```

# **Email Links**
```mermaid
sequenceDiagram
    title Proxima – Email Links (View Subscriptions & View Paper via OpenAlex)

    participant User
    participant MAIL as Email Client
    participant WEB as Proxima Web
    participant TRK as Link Tracker (OpenAlex only)
    participant OAX as OpenAlex

    %% --- A) View My Subscribed Papers (NO tracking) ---
    User->>MAIL: Open weekly email
    User->>MAIL: Click "View My Subscribed Papers"
    MAIL->>WEB: GET /subscriptions
    WEB-->>User: Render Subscriptions page

    %% --- B) View Paper (track & redirect ONLY to OpenAlex) ---
    User->>MAIL: Click "View Paper"
    MAIL->>TRK: GET /t/openalex?work_id=W123
    TRK->>OAX: 302 Redirect → https://openalex.org/W123
    OAX-->>User: Open paper page on OpenAlex

    %% --- Error handling (only for the tracked OpenAlex link) ---
    alt Expired/invalid tracking link
        TRK-->>User: Show "Link invalid or expired"
    else Unknown work_id
        TRK-->>User: Show "Paper not found"
    end

```

# **Unsubscribe from Email Footer**
```mermaid
sequenceDiagram
    title Proxima – Unsubscribe from Email Footer 

    participant User
    participant MAIL as Email Client
    participant WEB as Proxima Web
    participant SUB as Subscription Service
    participant DB as Data Store

    %% User initiates unsubscribe
    User->>MAIL: Click "Unsubscribe"
    MAIL->>WEB: GET /unsubscribe?sid=S1
    WEB-->>User: Show confirmation modal ("Are you sure?")

    %% User confirms
    User->>WEB: Click "Confirm Unsubscribe"
    WEB->>SUB: POST /subscriptions/{S1}/unsubscribe
    SUB->>DB: Set status = INACTIVE (soft removal)
    DB-->>SUB: OK
    SUB-->>WEB: 200 OK
    WEB-->>User: Show success alert ("Subscription removed")

    %% Error Handling
    alt Database error
        SUB-->>WEB: 500 Internal Error
        WEB-->>User: Show "Unsubscribe failed. Please try again later."
    else Invalid or expired subscription ID
        SUB-->>WEB: 404 Not Found
        WEB-->>User: Show "Invalid or expired unsubscribe link."
    end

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





