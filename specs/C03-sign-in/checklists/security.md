# Security Checklist: C03 Sign in so each person sees only their own tasks

**Purpose**: test whether the sign-in and secret requirements in the spec and plan are complete, clear, consistent and measurable. Reviewer audience, standard depth.
**Spec**: [spec.md](../spec.md) | **Plan**: [plan.md](../plan.md)

## Completeness

- [x] CHK001 Is the failure answer for wrong credentials defined, including that it does not say which part was wrong? [Completeness, Spec §FR-002]
- [x] CHK002 Is the answer for an empty email or password defined? [Completeness, Spec §Edge Cases]
- [x] CHK003 Is the refusal for a request with no valid sign-in defined for every task request? [Completeness, Spec §FR-004]
- [x] CHK004 Is the sign-in lifetime stated? [Completeness, Spec §Assumptions]
- [x] CHK005 Is it stated how a password is kept (never in plain form) and where the signing key comes from? [Completeness, Plan §Constraints, research.md]
- [ ] CHK006 Does the spec say what happens after many failed sign-ins in a row (limit, delay or none)? [Gap] Spec silent; the plan adds no limit. Only the spec owner can set it.
- [ ] CHK007 Does the spec say what makes an email or a password acceptable (format, length)? [Gap] Accounts are made outside the product, so the plan sets no rule; left to the spec owner.

## Clarity

- [x] CHK008 Is "expired" tied to a number? [Clarity, Spec §Assumptions: 7 days]
- [x] CHK009 Is "refused as unauthenticated" distinct from "not found or not allowed" in the contract? [Clarity, Spec §AC-4, §AC-7; contracts/auth.md 401 vs 404]
- [x] CHK010 Is the cookie's reach limited (HttpOnly, Secure, SameSite) in the contract rather than left to the build? [Clarity, contracts/auth.md]

## Consistency

- [x] CHK011 Do the web and the api agree that the api is the one that enforces access, with the web only redirecting? [Consistency, Spec §FR-003 and §FR-004; Plan §Summary]
- [x] CHK012 Is the removed stand-in (`X-User-Id`) named in both the spec assumptions and the plan files? [Consistency, Spec §Assumptions; Plan §Source Code]
- [x] CHK013 Do the characteristics (no secret in the repo, none in logs) have a matching test in the plan? [Consistency, Gap closed by tasks.md T016]

## Measurability

- [x] CHK014 Can "100% of task requests without a valid sign-in are refused" be checked for routes added later? [Measurability, Spec §SC-004; the route-list sweep in tasks.md]
- [x] CHK015 Can "no password or session token in logs" be checked? [Measurability, docs/architecture/architecture-characteristics.md AC-3; tasks.md T016]
- [x] CHK016 Is "under 30 seconds" measurable with a described check? [Measurability, Spec §SC-001; quickstart.md]

## Coverage of scenarios and edge cases

- [x] CHK017 Is each of the five sign-in scenarios (AC-1 to AC-5) matched to at least one test level? [Coverage, Spec §Story 1; tasks.md]
- [x] CHK018 Is the sign-in that expires while the list is open covered? [Coverage, Spec §Edge Cases, §AC-4]
- [x] CHK019 Is an altered or forged session covered, not only an expired one? [Coverage, Gap closed in plan: signed token, tested in tasks.md T006, T016]
- [x] CHK020 Is the same answer for a task id that does not exist covered? [Coverage, Spec §FR-008, §AC-7]

## Dependencies and assumptions

- [x] CHK021 Is the dependence on a secret held outside the repo (SESSION_SECRET) in the deploy files, not only the code? [Dependency, Plan §Source Code infra]
- [x] CHK022 Is the assumption that accounts are made outside the product backed by a way to make them? [Assumption, Spec §Assumptions; Plan scripts/create-person.ts]
