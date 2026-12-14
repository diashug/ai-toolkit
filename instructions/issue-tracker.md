# Issue tracker

- **Tracker:** Linear
- **MCP server namespace:** `linear`
- **Workspace:** diashug
- **Team:** DIA
- **Projects:** match the repository or product to an existing DIA project; if it is unclear which project applies, ask the user. Do not invent a project.

## Tools and discovery

- Linear tools are exposed through the `linear` MCP server, either as `tools.linear.*` inside `execute` or directly if that is how they are listed.
- Before using a Linear tool whose arguments you are unsure of, check its signature with `search({ namespace: "linear", query: "<tool>" })` or inspect the available tool definitions.
- Look up valid labels and statuses with `list_issue_labels` and `list_issue_statuses` before using them, and use only existing names.
- Search for existing work with `list_issues` before creating a new ticket.

## Ticket conventions

- **Issue types and labels:** use one existing type label: `Bug`, `Feature`, `Improvement`, or `Task`. Add `Triage` to newly filed tickets until they are triaged. Apply `ready-for-agent` only when the user explicitly approves the ticket for agent work.
- **Status:** use `Todo` for active work, or `Backlog` when the user defers the ticket.
- **Priority:** use Linear's numeric priority values:
  - `1` — Urgent: data loss, security exposure, wrong money or official records, or a blocked core flow.
  - `2` — High: a core flow gives a wrong result, or a bug users hit often.
  - `3` — Medium: ordinary features, improvements, and other bugs.
  - `4` — Low: minor, cosmetic, or polish work.
- **Project:** assign the matching DIA project.
- **Structure:** one ticket per deliverable. For multi-slice work, create a parent ticket with the overall plan and one child ticket per slice using `parentId`. Use `blockedBy` where order matters and `relatedTo` for related tickets.
- **References:** ticket identifiers use the form `DIA-123`.

## Allowed operations

- Use Linear only for reading, searching, creating or updating issues, and adding comments. Allowed tools include `list_*`, `get_*`, `search_*`, `whoami`, `extract_images`, `save_issue`, and `save_comment`.
- Never delete, retire, archive, or restore anything. Do not change ticket fields unrelated to the task you were given.
- After creating or updating a ticket, read it back with `get_issue` and confirm the team, project, labels, priority, and status.
- Never put secrets, `.env` contents, credentials, or personal data into tickets or comments.
