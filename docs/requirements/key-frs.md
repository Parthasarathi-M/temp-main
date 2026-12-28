# Key functional requirements

Source: `docs/product/vision.md` (End state: each person signs in and sees only their own tasks) and `docs/capabilities/C03-sign-in.md`.

- FR-1: A person with an account can sign in, and then lands on their own task list. (C03)
- FR-2: A person who is not signed in, or whose sign-in has expired, is sent to the sign-in screen and sees no task; every task request they make is refused as unauthenticated. (C03)
- FR-3: A signed-in user sees in their task list only the tasks they own; the tasks of any other user never appear. (C03)
- FR-4: A signed-in user who tries to edit, mark done or delete a task owned by another user is refused, and that task is unchanged. (C03)

Notes:

- C03 depends on C01 (manage tasks); the task list and task actions themselves are not restated here.
- Creating an account and signing out are not in C03 as written; they are not key FRs of iteration 0 until the person adds them.
