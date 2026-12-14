# Travel Weather Planner

A modern, lightweight, and fully responsive web app for planning trips with real-time weather checks and saving destinations to a personal wishlist.

---

## Demo (Animation)

![Travel Weather Planner Demo](https://github.com/reshetovadarina/travelweatherplanner/blob/main/travelweatherplanner.gif)

---

## Features

- **Weather Search & Check:** Finds and displays 6 weather metrics (temperature, feels-like temperature, humidity, pressure, wind speed, and cloud description).
- **Wishlist (Add & Save):** A successful weather search opens a planning form, allowing you to save the city to a separate card feed.
- **Calendar & Personal Notes:** Lets you pick a future trip date (past dates are automatically blocked in the calendar) and add your own wishlist notes.
- **Persistent Local Storage:** All saved cards are stored in the browser's `localStorage` and remain available after reloading the page.
- **Dynamic DOM Updates:** The plans feed updates locally — adding new cities or clicking the "Delete" button changes the interface instantly without reloading the page.
- **Loading Indicator:** During server requests, the search button changes to "Loading..." with an animated spinner, preventing duplicate clicks.
- **Local Validation & Error Handling:** Validates empty inputs, short city names, and non-Latin characters, and catches 404 errors if the entered city does not exist in OpenWeatherMap.

---

## Tech Stack

- **HTML5** — semantic markup and form structure.
- **CSS3** — two-column layout (CSS Grid, Flexbox), variables (`:root`), smooth transitions (`transition`), animations, and responsive media queries.
- **Vanilla JS (ES6+)** — pure JavaScript without third-party frameworks.
- **ES Modules** — modular architecture splitting logic using native `import/export` statements.
- **OpenWeatherMap API** — official asynchronous endpoint (`/data/2.5/weather`) for fetching current weather data.

---

## Project Structure

The project follows a modular file architecture with a clear separation of concerns:

- `index.html` — the single HTML file in the root folder that defines the basic app layout and forms.
- `eslint.config.js` — ESLint configuration for automatic code analysis and JavaScript quality checks.
- `.prettierrc` — Prettier rules for automatic code formatting (indentation, semicolons, quotes).
- `package.json` — npm configuration file listing installed development tools and run scripts.
- `.gitignore` — ignore file that keeps system and temporary files (`.DS_Store`, `.vscode/`, `node_modules/`) out of the repository.
- `css/style.css` — Clean & Soft Travel UI styles, animations, hover effects, and responsive media queries.
- `js/script.js` — main entry point that coordinates both forms and triggers initial data loading.
- `js/api.js` — module for asynchronous requests to the OpenWeatherMap API with error handling and a `switch` statement for HTTP status codes.
- `js/validation.js` — module for isolated input validation (Latin characters for city names, future dates in the calendar).
- `js/renderer.js` — UI rendering module that displays weather cards, the plans list, and targeted error messages.
- `js/storage.js` — data management module (saving, loading, and filtering arrays in the browser's `localStorage`).

---

## Live Demo

Live version of the app hosted online:  
**[https://reshetovadarina.github.io/travel-weather-planner/]**

---

## Note on the API Key

The `js/api.js` file publicly includes a free learning API key (`995dd282529ced4808cb6801f4e1123c`) for the OpenWeatherMap API.

**Why is it stored in the repository?**  
This project is a purely client-side application without a backend server. Because authorization happens entirely on the client side in your browser, hiding the key using server environment variables (`.env`) is technically impossible in this architecture. This key is for demo purposes only, has strict free-tier limits on requests per minute, and contains no billing or private developer data.
