# **Make search**

```mermaid
sequenceDiagram
    title Proxima – Make Search 

    participant User
    participant UI as Proxima UI (React)
    participant API as Django API
    participant OA as OpenAlex API
    participant LLM as Gemini LLM

    User->>UI: Enter Abstract(s) and/or Keyword(s)\n(optional Year Min/Max)
    UI->>UI: Normalize & dedupe inputs\nBuild URL params (abstract, keywords, year_min/year_max, page)
    UI->>UI: Read query from URL\n(restore lastSearch from sessionStorage if available)

    alt Eval mode OFF (VITE_SHOW_EVAL != true)
        UI->>API: POST /api/search/?page=N&per_page=30\n{abstracts[], keywords[], year_min?, year_max?}
        API->>API: Validate request (need abstracts or keywords)
        API->>API: Build OpenAlex query plan\n(progressive relaxation + date bounds)
        opt Optional phrase extraction
            API->>LLM: Extract phrases from abstracts
            LLM-->>API: Phrases/tokens
        end
        API->>OA: Fetch candidate works (metadata/abstract)
        OA-->>API: Candidate works list
        API->>API: Compute embeddings + similarity\nRerank by total similarity
        API-->>UI: {count, results[], query_summary}
        UI-->>User: Render ranked results\n(with pagination)
    else Eval mode ON (VITE_SHOW_EVAL == true)
        par Main semantic search (embedding rerank)
            UI->>API: POST /api/search/?page=N&per_page=30\n{abstracts[], keywords[], year_min?, year_max?}
            API->>API: Validate + OpenAlex query plan
            opt Optional phrase extraction
                API->>LLM: Extract phrases
                LLM-->>API: Phrases/tokens
            end
            API->>OA: Fetch candidates
            OA-->>API: Candidate works
            API->>API: Embeddings + rerank
            API-->>UI: Ranked results (+ scores)
        and Raw OpenAlex keyword-only (debug)
            UI->>API: POST /api/openalex-keyword-search/\n{keywords[], per_page, year_min?, year_max?}
            API->>OA: Fetch candidates by keywords only
            OA-->>API: Works list
            API-->>UI: {count, results[], query}
        and Gemini+keywords OpenAlex (debug)
            UI->>API: POST /api/openalex-gemini-keyword-search/\n{abstracts[], keywords[], per_page, year_min?, year_max?}
            API->>LLM: Extract tokens from abstracts
            LLM-->>API: Tokens
            API->>OA: Fetch candidates with combined tokens\n(progressive relaxation)
            OA-->>API: Works list
            API-->>UI: {count, results[], query}
        end

        UI->>UI: Wait until all 3 result sets are ready\n(randomized left/middle/right layout)
        UI-->>User: Render 3 columns for comparison
        User->>UI: Submit preference / ranking (optional)
        UI->>API: POST /api/eval-feedback/\n{query, ranking/choice, comment?, layout}
        API-->>UI: 204 No Content (logged to file)
    end


    alt Error Handling
        API-->>UI: 400 Bad Request (missing abstracts+keywords)
        UI-->>User: Show input/validation error
    else OpenAlex/Gemini Upstream Failure
        API-->>UI: 502 Upstream error contacting OpenAlex/Gemini
        UI-->>User: Show "Search temporarily unavailable"
    else Internal Error
        API-->>UI: 500 Semantic search error
        UI-->>User: Show generic error message
    end

```

# **Subscribe**

```mermaid
sequenceDiagram
    title Proxima – Subscribe to Query 

    participant User
    participant UI as Proxima UI (React)
    participant API as Django API
    participant SMTP as Email (SMTP)
    participant Frontend as Frontend Verify Page

    User->>UI: Click "Subscribe" (from results)
    UI->>UI: Open SubscribeModal\ncollect: email, query_name, abstracts[], keywords[]
    User->>UI: Enter email + search name\n(abstracts/keywords already selected)
    UI->>API: POST /api/subscribe-search/\n{email, query_name, abstracts[], keywords[]}

    API->>API: Validate payload (serializer)
    API->>API: Get/Create Subscriber(email)\nensure manage_token exists
    API->>API: Get/Create Subscription(email, query_name)\nstore abstracts/keywords
    alt Not verified yet
        API->>API: set consent_given_at, is_active=true\nset_new_token()
        API->>SMTP: Send verification email\n(verify_url + manage_url?token=manage_token)
        SMTP-->>User: Deliver verification email
        User->>API: Click verification link\nGET /api/subscribe-search/verify/<token>/
        API->>API: Lookup subscription by verification_token
        alt Token invalid
            API-->>User: Redirect to /subscription/verified?status=error
        else Token valid
            API->>API: Mark subscription is_verified=true
            API-->>User: Redirect to /subscription/verified?status=success&sub_id=<id>
        end
        User->>Frontend: Opens /subscription/verified page
        Frontend-->>User: Show "Subscription verified"
    else Already verified
        API-->>UI: {status:"already_verified", subscription_id}
        UI-->>User: Show "Already verified" / success state
    end


    %% Error Handling
    alt Invalid input (missing email/query_name, etc.)
        API-->>UI: 400 with serializer errors
        UI-->>User: Show validation message
    else Email send failure
        API-->>UI: 500/SMTP error (depends on runtime)
        UI-->>User: Show "Could not send verification email"
    end

```


