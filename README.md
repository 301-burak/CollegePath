# CollegePath 2.0

CollegePath 2.0 is a local college and career planning prototype for high school students. It combines an editable academic profile, rule-based career exploration and roadmaps, a small sourced university catalog, a personalized action plan, and a persistent checklist.

Career and action-plan suggestions are starting points for exploration, not professional or individualized guidance. University information is a reference to official sources, not an admissions assessment.

## Features

### Academic Profile

- Save grade level (9–12), weighted and unweighted GPA, completed courses, course level (Regular, Honors, AP, IB, Dual Credit), grade, school year, SAT Math, SAT Reading and Writing, ACT Composite, and test dates.
- Add, edit, and delete course and test-score records.
- Course grades accept A–F with optional +/- or a percentage from 0 to 100. GPA accepts a broad numeric range from 0 to 10; schools use different GPA scales and weighting.
- SAT section scores are 200–800; ACT Composite scores are 1–36.

### Career Recommendations and Roadmaps

- Match selected interests to curated career recommendations.
- Open roadmaps for Cybersecurity; Software Engineering / Computer Science; Mechanical Engineering; Medicine / Healthcare; Business / Finance; and Law.
- Roadmaps include suggested courses and advanced options, technical and soft skills, extracurricular ideas, projects, and flexible grade-by-grade guidance for grades 9–12.
- Saved courses are matched to roadmap course categories so the app can acknowledge related coursework and show possible subjects to explore next.
- Career catalog, interest selections, and roadmap content are handled in the frontend; career recommendations do not call an external AI service. Interest selections and selected pathway are not saved across page reloads.

### University Goal Tracker

- Search and save or remove goals from a starter catalog: Harvard, MIT, Stanford, UT Austin, and Boston University.
- Review location, official admissions link, application materials, testing policies, published score ranges when verified, and deadlines when verified.
- Each admissions fact includes its source URL and last-verified date. Details not verified for this catalog are labeled **“Not verified — check official admissions website.”**
- Published score ranges describe the source’s stated cohort; they are not minimums or admission guarantees. The app does not calculate admission probabilities or GPA cutoffs.
- General preparation ideas are suggestions, not university requirements.

### Personalized Action Plan

- Generate rule-based suggestions from the saved profile, selected career pathway, saved university goals, catalog facts, and current checklist.
- Group suggestions by category and display priority and an explanation of why each was suggested.
- Reuse the curated roadmap course, activity, and project content. Acknowledge saved courses, note missing profile information, and avoid assuming that a school offers a suggested course.
- University reminders link to the official catalog sources and distinguish verified from unverified facts.
- Add recommendations to My Checklist. A duplicate title is detected case-insensitively with surrounding whitespace ignored. The plan itself is generated in the browser and is not separately persisted; chosen checklist items are saved in SQLite.
- The selected career pathway is page state. Use **Refresh saved information** in the Action Plan after changing profile details or university goals.

### My Checklist

- Add tasks and mark them complete or incomplete.
- Tasks and completion state persist in SQLite across page refreshes and backend restarts, provided the same database file is used.
- Checklist items can be created and updated, but there are no edit or delete endpoints.

## Technology

- Frontend: React 19 and Vite 8
- Backend: Node.js and Express 5
- Database: SQLite using `better-sqlite3`
- Client scripts: `dev`, `build`, `lint`, `test`, and `preview`
- Server scripts: `start`, `dev`, and `test`

## Architecture

```mermaid
flowchart LR
    Student[Student browser] --> React[React + Vite frontend]
    React -->|/api requests through Vite proxy| Express[Express API on port 3001]
    Express -->|better-sqlite3| SQLite[(server/data/collegepath.db)]
    Migrations[Additive SQL migrations] --> SQLite
    Catalog[Curated university catalog and source facts] -->|Upsert at server startup| SQLite
    SQLite --- Profile[student_profile]
    SQLite --- Courses[student_courses]
    SQLite --- Scores[student_test_scores]
    SQLite --- Universities[universities and university_facts]
    SQLite --- Goals[student_university_goals]
    SQLite --- Checklist[checklist_items]
    React -->|Fetch profile, goals, catalog, and checklist| Express
    React -->|Local rules use saved records and career catalog| ActionPlan[Personalized Action Plan]
    ActionPlan -->|Selected action via recommendation endpoint| Express
    Express -->|Add recommendation to existing checklist| Checklist
```

