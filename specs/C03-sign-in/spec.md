# Capability Specification: C03 Sign in so each person sees only their own tasks

**Capability**: `docs/capabilities/C03-sign-in.md`

**Status**: Draft

## User Scenarios & Testing _(mandatory)_

### User Story 1 - Sign in and land on my task list (Priority: P1)

A person who has an account signs in and arrives at their own task list. A person who is not signed in, or whose sign-in has expired, cannot reach any task and is sent to the sign-in screen.

**Why this priority**: Without a verified identity nothing else in this capability can work; it is the gate to every task.

**Independent Test**: Can be fully tested by signing in with a known account, then visiting the app with no sign-in, and checking where each ends up.

**Acceptance Scenarios**:

1. **AC-1**: **Given** a person with an account who is on the sign-in screen, **When** they give their correct credentials, **Then** they land on their own task list [FR-1]
2. **AC-2**: **Given** a person on the sign-in screen, **When** they give wrong credentials, **Then** they stay on the sign-in screen, see a message that sign-in failed, and see no task [C03]
3. **AC-3**: **Given** a person who is not signed in, **When** they open the task list address, **Then** they are sent to the sign-in screen and see no task [FR-2]
4. **AC-4**: **Given** a person whose sign-in has expired, **When** they try to view or change a task, **Then** the request is refused as unauthenticated and they are sent to the sign-in screen [FR-2]
5. **AC-5**: **Given** a request for any task with no sign-in, **When** it is made directly, **Then** it is refused as unauthenticated and returns no task data [FR-2]

---

### User Story 2 - See only my own tasks (Priority: P1)

A signed-in person sees in their task list only the tasks they own. Tasks of other people never appear.

**Why this priority**: This is the privacy promise of the product's end state; sign-in has no value without it.

**Independent Test**: Can be fully tested with two accounts that each hold tasks; sign in as each in turn and compare lists.

**Acceptance Scenarios**:

1. **AC-6**: **Given** persons A and B each own tasks, **When** A is signed in and opens the task list, **Then** the list shows exactly A's tasks and none of B's [FR-3]
2. **AC-7**: **Given** B owns a task, **When** A asks for that task by its identifier, **Then** A is told it is not found or not allowed and no detail of it is shown [FR-3]
3. **AC-8**: **Given** a person with no tasks of their own while others have tasks, **When** they sign in, **Then** they see an empty list [C03]
4. **AC-13**: **Given** A is signed in, **When** A adds a task, **Then** it appears in A's list and in no one else's [FR-3]

---

### User Story 3 - Change only my own tasks (Priority: P1)

A signed-in person can edit, mark done and delete their own tasks, and cannot do any of these to a task owned by someone else.

**Why this priority**: Hiding other people's tasks is not enough if they can still be altered.

**Independent Test**: Can be fully tested by signing in as A and trying each change on one of A's tasks and one of B's tasks.

**Acceptance Scenarios**:

1. **AC-9**: **Given** A is signed in and owns a task, **When** A edits it, marks it done or deletes it, **Then** the change takes effect and shows in A's list [C03]
2. **AC-10**: **Given** A is signed in and B owns a task, **When** A tries to edit that task, **Then** the request is refused and the task is unchanged [FR-4]
3. **AC-11**: **Given** A is signed in and B owns a task, **When** A tries to mark it done, **Then** the request is refused and the task is unchanged [FR-4]
4. **AC-12**: **Given** A is signed in and B owns a task, **When** A tries to delete it, **Then** the request is refused and the task still exists for B [FR-4]

---

### Edge Cases

- A person's sign-in expires while the task list is open: the next action is refused and they are sent to the sign-in screen; nothing they typed changes any task.
- A person is signed in on two devices: both see the same own tasks, none of anyone else's.
- A person submits a task identifier that does not exist: the answer is the same as for a task owned by another person, so ownership is not revealed.
- Tasks that existed before sign-in was introduced have no real owner (see Assumptions).
- A person signs in with an empty identifier or empty password: sign-in fails with the same message as wrong credentials.

## Requirements _(mandatory)_

### Functional Requirements

- **FR-001**: Users MUST be able to sign in with their account credentials and then land on their own task list.
- **FR-002**: System MUST refuse sign-in for wrong or empty credentials, without saying which part was wrong.
- **FR-003**: System MUST send a person who is not signed in, or whose sign-in has expired, to the sign-in screen and show no task.
- **FR-004**: System MUST refuse every task request that has no valid sign-in as unauthenticated.
- **FR-005**: System MUST list only the tasks owned by the signed-in person.
- **FR-006**: System MUST allow a signed-in person to edit, mark done and delete only tasks they own.
- **FR-007**: System MUST refuse a change to a task owned by another person and leave that task unchanged.
- **FR-008**: System MUST give a task owned by another person and a task that does not exist the same answer.
- **FR-009**: System MUST give each newly added task to the signed-in person as its owner.

### Key Entities

- **Person**: someone with an account; has credentials and owns tasks.
- **Sign-in**: the proof that a request comes from one person; has a start and an expiry.
- **Task**: defined in C01; here it gains exactly one owner, a Person.

## Success Criteria _(mandatory)_

### Measurable Outcomes

- **SC-001**: A person with an account can sign in and see their task list in under 30 seconds.
- **SC-002**: In a test with two accounts holding tasks, 100% of lists show only the signed-in person's tasks.
- **SC-003**: 100% of attempts to edit, mark done or delete another person's task are refused and leave the task unchanged.
- **SC-004**: 100% of task requests made without a valid sign-in are refused and return no task data.

## Assumptions

- Sign-in uses an email address and a password. Reason: the simplest widely understood method for one person managing their own tasks; the vision names no other.
- Creating an account and signing out are out of this capability, as the key FRs note. Reason: C03 as written lists neither. Accounts needed for testing are created outside the product. This was a scope-changing choice; the smallest option was taken.
- A person who tries another person's task is told "not found" (same as a missing task). Reason: it keeps ownership hidden; it is the safest choice.
- A sign-in lasts 7 days, then expires. Reason: a reasonable default for a personal list; the value can be changed later without changing this spec.
- The web app is the only platform for this spec. Reason: the vision leaves web or mobile open; web is what is already built.
- The existing stand-in, where each browser makes up its own user id, is replaced by the signed-in person; the existing tasks made under stand-in ids stay with those ids and are not shown to any signed-in person. Reason: no safe way to tell whose they are; showing them would break the own-tasks-only rule.
- C01 (manage tasks) is built and its task actions are unchanged apart from the owner rule.

## Out of Scope

- Team or shared tasks (vision).
- Anything beyond a basic todo list (vision).
- Creating an account, signing out, password reset, changing a password, sign-in with a third-party account.
- Moving old stand-in tasks to a real account.
- Mobile apps.
- Defining the task list and task actions themselves (C01).
