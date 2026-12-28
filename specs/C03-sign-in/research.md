# Research: C03 Sign in

## Session form

- **Decision**: a signed token `personId.expiresAt.hmac` (HMAC-SHA256 with `SESSION_SECRET`), sent as an HttpOnly, Secure, SameSite=Lax cookie, 7 days (spec Assumptions); checked with a constant-time compare and the clock port.
- **Rationale**: no session table or new package; expiry is in the token; the web cannot read it (no token in script-reachable storage); Lax stops cross-site writes.
- **Alternatives**: server-side session table (extra table and clean-up, no gain for one list); JWT library (new dependency for the same thing); token in localStorage (script-readable).

## Password storage

- **Decision**: `Bun.password` argon2id behind a `PasswordHasher` port. An unknown email is checked against a fixed hash made at start-up, so the answer and its time do not reveal whether the email exists.
- **Rationale**: built in, current, nothing to add.
- **Alternatives**: bcrypt or scrypt package (new dependency).

## Same answer for a task of another owner

- **Decision**: no change. `findOwned` already returns nothing for another owner and the use cases throw `NotFoundError` (404). Tests now prove it with two real accounts.

## Old stand-in tasks

- **Decision**: no foreign key from `tasks.owner_id` to `persons.id`, so old rows stay as they are and are shown to no one (spec Assumptions).
- **Alternatives**: a FK (the migration would fail on the old rows).

## Creating accounts

- **Decision**: `scripts/create-person.ts`, run by hand or by tests' support code; the password comes from the environment, never an argument or a file. It is not a product feature (spec Out of Scope).

## Expired session in the web

- **Decision**: the shared http client already throws `ApiError` with the status; the query client marks the session signed-out on any 401, and the guard redirects. One path covers AC-3 and AC-4.
