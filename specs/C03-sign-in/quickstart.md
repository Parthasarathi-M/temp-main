# Quickstart: C03 Sign in

Contracts: `specs/C03-sign-in/contracts/auth.md`. Data: `specs/C03-sign-in/data-model.md`.

## Set-up

1. In `apps/api`: start Postgres (`docker-compose.yml`), set `SESSION_SECRET` in `.env` and `.env.test` (any long random value; both files stay out of git), run `bun run db:migrate`.
2. Make two accounts: `PERSON_PASSWORD=<value> bun scripts/create-person.ts a@example.test`, then the same for `b@example.test`.

## Checks

| Run                                                  | Should show                                                                                      |
| ---------------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| `bun test` in `apps/api`                             | all green: unit, integration, e2e (AC-1 to AC-13 on the api side, the no-secret-in-log check)   |
| `bun run lint` and `bun run typecheck` in `apps/api` | no findings                                                                                      |
| `bun run test` (vitest) in `apps/web`                | all green, coverage at least 80%                                                                 |
| `bunx playwright test` in `apps/web`                 | sign-in and redirect journeys green                                                              |
| By hand: open the web app, sign in as `a@example.test` | the task list shows within 30 s (SC-001); signing in as `b@example.test` shows none of A's tasks |