The client sends API requests to `/api`; Vite proxies these requests to Express at `http://127.0.0.1:3001` during local development. In production, Express uses the platform-provided port and binds to `0.0.0.0`. CORS allows only the origin configured by `FRONTEND_URL`. Career recommendations, roadmaps, and the Action Plan rules run in the frontend. The Action Plan loads saved profile data, university goals/catalog data, and checklist tasks; when a student chooses an action, it sends that task to the existing checklist API.

## Run Locally in VS Code

Prerequisites: Node.js 20.19+ or 22.12+ and npm. Open the repository folder in VS Code. Use two integrated terminals and leave both running.

**Terminal 1 — Express backend:**

```sh
cd server
npm ci
npm start
```

The API listens at `http://127.0.0.1:3001`.

**Terminal 2 — Vite frontend:**

```sh
cd client
npm ci
npm run dev
```

Open the Local URL printed by Vite (normally `http://localhost:5173/`). If the default port is busy, Vite selects and prints another available port.

In Windows PowerShell, `Set-Location server` and `Set-Location client` can be used in place of `cd server` and `cd client`.

## Public Demo Deployment

### Railway backend

Create a Railway service from this repository with the service root directory set to `server`. Use `npm start` as the start command; the existing start script runs `node index.js`. Railway supplies `PORT`. Add a Railway persistent volume mounted at `/data`, then configure:

| Variable | Value |
| --- | --- |
| `NODE_ENV` | `production` |
| `DATABASE_PATH` | `/data/collegepath.db` |
| `FRONTEND_URL` | The exact deployed Vercel origin, such as `https://collegepath-demo.vercel.app` (no trailing slash) |

The backend listens on `0.0.0.0` in production and creates the database directory/file as needed. If your Railway volume uses a different mount point, set `DATABASE_PATH` to a database file inside that mount. Railway provides `PORT` automatically; do not hard-code it. `COLLEGEPATH_DATABASE_PATH` remains supported as a fallback for existing local setups, but use `DATABASE_PATH` for new deployments.

### Vercel frontend

Set the project root directory to `client`, build command to `npm run build`, and output directory to `dist`. Configure the Vercel environment variable `VITE_API_URL` to the Railway backend origin (for example, `https://collegepath-production-b5f34044.up.railway.app`, without a trailing slash). The frontend uses this base URL for API requests in production. Leave it unset for local development; Vite's `/api` proxy continues to forward requests to `http://127.0.0.1:3001`. Set Railway's `FRONTEND_URL` to the exact deployed Vercel origin so its CORS policy allows the frontend. Do not put secrets in `VITE_` variables; they are embedded in the public frontend build.

### Public-demo privacy

This app has no authentication or account separation. All visitors share the same profile, university goals, and checklist, and the API accepts writes. CORS only controls which browser origins may read responses; it is not authentication and does not prevent direct API requests. Use sample data only, never enter or publish real student information, and start with a fresh Railway database rather than copying a local database file. Keep database files and environment files out of Git; do not add API keys or passwords to the repository.

## Run in GitHub Codespaces

The app has no Codespaces-specific configuration. Create or open a Codespace for this repository. Use two terminals in that Codespace and keep both processes running.

**Terminal 1 — Express backend:**

```sh
cd server
npm ci
npm start
```

**Terminal 2 — Vite frontend:**

```sh
cd client
npm ci
npm run dev -- --host 0.0.0.0
```

Open the forwarded Vite port shown in the Codespaces **Ports** tab. Keep the forwarded port private; do not make it public. Express remains bound to loopback inside the Codespace, and the Vite proxy forwards API requests to it. Do not enter real student data in a shared or publicly reachable Codespace.

## Local API

All routes are served by Express. Requests with a JSON body use `Content-Type: application/json`. The Vite frontend uses the same paths through its `/api` proxy. Student profile, goal, and checklist routes have no authentication; they are for the private local prototype only.

