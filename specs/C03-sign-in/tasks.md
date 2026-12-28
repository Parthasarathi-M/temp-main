# Tasks: C03 Sign in so each person sees only their own tasks

**Input**: the documents in `specs/C03-sign-in/`

**Prerequisites**: plan.md and spec.md (required); research.md, data-model.md, contracts/auth.md and quickstart.md are present. All paths below are in repo `temp`.

**Tests**: written first, at least one per acceptance scenario, each seen failing before its code.

## Format: `[ID] [P?] [Story] Description in file`

- **[P]**: can run in parallel (other files, no unfinished task needed)
- **[Story]**: the user story the task belongs to
- Every task names its exact file

## Phase 1: Setup

- [ ] T001 Add the `persons` table per data-model.md Person, and generate migration 0003, in `apps/api/src/adapters/outbound/persistence/postgres/schema.ts` and `apps/api/drizzle/0003_create_persons.sql`
- [ ] T002 [P] Require `SESSION_SECRET` by name in config (fail at start if missing), and add it to the env examples, in `apps/api/src/config/env.ts`

---

## Phase 2: Foundational

**Purpose**: the pieces every story signs in with. No story starts before this phase is done.

- [ ] T003 [P] Add `Person` with a checked, lower-cased email, and `InvalidCredentialsError`, in `apps/api/src/domain/person.ts` and `apps/api/src/domain/errors.ts`
- [ ] T004 [P] Add the ports `SignIn`, `Authenticate`, `PersonRepository`, `PasswordHasher`, `SessionTokens` in `apps/api/src/application/ports/` (`inbound/sign-in.ts`, `inbound/authenticate.ts`, `outbound/person-repository.ts`, `outbound/password-hasher.ts`, `outbound/session-tokens.ts`); token check returns a typed result, not `undefined`
- [ ] T005 [P] Add in-memory `InMemoryPersonRepository`, a fake `PasswordHasher` and `SessionTokens` (shared fakes) in `apps/api/test/support/fakes.ts`
- [ ] T006 [P] Unit test AC-4 and AC-5 (token layer): a token with a changed person id, a bad signature or a past expiry is refused, and a valid one gives its person, in `apps/api/test/unit/adapters/hmac-session-tokens.test.ts`
- [ ] T007 Build `HmacSessionTokens` (HMAC-SHA256, constant-time compare, 7 days, clock port) in `apps/api/src/adapters/outbound/system/hmac-session-tokens.ts` (depends on T006)
- [ ] T008 [P] Build `BunPasswordHasher` (argon2id) in `apps/api/src/adapters/outbound/system/bun-password-hasher.ts`
- [ ] T009 [P] Integration test, no AC of its own, supports AC-1 to AC-2: `DrizzlePersonRepository` finds a saved person by email, and not an unknown one, in `apps/api/test/integration/drizzle-person-repository.test.ts` (proved in CI)
- [ ] T010 Build `DrizzlePersonRepository` in `apps/api/src/adapters/outbound/persistence/postgres/drizzle-person-repository.ts` (depends on T001, T009)
- [ ] T011 [P] Add `scripts/create-person.ts` (email as argument, password from env `PERSON_PASSWORD`) and `apps/api/test/support/auth.ts` (make a person, sign in, return the cookie) in `apps/api/scripts/create-person.ts` and `apps/api/test/support/auth.ts`

**Checkpoint**: the foundation is ready; the stories can start

---

## Phase 3: User Story 1 - Sign in and land on my task list (Priority: P1) MVP

**Goal**: a person signs in and lands on their list; no or expired sign-in gets nothing and goes to the sign-in screen.

**Independent Test**: sign in with a known account, then open the app with no sign-in, and check where each ends.

### Tests for User Story 1 (write first, see them fail)

