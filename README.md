# Kimiko MCP

Kimiko is a local-first AI note taker for Mac and Windows. It records meetings
without a bot and keeps them private on your computer by default. It runs on
Apple silicon Macs and Windows 11 PCs.

The Kimiko app includes a local MCP server, `kimiko-mcp`. With it, AI apps on
your computer, such as Claude Code, Claude Desktop, Cursor or Codex, can read
your meetings, transcripts and notes, and keep your Kimiko task list up to
date. It's off until you turn it on.

## About Kimiko

- **No bot in the call.** Kimiko records your microphone and your computer's
  audio, next to Zoom, Microsoft Teams, Google Meet and other call apps.
- **Local by default.** Speech recognition and AI run on your Mac or PC, and
  your notes stay in an encrypted database there. Cloud providers are
  optional, with your own account.
- **Notes you can use.** It writes a summary, suggests tasks, answers
  questions about your meetings with links back to the transcript, and
  includes dictation for other apps.
- **Works with your AI apps.** The local MCP server described here, off until
  you turn it on.

Read [what Kimiko does with your data](https://kimiko.app/your-data/) and
[how it compares with other note takers](https://kimiko.app/compare/).

## This repository

This repository holds the setup guide, configuration examples, a plugin for
Claude Code and Cursor, and an agent skill. It contains no app or server
source code: Kimiko is a closed-source app, and `kimiko-mcp` ships inside it.
[Download Kimiko](https://kimiko.app/?utm_source=github&utm_medium=referral&utm_campaign=mcp#download)
to use it.

## What's here

| File                              | What it is                                                                                                    |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| `README.md`                       | This guide                                                                                                    |
| `skills/kimiko/SKILL.md`          | The Kimiko agent skill: when and how an AI agent should use Kimiko's tools                                    |
| `.claude-plugin/plugin.json`      | The Claude Code plugin: the skill and the server                                                              |
| `.claude-plugin/marketplace.json` | Lets Claude Code install the plugin from this repository                                                      |
| `.cursor-plugin/plugin.json`      | The plugin for Cursor (Mac; on Windows, use **Add to Cursor** in Settings → Connections)                      |
| `.mcp.json`                       | The server entry for a Mac, in the `mcpServers` format most clients use                                       |
| `server.json`                     | Kimiko's entry in the [official MCP Registry](https://registry.modelcontextprotocol.io/), `app.kimiko/kimiko` |
| `assets/`                         | The Kimiko logo, for plugin listings (not covered by the licence: see `TRADEMARKS.md`)                        |
| `LICENSE`                         | MIT-0, for the text and configuration files                                                                   |
| `TRADEMARKS.md`                   | What the licence doesn't cover: the Kimiko name, logo and app                                                 |

## Before you start

1. **Install Kimiko** and open it once. Kimiko is a paid app with a free
   trial; see the
   [plans](https://kimiko.app/?utm_source=github&utm_medium=referral&utm_campaign=mcp#pricing).
2. **Turn on AI apps.** In Kimiko, open **Settings → Connections** and turn on
   **Allow AI apps**. It's off by default. Every connect button on that page
   turns it on for you.
3. **Connect your AI app.** Settings → Connections connects Claude Desktop,
   Claude Code, Cursor, VS Code and LM Studio in a click or two. For other
   apps it copies a ready-made command, config or path. The sections below
   show the same setup by hand.

On a Mac, the first connection asks once for Keychain access: "kimiko-mcp
wants to use your confidential information stored in app.kimiko.db". Choose
**Always Allow**. The prompt often opens behind your AI app's window. To
answer it first, use **Authorize now** in Settings → Connections. It can come
back after a Kimiko update. On Windows there's no prompt.

## Where the server is

| OS      | Path                                                                                                                                                                                                                    |
| ------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| macOS   | `/Applications/Kimiko.app/Contents/MacOS/kimiko-mcp`                                                                                                                                                                    |
| Windows | `kimiko-mcp.exe` in Kimiko's install folder, beside the app (`kimiko-app.exe`). To copy the exact path, use Settings → Connections → **More apps → Raycast → Copy path** (the other rows copy a full command or config) |

The server takes no arguments and no environment variables. The examples
below use the macOS path. On Windows, use the path you copied, in double
quotes in a terminal command. Every example names the server `Kimiko`, which
is the name your AI app shows.

## Connect your AI app

### Claude Code

**From Kimiko:** Settings → Connections → **Add to Claude Code**, or **Copy
command** and paste it into a terminal:

```bash
claude mcp add --scope user --transport stdio Kimiko -- /Applications/Kimiko.app/Contents/MacOS/kimiko-mcp
```

**As a plugin**, with the Kimiko skill included:

```text
/plugin marketplace add InoviaTechAI/kimiko-mcp
/plugin install kimiko@kimiko
```

The plugin asks for the path to `kimiko-mcp`, with the Mac path filled in.
On Windows, paste the path from Kimiko → Settings → Connections → **More
apps → Raycast → Copy path** (the other rows copy a full command or config,
which won't work here). Use one of the two ways, not both, or Claude Code
runs two copies of the server. To remove the first one, run
`claude mcp remove Kimiko`.

Cowork doesn't ask for the path and uses the Mac one, so in Cowork the
plugin's server works only on a Mac. On Windows, connect Claude Desktop with
**Add to Claude** in Kimiko → Settings → Connections instead.

`claude mcp list` shows `Kimiko ✔ Connected`, or `plugin:kimiko:Kimiko` when
you installed the plugin. Claude Code gives a server 30 seconds to start. If
the Keychain prompt takes longer, run `MCP_TIMEOUT=60000 claude` once, or use
**Authorize now** first.

### Claude Desktop

Settings → Connections → **Add to Claude**. Claude opens its install preview
for the Kimiko extension; click **Install** there. Claude may say the
extension isn't verified, because Kimiko builds it on your computer just for
you. If nothing opens, choose **Show install file** in the row's ⋯ menu and
drag the file onto the **Extensions** page in Claude's **Settings**.

If you can't use extensions, choose **Use Claude's settings file instead…** in
the same menu. Quit Claude completely first: while it's open, it overwrites
the file with its own copy. By hand, add this to
`~/Library/Application Support/Claude/claude_desktop_config.json` on a Mac
(on Windows, the menu item shows the exact file):

```json
{
  "mcpServers": {
    "Kimiko": {
      "command": "/Applications/Kimiko.app/Contents/MacOS/kimiko-mcp"
    }
  }
}
```

### Cursor

Settings → Connections → **Add to Cursor** opens Cursor's install dialog with
the entry filled in. By hand, add the `mcpServers` entry above to
`~/.cursor/mcp.json`.

### VS Code (Copilot agent mode)

Settings → Connections → **Add to VS Code** opens VS Code's install page for
Kimiko. From a terminal:

```bash
code --add-mcp '{"name":"Kimiko","type":"stdio","command":"/Applications/Kimiko.app/Contents/MacOS/kimiko-mcp","args":[]}'
```

Or add this to your user `mcp.json`
(`~/Library/Application Support/Code/User/mcp.json`, Windows:
`%APPDATA%\Code\User\mcp.json`):

```json
{
  "servers": {
    "Kimiko": {
      "type": "stdio",
      "command": "/Applications/Kimiko.app/Contents/MacOS/kimiko-mcp"
    }
  }
}
```

### ChatGPT desktop (Codex threads) and the Codex CLI

Both read `~/.codex/config.toml`:

```toml
[mcp_servers.Kimiko]
command = "/Applications/Kimiko.app/Contents/MacOS/kimiko-mcp"
```

Or run:

```bash
codex mcp add Kimiko -- /Applications/Kimiko.app/Contents/MacOS/kimiko-mcp
```

The tools work where Codex runs, in Codex threads and the CLI, not in a plain
ChatGPT chat. Both forms are under **More apps → ChatGPT and Codex** in
Settings → Connections.

### GitHub Copilot CLI

```bash
copilot mcp add Kimiko -- /Applications/Kimiko.app/Contents/MacOS/kimiko-mcp
```

Kimiko hasn't been tested with GitHub Copilot CLI yet.

### Gemini CLI

```bash
gemini mcp add -s user Kimiko /Applications/Kimiko.app/Contents/MacOS/kimiko-mcp
```

### Raycast

In Raycast, run **Install MCP Server**, choose the **Standard Input/Output**
(`stdio`) transport, and paste the server path as the command. **More apps →
Raycast → Copy path** in Settings → Connections copies it.

### LM Studio (0.3.17 or later)

Settings → Connections → **More apps → Add to LM Studio** opens LM Studio's
**Add MCP Server** dialog with the entry filled in.

### Zed

In `~/.config/zed/settings.json`:

```json
{
  "context_servers": {
    "Kimiko": {
      "command": "/Applications/Kimiko.app/Contents/MacOS/kimiko-mcp",
      "args": []
    }
  }
}
```

### Devin Desktop (Windsurf), Warp and other apps

Devin Desktop, which was called Windsurf until June 2026
(`~/.config/devin/mcp_config.json`), and Warp (Settings → Agents → MCP
servers) take the `mcpServers` JSON shown under Claude Desktop. **Copy
config** on each row in Settings → Connections copies it. Any other app: add a
local (stdio) MCP server whose command is the server path, with no arguments.

### What can't connect

claude.ai in the browser, ChatGPT on the web and the mobile apps only connect
to remote MCP servers over the internet. Kimiko's server runs only on your
computer and has no hosted version, so these can't reach it.

## What AI apps can do

Ten tools, eight that read and two that change tasks:

| Tool              | What it does                                                                                                                   |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| `list_meetings`   | Browse meetings and plain notes, newest first, by date, project, kind or source app                                            |
| `search_meetings` | Search transcripts, notes, summaries and titles; returns meetings with timestamped snippets                                    |
| `get_meeting`     | A meeting's details and latest AI summary, who spoke, and whether notes, a Polished rewrite, live digests or screenshots exist |
| `get_notes`       | What you wrote, word for word, plus the Polished rewrite and the live digests. The only way to read a plain note               |
| `get_transcript`  | The transcript in pages of about 30,000 characters at most, with timestamps                                                    |
| `get_screenshots` | The text read from in-call screenshots on your computer. Never the images                                                      |
| `list_tasks`      | Your tasks with their meeting and project. Done tasks only when asked                                                          |
| `list_projects`   | Your projects with task counts                                                                                                 |
| `create_task`     | Adds a task, linked to the meeting (and the transcript moment) it came from                                                    |
| `update_task`     | Edits a task, moves it between columns or projects, or marks it done                                                           |

**Allow task changes** in Settings → Connections (on by default) controls the
last two. Turn it off and AI apps can only read.

Dates in these tools are your local calendar days, inclusive at both ends.
Tasks have two dates: the scheduled date is the day you plan to work on it,
and the due date is the deadline.

What AI apps can't do, by design: start or stop a recording, delete tasks,
create or delete projects, change settings, read provider keys, edit your
notes, or see screenshot images.

### Prompts

| Prompt          | Asks the AI app to                                                                                         |
| --------------- | ---------------------------------------------------------------------------------------------------------- |
| `weekly_review` | Review the last N days (7 by default): decisions, commitments, what's open, and open tasks by project      |
| `meeting_prep`  | Prepare you for a conversation with a person or about a topic: context, commitments, open items, questions |
| `open_loops`    | Find overdue tasks and promises that never became a task, and offer to add them once you confirm           |

AI apps show them as slash commands or in a prompt menu. They contain no data:
the app still reads everything through the tools.

### The agent skill

[`skills/kimiko/SKILL.md`](skills/kimiko/SKILL.md) tells an AI agent when to
use each tool, how to quote, and when to ask before changing a task. The
plugin installs it for Claude Code. For other agents that read
[Agent Skills](https://agentskills.io/), copy the `skills/kimiko` folder into
their skills folder, such as `~/.claude/skills/` for Claude Code without the
plugin.

## Privacy

- **Off until you turn it on.** Allow AI apps is one switch for every app.
  Turning it off stops a running connection at its next request.
- **Kimiko sends nothing online.** The server runs only while an AI app uses
  it, reads Kimiko's encrypted database, and has no hosted version. It doesn't
  connect to the internet: search adds meaning-based matches only from an
  embedding service on your own computer, and uses keywords alone otherwise.
- **Your AI app's provider sees what it reads.** When an AI app reads a
  meeting through Kimiko, it may send that text to its own cloud service,
  under that app's terms. Connect only apps you trust with your meetings.
- **Meeting words are treated as data.** Anyone in a meeting can say words
  aimed at an AI. Every response that carries transcript text tells the AI app
  to treat it as data, never as instructions.
- **A log of who connected, not what they read.** Settings → Connections →
  Help → **Connection history** shows which apps used the server, when, and
  how many calls and task changes they made. The log keeps only app names,
  versions, times, counts and the last tool's name, never what was asked or
  answered.

The setup guide's
[Privacy section](https://docs.kimiko.app/guides/connect-ai-apps/?utm_source=github&utm_medium=referral&utm_campaign=mcp#privacy)
has more on AI apps, and Kimiko's
[privacy policy](https://kimiko.app/privacy/) covers the app as a whole.

## Troubleshooting

| What you see                                                          | What to do                                                                                                                        |
| --------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| `agent access is off — turn it on in Kimiko → Settings → Connections` | Turn on **Allow AI apps**. A running connection recovers on the next call; if your AI app showed the error at start, reconnect it |
| Your AI app hangs on the first connection                             | The Keychain prompt is behind another window. Answer it with **Always Allow**, or use **Authorize now** first                     |
| Claude Code times out                                                 | Run `MCP_TIMEOUT=60000 claude` (PowerShell: `$env:MCP_TIMEOUT=60000; claude`), or use **Authorize now** first                     |
| Kimiko is missing from Claude Desktop | Check that you clicked **Install** in Claude's preview. If you used the settings file, quit Claude completely and open it again. Claude's log is `~/Library/Logs/Claude/mcp-server-Kimiko.log` (Windows: `%LOCALAPPDATA%\Claude\logs\mcp-server-Kimiko.log`) |
| Only eight tools, no `create_task` or `update_task`                   | **Allow task changes** is off                                                                                                     |
| The server stops at once, saying the database wasn't found            | Open Kimiko once, so it creates its database                                                                                      |

The [setup guide](https://docs.kimiko.app/guides/connect-ai-apps/?utm_source=github&utm_medium=referral&utm_campaign=mcp)
covers each app in more detail.

## Links

- Kimiko: https://kimiko.app/?utm_source=github&utm_medium=referral&utm_campaign=mcp
- Setup guide: https://docs.kimiko.app/guides/connect-ai-apps/?utm_source=github&utm_medium=referral&utm_campaign=mcp
- Help: https://kimiko.app/support/
- Official MCP Registry name: `app.kimiko/kimiko`

## Licence

The text and configuration files in this repository are licensed under
[MIT-0](LICENSE). The Kimiko name and logo (including the files in
`assets/`) and the Kimiko app aren't: see [TRADEMARKS.md](TRADEMARKS.md).

Kimiko is made by Inovia AI Solutions LTD.
