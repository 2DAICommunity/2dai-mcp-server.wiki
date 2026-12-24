# Getting Started

Three steps: mint an API key in the 2DAI dashboard, add the server to your
AI app (hosted or local), then ask your agent to run `get_account` to confirm
everything is wired up.

## 1. Mint an API key

1. **Have a 2DAI account** — sign up at [2dai.io](https://2dai.io) with your
   email, or sign in with your wallet. Any active account can create keys.
2. In the dashboard's left sidebar, open **Integrations**.
3. Switch to the **API keys** tab and click **+ New key**.
4. In the *New API key* dialog, fill in:
   - **Label** — a name for this integration (e.g. `claude desktop`,
     `cursor laptop`). Labels are how you tell keys apart later.
   - **Scopes** — what the key is allowed to do. Least privilege wins:

     | Scope | Pick it when… |
     |---|---|
     | `read` + `generate` | **The minimum for this server.** `read` covers listing, search, stats, downloads and queue checks; `generate` covers all the `generate_*` tools plus `upload_image`, `upload_audio` and `cancel_generation`. |
     | `manage` | You want the agent organising your drive — move, trash, restore, like, batch actions, folders and sidebar groups. |
     | `publish` | **Opt-in.** Only if you want the agent publishing to the public feed on your behalf. |
     | `finance` | **Opt-in, read-only.** Unlocks the wallet tools (`get_wallet_status`, `get_lock`, `get_wallet_history`). Never pre-selected, and no tool on this server can move money regardless — see [Stats & Wallet](Stats-and-Wallet). |
     | `chats` (« TIXI chats ») | **Opt-in, private.** With `read`, the agent lists and reads your TIXI conversations; with `manage`, it organises them. It never writes a message — see [TIXI chats](TIXI-Chats). |
     | `studio` (« Studio ») | **Opt-in, can spend.** With `read`, the agent looks at workflows, quotes and runs; with `generate`, it runs workflows and turns tasks on (that spends); with `manage`, it organises. It never edits a workflow — see [Studio](Studio). |

   - **Spend cap** *(optional)* — a per-key USD ceiling. Your account credit
     is always the real limit; the cap just stops one key (one agent) from
     spending more than you allow.
5. Create it, then **copy the secret immediately** — the full key
   (`2dai_sk_…`) is shown **once**. If you lose it, revoke and mint a new one.

Scopes are fixed once the key is minted; only the label and the spend cap can
be edited later. To change scopes, mint a new key.

## 2. Add the server to your app

Two ways, with the exact same tools:

- **Hosted at `https://mcp.2dai.io`** — nothing to install: add the address and your key to your AI app. Best when
  you want the fastest setup.
- **Local, over stdio via `npx`** — Node 22+, the server runs on your machine and can read and save files inside
  the folder it runs in. Best when you want full control of the process.

### Hosted — `https://mcp.2dai.io`

Any app that speaks remote MCP (Streamable HTTP) and can send an `Authorization` or `x-api-key` header can use the
hosted server.

- **Address** — `https://mcp.2dai.io`. `https://mcp.2dai.io/mcp` and the old `https://mcp.2dai.io:800/mcp` keep
  working.
- **Key** — `Authorization: Bearer 2dai_sk_...`, or `x-api-key: 2dai_sk_...`, on every request. The key is sent in
  the header each time; the server never stores or logs it, and each request is its own session.
- **In a browser** — opening the address shows a short JSON card: name, version, how to connect, docs link.
- **No disk of yours** — `savePath` and upload `path` are refused there: `download_creation` returns `downloadUrl`
  instead and uploads take `base64`. Same account, same behaviour otherwise.
- **Request size** — a request body above 140 MiB is refused with 413 before it is read; a file up to 100 MB (the
  Founder upload cap) fits in `base64`.
- **Restarts** — when the hosted server is redeployed, a call still waiting on a generation or a Studio run answers at
  once with its `queueId` / `runId` (« this server stopped following it »): collect it with `check_generation` /
  `check_run`, never submit it again.
- **POST only** — the server is stateless: every message is a POST. The optional SSE stream (`GET` on the address) is
  answered 405, which the MCP spec allows for a server that offers none; a client that follows the spec (the official
  MCP SDKs, `mcp-remote`, Cursor, Claude Code) carries on with POST. If an app ever fails to connect over this, tell
  us at the community links below.

Pick your app below and replace `2dai_sk_...` with your key.

#### Claude Code

```bash
claude mcp add --transport http -s user 2dai https://mcp.2dai.io --header "Authorization: Bearer 2dai_sk_..."
```

`-s user` adds it to all your projects.

#### Claude (claude.ai, Desktop, mobile) — custom connector

1. **Customize › Connectors › Add › Add custom connector.**
2. Name `2DAI`, URL `https://mcp.2dai.io`.
3. Authentication: **No sign-in**.
4. **Request headers:** name `authorization`, value `Bearer 2dai_sk_...` (or name `x-api-key`, value `2dai_sk_...`).
5. **Add.**

The Request headers section is in beta for some organizations. If you don't see it, the connector cannot send your
key: use Claude Desktop (bridge or local, below) or Claude Code.

- **Team / Enterprise:** the Owner adds the connector (Organization settings › Connectors) and members click
  **Connect**. The key is shared by every member, so they all spend on that 2DAI account.
- The Free plan allows one custom connector.
- The key cannot be edited: remove the connector and add it again.
- Use the address without a port: Claude refuses `:800`.

#### Claude Desktop — bridge

Claude Desktop skips `url` entries in `claude_desktop_config.json` (macOS:
`~/Library/Application Support/Claude/claude_desktop_config.json`, Windows:
`%APPDATA%\Claude\claude_desktop_config.json`). Use the `mcp-remote` bridge (started by `npx`, Node 22+), or the
[local server](#local--npx):

```json
{
  "mcpServers": {
    "2dai": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://mcp.2dai.io",
        "--header",
        "Authorization:${AUTH_HEADER}"
      ],
      "env": { "AUTH_HEADER": "Bearer 2dai_sk_..." }
    }
  }
}
```

Save the file and restart Claude Desktop.

#### Cursor · Grok Build

`~/.cursor/mcp.json` (all projects) or `.cursor/mcp.json` (this project), with no `type` field:

```json
{
  "mcpServers": {
    "2dai": {
      "url": "https://mcp.2dai.io",
      "headers": { "Authorization": "Bearer 2dai_sk_..." }
    }
  }
}
```

Cursor is now Grok Build; the Grok Build CLI reads the same file, or:

```bash
grok mcp add --transport http 2dai https://mcp.2dai.io --header "Authorization: Bearer 2dai_sk_..."
```

#### VS Code + GitHub Copilot

`~/.copilot/mcp-config.json` — the same file as GitHub Copilot CLI. In VS Code: **MCP: Add Server**, or Chat: Open
Customizations › MCP Servers › Add Server › Global.

```json
{
  "mcpServers": {
    "2dai": {
      "type": "http",
      "url": "https://mcp.2dai.io",
      "headers": { "Authorization": "Bearer 2dai_sk_..." },
      "tools": ["*"]
    }
  }
}
```

- `"Bearer ${TWODAI_API_KEY}"` works too, reading the key from your environment.
- `.vscode/mcp.json` (key `servers`) is the deprecated format.
- Copilot CLI: `copilot mcp add --transport http --header "Authorization: Bearer 2dai_sk_..." 2dai https://mcp.2dai.io`.
- On Copilot Business / Enterprise, an admin must turn on the « MCP servers in Copilot » policy (off by default).

#### Codex (CLI, IDE extension, ChatGPT desktop app)

`~/.codex/config.toml`, shared by all three:

```toml
[mcp_servers.2dai]
url = "https://mcp.2dai.io"
bearer_token_env_var = "TWODAI_API_KEY"
```

Then set `TWODAI_API_KEY=2dai_sk_...` in the environment Codex runs in. Without the variable, use
`http_headers = { "Authorization" = "Bearer 2dai_sk_..." }` instead of `bearer_token_env_var`.

#### Gemini CLI

```bash
gemini mcp add -s user --transport http --header "Authorization: Bearer 2dai_sk_..." 2dai https://mcp.2dai.io
```

Or in `~/.gemini/settings.json`:

```json
{
  "mcpServers": {
    "2dai": {
      "httpUrl": "https://mcp.2dai.io",
      "headers": { "Authorization": "Bearer 2dai_sk_..." }
    }
  }
}
```

Use `httpUrl`, not `url`: `url` means SSE, which this server does not speak. Without `-s user`, `gemini mcp add`
writes to the current project only.

#### Cline

`cline_mcp_settings.json` (Cline › MCP Servers › Configure):

```json
{
  "mcpServers": {
    "2dai": {
      "type": "streamableHttp",
      "url": "https://mcp.2dai.io",
      "headers": { "Authorization": "Bearer 2dai_sk_..." },
      "disabled": false
    }
  }
}
```

Keep `"type": "streamableHttp"`: without it, Cline uses SSE.

#### Devin Desktop (formerly Windsurf)

Devin Desktop's `mcp_config.json` (Customize › MCPs; `~/.config/devin/mcp_config.json`, on Windows
`%APPDATA%\devin\mcp_config.json`):

```json
{
  "mcpServers": {
    "2dai": {
      "url": "https://mcp.2dai.io",
      "transport": "http",
      "headers": { "Authorization": "Bearer 2dai_sk_..." }
    }
  }
}
```

`"transport": "http"` is the default for an entry with a `url`, so it can be left out. For a project,
`.devin/mcp_config.json`; keep the key in `.devin/mcp_config.local.json`, which git ignores.

#### n8n

- **For an AI Agent:** the **MCP Client Tool** node — endpoint `https://mcp.2dai.io`, Authentication **Bearer** (the
  token is your key) or **Header** (`Authorization` = `Bearer 2dai_sk_...`).
- **To call one tool directly:** the **MCP Client** node — Server Transport **Streamable HTTP**, MCP Endpoint URL
  `https://mcp.2dai.io`, the same authentication, then pick the **Tool**.

#### More apps

Same address and key; each app has its own field names.

**Zed** — Settings › AI › MCP Servers › Add Server › Add Remote Server, or `settings.json`. Without the
`Authorization` header, Zed starts an OAuth sign-in.

```json
"context_servers": {
  "2dai": { "url": "https://mcp.2dai.io", "headers": { "Authorization": "Bearer 2dai_sk_..." } }
}
```

**JetBrains Junie** — `~/.junie/mcp/mcp.json` (the plugin's MCP Settings › Add opens it). Keep the key out of the
project's `.junie/mcp/mcp.json`.

```json
{ "mcpServers": { "2dai": { "url": "https://mcp.2dai.io", "headers": { "Authorization": "Bearer 2dai_sk_..." } } } }
```

**GitHub Copilot in JetBrains, Xcode, Eclipse** — `mcp.json` (JetBrains: Copilot Chat in Agent mode › tools icon ›
Add MCP Tools; Xcode: Copilot for Xcode settings › MCP › Edit Config; Eclipse: GitHub Copilot preferences › MCP).

```json
{ "servers": { "2dai": { "url": "https://mcp.2dai.io", "requestInit": { "headers": { "Authorization": "Bearer 2dai_sk_..." } } } } }
```

**Kiro** (IDE and CLI; it replaces Amazon Q Developer) — `~/.kiro/settings/mcp.json`:

```json
{ "mcpServers": { "2dai": { "url": "https://mcp.2dai.io", "headers": { "Authorization": "Bearer 2dai_sk_..." } } } }
```

**Kilo Code** — `~/.config/kilo/kilo.jsonc`:

```jsonc
{ "mcp": { "2dai": { "type": "remote", "url": "https://mcp.2dai.io", "headers": { "Authorization": "Bearer 2dai_sk_..." }, "enabled": true } } }
```

**OpenCode** — `opencode.jsonc`. `"oauth": false` stops it from trying OAuth; `{env:NAME}` reads a variable. Older
versions put the server directly under `mcp`.

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "2dai": {
        "type": "remote",
        "url": "https://mcp.2dai.io",
        "oauth": false,
        "headers": { "Authorization": "Bearer {env:TWODAI_API_KEY}" }
      }
    }
  }
}
```

**Continue** — `config.yaml` (MCP works in Agent mode only):

```yaml
mcpServers:
  - name: 2DAI
    type: streamable-http
    url: https://mcp.2dai.io
    requestOptions:
      headers:
        Authorization: Bearer 2dai_sk_...