- [ ] T012 [P] [US1] Unit test AC-1 and AC-2: correct credentials give the person and a token; wrong password, unknown email, empty email and empty password all fail with the same `InvalidCredentialsError` message, in `apps/api/test/unit/sign-in.test.ts`
- [ ] T013 [P] [US1] Unit test AC-4 and AC-5: `Authenticate` refuses a missing token and one past its expiry (advance `FixedClock` 7 days), in `apps/api/test/unit/authenticate.test.ts`
- [ ] T014 [P] [US1] Unit test AC-1 and AC-2: `POST /auth/sign-in` sets an HttpOnly cookie on success and none, with 401 `INVALID_CREDENTIALS`, on failure; `GET /auth/me` gives 401 without a cookie, in `apps/api/test/unit/adapters/auth-routes.test.ts`
- [ ] T015 [P] [US1] Unit test AC-5: every task route returns 401 and no task data with no cookie, in `apps/api/test/unit/adapters/task-routes.test.ts` (replaces the `X-User-Id` cases)
- [ ] T016 [US1] E2E test AC-1, AC-2, AC-4, AC-5 against the real process: sign in then list (AC-1); wrong credentials (AC-2); a cookie signed with the test secret but expired, and a tampered one, on `GET`, `PATCH` and `DELETE` (AC-4); a sweep that reads the route list from the running app and calls each task route with no cookie, so a new route is covered (AC-5); the captured log of a sign-in holds neither the password nor the token; in `apps/api/test/e2e/auth-api.test.ts` (proved in CI)
- [ ] T017 [P] [US1] Web integration test AC-1 and AC-2: correct details on the sign-in page land on `/tasks`; wrong details keep the page, show "sign-in failed" and no task, in `apps/web/src/features/sign-in/sign-in-page.integration.test.tsx`
- [ ] T018 [P] [US1] Web integration test AC-3 and AC-4: opening `/tasks` signed out redirects to `/sign-in` with no task shown; a 401 on a task action redirects to `/sign-in`, in `apps/web/src/app/routes.integration.test.tsx`
- [ ] T019 [P] [US1] Web unit test AC-4: a 401 from any query marks the session signed out, in `apps/web/src/shared/api/session.test.ts`
- [ ] T020 [US1] E2E (browser) test AC-1 and AC-3: sign in lands on the list; opening the list address signed out lands on sign-in, in `apps/web/e2e/sign-in.spec.ts` (proved in CI)

### Build for User Story 1

- [ ] T021 [US1] Build `SignInUseCase` and `AuthenticateUseCase` (unknown email checked against a fixed dummy hash) in `apps/api/src/application/use-cases/sign-in.ts` and `apps/api/src/application/use-cases/authenticate.ts` (depends on T003, T004, T007, T008, T010)
- [ ] T022 [US1] Build `auth-routes.ts` (`POST /auth/sign-in`, `GET /auth/me`, cookie per contracts/auth.md), map `InvalidCredentialsError` to 401 in `responses.ts`, and add it to `server.ts` in `apps/api/src/adapters/inbound/http/auth-routes.ts`, `responses.ts`, `server.ts`
- [ ] T023 [US1] Replace `ownerOf` (X-User-Id) with the verified person from the cookie in `apps/api/src/adapters/inbound/http/task-routes.ts` (depends on T021)
- [ ] T024 [US1] Wire the new adapters and use cases in `apps/api/src/composition-root.ts`
- [ ] T025 [P] [US1] Build `session.ts` (session query on `GET /auth/me`, signed-out marker) in `apps/web/src/shared/api/session.ts`
- [ ] T026 [P] [US1] Build the sign-in feature (client, page with email and password, one failure message) in `apps/web/src/features/sign-in/` (`index.ts`, `sign-in-page.tsx`, `api/sign-in-client.ts`)
- [ ] T027 [US1] Add the `/sign-in` route, the `RequireSignIn` guard around the other routes, and a 401 handler in the query client, in `apps/web/src/app/routes.tsx`, `apps/web/src/app/layouts/require-sign-in.tsx`, `apps/web/src/app/query-client.ts` (depends on T025, T026)
- [ ] T028 [US1] Remove the stand-in: delete `current-user.ts` and its test, drop the `X-User-Id` header, and update the msw handlers and e2e stubs, in `apps/web/src/shared/api/current-user.ts`, `apps/web/src/features/tasks/api/tasks-client.ts`, `apps/web/src/test/mocks/`, `apps/web/e2e/`

**Checkpoint**: User Story 1 works and is tested on its own

---

