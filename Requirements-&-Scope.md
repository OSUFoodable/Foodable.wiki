# Requirements & Scope

> This page summarizes the key requirements and scope of the Foodable project. It provides a high-level description of system functionality, performance expectations, and feature boundaries. These requirements guide development decisions and help align implementation with project goals.

---

# Condensed Requirements

## Functional Requirements

1. Users can create an account and authenticate using AWS Cognito.
2. Users can search for foods and view nutrition information using the USDA FoodData Central API.
3. Users can manage pantry ingredients by adding, editing, and deleting items.
4. Users can create, edit, view, and delete recipes.
5. Users can generate grocery lists using an AI assistant.
6. Users can save generated grocery lists to their account.
7. Users can configure dietary preferences (e.g., vegetarian, vegan, pescatarian).
8. Users can create and view community posts related to recipes and food planning.

---

## Non-Functional Requirements (Metrics)

- **Responsiveness**  
  Core pages should load within approximately **3 seconds** under normal conditions.

- **Reliability**  
  User data such as ingredients, recipes, and grocery lists must persist in the database and remain available after page refresh.

- **Scalability**  
  The application should support **hundreds of users** performing basic operations simultaneously.

- **Security Baseline**  
  - Authentication is handled through **AWS Cognito**.  
  - Tokens are stored securely in the browser.  
  - API communication occurs over **HTTPS**.

---

# Key User Stories

1. **Account Creation**  
   As a new user, I want to create an account and log in so that my food data and preferences are saved.

2. **Food Discovery**  
   As a user, I want to search for foods and view nutrition data so that I can make informed dietary decisions.

3. **Pantry Management**  
   As a user, I want to manage my pantry ingredients so that I can track what food I already have available.

4. **Recipe Management**  
   As a user, I want to create and manage recipes so that I can organize meals I regularly cook.

5. **AI Grocery List Generation**  
   As a user, I want the AI assistant to generate grocery lists from meal ideas so that I can reduce time spent planning meals.

6. **Save Grocery Lists**  
   As a user, I want to save generated grocery lists so that I can reuse them later.

7. **Community Interaction**  
   As a user, I want to view and create posts so that I can share food ideas with other users.

---

# Scope

## In-Scope (This Term)

The following functionality is included in the current project scope:

- User authentication with AWS Cognito
- Food search using USDA FoodData Central API
- Ingredient and pantry management
- Recipe creation and management
- Grocery list generation with AI
- Saving grocery lists to MongoDB
- Basic community posting system
- Diet preference configuration

---

## Out-of-Scope

The following features are not included in the current project scope:

- Medical or nutritional advice
- Grocery purchasing or payment processing
- Grocery delivery services
- Real-time chat between users
- Sponsored product recommendations

---

# Project Risks (High-Level)

| Risk | Description | Mitigation |
|-----|-----|-----|
| AI API Costs | The OpenAI API has usage costs that may increase with traffic. | AI features may be disabled in public demo deployments. |
| External API Availability | USDA or OpenAI APIs may experience downtime. | Application features degrade gracefully if APIs fail. |
| Deployment Complexity | Full-stack deployment with environment variables can be complex. | Docker container and deployment documentation provided. |
| Authentication Integration | Misconfiguration of Cognito may cause login issues. | Use tested AuthContext implementation and environment configuration. |

See also:  
[Risk Register & Mitigations](<Risk Register & Mitigations>)