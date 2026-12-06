# Budget Planner (Firebase)
**Student:** Muhammad Izharulhaq
**Roll Number:** S25BDOCS1M01124
**Class:** BS-CS 4th, Section 4M

**Course:** BS-CS 4th – ADBMS (CS208) – Firebase Project Assignment
**Assigned project:** Personal Budget Planner — set category budgets, log spending and show remaining amounts.

A small web app where a student signs up, sets a monthly budget for each spending category, logs expenses, and instantly sees how much is spent and how much is remaining per category and overall.

## Tech stack
- HTML, CSS, vanilla JavaScript (ES modules, no build step)
- Firebase Authentication (Email/Password)
- Cloud Firestore
- Firebase Spark (free) plan only. No Storage, Functions, SMS auth or billing account.

## Features
- **Authentication:** sign up, sign in, sign out, input validation and friendly error messages.
- **Category budgets (CRUD):** add, view, edit, delete a budget for each category per month. Duplicate categories in the same month are blocked. Deleting a category also deletes its expenses.
- **Spending log (CRUD):** add, view, edit, delete expenses with amount, date and note.
- **Remaining amounts:** each category shows spent, remaining, percentage used and a progress bar (turns amber at 80% and red when over budget). A summary row shows total budget, total spent, total remaining and the number of categories over budget.
- **Queries & updates:**
  - Live listeners (`onSnapshot`) update the UI instantly.
  - Filter: `where("uid", "==", currentUser.uid)` and `where("month", "==", selectedMonth)`, plus a category filter in the UI.
  - Sort: budgets A–Z, expenses newest first.
  - Small queries with `limit()`.

## Firestore data model
`budgets/{id}`
| field | type |
|---|---|
| uid | string (owner) |
| category | string (1–40) |
| limit | number (> 0) |
| month | string `YYYY-MM` |
| createdAt | timestamp |

`expenses/{id}`
| field | type |
|---|---|
| uid | string (owner) |
| budgetId, category | string |
| amount | number (> 0) |
| date | string `YYYY-MM-DD` |
| month | string `YYYY-MM` |
| note | string (≤100) |
| createdAt | timestamp |

## Security rules
See `firestore.rules`.
- Authentication is required for everything.
- Every document stores the owner's `uid`; a user can only read, update or delete documents where `uid == request.auth.uid`, and can only create documents with their own uid.
- The `uid` field cannot be changed on update.
- Field types and ranges are validated.
- All other paths are denied.
- This app has no admin or shared features, so no admin role is needed.

## Run locally
1. Create a Firebase project (Spark plan, no billing account).
2. Enable **Authentication → Email/Password**.
3. Create a **Firestore Database** (production mode) and paste `firestore.rules` into the Rules tab, then Publish.
4. Register a **Web app** in Project settings and copy the config into `firebase-config.js`.
5. Serve the folder (ES modules do not work from `file://`):
   ```
   python -m http.server 8000
   ```
   Open http://localhost:8000

## Deploy
Deployed as a static site (GitHub Pages / Vercel, no build command).
In Firebase Authentication → Settings → Authorized domains, the deployed domain is added.

## Test account
Create your own account on the sign-up screen. Never share service account keys.
