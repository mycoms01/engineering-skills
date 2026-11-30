# PLAN — <run key>
## 1. Objective and requirements
## 2. Baseline and impact
Repo / base branch / HEAD / existing changes / out of scope.
## 3. Architecture and constraints
## 4. Task DAG
For each task: ID, Target, Change, Constraints, Read scope, Ownership (exact paths, new/delete/generated), Dependencies, Parallel safety, Acceptance (command + expected exit/output), test resources, worktree/branch and reviewer.
## 5. Definition of Done
- [ ] Each acceptance command passes with evidence.
- [ ] Ownership and independent review verified.
- [ ] All blocking product decisions resolved.
- [ ] Coordinator-only task commits verified.
- [ ] Integration checks: specify exact commands and expected results.
## 6. Decision Log
Link DECISIONS.md; deviations require recorded approval where material.
## 7. Integration and rollback
## 8. Approval and Git policy
User approves plan before implementation. Coordinator commits approved reviewed task changes only. No push/deploy/base merge without user approval.
