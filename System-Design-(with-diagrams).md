_Owner: TBD | Last updated: 2026-01-09 | Status: Draft_

# System Design (with diagrams)

> The big picture: main parts, how they talk, data flow, key assumptions, and links to important resources (Design Doc). Builds a shared mental model so teammates and reviewers can follow your design.

## Big picture
### Components
- **Client/UI:** The UI will consist of a home page where the user has a navigation bar to go to their desired page (find food, lists, public profile, etc). The home page will greet the user by their name as well as provide an overview of how the application might be useful for the user based on their previous use of the Foodable application.

  Each page in the navigation tab will serve their functionality while maintaining the navigation bar, so that the user can easily navigate to other pages. The integration of AI will allow the UX to drastically improve by simplifying or suggesting actions a user can take to reach their desired goals.

- **API/service(s):** We decided to implement local store ingredient suggestions for the user using the Google Map API. This software allows for displaying interactive maps and customizing them how you want, showing driver routes and updates in real time. This allows for locating nearby stores that have suggested ingredients for the user and give them a detailed route on how to get there.   

  The OpenAI API Integration functional area is responsible for generating recipes from user-provided ingredients. This system connects Foodable to an LLM that can interpret ingredient lists, dietary preferences, and cook times to produce personalized recipe suggestions. Because this feature is the core of Foodable’s value, the API integration must be accurate, performant, and cost-efficient.

- **Data store(s):**
1. Users: Stores user profiles, authentication credentials (hashed), favorite recipes, and social connections.  
2. Recipes: Stores detailed recipe information, including ingredients, steps, images, author ID, and associated tags/categories.  
3. Reviews/Ratings: Stores user feedback linked to a specific recipe ID and user ID.  
4. FoodItems: A potential reference collection for auto-completion or standardizing ingredient names.  

- External dependencies: TBD

### Data flow
1. User logs in --> profile settings retrieved
2. User searches for foods --> request sent to database and AI model --> nutritional summary returned
3. User adds items to grocery list --> stored under their account
4. User posts recipe --> shared to community feed

## Diagram
Use a simple diagram that communicates the main parts and how they talk.
![alt](url)
![System Design](https://github.com/user-attachments/assets/cba5218c-2aac-422e-a7ad-21ed10c37e6c)


## Key assumptions
- AI features are optional enhancements. Core feature such as navigation, manual lists, and basic community viewing remain usable without AI
- The team will prioritize stability and persistence over advanced personalization (budget, moderation, comments) for Alpha.


## Notes for diagrams, images, and rich docs
- Prefer simple diagrams over dense architecture pictures; link to the full design doc if needed.
- If you include images, ensure they have alt text and are stable URLs.

