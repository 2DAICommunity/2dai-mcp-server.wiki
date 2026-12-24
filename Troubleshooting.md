# Troubleshooting

Tool failures never crash the server — every error comes back to the agent
as a one-line, actionable message. This page covers the ones people actually
hit, plus the setup issues that happen *before* any tool can run — on the
hosted server and on the local one.

## Hosted server (`mcp.2dai.io`): the app doesn't connect

| What you see | What to do |
|---|---|
| 401 `unauthorized` | The request carried no key. Send it as `Authorization: Bearer 2dai_sk_...` or `x-api-key: 2dai_sk_...` — check the header name and that the value is the full key |
| Claude Desktop says some `mcpServers` entries were skipped | Claude Desktop does not read `url` entries in `claude_desktop_config.json`. Use the `mcp-remote` bridge or the local server ([Getting Started](Getting-Started#claude-desktop--bridge)) |
| Cline: « MCP settings schema error », no servers loaded | The entry's `type` must be `"streamableHttp"` (not `"streamable-http"`) |
| The app talks about SSE or OAuth | The key is missing or wrong, or a field is wrong. On a 401 some apps fall back to SSE or start an OAuth sign-in, which this server does not offer. Check the key and the header; in Gemini CLI and Android Studio use `httpUrl` (`url` means SSE); in Cline and AnythingLLM set `type`; in OpenCode set `"oauth": false`, in Factory Droid pass `--no-oauth` |
| A Claude connector has no « Request headers » section | That section is in beta for some organizations; without it the connector cannot send your key. Use Claude Desktop (bridge or local) or Claude Code |
| Claude refuses `https://mcp.2dai.io:800/mcp` | Claude connectors need an address without a port: use `https://mcp.2dai.io` |
| The address shows a JSON card in the browser | Normal: the address is for AI apps, and the card says how to connect |
| 413 `payload_too_large` | The request body is above 140 MiB and was refused before it was read. A file up to 100 MB fits as `base64` in `upload_image`; send one file per call |
| A call answers « … this server stopped following it (the MCP server is restarting) » | The hosted server was redeployed while the call waited. Nothing is lost: the reply carries the `queueId` / `runId` — collect it with `check_generation` / `check_run`, do not submit it again |

The key itself is checked by the API: a mistyped or revoked key gets
[« The API key was rejected »](#the-api-key-was-rejected-invalid_api_key).

## The local server doesn't appear in my app

Work through these in order:

1. **Node 22+.** `node --version` in the same environment your host runs in.
   The package declares `engines: node >=22` and will not run on older
   runtimes.
2. **Run it by hand** to see the real error — the same command your host
   runs:

   ```bash
   TWODAI_API_KEY=2dai_sk_... npx -y 2dai-mcp-server
   ```

   A healthy server prints `[2dai-mcp-server] ready on stdio` to stderr and
   then waits silently. Anything else it prints is your diagnosis.
3. **Stale npx cache.** `npx -y 2dai-mcp-server@latest` forces the current
   version past a cached older one. If npx behaves strangely, clear its
   cache (`npm cache clean --force`) and retry.
4. **Config file validity.** A single trailing comma makes some hosts
   silently ignore the whole `mcpServers` block. Validate the JSON.
5. **Restart the host.** Claude Desktop and most others only read MCP config
   at startup.

## The local server starts, then immediately exits

That's a config error, printed to stderr — almost always:

```
TWODAI_API_KEY is not set. Create a key at https://2dai.io → Dashboard →
Integrations → API keys, then add it to this server's "env" block in your
MCP client config.
```

Put the key in the server's `env` block (see
[Getting Started](Getting-Started#local--npx)). The key is
read from the environment only — it can't be supplied as a tool argument.

## Never let anything print to stdout

On stdio transports, **stdout is the JSON-RPC channel**. If you wrap the
binary in a shell script, a version manager shim, or a launcher that prints
*anything* to stdout (an nvm banner, an echo, a greeting), the very first
stray byte corrupts the stream and the host drops the connection with an
unhelpful "server disconnected". The server itself writes all diagnostics to
stderr — keep it that way: launch `npx -y 2dai-mcp-server` directly, and if
you must wrap it, make the wrapper stdout-silent.

## "The API key was rejected" (`INVALID_API_KEY`)

The key your app sends — the `Authorization: Bearer` or `x-api-key` header
on the hosted server, `TWODAI_API_KEY` for the local server — is mistyped,
truncated, or was revoked (revocation is instant, and it hits read-only calls
like `get_account` too). Check for copy/paste damage first — the key is the
full `2dai_sk_…` string, shown once at creation. If in doubt, mint a fresh key
at **2dai.io → Dashboard → Integrations → API keys** and swap it into the
config, then restart the app.

## "This API key lacks the scope…" (`MISSING_SCOPE`)

Scopes are set per key, at mint time, in **Dashboard → Integrations → API
keys**. The error names the missing scope:

- `read` — listing, checks, stats and downloads. The `generate_*` tools and
  `run_workflow` also read the job's status with it: without `read`, a
  submitted job comes back as the pending reply (« reading its status failed »):
  it is not lost, but this key cannot follow or collect it.
- `generate` — the key can read but not create. Mint a key with `generate`
  (uploads and cancels need it too).
- `manage` — organising (move/trash/folders/groups) was blocked.
- `publish` — the agent tried to publish/unpublish.
- `finance` — the wallet tools. This scope is **opt-in and never
  pre-selected**; existing keys don't gain it retroactively, so mint a
  finance-scoped key if you want wallet reads. See
  [Stats & Wallet](Stats-and-Wallet#the-finance-scope).
- `chats` / `studio` — the TIXI chat tools / the Studio tools. Opt-in like
  `finance`, and they work with a verb (`read`, `manage`, `generate` for
  Studio runs and tasks): the message names what the key lacks. Mint a new key
  with them. See [TIXI chats](TIXI-Chats) and [Studio](Studio).

Scopes are fixed when a key is minted; only its label and spend cap can be
edited. To change scopes, mint a new key, update the config, revoke the old
one.

## "Out of credit" (`INSUFFICIENT_CREDIT`)

Generations burn the account's USD credit; when it can't cover the next
generation's price the call is refused **before any charge**, with the
shortfall. Top up in the dashboard's **Credit** section, then just retry.
The related "spend cap reached" (`KEY_SPEND_LIMIT_REACHED`) means *this key's*
own USD ceiling is exhausted while the account may still have credit — raise
or remove the cap in **Dashboard → Integrations → API keys**.

## A generation "timed out"

Almost never a real failure. A `generate_*` call blocks up to its wait
budget (45 s by default) and then hands back a `queueId` — video and
high-quality images routinely outlive the budget. Ask the agent to run
`check_generation` with that queueId; the job kept running server-side and
the charge stands. Three rules of thumb:

- **Collect, don't re-submit** — a re-submitted prompt is a new generation
  and a new charge. (Accidental *rapid* duplicates are guarded: an identical
  submit inside the ~30 s idempotency window is refused by the server without
  charging, and the tool answers with the first job — `duplicate: true`,
  « charged once, not a second time » — except a retry that lands just past
  the edge of the window, which goes through as a new generation.)
- Old queueIds don't expire — settled jobs are archived, never deleted, so
  `check_generation` keeps answering.
- **Following failed is not a failure.** When the status read fails after the
  submit (a 429, a 5xx, a network error, a 401 or a 404) or the hosted server
  restarts, the call answers with the normal pending reply — `queueId`,
  `pending: true` — and « Submitted, but this server stopped following it
  (…) ». The job keeps running: collect it with `check_generation`. A Studio
  run answers the same way with its `runId` (« This server stopped following
  it (…); the run keeps going »): follow it with `check_run`.

If you want longer one-shot calls, raise `TWODAI_WAIT_BUDGET_MS`; if your
host's own tool timeout is short, lower it and lean on the ticket flow.

## "Too late to cancel" (`NOT_PENDING`)

`cancel_generation` only works while the job is still waiting in the queue.
Once a worker has it, there is no abort hook — let it finish and collect it
with `check_generation`. The race is benign: either you cancelled in time
and were refunded, or you keep the result. A job that fails on its own is
refunded automatically.

## "No cached $2DAI price quote" (`PRICE_UNAVAILABLE`)

`get_token_price` serves the platform's cached quote and never triggers a
live refresh. If no cache exists yet you get this message — retry in a few
minutes, and never treat it as a zero price.

## "Refusing to read/write outside the working directory"

`upload_image`, `upload_audio` and `download_creation` paths are sandboxed to the server's
working directory — symlinks included. Either keep files inside the project,
or start the server with `TWODAI_FILE_ACCESS=any` in its `env` block if you
accept agents touching arbitrary paths. See
[Library & Drive](Library-and-Drive#the-file-sandbox).

## "This server runs without filesystem access (hosted mode)"

You are on `mcp.2dai.io` (or a server started with `TWODAI_FILE_ACCESS=none`):
its disk is not yours. Upload with `base64` instead of `path`; download by
calling `download_creation` without `savePath` and fetching the `downloadUrl`
it returns, with `Authorization: Bearer <your key>` — even if your app sends
the key to the server as `x-api-key`.

## Other messages you may see

| Message says… | It means |
|---|---|
| `KEY_POLICY_FORBIDDEN` | A bot, community or partner key (a key with a policy) reached TIXI chats, Studio or the wallet tools — use a personal key |
| `RUN_IN_PROGRESS` | The workflow already has a live run: the message gives its `runId`, follow it with `check_run`. Nothing was charged |
| `COST_ABOVE_MAX` | The run's quote is above `maxCostUsd` — nothing was charged; ask the user before raising it |
| `FOLDER_GONE` | A Studio box uses a deleted collection (or a task watches one) — nothing was charged; the user picks another collection in the Studio editor |
| `TURN_IN_PROGRESS` | TIXI is writing a reply in that chat — trash or delete it once the reply is done |
| `STUDIO_PAUSED` | Studio is paused for a while — nothing was charged; try again later |
| `ACCOUNT_UNAVAILABLE` | The API key is valid, but the account cannot use the API: banned, deleted, email not validated, or it has never accepted the Terms of Use ([www.2dai.io/terms](https://www.2dai.io/terms)). Sign in at [www.2dai.io](https://www.2dai.io) to finish the account setup. A newer Terms version does not cut a key that accepted an earlier one |
| `NSFW_REJECTED` / `NSFW_REFS_BLOCKED` | The moderation pass refused the prompt, the upload or a reference — nothing was charged. The message gives the server's reason (one sentence per category, never the prompt), the category when the content is prohibited, the refused reference ids and the Terms of Use link ([www.2dai.io/terms](https://www.2dai.io/terms)). Relay the reason and the link; do not resubmit the same content. On « NSFW content is off for this request », rephrase without adult content or set `allowNSFW: true` if the account allows NSFW. Before MCP 2.5.0 it read « Blocked by content moderation » |
| "Your tier does not include this option" | A tier-gated option (a preset or a video length above the tier, video below Explorer — see [Tiers](Generating#tiers)) — the message names the tier that opens it; nothing was charged — see Dashboard → Tiers |
| `VIDEO_MODEL_UNAVAILABLE` / `IMAGE_MODEL_UNAVAILABLE` | `videoModel` / `imageModel: "next"` on a closed channel (it is kept for the next engine) — nothing was charged; submit again without the parameter |
| `INVALID_DURATION` | A clip length the channel does not render (the retired 6 / 7 s included) — nothing was charged; the message lists the lengths, pick an unlocked one from `get_account` → `videoDurations` |
| `GENERATION_PAUSED` | Submits are frozen for a short maintenance — nothing was charged or queued; try again in a few minutes |
| `KEY_POLICY_QUALITY` / `KEY_POLICY_DURATION` | The API key's own policy caps the preset or the clip length (`get_account` → `key`) — nothing was charged; submit at or under the cap, or use a key without that policy |
| `KEY_POLICY_CHANNEL` | The API key's policy stops at the `default` model channel: `imageModel` / `videoModel: "next"` is refused uncharged — submit on the default channel or use a key without a channel policy |
| `TOO_MANY_REFS` | A tool's strict reference cap (6 on `generate_image` and the reference tools, the first frame + 6 on `generate_video`, 3 extra on `generate_wallpaper`) — nothing was charged, drop references |
| "Too many generations already running" | The account's parallel-queue cap — wait for one to land or poll with `check_generation` |
| "Rate limited" | Sustained call pressure — the call was refused, nothing was submitted or charged; space the calls out a few seconds |
| « Submitted, but this server stopped following it (…) » / « This server stopped following it (…); the run keeps going » | **Not an error.** The generation or the run was submitted and keeps running; reading its status failed (a 429, a 5xx, a network error, a 401 or a 404) or the hosted server restarted. The reply carries the `queueId` (`pending: true`) or the `runId`: collect it with `check_generation` / `check_run` — do not submit it again |
| `<queueId>: could not be read (…)` in a `check_generation` batch | That lookup failed (`status: "unknown"`, `lookupFailed: true`, counted in `unreadable`); the job was **not** reported as ended — check it again in a few seconds |
| Generation … ended as "failed": « … You weren't charged … » | The job ended without an output and was refunded. Among the reasons: `NSFW_MAX_EXCEEDED` (the render reached the NSFW ceiling — rate 1.0, or 0.8 with Block NSFW on — and was discarded) and `VISION_UNAVAILABLE` (the moderation pass could not score the render, so it was discarded; try again in a moment) |
| "Upload rejected — … caps uploads at N MB" (`FILE_TOO_LARGE`) | The upload is above the tier's size cap: Explorer 10 MB, Holder 25 MB, Believer and Supporter 50 MB, Founder 100 MB. A Guest cannot upload (`UPLOAD_NOT_ALLOWED_FOR_TIER`); video clips upload from Holder (`VIDEOS_NOT_ALLOWED` below) |
| « Already submitted moments ago by this exact request … » / « This exact request was already submitted moments ago … » | **Not an error.** The same call was made twice within the idempotency window; the server charged it once and the reply is that first job (`duplicate: true`) — collect it, nothing to redo |
| `CLONE_NOT_PUBLISHABLE` | The creation is a copy of another account's creation: it cannot be made public — it stays private in the drive |
| `DB_UNAVAILABLE` | The server could not read what it needed right now (a batch poll, the original of a copy being published, a chat's cards) — nothing changed; retry in a moment |
| Similar-generation refused | Raw uploads and wallpaper outputs can't be re-derived by `generate_similar`, by design — generate them fresh instead |
| `NOT_IN_TRASH` | Deletion is two-step by design, for creations, chats and workflows: `trash` first, then `delete` |
| "That image is already in the target folder" | Duplicate-upload guard: same pixels, same folder |
| « The watermark could not be applied to this file right now … » (`WATERMARK_BUSY: …` with 2dai-cloud-sdk 3.8.3), or a download answers HTTP 503 « … watermark failed, retry shortly » | The watermark could not be applied right now, and a watermarked file is never served without it. It comes with `Retry-After: 10`; a `savePath` download has already tried three times. The creation is fine and nothing was charged — wait about 10 s and fetch again (`download_creation` or the `downloadUrl`), without looping |

Still stuck? Check the underlying client's wiki —
[`2dai-cloud-sdk`](https://github.com/2DAICommunity/2dai-cloud-sdk/wiki) —
for the full error catalogue, or open an issue on the
[2dai-mcp-server repo](https://github.com/2DAICommunity/2dai-mcp-server).
