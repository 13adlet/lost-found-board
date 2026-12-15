# Project Charter: Campus Lost & Found Board

**Status:** draft, to be approved by hour 6 of the sprint

**Team:** Adilet Zhambyl, Aksungkar Ganiyatov (SE-2420)

## Problem Statement

Students who lose or find an item on campus have no single place to report it. Messages are spread across group chats, where they scroll out of view and cannot be filtered by item, place or date. As a result, found items stay unclaimed and owners repeat the same question in several chats.

## Stakeholders

| Stakeholder | Role / interest | Influence | Engagement strategy |
| --- | --- | --- | --- |
| Instructor / Product Owner | Evaluates the charter, MVP and evidence against CLO1 and CLO3 | High | Artifact reviews, demo and defense |
| Project team (Adilet Zhambyl, Aksungkar Ganiyatov) | Plans, builds, reviews and documents the project | High | Syncs at hours 0, 6, 24 and 42 of the sprint, then weekly; shared repository and task board |
| Student who lost an item | Needs to search found items quickly | Medium | Walkthrough of the search scenario in week 3 |
| Student or staff member who found an item | Needs to post an item in a few steps | Medium | Walkthrough of the posting scenario in week 3 |
| Campus reception / security desk | May store found items and receive questions about them | Low | Informed after the MVP is accepted |

## Objectives

- **Academic objective:** demonstrate project initiation, MVP scoping, workspace setup and team coordination aligned with CLO1 and CLO3.
- **Product objective:** deliver by 20 December 2026, 18:00 (hour 48) a working, tested web prototype where a user can post a lost or found item, find it with filters, and close the post when the item is returned.
- **Validation objective:** test the prototype with at least 3 students by 27 December 2026 and fix the problems they find before the final release.
- **Governance objective:** deliver every change after the baseline through a ticket, a feature branch and a reviewed Pull Request.

## Scope

**In scope**

- Posting a lost or found item with title, category, place, date and contact
- List of open posts, newest first
- Filters by type and category, and keyword search
- Closing a post as Returned with a 4-digit PIN set by its author
- Repository with README.md, CHARTER.md, MVP.md and PRIOR_WORK.md, and a configured task board

**Out of scope**

- User accounts and university single sign-on
- Photo upload
- Automatic matching of lost and found posts
- Email or Telegram notifications
- Native iOS and Android applications

Scope is frozen at hour 6 of the sprint (19 December, 00:00). Any new idea after that becomes a change-request ticket and is not built during the sprint. The team decides on these tickets once, in week 5.

## Success Criteria

| No. | Criterion | Measure | Evidence |
| --- | --- | --- | --- |
| 1 | Charter and MVP approved | Both members approve by hour 6; the instructor accepts with no open scope issues | Approved Pull Request with CHARTER.md and MVP.md |
| 2 | Workspace ready | Repository and board are configured by hour 6; each member has at least one meaningful commit by hour 24 | Commit history and board activity |
| 3 | MVP shipped in 48 hours | 100% of P1 sprint tickets are in Done by hour 48 | Board, Pull Request merge times and the mvp-v1 tag |
| 4 | MVP flows work | Post, list, filter and close scenarios pass with 0 blocking defects | MVP checklist, automated test run and demo recording |
| 5 | Baseline is traceable | Snapshot contains the date, commit hash and status of every baseline item | PRIOR_WORK.md and the baseline tag |
| 6 | No scope creep | 0 features added to the MVP after hour 6 | History of MVP.md and change-request tickets |
| 7 | Changes are reviewed | 100% of Pull Requests are linked to a ticket and approved by the other member | List of merged Pull Requests |
| 8 | Users can complete the main scenario | At least 3 students try it in week 3; each posts and finds an item without help | Walkthrough notes in docs/USER_WALKTHROUGHS.md |
