# Issue tracker: Jira

Issues and specs for this repo live in Jira project `<PROJECT_KEY>` on the Atlassian site `<SITE>` (for example `acme.atlassian.net`). Use the Atlassian MCP server for all operations. If it isn't connected, stop and tell the user; don't fall back to guessing at URLs.

## Conventions

- **Create an issue**: `createJiraIssue` with `projectKey`, `issueTypeName`, `summary` and `description` (Markdown). Use the issue types in **Issue types** below.
- **Read an issue**: `getJiraIssue` by key (`<PROJECT_KEY>-123`). Read comments with `listJiraIssueComments`.
- **List / search issues**: `searchJiraIssuesUsingJql`, for example `project = <PROJECT_KEY> AND labels = "needs-triage" AND statusCategory != Done`.
- **Comment on an issue**: `addOrEditJiraIssueComment`.
- **Apply / remove labels**: `editJiraIssue`, updating the `labels` field. Jira labels can't contain spaces.
- **Change status**: `transitionJiraIssue`. Transition names are per-workflow, so read the available transitions first.
- **Parent / child**: set the `parent` field on create or edit (an Epic parents Stories; a Story parents Sub-tasks). Without a usable parent, put `Part of <KEY>` at the top of the child description.
- **Blocking**: Jira **issue links** of type `Blocks` (the child "is blocked by" the blocker). Create the link with the Atlassian MCP's generic write tool: find the operation with `discover` ("create issue link"), then run it with `executeWrite`. Where links aren't available, fall back to a `Blocked by: <KEY>, <KEY>` line at the top of the child description. A ticket is unblocked when every blocker is in a Done status category.
- **Count open blockers**: `searchJiraIssuesUsingJql` with `issue in linkedIssues(<KEY>, "is blocked by") AND statusCategory != Done`; zero results means startable.
- **Close**: post the explanation as a comment, then `transitionJiraIssue` to the Done (or Won't Do) status.

If the Atlassian site hosts more than one cloud, resolve the id once with `getAccessibleAtlassianResources` and pass it as `cloudId` on every call.

Create issues only in project `<PROJECT_KEY>`. Before the first create of a session, confirm the project key with the user if it was not stated in this file.

## Issue types

- Spec: `Epic` (or the team's equivalent; edit this line to match).
- Ticket: `Story` by default, `Bug` for defects, `Task` for chores.
- Wayfinder map: `Epic` labelled `wayfinder:map`. Wayfinder tickets: `Story` or `Task` under that Epic.

## When a skill says "publish to the issue tracker"

Create a Jira issue, then report its key and URL. For a batch (`/to-tickets`, `/wayfinder`), show the plan and create one ticket first for confirmation before creating the rest.

## When a skill says "fetch the relevant ticket"

Read it as in **Read an issue** above. The user will normally pass a key or a browse URL.

## Wayfinding operations

Used by `/wayfinder`. The **map** is an Epic with **child** issues as tickets.

- **Map**: an Epic labelled `wayfinder:map`, holding the Notes / Decisions-so-far / Fog body in its description.
- **Child ticket**: an issue whose `parent` is the map Epic. Labels: `wayfinder:<type>` (`research`/`prototype`/`grilling`/`task`). Once claimed, the ticket is assigned to the driving dev.
- **Blocking**: see **Blocking** under Conventions.
- **Frontier query**: `searchJiraIssuesUsingJql` for `parent = <map-key> AND statusCategory != Done AND assignee is EMPTY`, then drop any with an open blocker; first in map order wins.
- **Claim**: assign the issue to the current user with `editJiraIssue`, the session's first write.
- **Resolve**: post the answer as a comment, `transitionJiraIssue` to Done, then append a context pointer (gist + link) to the map's Decisions-so-far.
