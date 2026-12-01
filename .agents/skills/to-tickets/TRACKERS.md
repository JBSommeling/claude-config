# Trackers

Shared by the to-tickets and wayfinder skills: how to find the tracker and how to create, read, link and close tickets on it.

## Pick the tracker

Parse the host of `git remote get-url origin`:

- `github.com`, or a host where `gh auth status --hostname <host>` exits 0 → **GitHub**.
- `dev.azure.com`, `*.visualstudio.com`, `vs-ssh.visualstudio.com` → **Azure Boards**.
- Anything else, or no remote → **local files**, after asking the user.

The user can override the pick (for example "use local files").

## GitHub

Use the `gh` CLI for all operations.

- **Create an issue**: `gh issue create --title "..." --body "..."`. Use a heredoc for multi-line bodies.
- **Read an issue**: `gh issue view <number> --json number,title,body,labels,comments`.
- **List issues**: `gh issue list --state open --json number,title,body,labels,comments --jq '[.[] | {number, title, body, labels: [.labels[].name], comments: [.comments[].body]}]'` with appropriate `--label` and `--state` filters.
- **Make an issue a sub-issue of a parent**: `gh issue create --parent <parent> ...`, or `gh issue edit <parent> --add-sub-issue <child>` afterwards (`gh` 2.94+). Older `gh` (before 2.94) needs the fallback: `gh api --method POST repos/<owner>/<repo>/issues/<parent>/sub_issues -F sub_issue_id=<child-db-id>` (database id, as in **Blocking** below). Without sub-issues, put `Part of #<parent>` at the top of the child body.
- **Blocking**: GitHub's **native issue dependencies**, the canonical, UI-visible representation. Add an edge with `gh issue create --blocked-by <n>,<n> ...` or `gh issue edit <child> --add-blocked-by <blocker>` (`gh` 2.94+). Older `gh` (before 2.94) needs the fallback: `gh api --method POST repos/<owner>/<repo>/issues/<child>/dependencies/blocked_by -F issue_id=<blocker-db-id>`, where `<blocker-db-id>` is the blocker's numeric **database id** (`gh api repos/<owner>/<repo>/issues/<n> --jq .id`, _not_ the `#number` or `node_id`). Where dependencies aren't available, fall back to a `Blocked by: #<n>, #<n>` line at the top of the child body. A ticket is unblocked when every blocker is closed.
- **Count open blockers**: `gh api repos/<owner>/<repo>/issues/<n> --jq .issue_dependencies_summary.blocked_by` (open blockers only; 0 means startable). `gh issue view <n> --json blockedBy` also lists closed blockers, so filter it: `--jq '[.blockedBy.nodes[] | select(.state == "OPEN")] | length'`.
- **Comment on an issue**: `gh issue comment <number> --body "..."`
- **Apply / remove labels**: `gh issue edit <number> --add-label "..."` / `--remove-label "..."`
- **Claim**: `gh issue edit <number> --add-assignee @me`
- **Close**: post the explanation with `gh issue comment <number> --body "..."`, then `gh issue close <number>`. On an already-closed issue, `gh issue close --comment` drops the comment and still exits 0.

Infer the repo from `git remote -v`; `gh` does this automatically when run inside a clone.

File issues only into the user's own repo. In a fork, `gh` can default to the upstream parent, so before the first `gh issue create` of a session, check the target with `gh repo view --json nameWithOwner` and confirm it with the user if it is not their repo.

## Azure Boards

Use `az boards` (the azure-devops extension). Organization and project come from `az devops configure --defaults` or the `--org` / `--project` flags. Ask the user for the area path, the work item type for new items (suggest the type the team uses for stories, e.g. User Story or Product Backlog Item), and the parent item if there is one. Confirm these before the first create.

