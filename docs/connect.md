# Connect your agent

Fast 3JS is an MCP server that runs on your computer over stdio. With the Windows app it needs nothing else: use the `node.exe` and `mcp.mjs` in `%LOCALAPPDATA%\Fast 3JS\dist`, see [AGENTS.md](../AGENTS.md). Otherwise it needs [Node.js](https://nodejs.org) 22 or newer, [git](https://git-scm.com), [ffmpeg](https://ffmpeg.org) and a browser of the Chrome family. After connecting, start a new session and ask your agent to *check the Fast 3JS setup*.

**Claude Code**

```
claude plugin marketplace add abdulmunthakimpersonal-hash/fast-3js
claude plugin install fast-3js@fast-3js
```

**Claude desktop app:** open `fast-3js.mcpb` from the [releases](https://github.com/abdulmunthakimpersonal-hash/fast-3js/releases).

**Codex**

```
codex mcp add fast-3js -- npx -y --allow-git=root github:abdulmunthakimpersonal-hash/fast-3js#v2.0.0
```

The first start downloads it. If Codex gives up too early, add `startup_timeout_sec = 60` under `[mcp_servers.fast-3js]` in `~/.codex/config.toml`.

**Cursor** (`~/.cursor/mcp.json`), **Gemini CLI** (`~/.gemini/settings.json`) and most others

```json
{ "mcpServers": { "fast-3js": { "command": "npx", "args": ["-y", "--allow-git=root", "github:abdulmunthakimpersonal-hash/fast-3js#v2.0.0"] } } }
```

**VS Code** (`.vscode/mcp.json`)

```json
{ "servers": { "fast-3js": { "type": "stdio", "command": "npx", "args": ["-y", "--allow-git=root", "github:abdulmunthakimpersonal-hash/fast-3js#v2.0.0"] } } }
```

If `npx` is not found on Windows, use `"command": "cmd"` with `"args": ["/c", "npx", "-y", "--allow-git=root", "github:abdulmunthakimpersonal-hash/fast-3js#v2.0.0"]`.

**From a copy of the repository:** use `node` with the full path of `dist/mcp.mjs`. Nothing has to be installed or built first.

## Settings

These environment variables are optional.

| | |
|---|---|
| `FAST3JS_PORT` | One fixed port. Normally it is 23357, or the next free one up to 23361 if another program has it. The desktop app only looks at these |
| `FAST3JS_DATA` | Where it remembers its list and settings, instead of `~/.fast-3js` |
| `FAST3JS_BROWSER`, `FAST3JS_FFMPEG` | Full paths, if they are not found by themselves |
| `FAST3JS_UPDATES` | `off`: never look for a newer version. Normally Fast 3JS does that every time it is opened, and checks the signature before it uses one |
| `FAST3JS_GRAPHICS` | `gl`, `d3d11`, `vulkan` or `metal`, instead of the quickest one, which is found the first time |
