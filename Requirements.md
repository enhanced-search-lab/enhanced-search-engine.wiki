# Proxima – Requirements Document

## 🧾 Glossary

- **Abstract Search**: Function allowing users to find research papers by pasting a paragraph or abstract text.  
- **Article Card**: Visual component displaying title, authors, publication year, abstract snippet, and relevance score.  
- **Cosine Similarity**: A measure of similarity between user query embeddings and paper embeddings.  
- **Embedding Model**: Machine learning model used to represent text as vectors for semantic comparison.  
- **Guest**: User who can perform searches without subscribing.  
- **Keyword Search**: Function allowing users to input multiple thematic tags for paper discovery.  
- **OpenAlex API**: Open academic database providing metadata on papers, authors, and journals.  
- **Recommendation Engine**: System that generates personalized article suggestions for subscribers.  
- **Subscriber**: User who provides an email address to receive weekly recommendations.  
- **Subscription List**: Page displaying all followed papers with management options.  
- **Unsubscribe Modal**: Confirmation dialog to prevent accidental unsubscriptions.  
- **Weekly Email**: Personalized email containing top recommended research papers.  

---

## 1. Functional Requirements

### 1.1 User Requirements

#### 1.1.1 Guest Requirements

<details>
<summary>1.1.1.1 Search Functionality</summary>

- 1.1.1.1.1 Guests shall be able to search for papers using either **abstract text** or **keywords**.  
- 1.1.1.1.2 Guests shall view results ranked by **cosine similarity** (relevance score).  
- 1.1.1.1.3 Abstracts shall be truncated with “…” to improve readability.  
- 1.1.1.1.4 Guests shall be able to subscribe to papers but shall not receive weekly recommendation emails.  

</details>

<details>
<summary>1.1.1.2 Paper View</summary>

- 1.1.1.2.1 Guests shall access paper titles linking to their OpenAlex or DOI page.  
 

</details>

---

#### 1.1.2 Subscriber Requirements

<details>
<summary>1.1.2.1 Subscription Flow</summary>

- 1.1.2.1.1 Users shall be able to subscribe by entering a valid email address.  
- 1.1.2.1.2 Subscription shall require a **double opt-in** email confirmation.  
- 1.1.2.1.3 Subscribers shall manage subscriptions via a **My Subscriptions** page.  
- 1.1.2.1.4 Unsubscribe actions shall require confirmation through a modal window.  

</details>

<details>
<summary>1.1.2.2 Personalized Recommendations</summary>

- 1.1.2.2.1 Subscribers shall receive weekly personalized emails containing up to 5 recommended papers.  
- 1.1.2.2.2 Recommended papers shall be selected based on **cosine similarity** between followed articles and new entries.  
- 1.1.2.2.3 Each recommendation email shall include paper title, year, relevance score, and DOI link.  

</details>

---

### 1.2 System Requirements

<details>
<summary>1.2.1 Main Page</summary>

- 1.2.1.1 The main page shall include two search modes: **Abstract Search** and **Keyword Search**.  
- 1.2.1.2 The interface shall be fully responsive and optimized for desktop and mobile.  


</details>

<details>
<summary>1.2.2 Search Results</summary>

- 1.2.2.1 Each result card shall include title, authors, year, abstract snippet, and relevance score.  
- 1.2.2.2 Logged-in subscribers shall see a **Subscribe** button under each card.  
- 1.2.2.3 Metadata shall be retrieved from the **OpenAlex API** and ranked using the embedding model.  

</details>

<details>
<summary>1.2.3 Email Notifications</summary>

- 1.2.3.1 Weekly recommendation emails shall be automatically generated for active subscribers.  
- 1.2.3.2 Each email shall include 5 papers similar to user interests, ranked by similarity.  
- 1.2.3.3 Email design shall follow a responsive HTML template for consistent appearance.  

</details>

<details>
<summary>1.2.4 Subscription Management</summary>

- 1.2.4.1 The **My Subscriptions** page shall display all followed articles.  
- 1.2.4.2 Unsubscribe requests shall trigger a confirmation modal.  
- 1.2.4.3 When all subscriptions are removed, an empty state shall appear with a “Start Searching” button.  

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

- 2.2.1 The interface shall follow a clean, minimal design using Tailwind CSS.  
- 2.2.2 Color contrast and font sizes shall comply with WCAG 2.1 AA standards.  
- 2.2.3 The web app shall support UTF-8 and English language only.  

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

