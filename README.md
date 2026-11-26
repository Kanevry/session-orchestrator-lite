# Session Orchestrator Lite

Four working methods for coding agents, taken from the open-source Session Orchestrator plugin, plus a read-only documentation server.

## Skills

- **grill** stress-tests a plan or design one question at a time against the real code.
- **eli5** restates a result in plain words without dropping a fact.
- **deepen** makes a task deeper, not bigger, and has an outside judge check the result.
- **debug** finds the root cause of a bug in four phases before any fix.

## Install

In Claude Code 2.1.275 or later:

```
/plugin install session-orchestrator-lite --marketplace Kanevry/session-orchestrator-lite
```

In earlier versions, add the marketplace first:

```
/plugin marketplace add Kanevry/session-orchestrator-lite
/plugin install session-orchestrator-lite@session-orchestrator-lite
```

## Documentation server

The plugin declares one remote MCP server, https://mcp.session-orchestrator.com/mcp, with no sign-in. Its tools search and read the Session Orchestrator documentation, list the skills of the full plugin, return release notes and check a Session Config block for keys that have no effect. Every tool only reads.

What the server receives: the arguments of each tool call, that is search terms, a section id, a skill filter, a version, and the Session Config block you hand to the config check. It does not store or log them and keeps no database. For rate limiting it counts requests per address in memory for at most 60 seconds. Privacy policy: https://mcp.session-orchestrator.com/privacy

## What this plugin does not contain

No hooks, no scripts, no executables, no local MCP server and no package install. Nothing runs on your machine except the skills' instructions to Claude. The session workflow of the full plugin (planning, waves, quality gates, close-out) is not part of it; the full plugin is a separate install from its repository, https://github.com/Kanevry/session-orchestrator.

## License

MIT, see LICENSE.
