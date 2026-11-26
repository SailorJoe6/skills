# Issue tracker: Backlog.md

Issues and specs for this repo live as native Backlog.md tasks. Use the project-approved `backlog` executable and the configured task workspace. Check `BACKLOG_CWD` so it does not point at a different project. Use `backlog config list` to confirm the project and its statuses. The examples use Backlog.md 1.55.3; use an equivalent supported native command if your approved version differs. If a required operation is unavailable, report the blocker rather than editing task Markdown or creating a parallel tracker.

## Conventions

- **Create a task**: `backlog task create "<title>" --description "<body>" --status "<initial status>" --plain`. Pass real newlines for multiline Markdown. Add `--ac "<criterion>"` once per acceptance criterion to populate the native checklist, not a duplicate description checklist. Capture the ID returned by the CLI.
- **Read a task**: `backlog task view --json -- <id>`. Read the `task` object for the description, comments, native acceptance criteria, dependency and readiness details, and task path. Use the canonical ID it returns, which can have a custom prefix, padding, or a dotted child suffix. Never infer IDs from order or filenames.
- **List and search**: `backlog task list --json`, with `--status` / `--exclude-status`, `--labels`, or `--parent` as needed. Results are in `tasks`. Use `backlog search "<query>" --type task --json` to find an ID by text, then view that ID. These commands are not a cross-branch publication check.
- **Make a subtask**: `backlog task create "<title>" --parent <parent-id> ...` sets native parentage at creation. It does not make the parent a blocker. If a spec has no native task ID in this store, don't invent a parent; use a real source reference instead.
- **Blocking**: `backlog task create "<title>" --depends-on <ids> ...` or `backlog task edit <id> --depends-on <ids> --plain`, where `<ids>` is a comma-separated list of existing canonical IDs. Publish blockers first so their canonical IDs exist before wiring an edge. On edit, the flag **replaces** the dependency list: reread first and preserve still-needed dependencies. Use native readiness, not a second `Blocked by` list in the body. Missing dependencies are not completed work.
- **Comment**: `backlog task edit <id> --comment "<message>" --plain`. Use native comments for discussion and triage decisions; `--notes` replaces implementation notes and is not a comment command.
- **Labels**: use `--labels` on create and `--add-label "<label>"` or `--remove-label "<label>"` on edit. Remove superseded role labels without touching unrelated labels. No label provisioning is needed for these task operations.
- **Close**: after recording the explanation, `backlog task edit <id> --status "<terminal status>" --plain` for a permitted terminal transition. Use the repo's actual status names (defaults: `To Do`, `In Progress`, `Done`). Choose a completion state that native readiness recognizes when a task is a blocker. Archiving is separate: it removes a task from the active board and preserves its status. It is not how you mark work complete.

A successful CLI write confirms a local change. Follow the repository's policy for sharing it, verify the native task afterward, and distinguish a local write from a published change. Do not assume a Git remote means hosted issues or gives permission to push.

## When a skill says "publish to the issue tracker"

Create or update the authorized Backlog task using the conventions above and follow the repo's publication policy. If splitting a native spec, create its tickets with `--parent` and put acceptance criteria in each task's native checklist. Use `--depends-on` separately for real blocking edges.

## When a skill says "fetch the relevant ticket"

Use `backlog task view --json -- <id>` with the exact Backlog ID. Use an explicitly configured tracker URL if one exists; otherwise report the title and ID and, where useful, the CLI-returned repo-relative path. Do not fabricate a GitHub/GitLab issue URL.

## Triage

Backlog.md triages tasks, not PRs or MRs. Read open tasks with `backlog task list --exclude-status "<terminal status>" --json` (exclude every terminal state under local policy). Use `triage-labels.md` for role names. An untriaged task has none of the mapped role labels, even if it has other labels. Exclude wayfinding maps and decision tickets from discovery: their `wayfinder:*` labels are not triage roles. Sort each queue bucket oldest first using `createdAt`, then read the full task for comments and context. Triage roles are labels, not lifecycle statuses. Apply the chosen role via label edits, post the triage skill's comment through `--comment`, and close only as the local lifecycle allows. A rejected task retains its `wontfix` role and explanation; do not archive or delete it as a substitute for closure.

## Wayfinding operations

- **Map**: one Backlog task with `wayfinder:map`. Store the destination, Notes, Decisions so far, and fog in its Description.
- **Child ticket**: `backlog task create "<title>" --parent <map-id> --labels "wayfinder:<type>" --description "<question>" --status "<initial status>" --plain`. The type label is `research`, `prototype`, `grilling`, or `task` after the `wayfinder:` prefix. Do not use triage labels. Wire native blockers separately.
- **Frontier query**: `backlog task list --parent <map-id> --ready --unassigned --exclude-status "<terminal status>" --sort ordinal --json`. Apply the repository's open/eligible status policy (add `--status` filters if needed) and keep only children with a valid `wayfinder:<type>` label. First in map order wins. `--ready` checks dependencies, not lifecycle eligibility, claims, or permission to start.
- **Claim**: reread the exact child to confirm it is still open, unblocked, and unassigned. Where policy permits a direct claim, `backlog task edit <id> --assignee "<assignee>" --plain` is the session's first write. Reread and verify the claim before work; this edit replaces assignees and is not a lock.
- **Resolve**: comment with the answer, then close through the local lifecycle. Reread the map and append a title-linked gist under Decisions so far with `backlog task edit <map-id> --description "<complete updated body>" --plain`. The flag replaces Description, so retain all existing sections and compatible concurrent edits. Use the configured task link or an encoded link derived from the CLI-returned task path relative to the map's file. Keep the exact ID as a stable locator if the file is renamed or archived. Keep the full answer on the child.

## Prime Claw-managed projects

The project's Prime Claw task-provider, lifecycle, and publication instructions override the generic operations above. Use this adapter only if Backlog is the selected live provider. Run the approved CLI in the selected task workspace. Do not infer the provider from a Git remote, an installed CLI, or retained data.

- Route specification authoring and planning through the project's managed workflows. Authoring uses `In Design` and native acceptance criteria. Planning, direct implementation, and Episode admission have separate rules; a ready dependency graph, triage label, or assignee does not replace them. Do not use generic claim, close, or Wayfinder edits to bypass those rules. An owned Episode's Conversation controls its lifecycle. If a generic operation has no permitted equivalent, stop and explain the conflict.
- Publish authorized changes promptly under the project's task-only policy. Use only the exact CLI-returned task path as a literal pathspec, keep code and unrelated staging separate, and follow the selected topology and its publication verification rules (branch-local task store or independent task clone). Do not guess a target ref, assume a change is published, or retry an uncertain write or push without checking its actual effects.
