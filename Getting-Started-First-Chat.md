*Send your first turn in Kanna.*

After [installing](Getting-Started-Install) Kanna, run `kanna` from any directory. The web UI opens at `http://localhost:3210`.

## Create a project

Kanna discovers projects from your Claude and Codex local history and lists them under **Projects**; opening one saves it. For any other folder, choose **Add project…** in the project picker on Home.

![Sidebar with project groups](screenshots/light/sidebar-projects.png)

## Start a chat

Click the first entry at the top of the sidebar. It reads **New session**. With a project open it opens an empty chat there at once, and its tooltip says nothing runs until you send; otherwise it opens **Home**, where you describe the work and press **Start and send**. Kanna finds the project for the message and asks you when it is not sure; you can also choose the project yourself. Home stays open after you send, so you can start another session at once; press **Open session** or pick it from the list to follow it. **New Chat** under a project in the **By project** view does the same for that project. The composer accepts plain text, slash commands (`/`), and file/subagent mentions (`@`).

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
