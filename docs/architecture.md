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

- Presentation tier decision: Keep route components in `octofit-tracker/frontend/src/components`, use the shared `getJson` client for all API calls, and render loading, empty, success, and accessible error states for each capability.
- Logic tier decision: Keep Express routes thin and put validation and business behavior in `octofit-tracker/backend/src/services/octofitService.ts`. Convert invalid IDs, missing references, and unknown users into deliberate 4xx errors rather than allowing Mongoose cast errors or internal failures.
- Data tier decision: Define required fields and relationships in Mongoose schemas, and use `seed.ts` for stable upserts that preserve unrelated application data and reconcile demo team memberships.
- Activity tracking approach: Validate body fields and ObjectIds before lookup, confirm that the referenced user and team exist, calculate points from the activity minutes, set `occurredAt` when creating the record, and expose lean list/create results.
- Team management approach: Validate `name` and `mascot`, default `members` to an empty array, accept existing member ObjectIds, and return the submitted team fields in both create and list responses.
- Leaderboard approach: Aggregate activity `points` by team, sort descending, and map the sorted teams to `teamName`, `totalPoints`, and a 1-based `rank`.
- Workout suggestions approach: Find the user by email; use their fitness goal and recent activity pattern to select matching workouts, with a descriptive reason. Return a 404 for an unknown email.

## Test plan

- Data-tier command: `npm run test:data --prefix octofit-tracker/backend`
  - Failure means Mongoose schema validation or seed behavior does not satisfy the data contract.
- API command: `npm run test:api --prefix octofit-tracker/backend`
  - Failure means route/service behavior or API response shape does not satisfy the contract.
- Frontend command: `npm test --prefix octofit-tracker/frontend`
  - Failure means a route view, API request, or accessible loading/empty/error state is incomplete.
- Backend build command: `npm run build --prefix octofit-tracker/backend`
  - Failure means the backend TypeScript compilation must be corrected.
- Frontend build command: `npm run build --prefix octofit-tracker/frontend`
  - Failure means the React/TypeScript application or Vite bundle must be corrected.

Run the tiers from bottom to top. After completing data models and seed behavior, run the data suite; after implementing services and routes, run the API suite; after completing the React views and API client usage, run the frontend suite. Finally run both build commands and keep all five checks passing without authentication or unrelated data changes.
