# Data Model: C03 Sign in

## Person (new table `persons`)

| Field         | Type        | Rule                                                              |
| ------------- | ----------- | ----------------------------------------------------------------- |
| id            | uuid, PK    | becomes the `owner_id` of that person's tasks                     |
| email         | text, unique | lower-cased and trimmed before use; must not be empty            |
| password_hash | text        | argon2id hash; never the password; never returned or logged       |
| created_at    | timestamptz |                                                                   |

## Task (existing `tasks`)

No column change: `owner_id` already exists. No foreign key to `persons` (research.md). Rows made under stand-in ids match no person and are never listed.

## Sign-in (not stored)

A signed token carrying `personId` and `expiresAt` (start plus 7 days); valid until `expiresAt`, then refused. Nothing is saved on the server.
