# Decision Log (short design notes)

> This page records important design decisions made during the Foodable project. Each entry includes the question being considered, the available options, the chosen solution, and the reasoning behind the decision. This helps prevent repeated debates and documents the reasoning behind technical choices.

---

# Decision Entries

Use short entries so decisions are easy to audit and understand.

---

### Template

- **Date:** YYYY-MM-DD  
- **Owner:** @name  
- **Question:** What decision needed to be made?  
- **Options considered:** A) Option A, B) Option B, C) Option C  
- **Decision:** Which option was chosen  
- **Why:** Explanation of reasoning  
- **Consequences:** Impact of the decision  

---

# Entries

---

### Documentation Location

- **Date:** 2026-03-09  
- **Owner:** Team  
- **Question:** How should project documentation be organized?  
- **Options considered:**  
  A) Store all documentation in the repository  
  B) Use GitHub Wiki for documentation  
  C) Hybrid approach (Wiki + repo docs)  
- **Decision:** Use **GitHub Wiki** as the primary documentation source.  
- **Why:** The wiki allows structured pages, easier editing, and better readability for project documentation.  
- **Consequences:** Documentation updates must be maintained in the wiki rather than inside the repository.

---

### Backend Framework

- **Date:** 2026-03-09  
- **Owner:** Team  
- **Question:** What backend framework should be used?  
- **Options considered:**  
  A) Node.js with Express  
  B) Python with Flask  
  C) Django  
- **Decision:** Use **Node.js with Express**.  
- **Why:** Express integrates well with the React frontend and MongoDB database, and the team already has experience with JavaScript-based stacks.  
- **Consequences:** The project uses a JavaScript-based full stack.

---

### Database Choice

- **Date:** 2026-03-09  
- **Owner:** Team  
- **Question:** What database should store application data?  
- **Options considered:**  
  A) PostgreSQL  
  B) MongoDB  
  C) MySQL  
- **Decision:** Use **MongoDB with Mongoose**.  
- **Why:** MongoDB works well with JSON-style documents used by the application (recipes, ingredients, grocery lists). It also integrates easily with Node.js applications.  
- **Consequences:** Data is stored in document-based collections instead of relational tables.

---

### Authentication Method

- **Date:** 2026-03-09  
- **Owner:** Team  
- **Question:** How should users authenticate with the application?  
- **Options considered:**  
  A) Build a custom authentication system  
  B) Use AWS Cognito  
  C) Use Firebase authentication  
- **Decision:** Use **AWS Cognito** for authentication.  
- **Why:** Cognito provides secure user authentication and token management without needing to implement authentication logic from scratch.  
- **Consequences:** The application relies on JWT tokens provided by Cognito and requires environment configuration for Cognito credentials.

---

### AI Grocery List Assistant

- **Date:** 2026-03-09  
- **Owner:** Team  
- **Question:** Should the application include an AI-based grocery list generator?  
- **Options considered:**  
  A) No AI features  
  B) Simple rule-based list generator  
  C) AI-powered assistant using OpenAI API  
- **Decision:** Implement an **AI grocery list assistant using the OpenAI API**.  
- **Why:** AI can generate flexible grocery lists and meal ideas based on user requests and dietary preferences.  
- **Consequences:** AI functionality depends on an external API and may incur usage costs.

---

### AI Feature Deployment

- **Date:** 2026-03-09  
- **Owner:** Team  
- **Question:** Should the AI feature be enabled in the public demo deployment?  
- **Options considered:**  
  A) Enable AI in the deployed app  
  B) Disable AI in public deployment  
- **Decision:** **Disable AI functionality in the public deployment**.  
- **Why:** The OpenAI API requires paid usage, which could create unexpected costs if publicly accessible.  
- **Consequences:** The deployed demo version will run normally but without AI grocery list generation.

---

### Deployment Method

- **Date:** 2026-03-09  
- **Owner:** Team  
- **Question:** How should the application be deployed for demonstration?  
- **Options considered:**  
  A) Local-only execution  
  B) Manual deployment instructions  
  C) Containerized deployment with Docker  
- **Decision:** Use **Docker** to package the application for deployment.  
- **Why:** Docker ensures the frontend and backend run in a consistent environment and simplifies deployment for instructors or teammates.  
- **Consequences:** Deployment requires Docker configuration and environment variables to be set.