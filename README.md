# Trackerify plugins for Claude Code

A marketplace with one plugin, `trackerify`, for [Trackerify](https://github.com/AndriyGd), a time tracker for people and AI agents. With the plugin, a Claude Code session tracks its own time in Trackerify on the same computer.

## What the plugin does

- **Connects Trackerify's local MCP server.** The server gives the session its tools (`start`, `stop`, `current`, `task_by_link`, `keep_tracking`) and serves the skill `track-time`, which says how to track. The plugin carries neither the program nor the skill: the program comes with Trackerify, and the skill comes from the program.
- **Adds the hooks** that keep the Time entry running while the session works, and stop it when the session asks a question with options, when its turn ends, when it is interrupted and when it hits a usage limit.

## Install

You need Trackerify on the computer and Claude Code 2.1.331 or later.

```text
/plugin marketplace add AndriyGd/trackerify-marketplace
/plugin install trackerify@trackerify
```

Claude Code then asks for two values:

- **Trackerify MCP server:** the program `trackerify-mcp` (`trackerify-mcp.exe` on Windows) beside Trackerify's own program. In Trackerify, Settings > Agents > "Copy connection settings" shows its path.
- **Agent name:** the name this Agent's time is tracked under, `Claude Code` unless you change it.

Start a new session afterwards. In Trackerify's Settings, add each project's folder to Project folders and choose its Project, so that the hooks know where the work goes.

If you connected Trackerify by hand before, remove that `trackerify` server from Claude Code's settings and its hooks from `~/.claude/settings.json`, or the session tracks twice.

## License

MIT
