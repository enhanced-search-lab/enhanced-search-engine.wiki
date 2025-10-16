# Proxima – Requirements Document

## 🧾 Glossary

- **Guest** – A non-registered user who can perform searches (abstract or keyword) but cannot save queries or receive recommendation emails.  
- **Subscriber** – A registered user who has confirmed their email and receives weekly personalized recommendations based on subscribed queries.  
- **Abstract Search** – Function allowing users to find research papers by pasting one or more abstract texts.  
- **Keyword Search** – Function allowing users to input multiple thematic tags in the same query form.  
- **Unified Query** – A hybrid input combining abstracts and keywords, forming a single semantic search vector.  
- **Subscribed Query** – A saved combination of abstracts and keywords generating weekly recommendations (replacing per-paper subscriptions).  
- **Article Card** – Component displaying title, authors, venue, publication year, abstract snippet, and relevance score.  
- **Cosine Similarity** – Metric measuring similarity between user query embeddings and paper embeddings.  
- **Embedding Model** – Transformer-based model encoding text into vector space for semantic matching.  
- **OpenAlex API** – External open-access academic database providing metadata on papers, authors, and journals.  
- **Recommendation Engine** – Module ranking and suggesting new research papers to subscribers based on query similarity.  
- **Subscriber** – User providing an email to receive weekly personalized recommendations.  
- **Unsubscribe Modal** – Confirmation dialog preventing accidental removal of a subscribed query.  
- **Weekly Email** – Personalized HTML message summarizing top new papers related to each subscribed query.  
- **Query Editor** – Interface for updating abstracts and keywords within an existing subscribed query.  


---

## 1. Functional Requirements

### 1.1 User Requirements

#### 1.1.1 Guest Requirements

<details>
<summary>1.1.1.1 Unified Search Functionality</summary>

- 1.1.1.1.1 Guests shall perform searches using a **single unified input** that accepts both abstracts and keywords.  
- 1.1.1.1.2 Each query may contain multiple abstracts and multiple keywords simultaneously.  
- 1.1.1.1.3 The system shall generate a single embedding representation combining both input types.  
- 1.1.1.1.4 Search results shall be ranked by **cosine similarity (0–1)** converted into a percentage score.  
  
</details>

<details>
<summary>1.1.1.2 Paper Results</summary>

- 1.1.1.2.1 Each result card shall include **title, authors, venue, year, citation count, and relevance score**.  
- 1.1.1.2.2 Clicking the title shall open the paper’s **DOI or OpenAlex** page in a new tab.  
- 1.1.1.2.3 **Good Match is user-marked:** Users can manually **mark/unmark** any result as *Good Match* via a toggle button. 
- 1.1.1.2.4 Guests shall not be able to subscribe to queries until email confirmation.  

</details>

---

#### 1.1.2 Subscriber Requirements

<details>
<summary>1.1.2.1 Subscription Flow</summary>

- 1.1.2.1.1 Users shall subscribe by providing a **query name** and valid email address.  
- 1.1.2.1.2 Subscription shall follow a **double opt-in verification** process via email.  
- 1.1.2.1.3 Subscriptions shall store **abstracts and keywords** as part of a unified query.  
- 1.1.2.1.4 Weekly recommendations shall be based on **semantic similarity to the subscribed query**, not individual papers.  
- 1.1.2.1.5 Users shall manage their saved queries via the **My Subscribed Searches** page.  
- 1.1.2.1.6 Unsubscribe actions shall require explicit confirmation in a modal window.  
- 1.1.2.1.7 Successful unsubscription shall trigger a green **“Subscription removed”** alert.  

</details>

<details>
<summary>1.1.2.2 Personalized Recommendations</summary> 

- 1.1.2.2.1 Subscribers shall receive weekly emails containing up to **5 top relevant new papers**.  
- 1.1.2.2.2 Recommendations shall be derived via **cosine similarity** between stored queries and new indexed papers.  
- 1.1.2.2.3 Each recommendation shall include **title, year, authors, venue, similarity %, and DOI link**.  
- 1.1.2.2.4 Emails shall include sections:  
  - *New This Week* – newly indexed papers.  
  - *Relevant From Archive* – historically related papers.  
