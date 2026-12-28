# Data Isolation Checklist: C03 Sign in so each person sees only their own tasks

**Purpose**: test whether the owner rules in the spec, plan and data model are complete, clear, consistent and measurable. Reviewer audience, standard depth.
**Spec**: [spec.md](../spec.md) | **Plan**: [plan.md](../plan.md) | **Data**: [data-model.md](../data-model.md)

## Completeness

- [x] CHK001 Is each task action (list, view by id, add, edit, mark done, delete) given an owner rule? [Completeness, Spec §FR-005 to §FR-009]
- [x] CHK002 Is the owner of a new task defined? [Completeness, Spec §FR-009]
- [x] CHK003 Is the fate of tasks made under the old stand-in ids defined? [Completeness, Spec §Assumptions]
- [x] CHK004 Is the owner field and its link to a person defined in the data model? [Completeness, data-model.md Task]
- [ ] CHK005 Does the spec say what happens to a person's tasks if the account is removed? [Gap] Account removal is out of scope; left to the spec owner.

## Clarity

- [x] CHK006 Is "not found or not allowed" (AC-7) resolved to one answer? [Clarity, Spec §Assumptions: not found; contracts/auth.md 404]
- [x] CHK007 Is "unchanged" defined for a refused change (nothing saved, even partly)? [Clarity, Spec §FR-007, §AC-10 to §AC-12]

## Consistency

- [x] CHK008 Do FR-008 and the edge case on a missing id give the same answer as another owner's task? [Consistency, Spec §FR-008, §Edge Cases]
- [x] CHK009 Is it consistent that the plan adds no owner column, as C01 already holds one? [Consistency, Spec §Assumptions C01; data-model.md]
- [x] CHK010 Do the success criteria (SC-002, SC-003) match the scenarios that prove them? [Consistency, Spec §SC-002, §SC-003, §AC-6, §AC-10 to §AC-12]

## Measurability

- [x] CHK011 Is "100% of lists show only the signed-in person's tasks" checkable with a stated set-up (two accounts with tasks)? [Measurability, Spec §SC-002, §Story 2]
- [x] CHK012 Is each of edit, mark done and delete checked as its own case? [Measurability, Spec §AC-10, §AC-11, §AC-12]

## Coverage of scenarios and edge cases

- [x] CHK013 Is a person with no tasks while others have some covered? [Coverage, Spec §AC-8]
- [x] CHK014 Is a person on two devices covered? [Coverage, Spec §Edge Cases] Same cookie rule on any device; shown by the two-account tests, no extra test planned.
- [x] CHK015 Is a task added by A hidden from B covered? [Coverage, Spec §AC-13]

## Dependencies and assumptions

- [x] CHK016 Is the dependence on C01's owner-scoped store stated and true in the code? [Dependency, Spec §Assumptions; `apps/api` `TaskRepository` scopes every call by owner]
