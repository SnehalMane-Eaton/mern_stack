# Workboard

A production work-order dashboard for small operations teams. Workboard brings order ownership, delivery status, and section-level progress into one calm, searchable workspace. It is an original assessment project with fictional organizations and sample records; it does not contain company data.

## Features

- At-a-glance totals for all orders, the unassigned queue, active work, and completed orders.
- Search across order, customer, project, plant, and engineer; filter by status and plant.
- Create work orders and assign engineers directly from the table.
- Update status and track completed versus total sections.
- MongoDB-backed API with request validation, duplicate detection, and clear API errors.
- Responsive layout with loading, empty, success, and error states.
- Security hardening: HTTP security headers (Helmet) and rate limiting on write endpoints.
- Dockerized for a one-command local stack (API + client + MongoDB).
- Continuous integration runs the test suite and production build on every push.

## Technology

- React 18 and Vite
- Node.js and Express
- MongoDB and Mongoose
- Zod request validation
- Helmet and express-rate-limit
- Lucide icons
- Docker and GitHub Actions

## Architecture

```mermaid
flowchart LR
    A[React SPA<br/>client/] -- HTTP/JSON --> B[Express API<br/>server/]
    B -- Mongoose --> C[(MongoDB)]
```

The client owns presentation and filtering; the API validates every write and persists work orders in MongoDB. The `GET /api/health` endpoint reports API and database connection status.

## Run locally

Requirements: Node.js 20.19+ and a running MongoDB instance (local MongoDB or MongoDB Atlas).

1. In `server/`, copy `.env.example` to `.env` and set `MONGODB_URI`. The example points to a local database.

   ```powershell
   Copy-Item .env.example .env
   ```

2. Install and seed the API:

   ```powershell
   cd server
   npm.cmd install
   npm.cmd run seed
   npm.cmd run dev
   ```

3. In a second terminal, start the React app:

   ```powershell
   cd client
   npm.cmd install
   npm.cmd run dev
   ```

4. Open <http://localhost:5173>. API health is available at <http://localhost:5000/api/health>.

To use MongoDB Atlas, use its connection string in `server/.env` and ensure your network access and database user are configured. Never commit `.env` or database credentials.

### Run with Docker (alternative)

With Docker Desktop installed, start the full stack (MongoDB, API, client) in one command from the project root:

```powershell
docker compose up --build
```

Then seed sample data once the containers are running:

```powershell
docker compose exec server npm run seed
```

Open <http://localhost:4173> for the client and <http://localhost:5000/api/health> for the API.

## API

| Method | Path | Purpose |
|---|---|---|
| GET | `/api/health` | API/database status |
| GET | `/api/jobs` | List jobs; optional `search`, `status`, `priority`, and `plant` query parameters |
| POST | `/api/jobs` | Create a validated job |
| PATCH | `/api/jobs/:id` | Update assignment, status, priority, due date, or section progress |

## Tests and build

```powershell
cd server
npm.cmd test
cd ..\client
npm.cmd run build
```

The server suite includes:

- Zod/Mongoose validation unit tests (no database required).
- End-to-end API integration tests that start a real in-memory MongoDB and the actual Express app, exercising create, duplicate detection, update, and error paths over HTTP. These skip automatically with a clear message if the in-memory MongoDB binary can't be downloaded (common behind a corporate proxy) — they run normally on an unrestricted network or in CI.

The production build checks the React client. GitHub Actions (`.github/workflows/ci.yml`) runs both on every push and pull request.

## Code0 development notes

The assessment asks for evidence of actual use of the Code0 VS Code extension. Do not claim activities that you did not personally perform. During your Code0 sessions, ask it to help with specific tasks in this project, independently check its suggestions against the implementation/tests, and replace the prompts below with your real experience:

1. **API validation review** — Prompt: “Trace work-order create/update validation and identify edge cases. Suggest focused tests.” Independently verify the result with `npm.cmd test` in `server/` and inspect the route behavior.
2. **React workflow review** — Prompt: “Review the create and assign work-order flows for loading, validation, and error states.” Test both a successful write and an API error in the browser.
3. **MongoDB integration review** — Prompt: “Explain how Mongoose persists work orders and how duplicate order numbers are handled.” Verify by seeding, creating a duplicate, and checking the API response.
4. **Responsive UI review** — Prompt: “Inspect the dashboard for accessibility and narrow-screen layout issues; suggest small fixes.” Verify keyboard use and the layout at mobile and desktop widths.

**Record your real prompts, what Code0 suggested, what you independently checked, and the final outcome before submission.** This README is a truthful activity guide, not a claim that those Code0 sessions have already happened.

## Demo and screenshots

Run the app locally using the steps above and capture screenshots with the seeded fictional data. Add your own screenshot links here before publishing. No public hosted demo is included yet.

## Known limitations

- Authentication, roles, and multi-user authorization are not implemented.
- The team list in the assignment dropdown is a small demo roster.
- Filtering and sorting currently operate on the loaded list; pagination is not implemented.
- A MongoDB instance is required; the app intentionally does not silently substitute in-memory data when the API or database is unavailable.
