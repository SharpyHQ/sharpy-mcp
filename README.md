# Sharpy MCP server

[![SharpyHQ/sharpy-mcp MCP server](https://glama.ai/mcp/servers/SharpyHQ/sharpy-mcp/badges/score.svg)](https://glama.ai/mcp/servers/SharpyHQ/sharpy-mcp)

The local MCP server inside [Sharpy](https://getsharpy.com), the personal AI agent for Mac. Sharpy learns how you work from Slack, email and your screen, finds what you keep repeating, and has agents do it when you say yes. Its MCP server lets Claude Code, Codex, Cursor, Claude and the ChatGPT desktop app share one Sharpy task list across every session and worktree, search what you worked on and read your call notes. With your OK they can also set up automations, check on the coding agents Sharpy runs, and work in the apps you connected.

Not to be confused with Sharphy (a .NET diagnostics MCP server) or with the `sharpy-mcp` of the sharpy.live video editor. This is the server of Sharpy, the personal AI agent for Mac at getsharpy.com.

This repository holds the setup docs, example configs and a small launcher. The server itself ships inside the Sharpy app, so you have nothing to build or install from here.

- Runs on your Mac, over stdio. Nothing to host.
- Helper: `/Applications/Sharpy.app/Contents/Helpers/sharpy-mcp`, no arguments.
- Sharpy has to be running. When it isn't, the server offers only `sharpy_status`.
- Docs: [getsharpy.com/mcp](https://getsharpy.com/mcp)

## Requirements

- [Sharpy for Mac](https://getsharpy.com/download?ref=github). Free in early access.
- macOS 14 or later, Apple silicon.

## Setup

### Automatic

Sharpy connects itself to the AI tools it finds on your Mac, at first launch and again when you install a new one. It writes one entry called `sharpy` into each tool's own config file and leaves everything else in that file as it was. The first time it edits a file it keeps a copy beside it, named `<file>.sharpy-backup`.

It knows these tools: Claude Code, Claude, ChatGPT & Codex, Cursor, VS Code, Windsurf, Gemini CLI, Antigravity, Zed, OpenCode and LM Studio. The list is in Sharpy under Settings → Connections → AI tools, with Connect and Remove on each row. Remove is permanent: Sharpy won't add itself back unless you press Connect.

### By hand

**Claude Code**

```sh
claude mcp add --scope user sharpy -- /Applications/Sharpy.app/Contents/Helpers/sharpy-mcp
```

`--scope user` makes Sharpy available in every folder you open Claude Code in. Without it Claude Code adds the server to the one folder you ran the command in.

**Claude, Cursor, Windsurf, Gemini CLI, LM Studio and anything else that takes `mcpServers`**: [`examples/mcpServers.json`](examples/mcpServers.json)

```json
{
  "mcpServers": {
    "sharpy": {
      "command": "/Applications/Sharpy.app/Contents/Helpers/sharpy-mcp"
    }
  }
}
```

| Tool | File |
|---|---|
| Claude | `~/Library/Application Support/Claude/claude_desktop_config.json` |
| Cursor | `~/.cursor/mcp.json` |
| Windsurf | `~/.codeium/windsurf/mcp_config.json` |
| Gemini CLI | `~/.gemini/settings.json` |
| LM Studio | `~/.lmstudio/mcp.json` |

**Codex and the ChatGPT desktop app** (both read `~/.codex/config.toml`): [`examples/codex-config.toml`](examples/codex-config.toml)

```toml
[mcp_servers.sharpy]
command = "/Applications/Sharpy.app/Contents/Helpers/sharpy-mcp"
```

**VS Code** (`~/Library/Application Support/Code/User/mcp.json`): [`examples/vscode-mcp.json`](examples/vscode-mcp.json)

```json
{
  "servers": {
    "sharpy": {
      "type": "stdio",
      "command": "/Applications/Sharpy.app/Contents/Helpers/sharpy-mcp"
    }
  }
}
```

Every one of these tools reads its settings at start, so restart it after the change.

### Over HTTP

For a tool that can't launch a process, Sharpy also listens on `http://127.0.0.1:8787`, on this Mac only. Requests need `Authorization: Bearer <token>`. The token is created at first launch and kept beside your memory, readable only by you:

```sh
python3 -c 'import json,os;print(json.load(open(os.path.expanduser("~/Library/Application Support/Sharpy/credentials.json")))["values"]["mcp_http_token"])' | base64 -d
```

Requests that come from a web page are refused whatever token they carry.

### Without the app

[`start.sh`](start.sh) runs the app's helper when Sharpy is installed. On any other machine it starts [`server.mjs`](server.mjs), which lists the tools below as of Sharpy 0.16.0, plus `sharpy_status`. It can't run them: a call returns an error that says Sharpy needs a Mac. MCP directories use it to check this server in a container.

```sh
docker build -t sharpy-mcp .
docker run -i --rm sharpy-mcp
```

It needs Node 18 or later, has no dependencies, reads none of your data and opens no connection.

## Tools

As of Sharpy 0.16.0, a client you allowed gets these.

**Your list**, one for every session and worktree

- `list_work`: what is on the list and what is next
- `add_work_item`: add the tasks you ask for (Sharpy decides where they go on the list)
- `update_work_item`: mark tasks done, move, rename, merge or drop them
- `wait_for_list_change`: wait for the list to change (or subscribe to `sharpy://list`)
- `push_status`, `end_session`: show what an agent session is doing as a line on your list, and close it when it ends
- `ask_sharpy`: ask you something only you can answer and get your reply
- `list_followups`: what you promised and what is still open
- `set_routine`: tasks that come back every day or weekday
- `list_rules`: what counts as a task, in your words

**What you worked on**

- `get_context_pack`: everything Sharpy holds on one person, project, task or topic, in one call
- `search_memory`: search what you saw, wrote, said or were sent
- `get_snapshots`: open what a search found, in full
- `read_session`: read one stretch of work end to end, like a mail thread or a coding session
- `get_recent_activity`: the last few minutes
- `get_working_memory`: the last few hours
- `get_chronicle`: a day, a week or a month
- `get_time_report`, `list_time_rules`: where your hours went, and the rules that sorted them

**Calls**

- `search_calls`, `get_call`: find a call and read its notes and transcript

**People, and you**

- `list_wiki`, `search_wiki`, `get_wiki_page`: Sharpy's pages on the people, projects and tools in your work
- `update_person`, `update_profile`, `update_direction`, `set_identity_fact`: correct what Sharpy keeps about someone, about you and about your goals
- `my_details`, `set_detail`: your own details, for forms, invoices and bookings

**Automations**

- `list_automations`, `automation_history`, `automation_runs`: what you have automated and what each run did
- `automation_suggestions`, `answer_automation_suggestion`: what Sharpy offers to automate from what you repeat, and your yes or no
- `try_flow`, `create_automation`, `update_automation`: try an automation once without changing anything, then make or change it on a card you confirm
- `run_automation`, `switch_automation`, `stop_automation_run`, `delete_automation`: run, pause, stop or delete one
- `answer_automation`: pass your answer to a run that asked you something

**Agents and terminals**

- `agent_jobs`, `message_agent_job`: the coding agents Sharpy runs for your tasks (Claude Code, Codex), and writing to them
- `connected_agents`: every AI agent on this Mac and how Sharpy hears from it
- `terminals`, `terminal`: your Ghostty panes; type into one, or open a window of up to four

**Your apps**

- `list_connected_apps`, `find_app`, `set_up_connected_app`: the apps you connected, and connecting more
- `search_tools`, `get_tool_schema`, `read_connected_app`: find and read data in Gmail, Slack, Notion, Linear, GitHub and the rest
- `write_connected_app`: send a message, create a page or an issue, after you accept it in Sharpy
- `list_own_tools`, `add_own_tools`, `set_up_own_server`: give Sharpy your own MCP servers, command-line tools and skills
- `find_mcp_tool`, `read_mcp_tool`, `call_mcp_tool`: find and run tools on those servers

**Your Mac**

- `do_on_mac`: do a job on your Mac, cheapest route first and the screen last, asking before changes
- `open_place`: take you to an exact page, mail thread, chat or window
- `notify`: a banner on your Mac when something you aren't watching finished or needs you (open to every client)
- `set_reminder`, `change_reminder`, `list_reminders`: reminders on Sharpy's island
- `change_how_sharpy_works`: Sharpy's own settings, like the morning brief and quiet hours
- `read_manual`: Sharpy's manual, for questions about Sharpy itself

**Privacy controls**

- `pause_capture`, `resume_capture`, `add_exclusion`, `remove_exclusion`, `list_exclusions`, `delete_memory`: the same switches as in Settings

[`tools.json`](tools.json) has each tool's description and input schema as clients see them. Sharpy's own command-line tool also reaches a few internal tools over the same connection; they are left out here. Your version of Sharpy may offer more or fewer. Your client's tool list shows exactly what it has.

## Permissions

- A tool Sharpy set itself up in is allowed at once. Any other program asks on Sharpy's island the first time it connects. You can revoke either in Settings → Connections.
- Tools that change something (the list, automations, reminders, your apps, your Mac, memory) need the client's control right, which turns on when you press Allow. Without it a client gets the read tools and `notify`.
- Beyond the list, a change an agent asks for waits for your Accept on a card in Sharpy that names the agent. For a tool Sharpy set itself up in, **Change Sharpy without asking** (Settings → Connections → AI tools) lets its changes to Sharpy itself (its tools, automations, reminders, routines and settings) apply at once with a notice. Sends, memory deletes, payments, running or deleting an automation, and anything on your Mac still ask.
- In Claude Code, Sharpy allows its read tools and adds an `ask` rule for each tool that changes something (deleting memory, exclusions, pausing), so those still stop and ask you.

## Privacy

The server runs on your Mac and answers from the local database under `~/Library/Application Support/Sharpy/`. What an agent pulls into its context goes wherever that agent sends its context. For Claude Code that is Anthropic's API.

## Questions

**Can I use it from chatgpt.com in a browser?** No. Browser connectors run on OpenAI's servers, which can't reach your Mac. Use the ChatGPT desktop app, which reads Codex's config.

**Is this the same Sharpy as sharpy.live?** No. This Sharpy is the personal AI agent for Mac at [getsharpy.com](https://getsharpy.com), made by SharpyHQ. sharpy.live is an unrelated AI video editor with its own MCP server of the same name.

**Is this Sharphy?** No. Sharphy is a separate .NET diagnostics MCP server.

**Do Todoist and Linear tasks show up?** Connect Todoist and Linear in Sharpy, and their tasks are on the same list your agent reads.

## Links

- Website: [getsharpy.com](https://getsharpy.com)
- MCP docs: [getsharpy.com/mcp](https://getsharpy.com/mcp)
- X: [@sharpyinc](https://x.com/sharpyinc)
- Contact: hello@getsharpy.com

## License

Everything in this repository is MIT licensed. The Sharpy app is proprietary and free in early access.