```

**Warp** — Settings › Agents › MCP servers › + Add, then paste:

```json
{ "2dai": { "url": "https://mcp.2dai.io", "headers": { "Authorization": "Bearer 2dai_sk_..." } } }
```

**Amp** — `~/.config/amp/settings.json`:

```json
{ "amp.mcpServers": { "2dai": { "url": "https://mcp.2dai.io", "headers": { "Authorization": "Bearer 2dai_sk_..." } } } }
```

**Factory Droid** — `--no-oauth` stops it from trying OAuth. The key lands in `~/.factory/mcp.json`; never put it in
the project's `.factory/mcp.json`.

```bash
droid mcp add 2dai https://mcp.2dai.io --type http --header "Authorization: Bearer 2dai_sk_..." --no-oauth
```

**Android Studio (Gemini)** — Settings › Tools › AI › MCP Servers › Add via JSON, with `httpUrl` (not `url`):

```json
{ "mcpServers": { "2dai": { "httpUrl": "https://mcp.2dai.io", "headers": { "Authorization": "Bearer 2dai_sk_..." } } } }
```

**LM Studio** (0.3.17 or later) — right sidebar › Program › Install › Edit mcp.json:

```json
{ "mcpServers": { "2dai": { "url": "https://mcp.2dai.io", "headers": { "Authorization": "Bearer 2dai_sk_..." } } } }
```

**Raycast** (Pro) — Install MCP Server › Transport **HTTP** › URL `https://mcp.2dai.io` › HTTP Headers:
`Authorization` = `Bearer 2dai_sk_...`.

