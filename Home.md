*A web UI for the Claude Code and Codex CLIs. Long sessions, many projects, no chrome.*

## Run agents like documents, not log files.

A web UI for the Claude Code and Codex CLIs, built for long sessions across many projects. OAuth pool rotation, kanban-driven worktrees, subagent orchestration, durable approvals. No dashboard chrome.

```bash
bun install -g @cuongtran001/kanna
```

[Install guide](Getting-Started-Install) · [View on GitHub](https://github.com/cuongtranba/kanna)

![Kanna chat transcript with an expanded tool call group](screenshots/light/transcript-tool-call.png)

## Your plan, across as many tokens as you have.

![OAuth pool configuration in Kanna settings](screenshots/light/settings-providers.png)

Register one Claude OAuth token, or several. Kanna picks the least-loaded
one per chat and falls over automatically when a token hits a rate limit,
so a long session does not stop at the first limit you reach.

Codex, Antigravity and OpenRouter sit beside Claude in the same composer. Switch
provider mid-chat; previous turns stay where they are.

## Subagents that report back.

![Live subagent delegation inside a Kanna chat](screenshots/light/chat-subagent.png)

Configure named subagents with their own system prompts and tool
surfaces. The main agent decides when to delegate, calls
`mcp__kanna__delegate_subagent`, and synthesizes the reply back into
its own turn. Cycle detection and depth limits run on every
delegation. Live progress bubbles up to the transcript without a
separate window.

## A transcript you can audit.

![Kanna chat transcript with tool calls and inline diffs](screenshots/light/chat-transcript.png)

Tool calls render hydrated with collapsible groups. File diffs show
inline. Plan-mode and `AskUserQuestion` prompts route through a
durable approval protocol, so pending requests survive server
restarts and replay on reconnect. Thinking, text and tool input stream
in live while the model writes them, so a long turn never looks hung.

## Projects up front, chats below.

![Kanna sidebar grouped by project](screenshots/light/sidebar-projects.png)

Chats live under projects with live status (idle, running, waiting,
failed). Kanna auto-discovers projects from your local Claude and
Codex history, imports existing sessions with one click, and resumes
them with the full transcript intact.

Each project also gets a kanban board. Starting work on a card cuts a
branch, a git worktree and a chat in one gesture — which is what makes
three agents working at once safe from each other.


## Partners

[Undercroft](https://undercroft.lowbit.link) is an open-source, Vietnamese-first data platform that takes any REST source through an immutable raw lake and Postgres into dbt models and BI, and serves an MCP endpoint that Kanna connects to as an MCP client over OAuth. See its [source](https://github.com/muitneliss/undercroft) and [blog](https://blog.undercroft.lowbit.link).
