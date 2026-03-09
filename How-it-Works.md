## Purpose
This page explains the main ideas behind how the Foodable system works. It provides a high-level overview of the architecture and key flows without requiring readers to examine the full codebase.

---

# Overview

Foodable is a **full-stack web application** built using a MERN-style architecture.

Main components:

- **React (Vite)** – Frontend user interface
- **Node.js + Express** – Backend API server
- **MongoDB + Mongoose** – Database for storing application data
- **AWS Cognito** – User authentication
- **External APIs**
  - USDA FoodData Central API (nutrition data)
  - OpenAI API (AI grocery list assistant)

The system works by allowing the frontend React application to communicate with the Express backend through REST API endpoints. The backend then interacts with the database and external services before returning results to the frontend.

---

# Key Algorithms / Flows

## React Context for User Authentication

Foodable uses the **React `createContext()` API** to manage authentication state across the application.

The `AuthContext` stores authentication-related data such as:

- `user`
- `idToken`
- `accessToken`

These values allow the frontend to identify the currently logged-in user and securely communicate with backend services.

The authentication system includes several key behaviors:

- The **`useEffect` hook** checks `localStorage` when the application loads to restore an existing session.
- The **`login()` function** stores authentication tokens and decodes the JWT to extract user information.
- The **`logout()` function** removes authentication tokens from `localStorage`, which immediately removes access to protected features.

This approach ensures users remain logged in even when refreshing the page or navigating between different parts of the application.

---

## API Communication Flow

Most frontend actions trigger requests to the backend Express API.

Example flow:

1. User performs an action in the React interface.
2. React sends a request to the backend API.
3. Express processes the request.
4. Express retrieves or updates data in MongoDB.
5. The backend returns the result to the frontend.

Example API routes include:


/api/foods
/api/ingredients
/api/recipes
/api/lists
/api/ai/chat


This separation between frontend and backend keeps the system modular and easier to maintain.

---

## AI Grocery List Generation

Foodable includes an **AI-powered grocery list assistant** that helps users generate meal plans and shopping lists.

Flow:

1. The user opens the floating AI chat widget.
2. The user sends a prompt such as:


Generate a grocery list for healthy dinners this week.


3. The frontend sends the message to:


POST /api/ai/chat


4. The backend sends the request to the **OpenAI API**.
5. The AI returns a structured response containing:

- a text reply
- a grocery list

Example structure:


{
"reply": "Here is a grocery list for a high-protein meal plan.",
"groceryList": [
{ "name": "Chicken breast", "qty": 200, "unit": "g", "category": "protein" }
]
}


6. The backend **sanitizes the response** to ensure the grocery list is valid.
7. The frontend displays the response to the user.
8. The user can choose to **save the grocery list** to their account.

---

## Grocery List Persistence

When a user saves an AI-generated grocery list:

1. The frontend sends a request to:


POST /api/lists


2. The backend stores the list in MongoDB using the **GroceryList model**.
3. Saved lists can be viewed in the **My Lists** page.

This allows users to store multiple lists and access them later.

---

# Why This Design

## React Context for Authentication

Using React Context prevents **prop drilling**, allowing authentication data to be accessed by any component in the application.

Benefits include:

- centralized authentication logic
- simplified component communication
- easier state management
- improved maintainability

---

## API-Based Architecture

Separating the frontend and backend provides several advantages:

- clearer separation of responsibilities
- easier debugging and testing
- ability to modify frontend or backend independently
- scalable architecture for future features

---

## External APIs

External APIs are used to extend application functionality without requiring the team to build complex systems from scratch.

Examples:

- **USDA FoodData Central API** provides reliable nutrition data.
- **OpenAI API** enables flexible AI-powered grocery list generation.

---

# Related Documentation

For more details on the system architecture and design decisions:

- [System Design (with diagrams)](<System Design (with diagrams)>)
- [Decision Log (short design notes)](<Decision Log (short design notes)>)
- [Architecture Decision Records (ADRs)](<Architecture Decision Records (ADRs)>)