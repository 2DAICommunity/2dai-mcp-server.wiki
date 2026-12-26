# Tools Reference

All 37 tools, grouped the way agents use them. Every tool returns a
human-readable summary line **plus** a structured JSON block, so both the
model and any scripted consumer get what they need. Errors come back as tool
errors with an actionable one-liner — never a crashed server.

**Cost at a glance:** the six `generate_*` submission tools, `run_workflow` (a run or a resume, not a quote) and
`manage_task` (through the task it schedules: every run the task fires is charged) spend credit. Everything else —
every read, upload, download, organise, publish, cancel, wallet and chat tool — is free.

**Arguments** are listed as the tool schema declares them: name, type, whether it is required, and what happens when
it is left out. Ids of creations are 32-character strings; chat, workflow, run and task ids are 32 hex characters.

| Group | Tools | Scope |
|---|---|---|
| [Account & stats](#account--stats) | `get_account`, `get_stats` | `read` |
| [Generating](#generating) | `generate_image`, `generate_with_refs`, `generate_in_artistic_style`, `generate_video`, `generate_similar`, `generate_wallpaper`, `check_generation`, `cancel_generation` | `generate` (checks: `read`) |
| [Library & search](#library--search) | `list_creations`, `browse_feed`, `get_creation`, `upload_image`, `upload_audio`, `download_creation` | `read` (uploads: `generate`) |
| [Folders & organising](#folders--organising) | `list_folders`, `list_artistic_styles`, `manage_folder`, `organise_creation` | `manage` (listing and `list-groups`: `read`) |
| [Publishing](#publishing) | `publish_creation` | `publish` |
| [Wallet (read-only)](#wallet-read-only) | `get_wallet_status`, `get_lock`, `get_wallet_history`, `get_token_price` | `finance` (price: `read`) |
| [TIXI chats](#tixi-chats) | `list_chats`, `get_chat`, `manage_chat` | `chats` + `read` / `manage` |
| [Studio](#studio) | `list_workflows`, `get_workflow`, `manage_workflow`, `run_workflow`, `check_run`, `cancel_run`, `list_tasks`, `manage_task` | `studio` + `read` / `manage` / `generate` |
| [Chat and Studio folders](#chat-and-studio-folders) | `manage_item_folders` | `chats` or `studio` + `read` / `manage` |

---

## Account & stats

### `get_account`

The connected account: available credit, tier, the API key's label, scopes
and spend cap, **every quality preset with the account's access** (allowed or
tier-locked) and the best pick open to it, the video lengths with their locks,
and **the engine behind each channel** with what it takes, and **the style ids** `generate_image` and `generate_video`
accept (`styles.image` / `styles.video`, each with its name and a short description; server 2.16.1+). Agents are told to call this before proposing generations, to
check there is headroom and the right scopes — and to read the presets here
instead of probing them by submitting (a locked preset is refused at submit
with a 403 and wastes a round-trip).

- **Args:** none.
- **Returns:** `userId`, `username`, `creditUsd`, `tier` (the tier key: `tier0` Guest, `tier1` Explorer, `tier2`
  Holder, `tier3` Believer, `tier4` Supporter, `tier5` Founder), the `key` context
  (label, scopes, `spentUsd`, `spendLimitUsd`, and on a key with a policy its
  ceilings `maxQuality`, `maxVideoQuality`, `maxVideoDurationSec`),
  `qualities.image` / `qualities.video` (`id`, `name`, `description`,
  `allowed`, `recommended`; `qualities.imageNext` / `videoNext` for the `next`
  channel, empty while it is closed), `videoDurations` (`value` in exact seconds,
  `locked`, `recommended`), `defaultVideoDuration`, `canUseVideo`,
  `canUseImageNext`, `modelChannels` / `modelLabels` (the engine behind each
  channel), and while the `next` channel is open `videoDurationsNext` and
  `defaultVideoDurationNext`. A `recommendation`
  block gives the best preset open to the account — the platform pick (image
  `max`, video `high`) when the tier opens it, else the best one below it;
  video with the recommended length — and the prompt cap (`promptMaxChars`,
  1,500 for Guest to 20,000 for Founder; `promptMaxCharsNext` names the next tier that raises it). A `platform` block
  names the engine behind each channel
  and what it takes (`platform.engines`: per channel a `summary` and `state`,
  plus the server's facts from 2.9.0 — `engine`, `label`, `allowed`,
  `maxRefCreationIds`, `negativePrompt`, `traits`, and for video `sound`,
  `audioReference`, `audioUses`, `aspectRatio`, `outputFps`), the default label
  (`platform.model`) and the stack sentence (`platform.about`). From MCP 2.5.0
  the summary ends with the Terms of Use, the privacy policy, the website and
  every 2DAI community network, and `platform.links` returns them, read from
  the API: `website`, `terms`, `privacy` and `socials` (`id`, `name`,
  `description`, `url`, in the site's order: Telegram, X, Instagram, YouTube,
  Reddit, TikTok). From MCP 2.6.0, a personal key (no key policy) with the `studio` scope also gets a
  Studio line and `studio` (open or not, workflows, tasks, live runs, limits).
- **Cost:** free · scope `read`.

### `get_stats`

One consolidated read of the account's activity: creation counts and streak,
storage use, generation volume and spend over a window (split by day, tool
and origin), plus the most-used references, styles and keywords. The first
line is a ready-made summary; the JSON block has the detail. See
[Stats & Wallet](Stats-and-Wallet) for the full structure.

- **Args:**
  - `days` — number, optional: `30` (default) or `90`; any other value is refused.
- **Returns:** `overview` (storage, counters, streak, smart-collection
  counts, per-tool recents, cache freshness), `generations` (totals, by-day,
  by-tool, by-source), `top` (the first 8 refs, 10 styles and 10 keywords).
- **Cost:** free · scope `read`. Served from a server-side cache whose age is
  reported; a stale cache refreshes itself in the background.

---

## Generating

All six submission tools share the same wait behavior: they block up to the
wait budget (~45 s by default) and return the finished creation with an
inline preview — or, if the job outlives the budget, a `queueId` to collect
with `check_generation`. Pass `wait: false` for the ticket immediately (« Queued. », with `queueId`, `status`,
`quality`, `costUsd`). Full flows, retry semantics and NSFW notes: [Generating](Generating).

**A submitted job is never lost.** When following it fails — a 429, a 5xx, a network error, a 401 or a 404 on the
status read — or the hosted server restarts while it waits, the reply is **not an error**: it is the usual pending
reply (`queueId`, `status`, `pending: true`), and its text says « Submitted, but this server stopped following it
(…). The generation keeps running and is not lost — do not submit it again. » Collect it with `check_generation`.
Only the host's own cancel of the call ends it without a reply. A job that ends without an output (`failed`,
`cancelled`, `timeout`, `expired`…) comes back as a tool error with the server's outcome sentence.

**Scopes:** submitting needs `generate`; following the job and reading the result use `read` — keep both on the key.

### `generate_image`

Text-to-image. Style and quality default to `"auto"` — the server picks by
tier. Recommended quality: `max` (best balance of detail and price);
`ultimate` for the highest resolution — `get_account` → `recommendation.image`
gives the best pick open to the account. Up to 6 references kept natively,
legible text, long literal prompts, priced on render time.

- **Args:**
  - `prompt` — string, **required**, 1–20,000 characters; the account's own cap is lower below Founder
    (`get_account` → `recommendation.promptMaxChars`) and a longer prompt is refused, uncharged (`PROMPT_TOO_LONG`).
  - `imageModel` — `"default"` | `"next"`, optional (default `"default"`). Leave it unset: `next` is kept for the
    next engine — see [Channels](Generating#channels-and-engines).
  - `refCreationIds` — array of creation ids, optional, up to 6; strict (`TOO_MANY_REFS`, uncharged, above the cap of
    the engine behind the channel); each reference adds a surcharge.
  - `aspectRatio` — `"1:1"` (default), `"16:9"`, `"21:9"` (ultrawide), `"9:16"`, `"9:19.5"`, `"4:3"`, `"3:4"`, `"3:2"`, `"2:3"`. Phone
    wallpaper / lock screen = `9:19.5`, story = `9:16`, tablet portrait = `3:4`, desktop = `16:9`; "widescreen" alone
    is landscape; see [Choosing the aspect ratio](Generating#choosing-the-aspect-ratio).
  - `quality` — `"auto"` (default, picked by tier), `"fast"`, `"normal"`, `"high"`, `"max"`, `"ultra"`,
    `"ultimate"`.
  - `style` — string, optional: a style id of `get_account` → `styles.image`, or `"auto"` (default: the server picks one
    from the prompt). An unknown id is refused, uncharged (`INVALID_STYLE`).
  - `negativePrompt` — string, optional, up to 20,000 characters; applied at every preset. Past the account's cap it
    is cut, not refused.
  - `allowNSFW` — boolean, optional: permit adult content, if the account allows it.
  - `enhance` — boolean, optional (default `false`), see below.
  - `wait` — boolean, optional (default `true`); `false` returns the `queueId` at once.
- **`enhance`** (default `false`): runs **TIXI**, the 2DAI prompt enhancer,
  before the image model. TIXI rewrites the brief in a fixed order — subject
  and action, positions relative to objects and enclosures, secondary
  elements, setting, style — which removes most scene-logic errors (a hand
  reaching through glass, a character inside the machine it operates). Turn
  it on for scenes with several elements or interactions; leave it off when
  the prompt is already precise and must be honoured verbatim. No extra
  credit, about 2 s of latency. Your text stays in `prompt`; the rewrite is
  what the model saw.
- **Returns:** `queueId`, `status`, `creationId`, `viewUrl` (the only shareable
  link — opens in the owner's 2DAI drive, login prompt if needed), `costUsd`, `quality` (the resolved preset),
  `imageModel` (the channel the job was submitted on), `aiModel` and `imageEngine` (what rendered it),
  `startedAt` (once a worker picked the job up), `completedAt`, `width`, `height`, `nsfwRate` (0..1), `nsfwLabel` (`SFW` /
  `SFW 13+` — 0.4, safe for teens and up — / `Suggestive` / `Near-nude` / `Adult NSFW` / `Prohibited`; see
  [NSFW](Generating#nsfw)), `nsfwFlagged`
  and `contentRestricted` (only when true; `contentRestricted` from `nsfwRate ≥ 0.8` or on a flagged creation: kept
  and charged, masked in the drive, never publishable), `description` (vision-derived caption — withheld and
  replaced by `descriptionHidden: true` when `nsfwRate ≥ 0.8`; call
  `get_creation` for the caption if you need it) — plus an inline preview
  image. There is no `downloadUrl` or `cdnId` in the reply: bytes come
  through `download_creation`. Over the wait budget, or when following the job failed: the pending reply (`queueId`,
  `status`, `pending: true`).
- **Cost:** **spends credit** · scope `generate`.

### `generate_with_refs`

Image conditioned on existing creations, three ways, all on the Gen8 image
engine: `character-ref` keeps a character consistent across new scenes (face
shots, full-body shots or a character sheet; face photos lock the exact same
face, the prompt drives outfit, pose and scene), `style-transfer` extracts the
*style* of the refs and applies it to the prompt, `smart-edit` edits
`refCreationIds[0]` following the prompt as the edit instruction. The former
`face-ref` tool was merged into `character-ref`. `character-ref` always runs TIXI on the prompt.

- **Args:**
  - `tool` — `"character-ref"` | `"style-transfer"` | `"smart-edit"`, **required**.
  - `refCreationIds` — array of creation ids, **required**, 1–6; strict caps — character-ref 1–6 shots of the same
    character, style-transfer 1–6 style sources, smart-edit the image to edit (`refCreationIds[0]`) plus up to 5
    support refs.
  - `prompt` — string, optional, up to 20,000 characters: the scene to generate. Required for smart-edit (the edit
    instruction; refused before any submit without it), optional for style-transfer.
  - `aspectRatio` — same values as `generate_image`, default `"1:1"`.
  - `quality` — same values as `generate_image`, default `"auto"`.
  - `allowNSFW` — boolean, optional.
  - `extractionDirective` — string, optional, style-transfer only: what to extract from the refs (default
    `"style"`).
  - `wait` — boolean, optional (default `true`).
- **Returns:** same generation summary + inline preview.
- **Cost:** **spends credit** · scope `generate`.

### `generate_in_artistic_style`

Artist Painter: render the prompt as a *new* work in a curated artistic
style — the subject is painted in the chosen style, unsigned unless the
prompt asks for a signature. Up to 6 optional subject images anchor what
gets painted. TIXI always runs on the prompt.

- **Args:**
  - `prompt` — string, optional, up to 20,000 characters: your subject. A `prompt` or at least one
    `refCreationIds` entry is required.
  - `artisticStyleId` — string, optional: from `list_artistic_styles`, or `"auto"` (default) to let the server pick
    the best-matching style for the prompt.
  - `refCreationIds` — array of creation ids, optional, up to 6 subject images.
  - `aspectRatio` — same values as `generate_image`, default `"1:1"`.
  - `quality` — same values as `generate_image`, default `"auto"`.
  - `allowNSFW` — boolean, optional.
  - `wait` — boolean, optional (default `true`).
- **Returns:** same generation summary + inline preview; the reply text names the style the work was painted in
  (the creation's `artisticStyleName`).
- **Cost:** **spends credit** (billed like `style-transfer`) · scope `generate`.

### `generate_video`

Animate an existing still creation into a short clip **with sound**. Costs
several times an image and renders for minutes, so it usually returns a
`queueId` rather than the finished clip — collect it with `check_generation`,
never submit again.

- **Args:**
  - `prompt` — string, **required**, 1–20,000 characters: camera, motion, mood; with `style: "raw"` the scenario
    (opening frame, shots in order, the sound).
  - `inputCreationId` — creation id, **required**: the still to animate (the opening frame).
  - `videoModel` — `"default"` | `"next"`, optional (default `"default"`). Leave it unset: `next` is kept for the
    next engine — see [Channels](Generating#channels-and-engines).
  - `refCreationIds` — array of creation ids, optional, up to 6 references after the first frame (characters, props,
    places); each adds 5 % of the price.
  - `aspectRatio` — `"auto"` (default: keeps the first frame's ratio), `"1:1"`, `"3:2"`, `"4:3"`, `"16:9"`,
    `"21:9"`, `"2:3"`, `"3:4"`, `"9:16"`, `"9:19.5"`.
  - `audioCreationId` — creation id, optional: an MP3 from `upload_audio` as the audio reference; counts as one more
    reference for the price (`INVALID_AUDIO_REF` when the creation is not an audio file).
  - `audioUse` — `"music"` | `"voice"`, optional (default `"music"`, sent only with `audioCreationId`): `music` =
    soundtrack / sound design, `voice` = a voice sample the speaking character follows.
  - `duration` — number, optional: exact seconds, a length from `get_account` → `videoDurations` that is not locked;
    omitted = the account's `defaultVideoDuration` (5 s). Any other length is refused with `INVALID_DURATION`,
    uncharged.
  - `quality` — same values as `generate_image`, default `"auto"`: a preset from `get_account` → `qualities.video`,
    recommended `high`; `auto` takes `high` when the tier opens it, else the best of `normal` / `fast`.
  - `style` — string, optional: a motion style id of `get_account` → `styles.video`, or `"auto"` (default). Every style except `raw` — `auto`
    included — runs TIXI on the prompt and cannot switch it off; `raw` sends the prompt verbatim.
  - `enhance` — boolean, optional (default `false`): with `style: "raw"`, TIXI writes the full brief from your idea;
    a prompt starting with `tixi ` adds a thinking pass.
  - `allowNSFW` — boolean, optional.
  - `wait` — boolean, optional (default `true`).
- **Returns:** generation summary with `videoModel`, `videoEngine`, `duration` (the length the server accepted, also
  on the queued reply), and on completion `durationSeconds` / `fps` (measured on the file, 48 fps); the preview is
  the clip's first frame. Save the mp4 with `download_creation`.
- **Cost:** **spends credit** · scope `generate`. Video opens at Explorer.

### `generate_similar`

"More like this one" — the **server** re-derives the original tool's
parameters (prompt, style, quality, dimensions, references) from the stored
creation and submits a fresh generation. No parameters to reconstruct. Raw
uploads and wallpaper outputs can't be re-derived and are refused. A clip
rendered on an older engine replays with sound at the Gen8 length nearest to
its rendered length; a row from the `next` channel replays on the default channel. A length or preset the
account has lost since is not refused: the clip steps down to the longest length the tier and the key allow, a
locked preset replays as `auto` (the reply carries the resolved `quality`).

- **Args:**
  - `creationId` — creation id, **required**: the creation to re-run.
  - `wait` — boolean, optional (default `true`).
- **Returns:** generation summary + preview; the new creation records its
  parent (`retriedFromCreationId`). A video re-run also carries `duration`, with a note when it is shorter than the
  source's.
- **Cost:** **spends credit** (usual price) · scope `generate`. Like every `generate_*` tool it sends an idempotency
  token: the same call made again within the idempotency window (30 s by default) is not charged twice — it answers
  with the first job (`duplicate: true`, servers 2.15.7+). Later, a call is a new, charged generation — never resubmit
  to retry, collect the `queueId` with `check_generation`.

### `generate_wallpaper`

Expand an existing creation into a wallpaper format — the original content is
preserved and the surroundings are painted outward, on its own engine. Quality is fixed at Ultra
(no quality knob); the **dimension drives the price**. Unknown dimensions are
rejected, never priced at a default. TIXI always runs on the prompt.

- **Args:**
  - `inputCreationId` — creation id, **required**: the creation to expand.
  - `dimension` — string, **required**: landscape `"standard"` (4:3), `"photo"` (3:2), `"widescreen"` (16:9),
    `"ultrawide"` (21:9); `"square"` (1:1); portrait `"portraitphoto"` (2:3), `"portraitstandard"` (3:4),
    `"portraitwidescreen"` (9:16), `"phonefullscreen"` (9:19.5). Any other id is refused, uncharged. A NEW phone
    wallpaper is a `9:19.5` `generate_image`; this tool expands an existing creation.
  - `refCreationIds` — array of creation ids, optional, up to 3 extra refs to steer the new areas.
  - `prompt` — string, optional, up to 20,000 characters: guidance for the newly painted areas.
  - `allowNSFW` — boolean, optional.
  - `wait` — boolean, optional (default `true`).
- **Returns:** generation summary + preview.
- **Cost:** **spends credit** (by dimension) · scope `generate`.

### `check_generation`

Takes one `queueId`, or `queueIds` (up to 25) to poll a batch of shots in one call — one line per job,
finished ones hydrated, no inline previews in batch mode.

Look up a generation by the `queueId` returned when a `generate_*` call
outlived its wait budget (or when following it failed). Reports progress, and returns the finished creation
(with preview) once it lands. Stored `queueId`s keep answering indefinitely —
settled jobs are archived, not deleted.

- **Args:** one of the two:
  - `queueId` — string, optional: one queueId from a `generate_*` call.
  - `queueIds` — array of strings, optional, 1–25 queueIds (duplicates are read once). Wins over `queueId` when both
    are given.
- **Returns:** one id — the same generation summary as the submit tools with the preview once done, « Still
  `<status>` » while it runs, or a tool error naming the outcome when it ended without an output. A batch — read in
  one request (`GET /v1/queue?ids=`, servers 2.15.7+; one read per id on older ones) — one line per job, then `jobs`
  (a generation summary per job), `done`, `pending`, and `unreadable` when some jobs could not be read. A job the
  server does not know (« not found on this account ») or a batch read that failed (a 429, a 5xx, `DB_UNAVAILABLE`)
  is reported as « could not be read (…) — check it again; it was not reported as ended », with `status: "unknown"`
  and `lookupFailed: true` in `jobs` — never as « failed »: the job may well be running. A finished job's creation
  comes with the queue answer when the server sends it (one request less).
- **Cost:** free · scope `read`.

### `cancel_generation`

Cancel a generation that is still **waiting** in the queue — the charge is
refunded and the slot freed. Once a worker has picked the job up it cannot be
aborted; the tool then explains the current status instead (let it finish and
collect it — a job that fails on its own is refunded automatically).

- **Args:**
  - `queueId` — string, **required**.
- **Returns:** « Cancelled — the charge was refunded and the queue slot released » with the API's answer, or a
  « Too late to cancel » tool error with the current status.
- **Cost:** free (refunds on success) · scope `generate`.

---

## Library & search

### `list_creations`

Page through the account's creations, newest first — or pick one at random.
Filter **modes** are mutually exclusive: a folder (`folderId`, `"root"` for
ungrouped) / the trash / an activity lens / a smart collection / a folder
shared with the account / a folder group (`groupId`). Cross-cutting filters
combine with any mode. Full
detail: [Library & Drive](Library-and-Drive).

- **Args:** all optional.
  - `limit` — integer 1–100 (default 20).
  - `beforeDate` — string: the `nextBeforeDate` cursor of the previous page. Or `page` — integer ≥ 1 (offset
    paging).
  - `folderId` — string: one folder, or `"root"` for ungrouped creations.
  - `trashed` — boolean: the trash instead of the active library.
  - `activity` — `"all"`, `"history"`, `"uploaded"`, `"likes"`, `"public"`, `"trash"`, `"sdk"`, `"mcp"`,
    `"portfolio"`.
  - `smart` — string: `"faces"`, `"videos"`, `"crop"`, `"alpha"` or `"favorites"`.
  - `sharedFolderId` — string: a folder shared with this account.
  - `groupId` — string: a folder group (every folder filed in it; ids from `manage_folder` `list-groups`).
  - `search` — string, 1–128 characters: whole-word AND over descriptions and tags; a trailing `*` makes a prefix.
  - `sort` — `"newest"` (default), `"oldest"`, `"updated"`, `"size-desc"`, `"size-asc"`, `"type-asc"`,
    `"type-desc"`.
  - `ratioFilter` — array of 1–3 of `"square"`, `"landscape"`, `"portrait"`.
  - `from` / `to` — strings, ISO 8601 dates or instants, UTC; a day alone includes that whole day; anything else is
    refused.
  - `likeFilter` — `"liked"` | `"unliked"` (the account's own likes).
  - `mediaKind` — `"image"` (GIFs included), `"video"`, `"audio"`; not `"audio"` with `random`.
  - `blockNsfw` — boolean: hide NSFW rows on this call.
  - `hideFiled` — boolean: skip creations already filed (history / uploaded / likes / sdk / mcp lenses).
  - `random` — boolean: one creation from the same filtered set, images and videos only (not on the trash).
  - `usedRef` — creation id: creations built FROM that creation.
- **Returns:** `creations` — slim rows: `creationId`, `viewUrl`, `prompt` (first 120 characters, with
  `promptTruncated`) and `description` (first 160, with `descriptionTruncated`), `toolKind`, `source`, `width`,
  `height`, `mediaKind` (video and audio only), `duration`, `hasAudio`, `isUploaded`, `creationDate`, `folderId`,
  `inTrash`, `isPublicShared`, `likes`, `isLiked`, `isOwner` (only when false), `nsfwFlagged` / `nsfwRate`,
  `username`; flags only when set — plus `page` (offset paging) or a `nextBeforeDate` cursor when more rows exist.
  With `random`: `{ creation }` (`null` when nothing matches).
- **Cost:** free · scope `read`.

### `browse_feed`

Page through the 2DAI public feed — what creators across the platform have
published, newest first. Rows belong to other accounts (`isOwner: false`,
prompts hidden); your agent can like them with `organise_creation`.
NSFW-flagged rows are excluded unless `includeNsfw` is set.

- **Args:** all optional.
  - `limit` — integer 1–24 (default 12).
  - `page` — integer ≥ 1.
  - `includeNsfw` — boolean (default off).
- **Returns:** slim rows (`creations`) + `page`, `limit`, `hasMore`.
- **Cost:** free · scope `read`.

### `upload_image`

Upload a local image (or base64 bytes) to the cloud drive so it can be used
as a reference ("use THIS image"). Goes through the platform's moderation
pass. Uploads open at Explorer (`UPLOAD_NOT_ALLOWED_FOR_TIER` for a Guest); the size cap follows the tier —
Explorer 10 MB, Holder 25 MB, Believer and Supporter 50 MB, Founder 100 MB (a 413 `FILE_TOO_LARGE` carries the
account's max). jpeg / png / webp / gif, or an mp4 / m4v clip from Holder (`VIDEOS_NOT_ALLOWED` below; a
DRM-protected file is refused with `PROTECTED_MEDIA`). Paths are confined to the working directory
unless `TWODAI_FILE_ACCESS=any`; the hosted server has no filesystem — send
`base64` there (a request body above 140 MiB is refused with 413; a file up to 100 MB fits in base64).

- **Args:** `path` or `base64` is required (a path wins when both are given).
  - `path` — string, optional: a file relative to the working directory (local server only; refused on the hosted
    server).
  - `base64` — string, optional: the raw bytes.
  - `filename` — string, optional, up to 120 characters (default: the source name).
  - `contentType` — string, optional: the MIME type when sending base64 (e.g. `image/png`).
  - `targetFolderId` — string, optional: file it straight into a folder you can write to (default: the drive root).
  - `croppedFromCreationId` / `erasedFromCreationId` — string, optional: record the upload as a crop / erase edit of
    a creation you own — mutually exclusive.
- **Returns:** `creationId`, `viewUrl`, `cdnId`, `width`, `height`, `folderId`, and
  `nsfwFlagged` when the moderation pass flagged it.
- **Cost:** free · scope `generate`.

### `upload_audio`

Upload a local MP3 (or base64 bytes) to the cloud drive so it can be the
**audio reference** of a video clip: pass the returned `creationId` as
`audioCreationId` to `generate_video`, with
`audioUse: "music"` (soundtrack / sound design) or `"voice"` (a voice sample
the speaking character follows). MP3 only, **5 minutes max** (400
`AUDIO_TOO_LONG`), from Explorer, like video (403 `AUDIO_NOT_ALLOWED` below). No vision
caption — the file name and length label it; the row shows `mediaKind:
"audio"` in listings. Paths are confined to the working directory unless
`TWODAI_FILE_ACCESS=any`; the hosted server has no filesystem — send `base64`
there.

- **Args:** `path` or `base64` is required.
  - `path` — string, optional: an .mp3 file relative to the working directory (local server only).
  - `base64` — string, optional: the raw MP3 bytes.
  - `filename` — string, optional, up to 120 characters (default: the source name; it labels the audio in the drive).
  - `targetFolderId` — string, optional: file it straight into a folder (default: the drive root).
- **Returns:** `creationId`, `viewUrl`, `cdnId`, `durationSec`, `label`, `folderId`.
- **Cost:** free · scope `generate`; the reference itself adds one
  reference surcharge to the clip it is used on.

### `download_creation`

Fetch a creation's media. With `savePath` the **full-resolution** asset is
written to disk (extension appended automatically). Without it, a downscaled
preview comes back inline so the model can look at the image — full bytes
never go through the context window.

**Hosted server (`mcp.2dai.io`)** — no filesystem: `savePath` is refused, and
the reply carries `downloadUrl`, the full-resolution file on the API. GET it
with `Authorization: Bearer <your key>`, even if your app sends the key to the
server as `x-api-key` (public creations need none). Videos have no preview:
use the URL.

- **Args:** `creationId` or `cdnId` is required.
  - `creationId` — creation id, optional (preferred).
  - `cdnId` — string, optional, 8–64 characters: a CDN asset id, when no creationId is at hand.
  - `savePath` — string, optional: where to write the file, relative to the working directory (confined to it
    unless `TWODAI_FILE_ACCESS=any`; not on the hosted server).
  - `watermark` — boolean, optional (default `true`): overlay the 2DAI watermark on the bytes, images and video
    frames alike. Downloading without it is a Holder-and-above option of the account; an audio file is never stamped.
- **Returns:** with `savePath`, `path`, `cdnId`, `watermark`; without it, an inline preview (images) and `cdnId` —
  on the hosted server also `downloadUrl`, `watermark` and the `auth` header to send.
- **Watermark not ready:** a watermarked file is never served without its watermark. When it cannot be applied right
  now, the file answers HTTP 503 « … watermark failed, retry shortly » with `Retry-After: 10` (`WATERMARK_BUSY` from
  2dai-cloud-sdk 3.8.3). A `savePath` download tries three times, waiting the `Retry-After` in between, then answers
  « The watermark could not be applied to this file right now … »; a `downloadUrl` fetch gets the 503 itself.
  Nothing was charged: wait about 10 s and fetch again, without looping.
- **Cost:** free · scope `read`.

### `get_creation`

Fetch a single creation row by id. Same shape as `list_creations` rows, with
the **full** prompt and description. Fills the gap left by list-only access, and doubles as the opt-in path for
the vision-derived caption when a generation reply withheld it at the
Near-nude+ NSFW tier.

- **Args:**
  - `creationId` — creation id, **required**.
- **Returns:** `{ creation }` — the row: `creationId`, `viewUrl`,
  `prompt` (owner-only, in full), `description` (in full), `toolKind`, `source`, `width`,
  `height`, `mediaKind`, `duration`, `hasAudio`, `isUploaded`, `creationDate`, `folderId`, `inTrash`,
  `isPublicShared`, `likes`, `isLiked`, `isOwner` (only when false), `nsfwFlagged`, `nsfwRate`, `username`.
- **Cost:** free · scope `read`.

---

## Folders & organising

### `list_folders`

Page through the account's folders (collections). Use a `folderId` with
`list_creations` to see contents, or with `organise_creation` to move
something into it.

- **Args:** all optional.
  - `limit` — integer 1–100 (default 20).
  - `beforeDate` — string: the `nextBeforeDate` cursor of the previous page.
  - `sort` — `"index"` (the user's manual sidebar order), `"date-desc"`, `"date-asc"`, `"name-asc"`, `"name-desc"`,
    `"update-desc"`; default newest first.
- **Returns:** `folders` (`folderId`, `title`, `isShared` / `isPublicShared` when set, `createdAt`), plus
  `nextBeforeDate`.
- **Cost:** free · scope `read`.

### `list_artistic_styles`

The curated artistic styles available to `generate_in_artistic_style`.

- **Args:** none.
- **Returns:** `artisticStyles` — `artisticStyleId`, `title`, `blurb` (short public description), `thumbnailUrl` per
  style.
- **Cost:** free · scope `read`.

### `manage_folder`

Folder CRUD plus sidebar organisation — one tool, ten actions.

- **Args:**
  - `action` — **required**: `"create"`, `"rename"`, `"delete"`, `"set-favorite"`, `"set-poster"`,
    `"move-to-group"`, `"create-group"`, `"rename-group"`, `"delete-group"`, `"list-groups"`.
  - `folderId` — string: the folder (from `list_folders`); needed by every folder action except `create`.
  - `title` — string, 1–40 characters: required for `create` and `create-group`, optional for `rename` and
    `rename-group`.
  - `description` — string, up to 300 characters: `create` / `rename`.
  - `trashContents` — boolean (default `false`): `delete` only.
  - `favorite` — boolean: `set-favorite` (required there).
  - `posterCreationId` — string: `set-poster` (required there) — a creation id, or `"none"` to clear the cover.
  - `groupId` — string: the target of `move-to-group` (`"none"` detaches), the group of `rename-group` /
    `delete-group`, or where `create` files the new folder.
  - `color` — `"violet"` | `"indigo"` | `"blue"` | `"sky"` | `"teal"` | `"green"` | `"amber"` | `"orange"` | `"pink"` |
    `"red"`, optional: the group colour on `create-group` (default: the next one in turn) and `rename-group`.
  - `sort` — `"index"` | `"date-desc"` | `"date-asc"` | `"name-asc"` | `"name-desc"` | `"update-desc"`, optional:
    the order of `list-groups` (default `"index"`, the sidebar order).
- **What each action needs:**
  - `create` — `title` (+ optional `description`, `groupId` to create inside
    a group)
  - `rename` — `folderId` + `title` and/or `description`
  - `delete` — `folderId`; creations detach to the drive root by default, or
    go to trash with `trashContents: true`. Never a permanent delete.
  - `set-favorite` — `folderId` + `favorite` (starred folders feed the
    `favorites` smart collection)
  - `set-poster` — `folderId` + `posterCreationId` (a creation to pin as
    the folder cover, or `"none"` to clear)
  - `move-to-group` — `folderId` + `groupId` (`"none"` detaches)
  - `create-group` — `title` (+ optional `color`); groups are the collapsible sidebar sections
  - `rename-group` — `groupId` + `title` and/or `color` (a colour alone recolours it)
  - `delete-group` — `groupId`; only detaches its folders
  - `list-groups` — optional `sort`
- **Returns:** per action — `list-groups`: `groups` (`groupId`, `title`, `color` when set, `sortIndex`,
  `collapsed`); `create-group` / `rename-group`: `groupId`, `title`, `color` when set; `create`: `folderId`, `title`;
  `rename`: `folderId`, `title`, `description`;
  `set-favorite`: `folderId`, `isFavorite`; `set-poster`: `folderId`, `posterCreationId`; `move-to-group`:
  `folderId`, `groupId`; `delete` / `delete-group`: the API's answer.
- **Cost:** free · scope `manage` (`list-groups` only needs `read`).

### `organise_creation`

Move, like, trash or restore creations (all reversible), or delete one for
good. Every action can be undone except `delete`.

- **Args:**
  - `action` — **required**: `"move"`, `"trash"`, `"restore"`, `"delete"`, `"like"`, `"unlike"`,
    `"batch-trash"`, `"batch-restore"`.
  - `creationId` — creation id: every action except the `batch-*` ones.
  - `folderId` — string: `move` only — the target folder, or `"root"` to detach.
  - `ids` — array of 1–100 creation ids: `batch-trash` / `batch-restore` only.
- **What each action does:**
  - `move` — `creationId` + `folderId` (`"root"` detaches to the drive root)
  - `trash` / `restore` — `creationId`; trash deletes nothing: like a desktop
    Trash, the creation waits there and `restore` brings it back (until the
    trash retention empties it)
  - `like` / `unlike` — `creationId`; **sets** the like state, so repeats
    are harmless, and public creations can be liked too
  - `batch-trash` / `batch-restore` — `ids` (up to 100 in one call)
  - `delete` — `creationId`; the **only permanent** action, one creation per
    call by design, and only works on a creation already in trash
- **Returns:** confirmation and the API's answer per action; likes report `liked`, `changed`, `likeCount`; batches
  report processed / requested / skipped.
- **Cost:** free · scope `manage`.

---

## Publishing

### `publish_creation`

Flip one creation's public visibility. Publishing puts it on the 2DAI public
feed. Only the account's own AI generations can go public — raw uploads (`UPLOADED_NOT_PUBLISHABLE`), copies of
another account's creation (`CLONE_NOT_PUBLISHABLE`) and content-rated creations (`nsfwFlagged`, or `nsfwRate ≥ 0.8`:
`NSFW_NOT_PUBLISHABLE`) are refused by the platform, and a creation in the trash must be restored first. A 503
`DB_UNAVAILABLE` there means the server could not check the original right now: retry in a moment. Unpublish always works on
a public row. The tool description tells agents to publish only when the user
explicitly asked.

- **Args:**
  - `action` — `"publish"` | `"unpublish"`, **required**.
  - `creationId` — creation id, **required**.
- **Returns:** confirmation and the API's answer.
- **Cost:** free · scope `publish`.

---

## Wallet (read-only)

All four tools are strictly read-only — **no tool on this server can move
money**. The first three need the opt-in `finance` scope and a personal key (bot, community and partner keys are
refused with `KEY_POLICY_FORBIDDEN`); details and the
scope's rationale are in [Stats & Wallet](Stats-and-Wallet).

### `get_wallet_status`

$2DAI token balance, USD credit, and the account's effective tier with the
four signals it derives from (explicit assignment, staking watermark, 24h
hold watermark, live wallet value — the highest wins). Also flags any
in-flight withdrawal, swap or staking lock.

- **Args:** none.
- **Returns:** `wallet` (`tokens`, `creditUsd`, `pendingWithdrawal`, `pendingSwap`, `lockActive`…) and `tier`
  (`effective`, `legs`); the summary names the tier.
- **Cost:** free · scope `finance`.

### `get_lock`

Staking-lock status: none, active (with time remaining), or expiring-soon
(under 24 hours left). Locks are managed in the dashboard, never here.

- **Args:** none.
- **Returns:** `kind` (`none`, `active`, `expiring-soon`), and for a lock `remainingMs` and `lock`.
- **Cost:** free · scope `finance`.

### `get_wallet_history`

Money history, four kinds: `transactions` (deposits, withdrawals, swaps —
newest first, paged), `balance` ($2DAI chart points), `credit` (USD-credit
chart points), `sources` (where credit came from and went: accrued, bonuses,
swapped in, spent on generations).

- **Args:**
  - `kind` — `"transactions"` | `"balance"` | `"credit"` | `"sources"`, **required**.
  - `limit` — integer 1–365, optional: transactions — rows per page, 5–50, default 20; balance / credit — window in
    **days**, 7–365, default 90.
  - `page` — integer ≥ 0, optional: transactions only, 0-based.
  - `days` — integer 1–365, optional: sources only (default 30).
- **Returns:** the API's answer for the kind — transactions with `page` and `hasMore`; `currentBalance` or
  `currentCredit` with the chart `points`; for sources the window and `accruedUsd`, `bonusesUsd`, `swappedUsd`,
  `spentUsd`.
- **Cost:** free · scope `finance`.

### `get_token_price`

The cached $2DAI/USD quote with its staleness. Never triggers a live
refresh — treat it as indicative. Needs only `read`, not `finance`.

- **Args:** none.
- **Returns:** `usdPrice`, `asOf`, `staleMs`.
- **Cost:** free · scope `read`.

---

## TIXI chats

Opt-in scope `chats` (with `read` / `manage`), personal keys only. Read and organise only — no tool writes a
message, creates a chat or changes its mode. Guide: [TIXI chats](TIXI-Chats).

### `list_chats`

Page through your TIXI chats, newest activity first. NSFW chats are listed with `nsfw: true`.

- **Args:** all optional.
  - `search` — string, up to 64 characters: matched in the title and the summary.
  - `chatFolderId` — string: a chat folder, or `"none"` for the chats in no folder.
  - `favorite` — boolean: `true` favourites only, `false` the others.
  - `mode` — `"free"`, `"image"`, `"video"`.
  - `excludeNsfw` — boolean.
  - `trashed` — boolean: the conversations trash.
  - `sort` — `"last-message"` (default; `"trashed-at"` in the trash), `"updated"`, `"created"`, `"az"`,
    `"trashed-at"`.
  - `limit` — integer 1–100 (default 20).
  - `page` — integer ≥ 1.
- **Returns:** rows (`chatId`, `title`, `summary` (first 240 characters), `mode`, `favorite`, `nsfw`, `chatFolderId`,
  `messageCount`, `lastMessageAt`, `trashed` / `trashedAt`, `busy`, `generating`), `total`, `page`, `hasMore`,
  `counts` (`active`, `trashed`, `max`).
- **Cost:** free · scope `chats` + `read`.

### `get_chat`

One chat: a page of messages (oldest first within the page), its references and draft. Prompt cards list the
`creationIds` they made; no image is sent. Reading writes nothing.

- **Args:**
  - `chatId` — chat id, **required**.
  - `before` — integer ≥ 0, optional: the page just older than this message index (`nextBefore`).
  - `from` — integer ≥ 0, optional: the page from this index on. Not with `before`.
  - `limit` — integer 1–100, optional (default 20).
  - `maxChars` — integer 0–20,000, optional (default 1000; `0` = full; 1–99 count as 100).
- **Returns:** `chat` (with `references`, `draft`), `messages`, `hasMore`, `nextBefore`, `nextFrom`.
- **Cost:** free · scope `chats` + `read`.

### `manage_chat`

- **Args:**
  - `action` — **required**: `"rename"`, `"favorite"`, `"unfavorite"`, `"move"`, `"trash"`, `"restore"`,
    `"delete"`.
  - `chatId` — chat id, **required**.
  - `title` — string, 1–80 characters: `rename` only.
  - `chatFolderId` — string: `move` only — a chat folder, or `"none"` to take the chat out of its folder.
- `delete` is permanent and only works on a chat in the trash, one per call. `trash` is refused while TIXI is
  replying (`TURN_IN_PROGRESS`).
- **Returns:** the chat row after the change (`move` adds `previousChatFolderId`); `delete` returns the API's answer.
- **Cost:** free · scope `chats` + `manage`.

---

## Studio

Opt-in scope `studio` (with `read` / `manage` / `generate`), personal keys only. No tool creates, duplicates or
edits a workflow graph. Guide: [Studio](Studio).

### `list_workflows`

- **Args:** all optional.
  - `search` — string, up to 64 characters: matched in the title.
  - `workflowFolderId` — string: a Studio folder, or `"none"`.
  - `favorite` — boolean.
  - `sort` — `"az"` (default), `"edited"`, `"last-run"`.
  - `trashed` — boolean: the Studio trash.
  - `limit` — integer 1–100 (default 25).
  - `page` — integer ≥ 1.
- **Returns:** rows (`workflowId`, `title`, `favorite`, `locked`, `workflowFolderId`, `boxes`, `editedAt`,
  `lastRunAt`, `lastRunStatus`, `live`, `trashed`, `task`), `total`, `page`, `hasMore`, `counts`, `limits`.
- **Cost:** free · scope `studio` + `read`.

### `get_workflow`

A readable summary, never the raw graph.

- **Args:**
  - `workflowId` — workflow id, **required**.
- **Returns:** `workflow` (with `revision`, `viewUrl`), `boxes`, `inputs` (the input boxes a run may change, each
  setting with `key`, `label`, `type`, `value`, and when it has them `required`, `options`, `min` / `max`,
  `maxLength`), `issues` (e.g. `FOLDER_GONE`), `task`, `activeRunId`, `recentRuns` (the 5 latest).
- **Cost:** free · scope `studio` + `read`.

### `manage_workflow`

- **Args:**
  - `action` — **required**: `"rename"`, `"favorite"`, `"unfavorite"`, `"lock"`, `"unlock"`, `"move"`, `"trash"`,
    `"restore"`, `"delete"`.
  - `workflowId` — workflow id, **required**.
  - `title` — string, 1–80 characters: `rename` only.
  - `workflowFolderId` — string: `move` only — a Studio folder, or `"none"`.
- `trash` stops a live run after its current step and pauses the task; `delete` is permanent, from the trash only,
  one per call, with its task.
- **Returns:** the workflow row after the change; `delete` returns the API's answer.
- **Cost:** free · scope `studio` + `manage`.

### `run_workflow`

Quote, run or resume a workflow as saved.

- **Args:**
  - `workflowId` — workflow id: required unless `resumeRunId` is given (and not with it).
  - `quoteOnly` — boolean, optional: `true` = only the free quote.
  - `maxCostUsd` — number 0–10,000, optional in the schema but **required** to run or resume: the most the user
    agreed to spend, in USD (≥ the quote's `totalUsd`).
  - `inputs` — array of up to 50 `{ boxId, key, value }` (strings: `boxId` up to 24 characters, `key` up to 64,
    `value` up to 20,000), optional: this run only.
  - `forceAll` — boolean, optional: run every box again. Or `forceBoxIds` — array of up to 50 box ids: regenerate
    only those. Not both.
  - `revision` — integer ≥ 1, optional: the revision read in `get_workflow`.
  - `resumeRunId` — run id, optional: resume this ended run; takes only `maxCostUsd` and `wait`.
  - `wait` — boolean, optional (default `true`).
- **Returns:** a quote (`ok`, `totalUsd`, `minUsd`, `upTo`, `fullUsd`, steps, `errors`, `warnings`, credit and key
  headroom), or a run (`runId`, `status`, steps with `creationIds`, `outputs`, `netCostUsd`, `viewUrl`). The tool
  waits about 45 s, then returns the run still going: follow it with `check_run`. When following the run fails (a
  429, a 5xx, a network error, a 401 or a 404 on the read) or the hosted server restarts, the reply is still the run
  with its `runId`, not an error: its text says « This server stopped following it (…); the run keeps going » — do not
  start it again.
- **Cost:** the quote is free (`studio` + `read`); a run or a resume **spends credit** through this key
  (`studio` + `generate`; following it reads with `studio` + `read`). `inputs` also need `studio` + `read` (the
  workflow's input boxes are read to type the values).

### `check_run`

- **Args:** all optional.
  - `runId` — run id: one run.
  - Without `runId`, a list: `workflowId` (workflow id), `activeOnly` (boolean), `limit` (integer 1–50, default 10),
    `before` (string, an ISO date: the `createdAt` of the last row).
- **Returns:** one run with steps and outputs, or `runs` (rows) — with the Studio gate message when Studio is closed.
- **Cost:** free · scope `studio` + `read`.

### `cancel_run`

Stops a live run after its current step; queued steps are refunded. An ended run answers `NOT_ACTIVE`.

- **Args:**
  - `runId` — run id, **required**.
- **Returns:** the run, with what it charged so far.
- **Cost:** free (refunds) · scope `studio` + `generate`.

### `list_tasks`

- **Args:**
  - `workflowId` — workflow id, optional: only the task of this workflow (also when it is in the trash; without it,
    the tasks of trashed workflows are left out).
- **Returns:** tasks (`trigger`, `when`, `enabled`, `dailySpendCapUsd`, `spentTodayUsd`, `nextRunAt`, `pausedReason`,
  `lastSkip`, `lastRun`…) and `limits` (`canUseTasks`, `maxTasks`, the interval bounds, the daily cap range and
  default).
- **Cost:** free · scope `studio` + `read`.

### `manage_task`

- **Args:**
  - `action` — **required**: `"create"`, `"update"`, `"turn-on"`, `"turn-off"`, `"delete"`.
  - `taskId` — task id: every action except `create`.
  - `workflowId` — workflow id: `create` only (required there).
  - `title` — string, 1–80 characters: `create` / `update` (default: named from the trigger).
  - `triggerKind` — `"interval"`, `"daily"`, `"folder-new-file"`: required for `create`, optional for `update`.
  - `everyMinutes` — integer 10–10,080: `interval` — every N minutes, a multiple of 10 (10 minutes to 168 hours).
  - `time` — string `"HH:MM"` and `timeZone` — string, an IANA zone (e.g. `"Europe/Paris"`): `daily`.
  - `folderId` — string: `folder-new-file` — the Cloud collection to watch (`list_folders`).
  - `inputBoxId` — string, up to 24 characters: `folder-new-file` — the image / video input box the new file goes
    into; `"none"` clears it (`update`).
  - `inputs` — same shape as `run_workflow`: used by every run of the task. `clearInputs` — boolean, `update` only:
    drop them. Not both.
  - `dailySpendCapUsd` — number, optional: the most the task may spend per day, in USD — $0.10 to $1,000 (the schema
    accepts 0–1000), default $5.
  - `enabled` — boolean: `create` only (default `true`, the task is created on); use `turn-on` / `turn-off` after.
- A task fires on its own schedule within its daily cap, in the account's name, not within the key's cap. Tasks open
  at Holder.
- **Returns:** the task (trigger, `when`, `enabled`, daily cap, next run, pause reason…) with a one-line state;
  `delete` returns the API's answer (the workflow stays).
- **Cost:** the task **spends credit** when it runs · scope `studio` + `generate` (create, turn on, a change to the
  trigger, inputs, input box or daily cap) or `studio` + `manage` (turn off, rename, delete); an update that does
  both needs both. `inputs` also need `studio` + `read`.

---

## Chat and Studio folders

### `manage_item_folders`

- **Args:**
  - `kind` — `"chats"` | `"studio"`, **required**.
  - `action` — `"list"`, `"create"`, `"update"`, `"reorder"`, `"delete"`, **required**.
  - `chatFolderId` (kind `chats`) / `workflowFolderId` (kind `studio`) — string: the folder of `update` / `delete`.
  - `title` — string, 1–40 characters: `create` (required) / `update`.
  - `color` — `"violet"`, `"indigo"`, `"blue"`, `"sky"`, `"teal"`, `"green"`, `"amber"`, `"orange"`, `"pink"`,
    `"red"`: `create` / `update` (default: the next one in turn).
  - `sortIndex` — integer 0–100,000: `update` — the position in the manual order.
  - `chatFolderIds` / `workflowFolderIds` — array of up to 100 folder ids: `reorder` — the folders to put first, in
    order.
  - `items` — `"keep"` (default) | `"trash"`: `delete` — the items go back to no folder, or to their trash first
    (restorable; a workflow's run stops and its task pauses).
- These folders organise chats and workflows; they are not Cloud collections.
- **Returns:** `list` — `folders` (id, `title`, `color`, `sortIndex`) and `max`; `create` / `update` — the folder;
  `reorder` — `folders`; `delete` — `deleted`, `cleared`, `trashed`, `skipped` (and the trashed ids).
- **Cost:** free · scope `chats` or `studio`, with `read` (list) or `manage` (the rest).
