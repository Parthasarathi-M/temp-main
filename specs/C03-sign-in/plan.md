# Implementation Plan: C03 Sign in so each person sees only their own tasks

**Spec**: `specs/C03-sign-in/spec.md` | **Capability**: `docs/capabilities/C03-sign-in.md`

## Summary

C01 already scopes every task call by an owner id (`TaskRepository.findOwned`, `listByOwner`, `deleteOwned`; a task of another owner is the same as a missing one). The only gap is that the owner id comes from a client-made header (`X-User-Id`). C03 replaces that header with a verified sign-in: a `persons` table, one sign-in endpoint, and a signed, expiring, HttpOnly session cookie that every task route checks. The web gains a sign-in screen and a redirect to it when there is no valid session; the stand-in id is removed. Decisions: `research.md`. Interface: `contracts/auth.md`. Data: `data-model.md`. Proof: `quickstart.md`.

## Technical Context

**Apps touched**: `web` (`apps/web`, web-ui) and `api` (`apps/api`, backend-api), both in repo `temp`; see `docs/architecture/app-components.json`.

**Language/Version**: TypeScript (existing; Bun runtime on the api, React 19 + Vite on the web)

**Primary Dependencies**: no new package. Api: `Bun.password` (argon2id) and `node:crypto` HMAC. Web: React Router, TanStack Query, zod (all present).

**Storage**: PostgreSQL via Drizzle; one new table `persons`, one new migration.

**Testing**: api `bun test` (unit with in-memory fakes, integration with Postgres, e2e against the real process); web `vitest` + msw, and Playwright.

**Target Platform**: Cloud Run (api), the existing static hosting (web), dev only.

**Performance Goals**: SC-001 sign in and see the list in under 30 s (checked by hand in quickstart). The load target in `docs/architecture/architecture-characteristics.md` AC-4 is a design target; no load test is planned here (the spec has no such scenario).

**Constraints**: no secret in the repo (`SESSION_SECRET` read by name from the environment; in dev from Secret Manager like `DATABASE_URL`); no password or token in any log; same message for every failed sign-in; web only; no sign-out, sign-up or reset (spec Out of Scope).

## Standards Check

| Standard                  | Rule                                                              | Plan meets it?                                                                                                    |
| ------------------------- | ----------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| backend-ts (hexagonal)    | `domain-is-pure`                                                  | Yes: `person.ts` and the new error are plain code; hashing and HMAC live in adapters.                             |
| backend-ts (hexagonal)    | `application-uses-ports`                                          | Yes: use cases use `PersonRepository`, `PasswordHasher`, `SessionTokens`, `Clock` ports only.                     |
| backend-ts (hexagonal)    | `adapters-meet-at-composition-root`                               | Yes: only `src/composition-root.ts` wires the new adapters.                                                       |
| backend-ts                | bun, eslint, prettier, `bun test`, coverage 80%                   | Yes: same scripts; every new file has a behaviour test.                                                           |
| frontend-react (features) | `features-are-independent`: no feature imports another            | Yes: `features/sign-in` imports only `shared`; the redirect guard lives in `app/`, which may import features.     |
| frontend-react            | vitest, coverage 80%, function components                         | Yes.                                                                                                              |
| AGENTS.md                 | Strong types, no `any`/`!`/`as` outside a parser, errors as typed | Yes: token check returns a typed result; cookie and body parsing are the only parsers. Domain error is a typed class. |
| AGENTS.md                 | Behaviour tests; fake only a true external thing                  | Yes: fakes only for ports (`test/support/fakes.ts`); e2e uses the real argon2 and Postgres.                       |
| security defaults         | secrets never in code, config or logs                             | Yes: `SESSION_SECRET` by name; a test reads the sign-in log for the password.                                     |

Re-checked after design: no breach kept; Complexity Tracking is empty.

## Project Structure

### Documentation (this capability)

```text
specs/C03-sign-in/
├── spec.md
├── plan.md
├── research.md
├── data-model.md
├── quickstart.md
├── contracts/auth.md
├── checklists/{requirements,security,data-isolation}.md
└── tasks.md
```

### Source Code (all in repo `temp`)

```text
apps/api/
├── drizzle/0003_create_persons.sql                          # new (+ meta snapshot and journal, generated)
├── scripts/create-person.ts                                 # new: makes a test/dev account; password from env PERSON_PASSWORD
├── src/
│   ├── config/env.ts                                        # + SESSION_SECRET (required), SESSION_DAYS fixed at 7 in code
│   ├── domain/person.ts                                     # new: Person, checked email
│   ├── domain/errors.ts                                     # + InvalidCredentialsError
│   ├── application/ports/inbound/{sign-in,authenticate}.ts  # new
│   ├── application/ports/outbound/{person-repository,password-hasher,session-tokens}.ts  # new
│   ├── application/use-cases/{sign-in,authenticate}.ts      # new
│   ├── adapters/inbound/http/auth-routes.ts                 # new: POST /auth/sign-in, GET /auth/me
│   ├── adapters/inbound/http/task-routes.ts                 # ownerOf reads the cookie via Authenticate, not X-User-Id
│   ├── adapters/inbound/http/responses.ts                   # InvalidCredentialsError -> 401 INVALID_CREDENTIALS
│   ├── adapters/inbound/http/server.ts                      # + authRoutes, deps
│   ├── adapters/outbound/persistence/postgres/{schema.ts,drizzle-person-repository.ts}  # persons table, adapter
│   ├── adapters/outbound/system/{bun-password-hasher.ts,hmac-session-tokens.ts}         # new
│   └── composition-root.ts                                  # wire the above
├── test/support/{fakes.ts,auth.ts}                          # + fakes; auth.ts: make persons and sign in as them
├── test/unit/{sign-in,authenticate}.test.ts                 # new
├── test/unit/adapters/{task-routes,auth-routes,hmac-session-tokens}.test.ts  # new / changed
├── test/integration/drizzle-person-repository.test.ts       # new
├── test/e2e/{auth-api,tasks-api}.test.ts                    # new / changed to cookies
├── test/integration/drizzle-task-repository.test.ts         # changed only where it set an owner
├── README.md                                                # sign-in, SESSION_SECRET, create-person
└── infra/src/service.ts, infra/src/database.ts              # + SESSION_SECRET secret in Secret Manager, env on the service

apps/web/
├── src/features/sign-in/{index.ts,sign-in-page.tsx,api/sign-in-client.ts,sign-in-page.integration.test.tsx}  # new
├── src/shared/api/{session.ts,session.test.ts}              # new: session query (GET /auth/me), signed-out marker
├── src/shared/api/current-user.ts (+ .test.ts)              # deleted: the stand-in
├── README.md                                                # stand-in note replaced
├── src/features/tasks/api/tasks-client.ts                   # drop X-User-Id
├── src/app/{routes.tsx,query-client.ts}                     # /sign-in route; guard around the rest; a 401 marks signed-out
├── src/app/layouts/require-sign-in.tsx                      # new: redirect to /sign-in when signed out
├── src/app/routes.integration.test.tsx                      # + redirect cases
├── src/test/mocks/{handlers.ts,tasks-handlers.ts}           # + auth handlers, drop the header
└── e2e/{fixtures.ts,sign-in.spec.ts,tasks.spec.ts}          # new / stub sign-in
```

**Structure Decision**: follow the existing hexagonal api and feature-folder web; one new feature folder; no new app, package or service.

## Complexity Tracking

None.
