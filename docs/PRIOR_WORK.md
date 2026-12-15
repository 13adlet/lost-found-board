# Prior-Work Snapshot: Campus Lost & Found Board

- **Snapshot date:** 15 December 2026 (week 2 of 10)
- **Repository:** https://github.com/13adlet/campus-lost-found
- **Baseline:** branch main, tag baseline, commit [INSERT COMMIT HASH]

The hash is added to PRIOR_WORK.md in the first Pull Request after the baseline, because a commit cannot contain its own hash.

## State of Materials at the Baseline

| Item | State at baseline | Location |
| --- | --- | --- |
| Problem and idea | Described from the team's own observation; no user interviews conducted yet | docs/CHARTER.md (draft) |
| Scope and MVP list | First draft, not yet approved | docs/MVP.md (draft) |
| Data model | Draft of one entity, Post, with its fields and rules | docs/data-model-draft.md |
| Technology stack | Selected: Node.js with Express, HTML / CSS / JavaScript, JSON file storage | README.md |
| Branch protection, templates and task board | Not configured; set up after the baseline commit | – |
| Application code | Not started | – |
| Tests | Not started | – |

## Initial Risks

| Risk | Impact | Response |
| --- | --- | --- |
| 48 hours are not enough for all features | MVP is incomplete at hour 48 | Only four product features; P2 work is dropped first; hours 42–48 are kept for testing and fixes |
| New ideas appear during the sprint | Must Have tickets slip | Scope freeze at hour 6; new ideas become change-request tickets |
| With two members, Pull Requests wait for review | Work is blocked | Small Pull Requests; the other member reviews within 1 hour during working blocks |
| Merge conflicts in shared files | Rework | Short-lived branches, one ticket per branch, frontend and server code in separate folders |
| Fatigue leads to mistakes | Defects before the demo | Two planned night breaks; no new features after hour 42 |
| Problem statement is not yet confirmed by users | Wrong priorities | Walkthroughs with at least 3 students in week 3; results become tickets |
