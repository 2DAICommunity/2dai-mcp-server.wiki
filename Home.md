# 2dai-mcp-server

MCP server for [2DAI](https://2dai.io) — drive your 2DAI account from Claude,
Cursor, VS Code, Codex, Gemini CLI, Cline, Devin Desktop or any other MCP app. Ask your agent to generate
images (up to 6 references, legible text) and video **with sound** (your own audio reference too) — upload references, organise your cloud drive, browse the public
feed, read your stats and wallet data, read and organise your TIXI chats, and run your Studio workflows — in plain
language.

**Hosted** — add `https://mcp.2dai.io` to your AI app, with your API key in an
`Authorization: Bearer` or `x-api-key` header. Nothing to install. In Claude Code:

```bash
claude mcp add --transport http -s user 2dai https://mcp.2dai.io --header "Authorization: Bearer 2dai_sk_..."
```

**Local** — run it on your machine over stdio, with the key in its `env`:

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

The exact setup for each app (Claude, Cursor, VS Code, Codex, Gemini CLI, Cline,
Devin Desktop, n8n and more) is in **[Getting Started](Getting-Started)**.

## What your agent can do

| Area | Tools | Highlights |
|---|---|---|
| Account & stats | `get_account`, `get_stats` | credit, tier, key scopes; counters, streak, storage, 30/90-day volume + spend, top refs |
| Generating | `generate_image`, `generate_with_refs`, `generate_in_artistic_style`, `generate_video`, `generate_similar`, `generate_wallpaper`, `check_generation`, `cancel_generation` | text-to-image with up to 6 references, character refs (face photos lock the face), style transfer, smart edit, video **with sound** (first frame + 6 references, audio reference), "more like this", wallpaper expansion |
| Library & search | `list_creations`, `browse_feed`, `get_creation`, `upload_image`, `upload_audio`, `download_creation` | lenses + search + random pick, the public feed, reference uploads, full-res saves |
| Folders & organising | `list_folders`, `list_artistic_styles`, `manage_folder`, `organise_creation` | folders, sidebar groups, favorites, posters; move / trash / restore / like / batch |
| Publishing | `publish_creation` | publish / unpublish on the public feed |
| Wallet (read-only) | `get_wallet_status`, `get_lock`, `get_wallet_history`, `get_token_price` | balance, tier legs, staking lock, history — opt-in `finance` scope |
| TIXI chats | `list_chats`, `get_chat`, `manage_chat` | list, search, read and organise your conversations with TIXI — opt-in `chats` scope, never writes a message |
| Studio | `list_workflows`, `get_workflow`, `manage_workflow`, `run_workflow`, `check_run`, `cancel_run`, `list_tasks`, `manage_task` | quote and run your workflows, follow runs, manage tasks — opt-in `studio` scope, never edits a workflow |
| Chat & Studio folders | `manage_item_folders` | the folders of your chats and workflows |

Every tool is documented in the **[Tools Reference](Tools-Reference)**.

## Pages

- **[Getting Started](Getting-Started)** — mint a key, pick scopes, add the server to your app (hosted or local)
- **[Tools Reference](Tools-Reference)** — all 37 tools: arguments, returns, cost
- **[Generating](Generating)** — image / refs / video / similar / wallpaper flows, tiers, the wait-vs-ticket behavior, safe retries
- **[Library & Drive](Library-and-Drive)** — listing, search, the feed, folders & groups, uploads, downloads
- **[Stats & Wallet](Stats-and-Wallet)** — account analytics + read-only wallet data
- **[TIXI chats](TIXI-Chats)** — read and organise your TIXI conversations (`chats` scope)
- **[Studio](Studio)** — quote, run and schedule your workflows (`studio` scope)
- **[About the Models](About-the-Models)** — the engine per channel (`get_account` → `platform.engines`), the `next` channels, 2DAI❤️ART, private cloud
- **[Troubleshooting](Troubleshooting)** — key/scope errors, hosted and local setup issues, timeouts, credit errors

## Key facts

- **Pass the aspect ratio, always.** The shape comes only from
  `aspectRatio` (default square `1:1`), never from the prompt. Phone wallpaper
  or lock screen = `9:19.5`, story = `9:16`, tablet portrait = `3:4`, desktop = `16:9`; "widescreen"
  alone means landscape. Full table:
  [Choosing the aspect ratio](Generating#choosing-the-aspect-ratio).
- **Engines per channel.** `generate_image` and `generate_video` run the Gen8
  engines on their default channel; `get_account` names them (today Gen8.3)
  and says what each takes (`platform.engines`). Images keep up to 6
  references natively, with legible text and long literal prompts; clips come
  **with sound**, from a first frame plus up to 6 references, with an optional
  ratio and an audio reference of yours (`upload_audio` an MP3, then
  `audioCreationId` as music or a voice sample).
- **Presets and lengths follow the tier.** `get_account` lists the presets
  open to the account and the clip lengths in exact seconds (1, 5, 8, 10, 12,
  15, 17, 20, opened by tier). Video opens at Explorer. See
  [Generating](Generating#tiers).
- **`next` is kept for the next engine.** The next channel closed on
  2026-11-11: it answers `VIDEO_MODEL_UNAVAILABLE` / `IMAGE_MODEL_UNAVAILABLE`,
  uncharged, until an engine opens it. Leave `videoModel` / `imageModel`
  unset.
- **Hosted or local.** `https://mcp.2dai.io` needs nothing installed
  (`/mcp` and the old `:800/mcp` address keep working). The npm package
  [`2dai-mcp-server`](https://www.npmjs.com/package/2dai-mcp-server) runs
  locally over **stdio** via `npx` — nothing to install permanently, Node 22+.
- **One API key.** Created at **2dai.io → Dashboard → Integrations → API
  keys**. Hosted, your app sends it in a header (`Authorization: Bearer` or
  `x-api-key`); locally, it is the `TWODAI_API_KEY` environment variable.
  Never a tool argument.
- **37 tools, least privilege.** Keys are scoped (`read`, `generate`,
  `manage`, `publish`, and the opt-in areas `finance`, `chats`, `studio`); a
  tool your key doesn't cover returns an actionable error, not a crash.
- **Generation, Studio runs and Studio tasks spend real credit.** Everything else —
  listing, stats, downloads, organising, wallet and chat reads, quotes — is
  free. A Studio run needs a quote first and a `maxCostUsd`; a task spends on
  its own schedule within its daily cap. The server tells agents to
  check `get_account` before proposing work.
- **A paid job is never lost.** A long generation answers with its `queueId`,
  a Studio run with its `runId` — also when following it fails or the hosted
  server restarts mid-wait. Collect it with `check_generation` / `check_run`;
  never submit it again.
- **The model can see what it made.** Finished images come back as inline
  downscaled previews, so the agent can look at the result and iterate;
  full-resolution bytes go to disk (local server) or come through
  `downloadUrl` (hosted).
- **Recommended presets.** Images: `max` (best balance of detail and price),
  `ultimate` for the highest resolution. Video: `high` at 5 seconds.
  `get_account` → `recommendation` gives the best pick open to your tier.
- **A skill for your agent.** The npm package ships `skills/2dai/SKILL.md` —
  the platform guide (quality ladder, costs, the film recipe, the
  brand-consistency recipe, what not to do). Point your agent runtime at it.
- **Wallet data is read-only, structurally.** No tool on this server can
  deposit, withdraw, swap or lock — see [Stats & Wallet](Stats-and-Wallet).
- **Built on [`2dai-cloud-sdk`](https://github.com/2DAICommunity/2dai-cloud-sdk/wiki).**
  Creations made through this server are labelled **MCP** in the dashboard
  and collected under Cloud Drive → MCP. If you'd rather script the API
  directly from TypeScript (or any language over REST), use the SDK.
- **Proprietary stack on 2DAI's private cloud** — same weights the
  studio uses, not resold third-party access. See
  **[About the Models](About-the-Models)**.

## Links

- **Website** — [www.2dai.io](https://www.2dai.io)
- **Terms of Use** — [www.2dai.io/terms](https://www.2dai.io/terms) · **Privacy policy** — [www.2dai.io/privacy](https://www.2dai.io/privacy)
- **Telegram** — [t.me/Token2dAI](https://t.me/Token2dAI) · chat, the free /gen bot, support
- **X** — [@2DAICommunity](https://x.com/2DAICommunity) · news, launches, drops
- **Instagram** — [@2dai.io](https://www.instagram.com/2dai.io/) · art and series
- **YouTube** — [@2DAICommunity](https://www.youtube.com/@2DAICommunity) · videos and sagas
- **Reddit** — [r/2DAI](https://www.reddit.com/r/2DAI/)
- **TikTok** — [@2daicommunity](https://www.tiktok.com/@2daicommunity) · short clips

Agents get the same links from `get_account` (the end of its summary, and
`platform.links`, MCP ≥ 2.5.0). A moderation refusal carries the reason and the
Terms of Use link: see [Troubleshooting](Troubleshooting#other-messages-you-may-see).