| Method | Path | Request | Response and behavior |
|---|---|---|---|
| `GET` | `/api/health` | — | `200` with `{ "status": "ok" }`. |
| `GET` | `/api/profile` | — | `200` with `{ "profile": { "gradeLevel", "weightedGpa", "unweightedGpa", "updatedAt" }, "courses": [...], "testScores": [...] }`. Empty profile values are `null`; collections are arrays. |
| `PUT` | `/api/profile` | `{ "gradeLevel": 11, "weightedGpa": 4.2, "unweightedGpa": 3.8 }`; use `null` for unset values. | `200` with the saved profile. Grade must be `null` or an integer from 9 to 12; GPA values must be `null` or numbers from 0 to 10. |
| `GET` | `/api/courses` | — | `200` with an array of this local profile’s course records. |
| `POST` | `/api/courses` | `{ "courseName": "Biology", "level": "Honors", "grade": "A-", "schoolYear": "2025-2026" }` | `201` with the new course. Course name is 1–120 characters; level is Regular, Honors, AP, IB, or Dual Credit; grade is A–F (optional +/-) or 0–100; school year must contain consecutive years. |
| `PUT` | `/api/courses/:id` | Same fields as `POST /api/courses`. | `200` with the updated course; `400` for invalid input or ID; `404` if no course has that ID. |
| `DELETE` | `/api/courses/:id` | — | `204` on deletion; `400` for invalid ID; `404` if no course has that ID. |
| `GET` | `/api/test-scores` | — | `200` with an array of this local profile’s score records. |
| `POST` | `/api/test-scores` | `{ "testType": "sat_math", "score": 720, "testDate": "2026-03-14" }`; `testDate` may be `null`. | `201` with the new score. `testType` is `sat_math`, `sat_reading_writing`, or `act_composite`; scores are integer 200–800 for SAT sections and 1–36 for ACT. Dates must be valid `YYYY-MM-DD` dates or `null`. |
| `PUT` | `/api/test-scores/:id` | Same fields as `POST /api/test-scores`. | `200` with the updated score; `400` for invalid input or ID; `404` if no score has that ID. |
| `DELETE` | `/api/test-scores/:id` | — | `204` on deletion; `400` for invalid ID; `404` if no score has that ID. |
| `GET` | `/api/universities?search=MIT` | Optional `search` query, up to 80 characters. | `200` with catalog entries matching name, location, or catalog ID. Each entry includes `id`, `name`, `location`, `admissionsUrl`, and `facts` with `type`, `title`, `text`, `status`, `sourceUrl`, and `lastVerified`. Invalid search input returns `400`. This is catalog data, not student data. |
| `GET` | `/api/university-goals` | — | `200` with saved goals, each containing `id`, `universityId`, and `createdAt`. |
| `POST` | `/api/university-goals` | `{ "universityId": "mit" }` | `201` with the saved goal; `400` for invalid ID format; `404` when the ID is not in the catalog; `409` for a duplicate goal. |
| `DELETE` | `/api/university-goals/:id` | — | `204` on deletion; `400` for invalid ID; `404` if no goal has that ID. |
| `GET` | `/api/checklist` | — | `200` with checklist items, newest first. Each item contains `id`, `title`, `completed`, and `created_at`. |
| `POST` | `/api/checklist` | `{ "title": "Ask my counselor about course options", "completed": false }`; `completed` is optional and defaults to `false`. | `201` with the created item. Title must contain 1–200 characters; `completed` must be boolean. |
| `POST` | `/api/checklist/recommendation` | `{ "title": "Explore a supervised project" }` | `201` with a new incomplete checklist item. A case-insensitive duplicate (ignoring surrounding whitespace) returns `409` with `{ "error": "...", "item": <existing item> }`. Title must contain 1–200 characters. |
| `PATCH` | `/api/checklist/:id` | `{ "completed": true }` or `{ "completed": false }` | `200` with the updated item; `400` for invalid ID or non-boolean value; `404` if no item has that ID. |

Malformed JSON receives `400`. Other unexpected server errors receive `500` with a generic error response.

