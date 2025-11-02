## 📘 UseCase Diagram

![Enhanced Research Article Search System](https://uml.planttext.com/plantuml/png/XLHTQzim57qt-3zSieTrC7VELvsEB3IaJHYZhCHieum-AFPjB69BHfBNcgt_VPByaMHrcFLqppdttgEhYw-a8a8LMUewAJugK1m4tIOAOYemKfGprv4xod8YI0OfPQZA784BbN3NCOT4YWleXSL6He9kKFI0I0ZtH2aLPXLuluTN1KfbqPMfOfeHjaqHUZSi8Ip26DOeaOWeWRbGDD9KM8LDnT-k0_hBIRGZMvrOqyk2MUEoLG2SpJTI2Tswhl7EDFwswBVy5ooVk8YFwK5BVwVu17SaHm7Ng0XDPIqPLfANVwrKqyYDZsv3xRpCo6tbkkAebQnnI_LD1No0LbsBngtebZ3JyR1Xu-sYsziQ8vvbo69osftM8Fs5y0DnbvPmdDBK3rhvWcTveH0MNEeDWP1cD2M2gh9MNkwlhOiqLM-oWq7s_IEtPqjK-YrlzR1rKmAFWcVmDKSsJ_4PvdUVwxI9wxoO_NchUpDMRQmqm0eykyXUzSohEhAZsmU3ms1OBNG8tiytlXzCheC7RrQbly867TYm0njrOECExA832woRUuilbxx-AdpIYLvsecQipT4Hd5ifV8JfbB8eBMASpGmpECa4_sFw_cjg3EUDZ_SgeT6EePIV1WysOMJr-ApqBbJooOaUPYZJFvvd_X5NMct_Kty1)




```mermaid
flowchart LR
  %% ===== Actors (left) =====
  Sys[(System Scheduler / Mailer)]
  Guest([Guest])
  Sub([Subscriber])
  Guest ---| | Sub

  %% ===== System Boundary =====
  subgraph PROXIMA["Proxima – Research Article<br/>Search & Subscription"]
    direction TB

    %% ==== Recommendation (top) ====
    subgraph RECO["Recommendation Functions"]
      direction LR
      R1["Compose Weekly<br/>Recommendations"]
      Jr1(( )):::ghost
      R3["Compute Similarity and<br/>Rank"]
      Jr2(( )):::ghost
      R4["Fetch Metadata from<br/>OpenAlex API"]
      Jr3(( )):::ghost
      R2["Send Weekly Emails"]
    end

    %% ==== Search (middle) ====
    subgraph SEARCH["Search Functions"]
      direction TB
      S1["Unified Search<br/>(Abstracts + Keywords)"]
      Js1(( )):::ghost
      S2["View Paper Details<br/>(DOI / OpenAlex)"]
      Js2(( )):::ghost
      S3["Mark or Unmark<br/>Good Match"]
    end

    %% ==== Subscription (bottom) ====
    subgraph SUBS["Subscription Functions"]
      direction TB
      Q1["Subscribe to Query<br/>(Double Opt-in)"]
      Jq1(( )):::ghost
      Q2["Manage Subscribed<br/>Searches"]
      Q3["Edit Subscribed Query<br/>(Name, Abstracts, Keywords)"]
      Q4["Unsubscribe (Confirm)<br/>-&gt; set INACTIVE"]
      Jq4(( )):::ghost
      Q5["Reactivate INACTIVE<br/>Query"]
    end
  end

  %% ===== Actor → Use cases =====
  Sys --> R1
  Guest --> S1
  Guest --> S2
  Guest --> S3
  Sub --> S1
  Sub --> S2
  Sub --> S3
  Sub --> Q1
  Sub --> Q2
  Sub --> Q3
  Sub --> Q4
  Sub --> Q5

  %% ===== include (dotted) =====
  R1 -.-> Jr1
  Jr1 -.->|include| R3
  R3 -.-> Jr2
  Jr2 -.->|include| R4
  R1 --> Jr3
  Jr3 --> R2

  S1 -.-> Js1
  Js1 -.->|include| R4
  S2 -.-> Js2
  Js2 -.->|include| R4

  Q1 -.-> Jq1
  Jq1 -.->|include: sends confirmation email| R2

  %% ===== extend (solid) =====
  S3 -->|extend: visible after results| S1
  Q1 -->|extend: from search results| S1
  Q3 -->|extend| Q2
  Q4 -->|extend| Q2
  Q5 -->|extend| Q2

  %% ===== state link =====
  Q4 -.-> Jq4
  Jq4 -.->|status INACTIVE| Q5

  %% invisible router node style
  classDef ghost fill:none,stroke:none;


```

![XLRDRjj64BxpAGOEqCX8x5QIdJf1QaIMw5Im9LcYbFQWoueSIWkHkyBkChPQ6EYf3z2-OPwai_mNhI8y3MVd-tRdczaXFsd3b4dYo7aDlzW71foj5OiXu0fzmwK09WBuodN28j1e31ThdSKw4OO6Z0J5rnjJ8HozvMB7BCkE-LksHi_i8mIxpCGwGgSMeJSia8z42Y6BDDPM0WnP4fbRASoOnGWznLbKXvPyyAS3S4DRhPLC](https://github.com/user-attachments/assets/0655e361-f326-4097-95e1-13f41762109b)