# **Double Opt-In (Mail Instructions)**

```mermaid
sequenceDiagram
    title Proxima – Double Opt-In 

    participant User
    participant UI as Proxima UI (React)
    participant API as Django API
    participant SMTP as Mail (SMTP)
    participant DB as DB (Subscription table)
    participant FE as Frontend Verified Page

    User->>UI: Submit Subscribe (email, query_name, abstracts/keywords)
    UI->>API: POST /api/subscribe-search/\n{email, query_name, abstracts[], keywords[]}

    API->>DB: get_or_create Subscriber(email)\n(get manage_token)
    API->>DB: get_or_create Subscription(email, query_name)\n(save abstracts/keywords)

    alt Subscription not verified yet
        API->>DB: set consent_given_at, is_active=true\nset_new_token() -> verification_token\nsave
        API->>SMTP: Send "Confirm your subscription" email\nincludes:\n- GET /api/subscribe-search/verify/<token>/\n- Manage URL ?token=manage_token
        SMTP-->>User: Deliver email

        User->>API: Click "Confirm subscription"\nGET /api/subscribe-search/verify/<token>/
        API->>DB: Lookup Subscription by verification_token

        alt Token invalid (not found)
            API-->>User: 302 Redirect\n/subscription/verified?status=error
            User->>FE: Open verify result page
            FE-->>User: Show "Verification link is not valid"
        else Token valid
            API->>DB: Mark is_verified=true
            API-->>User: 302 Redirect\n/subscription/verified?status=success&sub_id=<id>
            User->>FE: Open verify result page
            FE-->>User: Show "Subscription verified"
        end

    else Subscription already verified
        API-->>UI: 200 {status:"already_verified", subscription_id}
        UI-->>User: Show already verified / success state
    end

```


# **Weekly Recommendation Email**
```mermaid
sequenceDiagram
    title Proxima – Weekly Recommendation Email 

    participant CRON as Scheduler/Admin
    participant CMD as Django Command\nsend_weekly_subscriptions
    participant DB as DB (Subscription/SentWork)
    participant OA as OpenAlex API
    participant RER as Rerank Pipeline\n(rerank_openalex_for_abstracts)
    participant TMP as Django Template\nweekly_update_email.html
    participant SMTP as Mail (SMTP)
    participant User

    CRON->>CMD: Run `python manage.py send_weekly_subscriptions`
    CMD->>DB: Select subscriptions\nis_verified=true AND is_active=true AND weekly\nAND (last_sent_at < now-7d OR null)

    loop For each subscription
        CMD->>CMD: Build query from subscription\nabstracts[] + keywords[]
        CMD->>RER: Rerank OpenAlex works\nwith date range: last 7 days
        RER->>OA: Fetch candidate works (metadata/abstract)
        OA-->>RER: Candidate works list
        RER-->>CMD: Scored results (similarity)

        CMD->>CMD: Filter by similarity threshold\npick top N items
        CMD->>DB: Read previously sent work_ids\n(SentWork) to avoid duplicates

        CMD->>CMD: Build "GoodMatch" signed links\n/api/goodmatch/record/?gm=<signed>
        CMD->>RER: Fetch archive items (no date restriction)\nexclude current + previously sent
        RER->>OA: Fetch archive candidates
        OA-->>RER: Archive candidates
        RER-->>CMD: Archive items

        CMD->>TMP: Render weekly_update_email.html\n{new_items, archive_items, manage_url, ...}
        TMP-->>CMD: HTML email

        CMD->>SMTP: Send email to subscription.email
        alt Email sent successfully
            CMD->>DB: Update subscription.last_sent_at = now
            CMD->>DB: Upsert SentWork for each sent item\n(new + archive)
            SMTP-->>User: Deliver weekly email
        else SMTP send failed
            SMTP-->>CMD: Raise error (logged to stderr)
            CMD-->>DB: Do NOT update last_sent_at\n(subscription will retry next run)
        end
    end

```


