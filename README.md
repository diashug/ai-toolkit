# AI Toolkit

A collection of specialized agents and skills for AI-assisted software development.

## Agents

| Agent | Purpose |
|-------|---------|
| **code-editor** | Implements precise code changes — new features, bug fixes, refactoring. Use when you know exactly what needs to change. |
| **code-reviewer** | Reviews written code for correctness, quality, security, and adherence to project standards. Invoked after code is written, before committing. |
| **code-searcher** | Locates code patterns, function calls, class usages, or text strings across the entire codebase. Returns file paths and line numbers. |
| **context-gatherer** | Explores a codebase to gather understanding before implementation or debugging. The first agent to call when working on something unfamiliar. |
| **deep-reasoner** | Analyzes complex problems thoroughly — breaks down multi-faceted issues, considers trade-offs, and produces structured plans with actionable recommendations. |
| **directory-mapper** | Maps project directory layout and code organization. Useful for onboarding, finding file types, or documenting structure. |
| **file-fetcher** | Discovers which files in a codebase are relevant to a given topic, feature, or bug. Returns ranked file lists with explanations. |
| **technical-researcher** | Finds technical information from the web — API documentation, best practices, troubleshooting steps, and latest updates on technologies. |

## Skills

| Skill | Purpose |
|-------|---------|
| **code-optimization** | Optimizes code for speed, reliability under load, lower latency, higher throughput, or resource efficiency. Establishes evidence, targets the real bottleneck, and makes the smallest maintainable change without weakening correctness. |

## Configuration

### Instructions

OpenCode loads persistent instructions from `AGENTS.md` files automatically. Use the `instructions` array in `opencode.json` (or `opencode.jsonc`) to load additional Markdown files, such as shared team rules or issue-tracker conventions. Entries can be project-relative paths, absolute paths, `~/` paths, globs, or HTTP(S) URLs. Configured instructions load after `AGENTS.md` files, in the order listed.

Global configuration in `~/.config/opencode/opencode.json`:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "instructions": [
    "~/.config/opencode/issue-tracker.md"
  ]
}
```

Project-specific configuration in `<repo>/opencode.json` or `<repo>/.opencode/opencode.json`:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "instructions": [
    ".opencode/issue-tracker.md",
    "docs/agent-rules.md"
  ]
}
```

Use global instructions for conventions shared by all projects, and project-level instructions for repository-specific tracker details, workflows, or commands. Local instruction files are reloaded when they change; start a new session if a running session does not pick up an edit.

### Issue-tracker configuration

The agents are issue-tracker agnostic. Define the active tracker in an instruction file so `reqs-gatherer` and `bug-catcher` know which tools and conventions to use.

This repository includes a ready-to-copy `instructions/issue-tracker.md`. To use it globally, copy it to `~/.config/opencode/issue-tracker.md` and list that path in the global `instructions` array. To use it per project, copy it to `.opencode/issue-tracker.md` in the project and reference that path from the project's `opencode.json`. Edit the workspace, team, and project values if the target machine uses a different Linear setup.

Example `.opencode/issue-tracker.md`:

```md
# Issue tracker

- **Tracker:** Linear
- **MCP server namespace:** `linear`
- **Workspace:** <workspace>
- **Team:** <team>
- **Projects:** match the repository or product to an existing project; ask if unclear
- **Issue types and labels:** Bug, Feature, Improvement, Task
- **Triage label:** Triage
- **Ready marker:** `ready-for-agent`
- **Status:** Todo (active), Backlog (deferred)
- **Priority:** Urgent=1, High=2, Medium=3, Low=4
- **Structure:** parentId for slices; blockedBy and relatedTo for links
- **Allowed operations:** read and search, create or update issues, add comments; never delete, archive, or restore
```

Define the tracker connection as an MCP server in `opencode.json`. The server key becomes the tool namespace agents use:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "linear": {
        "type": "remote",
        "url": "https://mcp.linear.app/mcp"
      }
    }
  },
  "instructions": [
    ".opencode/issue-tracker.md"
  ]
}
```

Keep credentials in the MCP server configuration or environment variables, never in instruction files. If multiple trackers are configured, state which one applies in the project's instruction file. See the OpenCode instructions documentation for path resolution and loading details.