**Open WebUI** (0.6.31 or later) — Admin › Settings › Integrations › External Tool Servers › + Add Connection › Type
**MCP (Streamable HTTP)** › URL `https://mcp.2dai.io` › Auth **Bearer** › Key = your key.

**LibreChat** — `librechat.yaml`; each user enters their own key. Restart LibreChat after the change.

```yaml
mcpServers:
  2dai:
    type: streamable-http
    url: https://mcp.2dai.io
    headers:
      Authorization: 'Bearer {{TWODAI_API_KEY}}'
    customUserVars:
      TWODAI_API_KEY:
        title: '2DAI API key'
        description: 'Your personal 2DAI API key'
        sensitive: true
```

**AnythingLLM** — `anythingllm_mcp_servers.json` (in `storage/plugins`). Without `type`, AnythingLLM uses SSE.

```json
{ "mcpServers": { "2dai": { "type": "streamable", "url": "https://mcp.2dai.io", "headers": { "Authorization": "Bearer 2dai_sk_..." } } } }
```

**Microsoft Copilot Studio** — Agent › Tools › Add a tool › New tool › Model Context Protocol › Server URL
`https://mcp.2dai.io` › Authentication **API key** › Type **Header** › header name `x-api-key` › Create › Create a
new connection › Add to agent. The agent's user enters the key.

