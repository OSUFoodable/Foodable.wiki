# Release Plan & Notes (milestones/demos)

> This page tracks development milestones for the Foodable project.  
> Each milestone documents new functionality, how to test the feature, and any known issues.  
> These notes help the team prepare demonstrations and track project progress.

---

# Milestones

---

## Milestone 1 — Core Application Prototype (Target: 2026-02-01)

### What’s new
- Initial **React frontend setup using Vite**
- **Express backend API** created
- **MongoDB database integration**
- Basic **ingredient CRUD functionality**
- Initial **recipe management system**
- Integration with **USDA FoodData Central API** for nutrition data

### How to try it

1. Start the backend server


cd server
npm install
npm run dev


2. Start the frontend


cd client
npm install
npm run dev


3. Open the application in a browser


http://localhost:5173


4. Test features:
- Search for foods
- Add ingredients
- Create and edit recipes

### Known issues

- No user authentication yet
- Community posts stored locally instead of database
- UI styling still in early development

---

## Milestone 2 — Authentication & User Features (Target: 2026-02-20)

### What’s new

- **AWS Cognito authentication integration**
- **AuthContext system** for managing login sessions
- User session persistence using **JWT tokens**
- **Profile page** for storing dietary preferences
- Improved ingredient and recipe data persistence

### How to try it

1. Log in using the Cognito authentication system

2. Navigate through the application pages:

- Discover
- Profile
- My Lists
- Recipes

3. Test user features:

- Save ingredient data
- Create and edit recipes
- Set dietary preferences

### Known issues

- Development mode uses **auth bypass option** for testing
- Some UI elements may not fully handle edge cases

---

## Milestone 3 — AI Grocery List & Deployment Preparation (Alpha Release) (Target: 2026-03-10)

### What’s new

- **AI Grocery List Assistant** using OpenAI API
- Floating **AI chat widget**
- AI-generated grocery lists returned in structured JSON
- Ability to **save generated grocery lists to MongoDB**
- Backend validation of AI responses
- **Docker support** added for easier deployment
- Preparation for **Render hosting**

### How to try it

1. Start the backend and frontend servers locally.

2. Log in to the application.

3. Open the **AI chat widget** in the bottom corner.

4. Example prompt:


Generate a grocery list for high-protein meals this week.


5. Save the generated grocery list to **My Lists**.

### Known issues

- AI feature requires an **OpenAI API key**
- AI functionality may be **disabled in public deployment** due to API costs
- Community posts are still stored in **localStorage instead of MongoDB**

---

# Demo Readiness Checklist (Per Milestone)

- [ ] Core functionality tested
- [ ] Major UI bugs resolved
- [ ] Demo script updated: [Demo Scripts](<Demo Scripts>)
- [ ] Release notes updated: [Release Notes / Changelog](<Release Notes - Changelog>)
- [ ] Deployment environment verified (if applicable)