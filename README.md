# Reece Hannah's Portfolio & Hospital Triage App

This repository contains the updated portfolio for **Project Deliverable #3**, featuring a full-stack **Hospital Triage App** built for Assignment #3.

## Tech Stack & Design System
- **Frontend:** HTML5, CSS3, Vanilla JavaScript (ES6+)
- **Backend:** Node.js, Express.js
- **Database:** SQLite via `better-sqlite3`
- **Design System:** Custom "Galaxy" theme using `Inter`, `Fira Code`, and `Press Start 2P` fonts with CSS variables for a unified color palette.

---

## Part 1: Hospital Triage App

### What it does
The Hospital Triage App is an emergency room waitlist management system.
- **Admin Dashboard:** Triage staff can register patients, assign a severity level (1-5), assign a doctor and room, re-triage patients, and update their status (`WAITING`, `IN_TREATMENT`, `DISCHARGED`).
- **Patient Portal:** Patients sign in with their name and a 3-letter code to view their current status and a live estimated wait time. The wait time updates automatically every 15 seconds based on the severity of patients ahead of them in the queue.

### Technical Documentation
- **Database Schema (ERD):** The SQLite database mirrors the ERD, utilizing an associative entity (`TriageAssessment`) to resolve the many-to-many relationship between Patients and Priorities. 
- **REST API:** The Express server acts as a state machine, exposing routes like `POST /api/patient/login` and `GET /api/admin/queue`. All critical wait-time logic is handled server-side to prevent client-side spoofing.
- **Transactions:** When a patient is registered, the `Patient` and initial `TriageAssessment` inserts, plus the `Room` occupancy update, are wrapped in a single `better-sqlite3` transaction to ensure data integrity.
- **Graceful Constraints:** The database enforces a `UNIQUE` constraint on patient names + codes. The server catches `SQLITE_CONSTRAINT_UNIQUE` errors and returns a `409 Conflict` with a friendly error message instead of crashing.

### App Setup Instructions
To run the Triage App locally:
1. Navigate to the app folder:
   `cd emergency-waitlist`
2. Install dependencies:
   `npm install`
3. Initialize and seed the database:
   `npm run seed`
4. Start the server:
   `npm start`
   The app will be running at `http://localhost:3000`.

---

## Part 2: Portfolio Setup (Project Deliverable #3)

To view the portfolio with the live Triage App demo embedded, you **must** serve the portfolio via a local web server. Opening `index.html` directly from the file system (`file://`) will block the iframe from connecting to `localhost` due to browser security policies.

### How to run the Portfolio:
1. Open a **new terminal** and navigate to the `portfolio-project2` root folder (where `index.html` is located).
2. Start a local web server. If you have Node.js installed, you can use `npx`:
   `npx serve .`
   *(Alternatively, use Python: `python -m http.server 8000`)*
3. Click the local link provided in the terminal (e.g., `http://localhost:3000` or `http://localhost:3001`).
4. **Important:** Ensure the Triage App server is running simultaneously in a *different* terminal on port 3000. The portfolio's iframe is hardcoded to look for `http://localhost:3000`.

### Portfolio Design System Notes
- No new CSS files or themes were created for this deliverable. 
- The new Triage App section strictly adheres to the Deliverable #2 design system, reusing the existing `.demo-window`, `.section-title`, `.doc-grid`, `.resume-card`, and `.api-table` components. 
- Added a new **Data & Persistence** and **Async & AJAX** card to the "Learning" section to demonstrate integration of additional technologies learned throughout the course.