# **Email Links**
```mermaid
sequenceDiagram
    title Proxima – Email Links (Manage Subscriptions + GoodMatch + OpenAlex)

    participant User
    participant MAIL as Email Client
    participant FE as Proxima Frontend (React)
    participant API as Django API
    participant OAX as OpenAlex

    %% --- A) Manage Subscriptions (token-based, NO auth) ---
    User->>MAIL: Open verification / weekly email
    User->>MAIL: Click "Manage my subscriptions"
    MAIL->>FE: GET /subscriptions/manage?token=<manage_token>
    FE->>API: GET /api/subscriber/subscriptions/?token=<manage_token>
    API-->>FE: {email, subscriptions[]}
    FE-->>User: Render Manage page\n(list, toggle active, delete)

    %% --- B) View a paper (direct OpenAlex link, NO tracker) ---
    User->>MAIL: Click "View on OpenAlex" (paper link)
    MAIL->>OAX: GET https://openalex.org/W123...
    OAX-->>User: Show paper page on OpenAlex

    %% --- C) "GoodMatch" link (tracked in Proxima, then redirect to OpenAlex) ---
    User->>MAIL: Click "Mark as Good Match"
    MAIL->>API: GET /api/goodmatch/record/?gm=<signed_token>
    API->>API: Verify signed token (Django signing)\nmax_age ~ 30 days
    API->>API: Create/Update GoodMatch\n(subscriber_token + work_id + optional subscription_id)
    API-->>OAX: 302 Redirect to https://openalex.org/W123...
    OAX-->>User: Show paper page on OpenAlex

    %% --- Error handling (GoodMatch link only) ---
    alt Missing/invalid/expired gm token
        API-->>User: 400 Bad Request\n("Missing token" / "Invalid token" / "Token expired")
    else Subscriber not found (bad manage_token inside token)
        API-->>User: 400 Bad Request ("Subscriber not found")
    end

```

# **Subscribe via Confirmation Email (Double Opt-in)**
```mermaid
sequenceDiagram
    title Proxima – Subscribe via Confirmation Email (Double Opt-in) 

    participant U as User
    participant UI as Proxima UI (React)
    participant API as Django API (Subscriptions)
    participant DB as DB (Subscriber + Subscription)
    participant SMTP as Email (SMTP)
    participant FE as Frontend Verified Page
    participant MNG as Manage Subscriptions Page

    U->>UI: Open "Subscribe" modal (from search)
    U->>UI: Enter email + query_name\n(abstracts/keywords already selected)
    UI->>API: POST /api/subscribe-search/\n{email, query_name, abstracts[], keywords[]}

    API->>DB: get_or_create Subscriber(email)\n(manage_token generated by model default)
    API->>DB: get_or_create Subscription(email, query_name)\n(save abstracts/keywords)

    alt Subscription not verified yet
        API->>DB: set consent_given_at, is_active=true\nset_new_token() => verification_token\nsave
        API->>SMTP: Send confirmation email\ncontains:\n- GET /api/subscribe-search/verify/<token>/\n- Frontend manage link\n  /subscriptions/manage?token=<manage_token>
        SMTP-->>U: Deliver "Confirm your subscription" email

        U->>API: Click "Confirm subscription"\nGET /api/subscribe-search/verify/<token>/
        API->>DB: Find Subscription by verification_token

        alt Token invalid (not found)
            API-->>U: 302 Redirect -> /subscription/verified?status=error
            U->>FE: Open verified page
            FE-->>U: Show error state
        else Token valid
            API->>DB: Mark is_verified=true
            API-->>U: 302 Redirect -> /subscription/verified?status=success&sub_id=<id>
            U->>FE: Open verified page
            FE-->>U: Show "Subscription verified"
        end

        %% Optional next step for the user
        U->>MNG: Click "Manage my subscriptions"\n(from any email)
        MNG->>API: GET /api/subscriber/subscriptions/?token=<manage_token>
        API-->>MNG: {email, subscriptions[]}
        MNG-->>U: Render manage page
    else Subscription already verified
        API-->>UI: 200 {status:"already_verified", subscription_id}
        UI-->>U: Show already verified / success state
    end

```

# **Unsubscribe (Soft State) and Reactivation**

