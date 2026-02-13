_Owner: Bryan Piedra | Last updated: 2026-02-12 | Status: Draft_

# How it Works

## Purpose
Details on the ideas behind the code; keep it digestible and link to deeper resources.

## Overview
- TBD

## Key algorithms / flows
- React Context for User Authentication: We use the React createContext() API. It provides authentication-related state and functions through the Context Provider, allowing a user to stay logged in even with a refresh or switching pages. The Authentication Context contains a user, idToken, and accessToken for authentication and for retrieving user data stored in the DB.

  Additionally, there are three essential functions used for authentication purposes. useEffect hook will check localStorage for authentication tokens to restore previous user, helps avoid unnecessary user login. The login() function decodes the token to assign user and logout() to remove user to revoke access to sensitive user info.


## Why this design
- React Context for User Authentication: Prevents prop drilling and allows any component in the application to access authentication data and methods through the use of the AuthContext that is wrapped in the App (main) component. This centralizes authentication logic and keeps the application architecture clean, scalable, and maintainable. 
 
- Link to [System Design (with diagrams)](<System Design (with diagrams)>)
- Link to [Decision Log (short design notes)](<Decision Log (short design notes)>) / [Architecture Decision Records (ADRs)](<Architecture Decision Records (ADRs)>)