## Phase 4: User Story 2 - See only my own tasks (Priority: P1)

**Goal**: each person's list holds only their own tasks.

**Independent Test**: two accounts that each hold tasks; sign in as each and compare lists.

### Tests for User Story 2 (write first, see them fail)

- [ ] T029 [US2] E2E test AC-6, AC-7, AC-8, AC-13: A lists exactly A's tasks (AC-6); A asks for B's task id and for an id that does not exist, and gets the same 404 with no detail (AC-7); a person with no tasks gets an empty list while others have tasks (AC-8); A adds a task, it shows for A and not for B (AC-13), in `apps/api/test/e2e/tasks-api.test.ts` (proved in CI)

### Build for User Story 2

- [ ] T030 [US2] Move the task e2e helpers from `X-User-Id` to cookies from `signInAs` in `apps/api/test/e2e/tasks-api.test.ts` and `apps/api/test/integration/drizzle-task-repository.test.ts` where they set an owner (no product code is expected here; the owner scoping is C01's, and a red result is fixed at its root)

**Checkpoint**: User Stories 1 and 2 each work on their own

---

## Phase 5: User Story 3 - Change only my own tasks (Priority: P1)

**Goal**: a person changes only their own tasks.

**Independent Test**: sign in as A; try each change on one of A's tasks and one of B's.

### Tests for User Story 3 (write first, see them fail)

- [ ] T031 [US3] E2E test AC-9, AC-10, AC-11, AC-12: A edits, marks done and deletes A's task and the list shows it (AC-9); A's edit, mark done and delete of B's task are each refused and B's task is unchanged and still exists (AC-10, AC-11, AC-12), in `apps/api/test/e2e/tasks-api.test.ts` (proved in CI)

### Build for User Story 3

- [ ] T032 [US3] No new code expected: the use cases already refuse another owner's task as not found; if T031 is red, fix the cause in `apps/api/src/application/use-cases/` (one file per action: `change-task-title.ts`, `set-task-done.ts`, `delete-task.ts`)

**Checkpoint**: all three stories work on their own

---

## Phase 6: Polish

- [ ] T033 [P] Add the `SESSION_SECRET` secret in Secret Manager, the runtime access and the Cloud Run env on the service, in `apps/api/infra/src/database.ts` and `apps/api/infra/src/service.ts`
- [ ] T034 [P] Document sign-in, `SESSION_SECRET` and `scripts/create-person.ts` in `apps/api/README.md`, and replace the stand-in note in `apps/web/README.md`
- [ ] T035 Run the checks in `specs/C03-sign-in/quickstart.md` (lint, types, all tests, coverage of at least 80% in each app, the 30-second hand check)

---

## Dependencies & Execution Order

- **Setup**: no dependencies
- **Foundational**: after Setup; blocks every story
- **US1** first (it replaces the identity source); US2 and US3 after US1's api build (T021 to T024) since their tests sign in
- **Polish**: after the stories
- Within a story: tests first and failing, then modules, endpoints, wiring

## Parallel Opportunities

- Setup: T002 beside T001
- Foundational: T003, T004, T005, T006, T008, T009, T011 together (T007 after T006; T010 after T009)
- US1 tests: T012 to T015, T017 to T019 together; T016 after T011 and T020 after T016 (it uses the same sign-in)
- US1 build: api (T021 to T024) beside web (T025, T026), then T027, T028
- US2 and US3 each have one test file that they share (`tasks-api.test.ts`), so run T029 to T031 in order
- Polish: T033, T034 together

## Implementation Strategy

1. Setup, then Foundational
2. US1: stop and check it on its own (the smallest slice worth shipping: no task is reachable without sign-in)
3. US2, then US3, each checked on its own

## Scenario coverage

| AC | Test tasks |
| -- | ---------- |
| AC-1 | T012, T014, T016, T017, T020 |
| AC-2 | T012, T014, T016, T017 |
| AC-3 | T018, T020 |
| AC-4 | T006, T013, T016, T018, T019 |
| AC-5 | T006, T013, T015, T016 |
| AC-6, AC-7, AC-8, AC-13 | T029 |
| AC-9 to AC-12 | T031 |
