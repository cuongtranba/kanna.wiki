*Send your first turn in Kanna.*

After [installing](Getting-Started-Install) Kanna, run `kanna` from any project directory. The web UI opens at `http://localhost:3210`.

## Create a project

Kanna auto-discovers projects from your Claude and Codex local history. Your current working directory is added as a new project on first launch.

![Sidebar with project groups](screenshots/light/sidebar-projects.png)

## Start a chat

Click **New Chat** under your project. The composer accepts plain text, slash commands (`/`), and file/subagent mentions (`@`).

If you open a new chat and leave it without typing anything, Kanna deletes it a few seconds later, so empty chats don't pile up in the sidebar. A chat with an unsent draft is kept.

![Composer with slash command picker](screenshots/light/composer.png)

## Send a turn

Type a prompt and press Enter. The agent runs in the background; tool calls render inline in the transcript.

![Expanded tool call group in transcript](screenshots/light/transcript-tool-call.png)

Next: [add a Claude OAuth token](Getting-Started-Oauth-Pool-Setup) so Kanna
runs on your Claude plan.

From there, two things are worth knowing early:

- **[Boards](Features-Boards)** — starting work on a card gives the agent its
  own branch and worktree, so it cannot wreck your checkout.
- **[Slash commands](Features-Slash-Commands)** — `/clear`, `/compact` and
  `/cron` are handled by Kanna itself.
