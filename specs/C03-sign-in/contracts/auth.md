# Contract: auth (api)

Served under `/api` as well as unprefixed, like every route (`apps/api/src/adapters/inbound/http/server.ts`). Errors use the existing body `{ "error": { "code", "message" } }`.

| Call                | Request                              | Success                                                           | Failure                                                                   |
| ------------------- | ------------------------------------ | ----------------------------------------------------------------- | ------------------------------------------------------------------------- |
| `POST /auth/sign-in` | JSON `{ email: string, password: string }` | 200 `{ id, email }` and `Set-Cookie: session=...; HttpOnly; Secure; SameSite=Lax; Path=/; Max-Age=604800` | 401 `INVALID_CREDENTIALS`, same message for wrong or empty email or password, no cookie; 400 `BAD_REQUEST` for a body that is not that shape |
| `GET /auth/me`       | cookie                               | 200 `{ id, email }`                                               | 401 `UNAUTHENTICATED`                                                     |

## Changed: every task route (`/tasks`, `/tasks/:id`)

- The caller is the person in a valid, unexpired `session` cookie. No cookie, a bad signature or an expired one gives 401 `UNAUTHENTICATED` and no task data.
- `X-User-Id` is no longer read.
- Another person's task, or a missing one, gives 404 `NOT_FOUND` for read, edit, mark done and delete (unchanged).
- A new task is owned by the cookie's person.
