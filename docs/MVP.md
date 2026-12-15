# Agreed MVP: Campus Lost & Found Board

**Status:** draft, to be approved and frozen at hour 6 of the sprint

A feature is a Must Have only if the main scenario (post an item, find it, return it) cannot be completed without it, or if the assignment requires it.

## Core Deliverables

| ID | Feature / MVP element | Priority | Definition of Done |
| --- | --- | --- | --- |
| MVP-1 | Post an item (type, title, category, place, date, contact, PIN) | Must Have | A valid post is saved and appears in the list; a post with an empty required field is rejected with a message |
| MVP-2 | List of open posts | Must Have | All open posts are shown newest first and remain after a server restart |
| MVP-3 | Filter by type and category, keyword search | Must Have | Only posts matching all selected conditions are shown; an empty result shows a message |
| MVP-4 | Close a post as Returned with a PIN | Must Have | The correct PIN removes the post from the open list; a wrong PIN changes nothing |
| MVP-5 | Repository documents and configured task board | Must Have | README.md, CHARTER.md, MVP.md and PRIOR_WORK.md are up to date and linked to board tickets |

## Deferred Features

| Feature | Priority | Rationale for deferring |
| --- | --- | --- |
| Photo upload | Won't Have (v1) | Adds file storage, size limits and moderation; a text description is enough to test the main scenario |
| User accounts and single sign-on | Won't Have (v1) | Needs integration with university systems; a PIN is enough to protect a post in the prototype |
| Automatic matching | Won't Have (v1) | Needs real posts to tune; filters already let the user find an item manually |
| Email / Telegram notifications | Won't Have (v1) | Depends on external services and stored personal contacts |
| Native mobile applications | Won't Have (v1) | Two extra code bases for a team of two; the web page opens in a mobile browser |