- **Create**: `az boards work-item create --type "<type>" --title "<title>" --area "<area path>" --description "<html>"`. The description field is HTML: convert headings, lists and checkboxes to simple HTML. Capture the id with `--query id -o tsv`.
- **Read**: `az boards work-item show --id <id> --expand relations`.
- **Child of a parent**: `az boards work-item relation add --id <child> --relation-type parent --target-id <parent>`.
- **Blocking**: `az boards work-item relation add --id <blocked> --relation-type predecessor --target-id <blocker>` (the blocker is the predecessor). Confirm the exact relation name once with `az boards work-item relation list-type`; it maps to `System.LinkTypes.Dependency`.
- **Comment**: `az boards work-item update --id <id> --discussion "<text>"`.
- **Labels**: tags are set with `--fields "System.Tags=<tags>"`. This replaces all tags, so read the current `System.Tags` first and append (tags are separated by `; `).
- **Claim**: `az boards work-item update --id <id> --assigned-to "<user email or name>"`.
- **Close**: post the comment, then `az boards work-item update --id <id> --state <closed state>`. The closed state name depends on the process (Done, Closed, Removed): read it from the item's type, and ask if unsure.
- **Count open blockers**: show the item with relations, take the predecessor (Dependency-Reverse) targets, and count those not in a closed state.

## Local files

Everything lives under `.scratch/<feature-slug>/` in the repo:

- Tickets are `issues/<NN>-<slug>.md`, using the to-tickets template. The map is `map.md`.
- Blocking is the "Blocked by" line. Claim is a `**Claimed by:**` line.
- Resolve by appending a `## Resolution` section and a `**Status:** closed` line.

If `.scratch/` is not ignored, suggest adding it to `.gitignore`. Ask; do not do it silently.

## Wayfinding operations

Used by the wayfinder skill. The **map** is a single item with **child** items as tickets. Map label or tag: `wayfinder:map`. Ticket type label or tag: `wayfinder:<type>` (`research`/`prototype`/`grilling`/`task`).

### GitHub

- **Map**: a single issue labelled `wayfinder:map`, holding the Notes / Decisions-so-far / Fog body. `gh issue create --label wayfinder:map`.
- **Child ticket**: an issue linked to the map as a GitHub sub-issue (see **Make an issue a sub-issue of a parent**). Where sub-issues aren't enabled, add the child to a task list in the map body and put `Part of #<map>` at the top of the child body. Labels: `wayfinder:<type>` (`research`/`prototype`/`grilling`/`task`). Once claimed, the ticket is assigned to the driving dev.
- **Blocking**: see **Blocking** above.
- **Frontier query**: list the map's open sub-issues with no assignee and no open blocker, in map order; the first wins. `gh api --paginate repos/{owner}/{repo}/issues/<map>/sub_issues --jq '.[] | select(.state == "open" and (.assignees | length) == 0 and .issue_dependencies_summary.blocked_by == 0) | "#\(.number) \(.title)"'`. Without sub-issues, read the children from the map's task list instead, and drop any with an assignee or an open issue in its `Blocked by` line.
- **Claim**: `gh issue edit <n> --add-assignee @me`, the session's first write.
- **Resolve**: `gh issue comment <n> --body "<answer>"`, then `gh issue close <n>`, then append a context pointer (gist + link) to the map's Decisions-so-far.

### Azure Boards

- **Map**: a work item tagged `wayfinder:map`, holding the Notes / Decisions-so-far / Fog body.
- **Child ticket**: a work item with a child link to the map item (see **Child of a parent**). Tags: `wayfinder:<type>`.
- **Blocking**: see **Blocking** above (predecessor link).
- **Frontier query**: show the map with relations and take its children (relations of type Hierarchy-Forward) that are open, unassigned, and have no open predecessor; in map order, the first wins.
- **Claim**: `az boards work-item update --id <id> --assigned-to "<user>"`, the session's first write.
- **Resolve**: post the answer as a comment, close the item (see **Close**), then append a context pointer (gist + link) to the map's Decisions-so-far.

### Local files

- **Map**: `.scratch/<feature-slug>/map.md`, holding the Notes / Decisions-so-far / Fog body.
- **Child ticket**: a file in `.scratch/<feature-slug>/issues/`. Type: a `**Type:** wayfinder:<type>` line.
- **Blocking**: the "Blocked by" line.
- **Frontier query**: the files in `issues/` that are not closed, have no `**Claimed by:**` line, and whose "Blocked by" tickets are all closed; in numbered order, the first wins.
- **Claim**: add a `**Claimed by:**` line, the session's first write.
- **Resolve**: append a `## Resolution` section and a `**Status:** closed` line, then append a context pointer (gist + link) to the map's Decisions-so-far.