```mermaid
sequenceDiagram
    title Proxima – Unsubscribe (Soft State) & Reactivation 

    participant U as User
    participant FE as Manage Subscriptions Page (React)
    participant API as Django API
    participant DB as DB (Subscriber/Subscription)

    %% Subscription list (token-based manage page)
    U->>FE: Open /subscriptions/manage?token=<manage_token>
    FE->>API: GET /api/subscriber/subscriptions/?token=<manage_token>
    API->>DB: Find Subscriber by manage_token
    API->>DB: Fetch subscriber.subscriptions (ACTIVE + INACTIVE)
    DB-->>API: Subscriptions list
    API-->>FE: {email, subscriptions[]}
    FE-->>U: Render list (UI shows inactive with reduced opacity)

    %% Soft unsubscribe (implemented as is_active = False)
    U->>FE: Click "Unsubscribe" (for an active subscription)
    FE->>API: POST /api/subscriptions/{id}/unsubscribe/?token=<manage_token>
    API->>DB: Verify subscription belongs to subscriber (by token)
    API->>DB: Set is_active = False  (soft state)
    DB-->>API: OK
    API-->>FE: 204 No Content
    FE-->>U: UI updates state (shows as inactive)

    %% Reactivation (toggle endpoint flips is_active)
    U->>FE: Click "Reactivate" (for an inactive subscription)
    FE->>API: POST /api/subscriptions/{id}/toggle-active/?token=<manage_token>
    API->>DB: Verify subscription belongs to subscriber (by token)
    API->>DB: Toggle is_active (False -> True)
    DB-->>API: OK
    API-->>FE: 200 Updated subscription JSON
    FE-->>U: UI updates state (shows as active)

```

# **Good Match**

```mermaid
sequenceDiagram
    title Proxima – Good Match (Email Link Only)

    participant U as User
    participant MAIL as Email Client
    participant FE as Manage Subscriptions Page (React)
    participant API as Django API
    participant DB as DB (GoodMatch)
    participant OAX as OpenAlex

    %% --- Good Match kaydı sadece email linkiyle yapılır ---
    U->>MAIL: Open weekly recommendation email
    U->>MAIL: Click "Mark as Good Match" (link with signed token)
    MAIL->>API: GET /api/goodmatch/record/?gm=<signed_token>
    API->>API: Verify signed token (subscriber_token, work_id, subscription_id, score)
    API->>DB: Create or update GoodMatch (subscriber, subscription, work_id, score)
    API-->>OAX: 302 Redirect to https://openalex.org/W123...
    OAX-->>U: Show paper page on OpenAlex

    %% --- Good Match list & delete (Manage page) ---
    U->>FE: Open /subscriptions/manage?token=<manage_token>
    FE->>API: GET /api/goodmatches/?token=<manage_token>
    API->>DB: Fetch GoodMatch for subscriber
    DB-->>API: List of GoodMatch
    API-->>FE: { good_matches: [...] }
    FE-->>U: Show GoodMatch list (per subscription)

    U->>FE: Click "Remove" on a GoodMatch
    FE->>API: DELETE /api/goodmatches/{id}/delete/?token=<manage_token>
    API->>DB: Delete GoodMatch
    DB-->>API: OK
    API-->>FE: { ok: true }
    FE-->>U: Remove from UI

  ```
# **Good Match Removal**

```mermaid
sequenceDiagram
    title Proxima – Remove Good Match (From Manage Page)

    participant U as User
    participant FE as Manage Subscriptions Page (React)
    participant API as Django API
    participant DB as DB (GoodMatch)

    U->>FE: Open /subscriptions/manage?token=<manage_token>
    FE->>API: GET /api/subscriber/subscriptions/?token=<manage_token>
    API-->>FE: {email, subscriptions[]}
    FE->>API: GET /api/goodmatches/?token=<manage_token>
    API->>DB: Fetch GoodMatch for subscriber
    DB-->>API: { good_matches: [...] }
    API-->>FE: GoodMatch list
    FE-->>U: Display subscriptions with GoodMatch items (per subscription)

    U->>FE: Click "Remove" on a GoodMatch
    FE->>API: DELETE /api/goodmatches/{id}/delete/?token=<manage_token>
    API->>DB: Verify GoodMatch belongs to subscriber (by token)
    API->>DB: Delete GoodMatch record
    DB-->>API: OK
    API-->>FE: 200 { ok: true }
    FE->>FE: Remove from local state (goodMatches array)
    FE-->>U: Item removed from UI

    alt Token missing or invalid
        API-->>FE: 400 "Missing token" / 404 "Subscriber not found"
        FE-->>U: Show alert with error
    else GoodMatch not found or doesn't belong to user
        API-->>FE: 404 "Not found"
        FE-->>U: Show alert "Failed to remove match"
    else Database/Server Error
        API-->>FE: 500 Internal Error
        FE-->>U: Show alert "Could not remove. Please retry."
    end

 ```