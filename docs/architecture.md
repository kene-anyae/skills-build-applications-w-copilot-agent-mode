# OctoFit Tracker architecture

OctoFit Tracker is a three-tier application for a school fitness program. The starter code includes API contracts and intentionally incomplete implementation points so you can use GitHub Copilot agent mode in a test-driven loop.

![Three-tier OctoFit architecture](../.github/images/octofit-architecture.svg)

## Tier boundaries

- **Presentation tier**: React 19, Vite, React Router, Bootstrap, and a shared API client in `octofit-tracker/frontend/src`.
- **Logic tier**: Express and TypeScript routes/services in `octofit-tracker/backend/src` expose `/api/*` behavior on port `8000`.
- **Data tier**: Mongoose models and seed data in `octofit-tracker/backend/src/models` and `src/scripts/seed.ts` persist to MongoDB on port `27017`.

## Ports and environment rules

- MongoDB: `27017`
- Express API: `8000`
- Vite frontend: `5173`
- The browser calls relative `/api` paths. Vite proxies them to `http://localhost:8000`, so the unauthenticated API port stays private in Codespaces. `VITE_API_BASE_URL` can override the base URL.

## API contract

| Capability | Method and path | Expected behavior |
| --- | --- | --- |
| Activity tracking | `GET /api/activities`, `POST /api/activities` | List and create valid activity records. POST accepts `userId`, `teamId`, `type`, and `minutes`; `userId` and `teamId` must be well-formed IDs for an existing user and team; otherwise respond with a deliberate 4xx (never a 500 from a cast error). A created activity stores the submitted `user`, `team`, `type`, and `minutes` plus computed `points` and `occurredAt`. |
| Teams | `GET /api/teams`, `POST /api/teams` | List and create teams with members. Created and listed teams keep the submitted `name` and `mascot`. Reject a team without a name with `400`. |
| Leaderboard | `GET /api/leaderboard` | Return teams ordered by the sum of their activity points, highest first. Each entry has `teamName`, `totalPoints`, and a 1-based `rank`. |
| Workout suggestions | `GET /api/workouts/suggestions/:userEmail` | Recommend workouts from recent activity patterns for the matching seeded user's email address. The first suggestion's `focus` matches that user's goal or recent activity, with a `reason` explaining why. An email with no matching user returns a deliberate 4xx (for example, `404`). |

## Implementation decisions

Record your plan here before editing code.

- Presentation tier decision: Implement focused React route components that consume the shared API client. Preserve loading, empty, success, and accessible error states for all four capabilities.
- Logic tier decision: Keep HTTP concerns in Express routes and validation/data operations in `octofitService.ts`. Return deliberate 4xx responses for invalid input or missing records rather than exposing database cast errors.
- Data tier decision: Add required Mongoose validation to the existing models, preserve seeded records and sentinel data, and keep seed operations idempotent.
- Activity tracking approach: Validate `userId` and `teamId` as ObjectIds and verify that both referenced records exist. Create activities with the submitted references, type, and minutes; compute positive points and set `occurredAt`.
- Team management approach: Require a team name and mascot, default members to an empty array, validate submitted member references, and expose teams with their member IDs.
- Leaderboard approach: Aggregate `Activity.points` by team, sort totals descending, and assign a 1-based rank to each team entry.
- Workout suggestions approach: Resolve the user by email, derive or match an appropriate workout focus from the user's goal or recent activity, and return a clear reason with the suggested workout. Return 404 for an unknown email.

## Test plan

Record the commands you run and what each failure means.

- Data-tier command: `npm run test:data --prefix octofit-tracker/backend`
- Data-tier implementation order: Add and verify Mongoose required fields and defaults before implementing API behavior.
- API command: `npm run test:api --prefix octofit-tracker/backend`
- API implementation order: Implement activity/team validation and creation, then leaderboard aggregation, then user-specific workout suggestions.
- Frontend command: `npm test --prefix octofit-tracker/frontend`
- Frontend implementation order: After the API contract passes, replace placeholder cards and implement loading, empty, success, and accessible failure states.
- Backend build command: `npm run build --prefix octofit-tracker/backend`
- Frontend build command: `npm run build --prefix octofit-tracker/frontend`
- Completion check: Run all three test suites and both builds after the implementation order is complete; do not push or open a pull request.