**APIs** — for your own code:

- OpenAI Responses API, as a tool (`require_approval` defaults to `"always"`):
  `{ "type": "mcp", "server_label": "2dai", "server_url": "https://mcp.2dai.io", "headers": { "Authorization": "Bearer 2dai_sk_..." }, "require_approval": "never" }`
- Claude API, [MCP connector](https://platform.claude.com/docs/en/agents-and-tools/mcp-connector) (beta):
  `"mcp_servers": [{ "type": "url", "url": "https://mcp.2dai.io", "name": "2dai", "authorization_token": "2dai_sk_..." }]`
  with the tool `{ "type": "mcp_toolset", "mcp_server_name": "2dai" }`.
- xAI API, as a tool:
  `{ "type": "mcp", "server_label": "2dai", "server_url": "https://mcp.2dai.io", "headers": { "Authorization": "Bearer 2dai_sk_..." } }`

#### Not working today

- **ChatGPT web and mobile** — custom MCP servers sign in with OAuth only, which this server does not offer. The
  ChatGPT desktop app works through [Codex](#codex-cli-ide-extension-chatgpt-desktop-app).
- **The Gemini app** — OAuth only.
- **Claude connectors without the Request headers section** — use Claude Desktop (bridge or local) or Claude Code.

### Local — `npx`

The server runs on your machine over stdio via `npx` (Node 22+). The key is read from the `TWODAI_API_KEY`
environment variable **only** — it is never passed as a tool argument, so it never appears in the model's context.
The local server can read and save files inside the folder it runs in (`TWODAI_FILE_ACCESS=cwd`, the default; see
[Library & Drive](Library-and-Drive#the-file-sandbox)).

#### Claude Desktop

Edit `claude_desktop_config.json` (paths above), then restart Claude Desktop:

```json
{
  "mcpServers": {
    "2dai": {
      "command": "npx",
      "args": ["-y", "2dai-mcp-server"],
      "env": { "TWODAI_API_KEY": "2dai_sk_..." }
    }
  }
}
```

#### Claude Code

```bash
claude mcp add 2dai --env TWODAI_API_KEY=2dai_sk_... -- npx -y 2dai-mcp-server
```

#### Cursor

Add the same block to `.cursor/mcp.json` in your project (or `~/.cursor/mcp.json` for all projects):

```json
{
  "mcpServers": {
    "2dai": {
      "command": "npx",
      "args": ["-y", "2dai-mcp-server"],
      "env": { "TWODAI_API_KEY": "2dai_sk_..." }
    }
  }
}
```

#### Any other stdio app (Cline, Devin Desktop, …)

Every MCP app that speaks stdio takes the same three ingredients, whatever its config file is called:

```json
{
  "command": "npx",
  "args": ["-y", "2dai-mcp-server"],
  "env": { "TWODAI_API_KEY": "2dai_sk_..." }
}
```

## 3. First-call sanity check

Ask your agent:

> Run `get_account` on the 2dai server.

You should get one line back — account name, available credit, tier, and the
key's label, scopes and spend cap:

```
Account yourname — $12.40 credit, tier tier2. Key "claude desktop" has
scopes [read, generate, manage]; no cap on this key. Images (generate_image,
default channel — Gen8.2 — up to 6 refCreationIds, negativePrompt applied at
every preset; long, literal prose prompts; renders quoted text reliably):
presets fast, normal, high, max (recommended) — locked on this tier: ultra,
ultimate. imageModel "next" is closed (kept for the next engine): omit
imageModel. Video (generate_video, default channel — Gen8.2 — clips with
sound at 24 fps, the first frame plus up to 6 refCreationIds, aspectRatio and
an optional audio reference): presets fast, normal — locked on this tier:
high, max, ultra, ultimate; lengths 1s, 5s (recommended), 8s, 10s (locked),
12s (locked), 15s (locked), 17s (locked), 20s (locked); default 5s.
videoModel "next" is closed (kept for the next engine): omit videoModel.
Prompts up to 4000 characters on this account (Believer raises it to 6000).
Styles — images: raw (Raw), realistic (Realistic), anime (Anime), …; video:
raw (Raw), wallpaper (Wallpaper Loop), …. Pass the id as style, or "auto" to
let the server pick one from the prompt. Powered by 2DAI's own Gen8.2 models
on the 2DAI Private Cloud. Terms of Use:
https://www.2dai.io/terms; privacy policy: https://www.2dai.io/privacy;
website: https://www.2dai.io. 2DAI community: Telegram https://t.me/Token2dAI
· X https://x.com/2DAICommunity · …
```

The engine names, preset, length and style lines are the account's real access, read from the server: an agent picks
from them instead of discovering locks by submitting. The next channel closed on 2026-11-11, so the two "next" lines
read "is closed (kept for the next engine)". A key with a policy adds one line with its
ceilings (quality, video quality, clip length). Locked entries are listed too, so
the agent can tell the user which tier opens them (Dashboard → Tiers). The package also ships a skill
for agents — [`skills/2dai/SKILL.md`](https://github.com/2DAICommunity/2dai-mcp-server/blob/main/skills/2dai/SKILL.md)
— that explains the platform, the presets and the film recipe.

If instead you see a key or scope error, [Troubleshooting](Troubleshooting)
has the fixes. From here, try:

> Generate a 16:9 image of a lighthouse at dusk, then show it to me.

## Configuration (env)

For the local server. All optional except the key; set them in the same `env`
block. The hosted server reads none of them from your app — your app sends only
the key header, and the server uses its own defaults for previews, wait budget,
etc. Use the local server if you need to tune them.

| Variable | Default | Meaning |
|---|---|---|
| `TWODAI_API_KEY` | — (required) | Your 2DAI API key |
| `TWODAI_PREVIEWS` | `1` | Attach downscaled inline previews to finished generations so the model can see them. `0` disables |
| `TWODAI_PREVIEW_MAX_SIDE` | `512` | Longest edge of those previews, in px (64–2048; aspect ratio preserved) |
| `TWODAI_WAIT_BUDGET_MS` | `45000` | How long a generation call blocks before degrading to a `queueId` (see [Generating](Generating)); `0` = never block |
| `TWODAI_IDEMPOTENCY_WINDOW_MS` | `30000` | Window in which an identical re-submit is treated as a retry, not a new charge |
| `TWODAI_FILE_ACCESS` | `cwd` | What `upload_image` / `upload_audio` / `download_creation` file paths may touch: `cwd` (confined to the working directory), `any` (no boundary; `TWODAI_ALLOW_ANY_PATH=1` still means this), `none` (no filesystem — uploads by `base64`, downloads by `downloadUrl`; the hosted server's mode). See [Library & Drive](Library-and-Drive#the-file-sandbox) |
| `TWODAI_API_BASE` | `https://api.2dai.io` | API origin override (for self-hosted testing). The old `https://dapp.2dai.io:444` still works |
| `TWODAI_PUBLIC_API_BASE` | `TWODAI_API_BASE`, else `https://api.2dai.io` | Origin `downloadUrl` is built on (with `TWODAI_FILE_ACCESS=none`) — the API address the caller can reach, not a private one |
