# nullprint-mcp

<!-- mcp-name: io.github.nullprintai/nullprint-mcp -->

Let your AI agent work inside real browser profiles. `nullprint-mcp` is the open-source (MIT) [MCP](https://modelcontextprotocol.io) server for [Nullprint](https://nullprint.ai), the AI antidetect browser. Claude Code, Claude Desktop, OpenAI Codex, Cursor, Kimi and any other MCP client can create profiles, check them, start them and drive the pages inside, in plain language. Each profile keeps its own fingerprint, cookies and proxy, so the agent gets the same device and the same logins every time.

![Claude Code opens a Nullprint profile through MCP, checks its exit IP, reads a Wikipedia page and closes the profile](https://raw.githubusercontent.com/nullprintai/nullprint-mcp/main/docs/demo.gif)

*One prompt in Claude Code: the agent opens a profile, checks where it connects from, reads a page and closes the profile when it is done.*

## Quick start (30 seconds)

1. **Install Nullprint** for Windows or macOS from [nullprint.ai/download](https://nullprint.ai/download/), sign in and leave it running.
2. **Add the server to your AI client** (pick the runtime you already have):

   ```bash
   # Claude Code
   claude mcp add nullprint -- npx -y nullprint-mcp   # Node.js 18+
   claude mcp add nullprint -- uvx nullprint-mcp      # or Python 3.11+ with uv

   # OpenAI Codex
   codex mcp add nullprint -- npx -y nullprint-mcp
   ```

3. **Ask:** "List my Nullprint profiles and tell me which ones are running."

No port or API key to set up: the server finds the running app by itself. New to MCP? The [Claude Code / Codex setup guide](https://nullprint.ai/docs/mcp/claude-codex/) walks through it from zero.

## What you can ask

- "Create 20 profiles from this list of proxies, run a check-up on each and tell me which ones are not Consistent."
- "Open profile shop-07, go to the orders page and read me the unfulfilled orders."
- "Test these 5 proxies and tell me the exit country and latency of each."
- "Which profiles are running right now? Stop the ones that have been idle for an hour."
- "Create an Android profile on the Chrome kernel and open m.example.com in it."

## Install for other clients

Claude Desktop: download the `.mcpb` extension from the [MCP docs](https://nullprint.ai/docs/mcp/) and double-click it; Claude Desktop installs and manages it.

Cursor, Windsurf, Cline, Kimi, Qwen and other clients with an `mcpServers` config file:

```json
{
  "mcpServers": {
    "nullprint": {
      "command": "npx",
      "args": ["-y", "nullprint-mcp"]
    }
  }
}
```

This npm package is the Node build: one bundled file with no runtime dependencies. For the Python build use `"command": "uvx", "args": ["nullprint-mcp"]`, or `pip install nullprint-mcp` and `"command": "nullprint-mcp"` without uv.

Both builds (Python on PyPI, Node on npm, in [`node/`](https://github.com/nullprintai/nullprint-mcp/tree/main/node)) ship the same tools with the same names, arguments, behaviour and version number.

### Connecting to the app

The server reads the running app's port and API key from `~/.nullprint/daemon.json`, which the app writes on start-up, and checks that the port really answers with that key before using it. Calls to 127.0.0.1 never go through a system proxy. To reach an app on another machine, pass `--daemon-url http://host:port` (or `--port 7801` for localhost) and set `NULLPRINT_API_KEY`. Resolution order, most explicit first:

1. `--daemon-url` / `--port`
2. `NULLPRINT_DAEMON_URL`
3. `NULLPRINT_PORT`
4. `~/.nullprint/daemon.json` (`NULLPRINT_HOME` changes the directory)

If the app is not running, the tools say so plainly instead of throwing a connection trace.

## Tools (20)

Every tool maps to one endpoint of the app's [Local API](https://nullprint.ai/docs/api/).

**Profiles**

| Tool | What it does | Local API endpoint |
|---|---|---|
| `profiles_list` | List every profile with status (running / idle), exit and ledger metadata | `GET /profiles` |
| `profile_create` | Create a profile (fingerprint generated and frozen), optionally with proxy, ledger and start pages; `os` can be windows, macos, linux, android or ios (phones need the Chrome kernel) | `POST /profiles` |
| `profile_settings` | Change a display setting of an existing profile; today `force_dark` (off by default) | `GET` + `PATCH /profiles/{name}` |
| `profile_checkup` | Consistency check-up, returns `{summary, checks}` | `GET /profiles/{name}/checkup?live=` |
| `profile_start` | Open a browser session for a profile; returns the driving endpoints | `POST /sessions/{name}` |
| `profile_stop` | Stop that profile's browser (session or app-launched window) | `DELETE /sessions/{name}` → falls back to `POST /profiles/{name}/stop` |
| `proxy_check` | Stateless proxy test: exit IP, country, latency | `POST /proxy-check` |
| `profile_delete` | Soft delete to the recycle bin (recoverable); refused while running | `DELETE /profiles/{name}` |
| `trash_list` | Read-only list of recoverable profiles in the recycle bin | `GET /trash` |
| `profile_restore` | Restore from the recycle bin with fingerprint, proxy and logins intact | `POST /trash/{name}/restore` |

**Pages in a running profile** (call `profile_start` first)

| Tool | What it does | Local API endpoint |
|---|---|---|
| `session_goto` | Navigate the current page | `POST /sessions/{name}/goto` |
| `session_snapshot` | Accessibility tree of the current page (find selectors, read state) | `GET /sessions/{name}/snapshot` |
| `session_screenshot` | Screenshot of the current page as an image (`full_page` optional; size-capped) | `GET /sessions/{name}/screenshot` |
| `session_click_selector` | Click an element by CSS selector | `POST /sessions/{name}/click_selector` |
| `session_fill_selector` | Fill an input by CSS selector | `POST /sessions/{name}/fill_selector` |
| `session_press` | Send a key (e.g. `Enter`) | `POST /sessions/{name}/press` |
| `session_eval` | Run JavaScript on the page, returns `{ok, result}` | `POST /sessions/{name}/eval` |
| `session_tabs` | List the tabs and the active one | `GET /sessions/{name}/tabs` |
| `session_switch_tab` | Bring a tab to the front | `POST /sessions/{name}/switch_tab` |
| `session_dialog` | Answer the alert / confirm / prompt / beforeunload dialog open on the page: `accept` or `dismiss` | `POST /sessions/{name}/dialog` |

### Notes for writing prompts

- **`session_*` tools need an open session.** Without one they return 409 and tell the agent to run `profile_start`. Selectors are CSS, not XPath or role/name; call `session_snapshot` first when you don't know a selector. A selector that matches several elements fails with "matched N elements": make it more specific or pass `nth` (0-based).
- **Dialogs stay open, as in a normal browser.** While one is open, other `session_*` calls fail with 409 naming the dialog; answer it with `session_dialog`, then retry. A "Leave site?" prompt caused by the agent's own navigation is accepted automatically.
- **`session_screenshot` is size-capped and needs Nullprint 0.2.31+.** Shots are in CSS pixels, at most 2000 px on the longest side: a bigger full page comes back as the viewport, a bigger viewport is an error asking for a smaller window, and a PNG over 1 MB comes back as JPEG. Use `session_snapshot` to read text, the screenshot to see layout.
- **`session_eval` returns an envelope.** A page-side JavaScript error comes back as data (`{ok: false, error, error_type}`), not as a tool failure.
- **`profile_stop` has two levels.** It tries the session first and falls back to the app-level stop, which is safe on idle profiles. It returns `{name, stopped, closed}`.
- **`profile_create` doesn't hard-code a kernel.** Leave `engine` empty for the app's default; unknown values come back as a 422 listing the options. Phone profiles without `mobile_model` get a model picked from the profile's seed.
- **Profiles created here start without the app's "web behaviour" defaults.** The app's New Profile dialog turns on mute, block notifications, block clipboard reads and hide the translate bubble; profiles created through `profile_create` leave them off. Turn them on in the app (Edit → Launch) if you want the same behaviour.
- **`proxy_check` failures are data.** An unreachable proxy returns `{ok: false, error}`; only an unreachable app raises.
- **`profile_start` can return a `cdp_endpoint`** for Chrome kernels when external debugging is switched on for that profile in the app (off by default, needs a second verification). Otherwise it is `null`, with `cdp_unavailable` and `cdp_note` saying why. An outside tool attached over CDP bypasses Nullprint's consistency guards and can make the profile detectable; prefer the `session_*` tools.

## Give the agent the Nullprint tools, not your shell

The server reads the app's port and API key from `~/.nullprint/daemon.json`. Any program running as the same OS user can read that file too, including an AI agent that is allowed to run shell commands or read files. With the key it can call the Local API directly, outside the tools listed here (and outside what this server deliberately leaves out). We saw it happen while recording our own demo: when the agent could not do what it wanted with the tools, it read `daemon.json` on its own and sent requests with that key. When an agent drives Nullprint, allow only the Nullprint tools (in Claude Code, the `mcp__nullprint__*` tools) and keep shell and file-reading tools off, or approve each such call yourself.

## What is deliberately not exposed

- **Permanent deletion.** Emptying the recycle bin destroys a profile's logins and can't be undone, so it is a human action in the desktop app. `profile_delete` tells the agent to say so instead of working around it, and a test keeps the purge endpoint out of every tool.
- **Writing files to disk** (screenshot-to-disk, downloads), for local path safety. `session_screenshot` returns the image inline and writes nothing.

## FAQ

**Does anything go to Nullprint's servers?** Not from this package. The agent talks to the app on 127.0.0.1; the MCP layer makes no other network calls.

**Is Nullprint itself open source?** No. This MCP server is (MIT). The desktop app, browser kernels and fingerprint engine are closed and ship with the app.

**Which plan do I need?** Any plan, including Free and the trial: the Local API and this server are not plan-gated. The plan only sets how many profiles you can have. See [pricing](https://nullprint.ai/pricing/).

**Python or Node?** Same tools, same behaviour. Use whichever your client already has: `uvx` for Python, `npx` for Node.

**The agent says the app isn't running.** Start Nullprint and sign in; the app writes `~/.nullprint/daemon.json` on start-up. If a proxy app is installed, add a loopback exception (127.0.0.1 / localhost).

**Can I watch what the agent does?** Yes. `profile_start` opens the profile in a normal, visible window unless the agent asks for `headless`, so you see every page it opens.

## Links

- MCP docs: https://nullprint.ai/docs/mcp/
- Setup guide (Claude Code / Codex): https://nullprint.ai/docs/mcp/claude-codex/
- Local API: https://nullprint.ai/docs/api/
- Changelog: [CHANGELOG.md](https://github.com/nullprintai/nullprint-mcp/blob/main/CHANGELOG.md)
- MCP Registry: `io.github.nullprintai/nullprint-mcp` · PyPI: `nullprint-mcp` · npm: `nullprint-mcp`

## Development

```bash
# Python build
pip install -e ".[dev]"
pytest tests

# Node build
cd node && npm install && npm test
```

Python tools live in `nullprint_mcp/tools.py` (the `TOOLS` tuple). Nothing may be printed to stdout: stdout is the MCP channel; diagnostics go to stderr.

## License

MIT. Copyright (c) 2026 HENGCHENG LLC.

---

## 中文说明

`nullprint-mcp` 是 [Nullprint](https://nullprint.ai)（AI 指纹浏览器）的开源 MCP 服务（MIT）。Claude Code、Claude Desktop、OpenAI Codex、Cursor、Kimi 等任何支持 MCP 的 AI，都能用自然语言建身份、做一致性体检、启动身份、操作身份里的网页。每个身份有自己的指纹、Cookie 和代理，AI 每次用的都是同一台“设备”、同一套登录状态。

**30 秒上手**：

1. 从 [nullprint.ai](https://nullprint.ai/zh/download/) 下载 Nullprint（Windows / macOS），登录并保持运行。
2. 把服务加到 AI 客户端（有哪个运行时用哪个）：

   ```bash
   claude mcp add nullprint -- npx -y nullprint-mcp   # Claude Code，Node.js 18+
   claude mcp add nullprint -- uvx nullprint-mcp      # 或 Python 3.11+ 和 uv
   codex mcp add nullprint -- npx -y nullprint-mcp    # OpenAI Codex
   ```

3. 问它：「列出我的 Nullprint 身份，哪些在运行？」

不用配端口和密钥：服务自动读桌面应用写在 `~/.nullprint/daemon.json` 里的端口和 API Key。走 `mcpServers` 配置文件的客户端加 `{"command": "npx", "args": ["-y", "nullprint-mcp"]}`（Python 版用 `uvx nullprint-mcp`）。国内用户看 [国内 AI 接入教程](https://nullprint.ai/zh/docs/mcp/china/)。

**20 个工具**：身份类 `profiles_list`、`profile_create`（可建 Windows / macOS / Linux / Android / iOS 身份，手机身份要 Chrome 内核）、`profile_settings`、`profile_checkup`、`profile_start`、`profile_stop`、`proxy_check`、`profile_delete`、`trash_list`、`profile_restore`；网页类 10 个（先 `profile_start` 再用）：`session_goto`、`session_snapshot`、`session_screenshot`、`session_click_selector`、`session_fill_selector`、`session_press`、`session_eval`、`session_tabs`、`session_switch_tab`、`session_dialog`。

`session_screenshot` 直接回图片，不落盘（需要 Nullprint 0.2.31 及以上；按 CSS 像素、长边不超过 2000 px，超过 1 MB 改 JPEG）。选择器匹配到多个元素时报「matched N elements」，写得更具体或传 `nth`（从 0 数）。所有套餐（含免费版和试用）都能用本机接口和 MCP，套餐只限身份数。

彻底删除身份故意不做成工具：清空回收站只能在桌面应用里由人操作。服务只连本机 127.0.0.1 上的桌面应用，本包不向 Nullprint 服务器发任何数据。

**只把 Nullprint 工具放行给 AI**：本服务从 `~/.nullprint/daemon.json` 读桌面应用的端口和 API Key；这个文件同一系统用户的任何程序都能读到，包括被允许跑命令、读文件的 AI。拿到 Key 就能绕过这里的工具直接调本机接口（包括本服务故意不开放的）。我们自己录演示时就遇到过：AI 用工具做不到想做的事，自己去读了 `daemon.json`，拿 Key 发请求。让 AI 操作 Nullprint 时，只放行 Nullprint 的工具（Claude Code 里是 `mcp__nullprint__*`），命令行和读文件类工具关掉，或者每次由你自己批准。
