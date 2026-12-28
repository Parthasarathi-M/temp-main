# Architecture characteristics

Source: `docs/product/vision.md`, `docs/requirements/key-frs.md`, `docs/capabilities/C03-sign-in.md`, `/project/project.json`. Scope is iteration 0: a basic personal todo list. The vision sets no success target yet, so these are design targets, not product promises.

- AC-1: Data isolation. A signed-in user can never read or change another user's task.
  - Comes from: FR-3, FR-4 (C03).
  - Target: 0 cross-user reads or writes in the automated isolation suite (list, edit, mark done, delete as user B on user A's task ids; each returns not found or forbidden and leaves the task unchanged).
  - Check: a behaviour test run by one script in the pipeline; any breach fails the build.

- AC-2: Access control. Every task operation needs a verified sign-in.
  - Comes from: FR-1, FR-2 (C03).
  - Target: 100% of task routes return an unauthenticated error with no session and with an expired session; 0 task routes reachable without the check.
  - Check: a test that reads the route list from the app and calls each route with no session and with an expired one, so a new route is covered.

- AC-3: Credential and secret safety. No secret is in the repository and no password is stored in plain form.
  - Comes from: FR-1 (C03).
  - Target: 0 secrets in the repository (signing keys and provider settings are referenced by name from the environment); 0 high or critical findings from the secret and dependency scans; 0 passwords or session tokens in logs.
  - Check: secret and dependency scans in the pipeline fail the build; a test reads the captured log of a sign-in and finds no credential.

- AC-4: Sign-in responsiveness. Checking who the user is does not slow a task action.
  - Comes from: FR-1, FR-2 (C03).
  - Target: sign-in completes with p95 of 2 seconds or less, and the per-request sign-in check adds 20 ms or less at p95, with 20 concurrent users.
  - Check: a load test against the dev environment, run by one script, reports both figures.

- AC-5: Testability and deployability. A change is proved and shipped by one repeatable path.
  - Comes from: FR-1 to FR-4 (C03); `/project/project.json` (done is checks-green, dev on gcp with deploy).
  - Target: one script runs all behaviour tests, lint and type checks in 10 minutes or less; every FR has at least one behaviour test that names it; a merge to main deploys to dev with no manual step and a failed check blocks it.
  - Check: pipeline run time and a trace table from FR ids to test names, read from the CI result.

## Not an iteration 0 characteristic

- Scalability beyond one person's list, team or shared tasks: out of scope in the vision.
- Mobile or offline use: the platform question is open in the vision.
