# How to spawn Claude Code sessions from a session in VS Code

Researched: 2026-12-28, Claude Code 2.1.358 on macOS

## Summary

**Question:** can one Claude Code session, running in the VS Code extension, start more sessions?

**Yes.** The session runs `claude --bg "<task>"` through its Bash tool, once per task. Each command starts a full,
independent session in the background and returns immediately. These sessions do not appear as extension tabs; they are
managed with `claude agents`.

The extension can also open new tabs from a link, but a person has to press Enter in each one.

## Sources and confidence

| Label | Source |
|---|---|
| **[vscode]** | [VS Code guide](https://code.claude.com/docs/en/vs-code-guide.md) and [VS Code settings](https://code.claude.com/docs/en/vs-code-settings.md) |
| **[agent-view]** | [Agent view](https://code.claude.com/docs/en/agent-view.md) (background sessions; research preview) |
| **[parallel]** | [Run agents in parallel](https://code.claude.com/docs/en/agents.md) |
| **[cli]** | `claude --help`, version 2.1.358 |

Labels also include **[inference]** for my conclusions.

Caveat: this comes from the documentation and the CLI's help text. **No background session was started as a test.**

## Which method to use

| Need | Use | Starts without a person? |
|---|---|---|
| Parallel work with results returned to the same chat | Subagents | Yes |
| Long, independent tasks you may want to talk to directly | `claude --bg` | Yes |
| One scripted run that prints its answer and exits | `claude -p` | Yes |
| Visible VS Code tabs that you control | `vscode://` link | No, press Enter in each tab |

## Method 1: background sessions (recommended)

Ask the running session, for example: *"Start 3 background sessions, one for each of these tasks: ..."*. For each task
it runs:

```bash
claude --bg --name "harvest-tests" "Write tests for the Workday harvest module"
```

The command prints a short id for managing the session **[cli]**:

| Command | What it does |
|---|---|
| `claude agents` | Lists background sessions and shows which need input |
| `claude logs <id>` | Prints recent output |
| `claude attach <id>` | Opens the session in the terminal, to talk to it or answer a permission prompt |
| `claude stop <id>` | Stops the session and keeps its conversation |
| `claude rm <id>` | Removes the session and its worktree, if that is safe |

**File isolation:** in a git repository, a background session normally moves into its own worktree under
`.claude/worktrees/` before it edits files. Exceptions include a session that is already in a linked worktree, and
`worktree.bgIsolation` set to `"none"`. Outside git, sessions edit the same files unless a `WorktreeCreate` hook is
configured. **[agent-view]**

**Communication:** Claude can list and message other sessions on the same machine through cross-session messaging.
Background sessions otherwise report to the person, not to the session that started them. **[parallel]**

## Method 2: extension tabs

By hand **[vscode]**:

- New tab: `Cmd+Shift+Esc` on Mac, or **Claude Code: Open in New Tab** in the Command Palette
- New window: **Claude Code: Open in New Window**
- Copy of the current conversation: `/fork`

From a script, or from a session through Bash:

```bash
open "vscode://anthropic.claude-code/open?prompt=review%20my%20changes"
```

The prompt must be URL-encoded. It is filled in but **not submitted**. **[vscode]**

Tabs opened in the same folder share its files and branch, so parallel edits can collide **[inference]**. For parallel
coding, start sessions with `claude --worktree <name>` in a terminal, or use method 1.

## Limits

- **Context:** a session started with `claude --bg "<task>"` does not know the conversation that started it. Its prompt
  must contain everything it needs. `/fork` does copy the conversation.
- **Permissions:** a session can stop at a permission prompt and wait until someone attaches and answers. **[agent-view]**
- **Usage:** every session uses the subscription's quota, so running several multiplies token use. **[agent-view]**, **[parallel]**
- **Shutdown:** sessions survive sleep, but shutting the computer down stops them. **[agent-view]**
- **Stability:** agent view is a research preview and may change. **[agent-view]**

## Open questions

- How reliably can one session coordinate several background sessions through messaging?
- How many parallel sessions are practical before the quota, the machine or human review becomes the limit?
