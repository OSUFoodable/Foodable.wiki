# Assumptions, Dependencies, Constraints

## Purpose
This page documents assumptions made during development, external dependencies the system relies on, and technical or project constraints that influence design decisions.

---

# Assumptions

- Users will access the application using a **modern web browser** (Chrome, Firefox, Edge, or Safari).
- Users will have **reliable internet access**, since the application relies on external APIs.
- AWS Cognito authentication services will remain available and properly configured.
- The MongoDB database will remain accessible through the configured connection string.
- External APIs such as the USDA FoodData Central API and OpenAI API will remain operational.
- The application will primarily be used by **small to moderate numbers of users** (hundreds rather than thousands).
- Environment variables required for deployment will be configured correctly on the hosting platform.

---

# Dependencies

Foodable relies on several external services and libraries.

### Core Technologies

- **React** – Frontend user interface
- **Vite** – Frontend build tool and development server
- **Node.js** – Backend runtime environment
- **Express.js** – Backend API framework
- **MongoDB** – Database used to store application data
- **Mongoose** – MongoDB object modeling library

### External Services / APIs

- **AWS Cognito** – User authentication and identity management
- **USDA FoodData Central API** – Nutrition data for food discovery
- **OpenAI API** – AI-powered grocery list generation

### Deployment / Infrastructure

- **Docker** – Containerization for deployment
- **Render (planned)** – Hosting platform for public demo deployment

---

# Constraints

## Time

- Development occurs within a **single academic term**, which limits the amount of features and polish that can be implemented.
- Some advanced functionality (such as full social networking features or large-scale deployment) is outside the available development timeframe.

---

## Technology Stack

The project uses a **MERN-style architecture**, which influences design decisions.

Stack components:

- React (frontend)
- Node.js + Express (backend)
- MongoDB (database)

Using a JavaScript-based stack simplifies integration but also constrains the architecture to technologies familiar to the team.

---

## External API Costs

- The **OpenAI API** incurs usage costs.
- To prevent unexpected charges, AI functionality may be **disabled in public demo deployments**.
- The AI assistant is intended primarily for **local demonstration and development**.

---

## Security and Configuration

- API keys and database credentials must be stored in **environment variables** rather than committed to the repository.
- Authentication is handled through **AWS Cognito**, which requires proper configuration of identity pools and tokens.

---

## Deployment Environment

The deployed application requires proper configuration of environment variables such as:


- MONGODB_URI
- OPENAI_API_KEY
- USDA_API_KEY
- VITE_DEV_AUTH_BYPASS


These variables must be configured through the hosting environment rather than stored in source control.

---