## SQLite, Migrations, and Existing Data

The default database file is `server/data/collegepath.db`. The backend creates `checklist_items` and `schema_migrations` if they do not already exist. It reads sorted `.sql` files from `server/src/migrations/` and applies each unapplied migration in a transaction, recording its filename in `schema_migrations`.

- `001_academic_profile.sql` adds the single-student profile, courses, test scores, their constraints, and indexes.
- `002_university_goals.sql` adds the university catalog, sourced facts, saved university goals, and an index.
- Catalog entries and facts are upserted at server startup. This maintains catalog content without deleting saved university goals.
- No separate action-plan tables exist. The generated plan is browser state; adding an action inserts it into the existing checklist.
- Migrations are additive; they do not drop or rewrite existing checklist rows. The migration runner skips files already recorded as applied.

To confirm which migrations have run, inspect only the migration names:

```sql
SELECT version, applied_at
FROM schema_migrations
ORDER BY version;
```

To verify saved data without printing course names, scores, or checklist text, inspect row counts:

```sql
SELECT 'checklist_items' AS table_name, COUNT(*) AS row_count FROM checklist_items
UNION ALL
SELECT 'student_profile', COUNT(*) FROM student_profile
UNION ALL
SELECT 'student_courses', COUNT(*) FROM student_courses
UNION ALL
SELECT 'student_test_scores', COUNT(*) FROM student_test_scores
UNION ALL
SELECT 'student_university_goals', COUNT(*) FROM student_university_goals;
```

The `.db`, `.sqlite`, `.sqlite3`, `.env`, and `node_modules` patterns are excluded by `.gitignore`. A fresh clone or Codespace creates its own database; it does not fetch another machine’s ignored local records. Keep backups private and do not replace the database file when it contains data you need.

## University Admissions Information: Sources and Limitations

The starter catalog contains Harvard, MIT, Stanford, UT Austin, and Boston University. Verified facts include the official source URL and catalog last-verified date (`2026-11-04`). Admissions policies and deadlines can change, so open the source and verify the information for the application cycle you intend to use.

Catalog details marked **“Not verified — check official admissions website.”** were not confirmed for this catalog and should not be treated as facts. Published test-score ranges are cohort-specific context, not minimums or promises. Preparation and extracurricular ideas are optional suggestions, never requirements. The app does not invent admission probabilities, guaranteed thresholds, or GPA cutoffs.

## Privacy and Local-Prototype Limitations

This is a single-student prototype with **no authentication or account separation**. The academic profile, university goals, and checklist are shared by anyone using the same deployment. Never use real student information in a public deployment, and do not treat CORS as access control. Use sample data only.

Career and action-plan suggestions are rule-based and exploratory, not a measure of career fit or admission likelihood. Career interest choices and the selected Action Plan pathway are not persisted. University admissions facts are a small catalog and require rechecking with official sources.

## Demo Day Walkthrough

1. **Academic Profile:** Show the saved grade, courses, grades, GPA, and test records. Explain that this information is reused by roadmaps and the Action Plan rather than entered again.
2. **Career Roadmaps:** Select interests in Career Recommendations, open a roadmap, and point out saved-course acknowledgements alongside optional course, skill, activity, project, and grade-level suggestions.
3. **University Goals:** Search the catalog, inspect official source links and last-verified dates, and show how verified and unverified details are distinguished. Saved university goals persist in SQLite.
4. **Action Plan:** Select a pathway (or open a roadmap first), review recommendation categories, priorities, and “Why this fits” explanations. Point out that course suggestions account for saved courses and school availability is not assumed. Add an action only if you intend to keep it in the checklist.
5. **Checklist persistence:** Find the added task in My Checklist and mark it complete. Refresh the page to confirm that checklist items and completion states remain saved. No checklist delete endpoint is provided, so avoid adding temporary tasks to a database you need to keep unchanged.

## Build, Lint, and Tests

Run the frontend commands from `client/`:

```sh
npm run build
npm run lint
npm test
```

Run the API and SQLite tests from `server/`:

```sh
npm test
```

The server tests use temporary SQLite files and do not modify the default local database.