- 1.1.2.2.5 A button labeled **“View My Subscribed Papers”** shall link to the user’s subscription dashboard.  

</details>

<details>
<summary>1.1.2.3 Query Management</summary>

- 1.1.2.3.1 Users shall view all subscribed queries in a consolidated management dashboard.  
- 1.1.2.3.2 Each entry shall list **abstracts**, **keywords**, and **Good Matches**.  
- 1.1.2.3.3 Users shall edit existing queries through the **Edit Query Modal**, enabling updates to abstracts and keywords.  
- 1.1.2.3.4 Unsubscribing shall remove the entire query, not individual papers.   
- 1.1.2.3.5 Removing a Good Match from a subscribed query shall use a **two-step confirmation** (prompt → confirm) to prevent accidental deletion.
</details>

---

### 1.2 System Requirements

<details>
<summary>1.2.1 Main Page</summary> 

- 1.2.1.1 The main interface shall feature a unified form containing both **Abstracts** and **Keywords** fields.  
- 1.2.1.2 Abstracts shall support adding and removing multiple entries dynamically.  
- 1.2.1.3 Keywords shall be represented as **removable tag elements**.  
- 1.2.1.4 The interface shall include example query suggestions under the search box.  
- 1.2.1.5 The layout shall be responsive and mobile-friendly.  

</details>

<details>
<summary>1.2.2 Search Results</summary>  

- 1.2.2.1 Each paper result shall display metadata, similarity %, and an optional **Subscribe** button for verified users.  
- 1.2.2.2 Results shall include badges for **Open Access** status.  
- 1.2.2.3 Data shall be fetched from the **OpenAlex API**, processed through the embedding model, and ranked.  

</details>

<details>
<summary>1.2.3 Email Notifications</summary>
 
- 1.2.3.1 Each email shall include the user’s saved abstracts, keywords, and top matches.  
- 1.2.3.2 HTML templates shall be responsive (max width: 700 px).  
- 1.2.3.3 The footer shall include links to **View My Subscribed Papers** and **Unsubscribe**.  

</details>

<details>
<summary>1.2.4 Subscription Management</summary>
 
- 1.2.4.1 The **My Subscribed Searches** page shall display all active queries with date of subscription.  
- 1.2.4.2 Users shall edit abstracts and keywords in place using a modal dialog.  
- 1.2.4.3 The **Unsubscribe Modal** shall confirm user intent before deletion.  
- 1.2.4.4 A success message (“Subscription removed”) shall appear immediately after confirmation.  

</details>

---

## 2. Non-Functional Requirements

<details>
<summary>2.1 Performance</summary>

- 2.1.1 Search responses shall be delivered within **3 seconds** under standard conditions.  
- 2.1.2 The recommendation system shall update embeddings weekly.  

</details>

<details>
<summary>2.2 Usability & Accessibility</summary>

- 2.2.1 The UI shall follow **HCI best practices** for clarity, feedback, and consistency.  
- 2.2.2 Colors, contrasts, and font sizes shall comply with **WCAG 2.1 AA** standards.  
- 2.2.3 The design system shall use **Tailwind CSS** components.  

</details>

<details>
<summary>2.3 Security & Privacy</summary>

- 2.3.1 All user data shall be transmitted over **HTTPS**.  
- 2.3.2 Subscriber emails shall be encrypted with **AES-256**.  
- 2.3.3 The system shall comply with **GDPR** for data consent and deletion.  

</details>

<details>
<summary>2.4 Scalability & Maintainability</summary>

- 2.4.1 The backend shall scale to support at least **100,000 subscribers**.  
- 2.4.2 API endpoints shall be modular and independently upgradable.  
- 2.4.3 Documentation and API reference shall be maintained in version control.  

</details>

---

