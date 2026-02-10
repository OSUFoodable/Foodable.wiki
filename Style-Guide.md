# 🎨 Code Style & Documentation Standards

This document serves as the guide for naming, formatting, and commenting in our codebase.

---

## 1. Naming Conventions

### General Rules
* **English Only:** All variable names, function names, and comments must be in English.
* **Descriptive:** Avoid single-letter variables (except `i`, `j` in loops).
    * ❌ `const n = 'John';`
    * ✅ `const firstName = 'John';`

### Frontend (React)
| Item | Case Style | Example |
| :--- | :--- | :--- |
| **Components** | PascalCase | `UserProfile.jsx`, `NavBar.js` |
| **Hooks** | camelCase (prefix `use`) | `useFetchData.js`, `useAuth.js` |
| **Prop Names** | camelCase | `<Button onClick={handleClick} />` |
| **Event Handlers** | camelCase (prefix `handle`) | `handleSubmit`, `handleInputChange` |
| **Boolean Props** | camelCase (prefix `is`/`has`) | `isLoading`, `hasError`, `isVisible` |

### Backend (Node/Express/MongoDB)
| Item | Case Style | Example |
| :--- | :--- | :--- |
| **Files** | camelCase | `userController.js`, `authRoutes.js` |
| **Models** | PascalCase (Singular) | `User.js`, `Product.js` |
| **Database Collections** | lowercase (Plural) | `users`, `products` |
| **API Endpoints** | lowercase (hyphen-sep) | `/api/users/reset-password` |

### Variables & Constants
* **Variables:** `camelCase`
    * `let userCount = 0;`
* **Constants (Global/Config):** `UPPER_SNAKE_CASE`
    * `const MAX_RETRIES = 5;`
    * `const API_BASE_URL = '...';`

---

## 2. Formatting Rules

We enforce these rules using **Prettier** formatting. Please ensure your editor is set to "Format on Save".

* **Indentation:** 4 Spaces (No tabs). If using tabs, ensure your editor is set to interpret tabs as 4 spaces.
* **Semicolons:** Always use semicolons at the end of statements.
* **Quotes:** Use Single Quotes (`''`) for JS strings; Double Quotes (`""`) for JSX attributes.
    * JS: `const name = 'Alice';`
    * JSX: `<div className="container">`
* **Trailing Commas:** ES5 (Objects, Arrays, etc.) — *makes git diffs cleaner.*
* **Line Length:** 80 characters (soft limit), 100 characters (hard limit).
* **Brackets:**
    * Opening brace on the **same line**.
    * `if`/`else` blocks must always use braces, even for one-liners.

**Example:**
```javascript
// ✅ Correct
if (isValid) {
  doSomething();
}

// ❌ Incorrect
if (isValid) doSomething();
```

---

## 3. Comments and Documentation

Comments and Documentation exist to explain and provide detail.

### Function Documentation

For complex functions use the [JSDOC](https://jsdoc.app/about-getting-started) format (`/** ... */`).
* A brief description of what the function does.
* `@param` - Explanation of each parameter.
* `@returns` - Explanation of the return value.

**Example**
```javascript
/**
 * Finds the nth fibonnacci number.
 * @param {number} nth - The fibonnaci number to be found.
 * @returns {number} - The nth fibonnaci number.
 */
function fib(nth) {
     // ...
}
```

### Inline Comments

* Use `//` for single line comments.
* Place comments above the code they refer to, not on the same line.
* Use `TODO:` tags to identify incomplete functions so they can be easily found and completed later.

**Example**
```javascript
// ✅ Good:
// We need to reverse the array to show the newest items first
const sortedItems = items.reverse();

// ❌ Bad:
const sortedItems = items.reverse(); // Reverses the array

// ⚠️ TODO Example:
// TODO: Refactor this to use a switch statement later - [YourName]
```