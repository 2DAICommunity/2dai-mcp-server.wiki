# Generating

Everything here **spends your account's real credit** — the same credit the
studio uses. The server tells agents to check `get_account` first when unsure
and never to generate speculatively, but the best guardrails are yours: a
per-key spend cap (set at mint time) and asking for one image before asking
for ten.

Finished images come back with an **inline downscaled preview**, so your
agent can look at what it made and iterate — full-resolution bytes go to disk
via `download_creation` on the local server, or come through its
`downloadUrl` on the hosted server.

## Text to image

> Generate a 16:9 image of a neon city street after rain, cinematic.

That's `generate_image`. Style and quality default to `"auto"` — the server
picks sensible presets for your tier — and the agent can pass a
`negativePrompt` for things to avoid. Aspect ratios: `1:1` (default),
`16:9`, `21:9` (ultrawide), `9:16`, `9:19.5`, `4:3`, `3:4`, `3:2`, `2:3`. Prompts are capped per account tier — Guest 1,500,
Explorer 3,000, Holder 4,000, Believer 6,000, Supporter 8,000, Founder 20,000 characters (`get_account` →
`recommendation.promptMaxChars`). A longer prompt is refused before any charge (`PROMPT_TOO_LONG`); a longer
`negativePrompt` is cut, not refused.

**Which quality?** The ids are the same for every tool — `fast`, `normal`,
`high`, `max`, `ultra`, `ultimate`. The recommended everyday pick is **`max`**
(the best balance of detail and price); **`ultimate`** is the highest
resolution, for final masters; `fast` and `normal` are for drafts. `max`,
`ultra` and `ultimate` finish with a model upscale (a second pass), so they
take longer than the presets below them. Every
preset above `normal` is tier-gated (see [Tiers](#tiers)): `get_account` lists
which presets the connected account may submit and gives the best pick open
to it (`recommendation.image`), so the agent never has to probe.

### Choosing the aspect ratio

`aspectRatio` is the only thing that decides the shape of the picture: the
words in the prompt ("iPhone", "widescreen", "portrait", "poster") never
change it, and the default is a square `1:1`. Always pass the ratio of the
place the picture is going to, picked from this table:

| Where the picture goes | `aspectRatio` | Name in the 2DAI studio |
|---|---|---|
| **Phone wallpaper or lock screen** (iPhone, Galaxy, Android), filling the screen | **`9:19.5`** | Phone Full Screen |
| Story, Reels, TikTok, Shorts, vertical video cover | `9:16` | Portrait Widescreen |
| Tablet in portrait (iPad), Instagram portrait post, poster | `3:4` | Portrait Standard |
| Book cover, character sheet, print in portrait | `2:3` | Portrait Photo |
| Avatar, profile picture, square feed post | `1:1` | Square |
| Photo print, postcard, X/Twitter feed image | `3:2` | Landscape Photo |
| Tablet in landscape, classic monitor, illustration | `4:3` | Landscape Standard |
| **Desktop or laptop wallpaper** (MacBook, PC), YouTube cover, video thumbnail | **`16:9`** | Widescreen |
| Curved or ultrawide monitor, panorama, cinematic banner | `21:9` | Ultrawide |

The ratio sets the shape; the preset sets the resolution. The exact size comes
back as `width` / `height` on every generation.

Read the request the way a person would:

- **"widescreen" on its own means landscape `16:9`.** A phone held upright is
  the opposite: an "iPhone wallpaper" or a "lock screen" is **`9:19.5`** (the
  studio calls it *Phone Full Screen*: it fills iPhones since the X and Galaxy S
  phones edge to edge, where a `9:16` picture loses about 18 % of its width); a
  story, a Reels or a "vertical" video cover is **`9:16`** (*Portrait Widescreen*).
- **`4:3` and `3:2` are landscape** (wider than tall); `3:4` and `2:3` are
  their portrait twins. Never use `4:3` for a phone.
- One device, one ratio: when the user asks for a set (iPhone + iPad +
  MacBook), generate one picture per device with its own ratio rather than one
  picture reused everywhere.
- Check the reply: `width` and `height` come back with every generation — a
  phone picture must have `height > width`.

`generate_wallpaper` only **expands an existing creation** to another shape
(landscape, square, portrait, or `phonefullscreen` 9:19.5 — see
[Wallpapers](#wallpapers)). For a NEW phone wallpaper, generate the picture
directly in `9:19.5` with `generate_image`.

### Up to 6 references, legible text

> Make a concert poster titled "NEON TIDE": the singer from my portrait on
> the stage of the venue shot, bold white typography, rain and neon.

`generate_image` keeps up to **6** `refCreationIds` natively — characters,
products, places that stay recognisable — renders legible text in the picture
and honours long, literal prompts: describe the scene plainly, refer to each
reference by what it shows ("the singer with the red braids", "the neon-lit
stage") — never by its position ("the second reference") — and avoid keyword
lists. Each preset is priced on render time and every reference adds a
surcharge (7 % of the price each) — `costUsd` on the reply is the truth. `negativePrompt` is applied at
every preset. Finished creations are stamped `aiModel: "gen8.3"`
and `imageEngine: "gen8"`.

### Channels and engines

`get_account` names the engine behind each channel and what it takes
(`platform.engines.<video|image>.<default|next>`: `summary`, `state` — `open`,
`same` or `closed` — and, from server 2.9.0, `maxRefCreationIds`, sound,
aspect ratio and frame rate); today the default channels of `generate_image` and
`generate_video` run the Gen8 engines (Gen8.3). `next` (`imageModel` /
`videoModel`) is kept for the next engine: the next channel closed on
2026-11-11 and answers `IMAGE_MODEL_UNAVAILABLE` / `VIDEO_MODEL_UNAVAILABLE`,
uncharged, until an engine opens it. Leave both parameters unset.

### Tiers

Presets and clip lengths open by tier. `get_account` resolves them for the
connected account — read them there; this table is the reference at the time
of writing:

| Tier | Image presets | Video presets | Video lengths | Prompt cap |
|---|---|---|---|---|
| Guest | `fast`, `normal` | — (no video) | — | 1,500 |
| Explorer | + `high` | `fast` | 1, 5 s | 3,000 |
| Holder | + `max` | + `normal` | + 8 s | 4,000 |
| Believer | + `ultra` | + `high` | + 10 s | 6,000 |
| Supporter | + `ultimate` | `fast`, `normal`, `high` | + 12 s | 8,000 |
| Founder | every preset | + `max`, `ultra`, `ultimate` | + 15, 17, 20 s | 20,000 |

`"auto"` picks within the tier — images: `normal` for a Guest, `high` for an
Explorer, from Holder a weighted draw over `max` / `ultra` / `ultimate` among
the presets the tier opens; video: `high` when the tier opens it, else the best
of `normal` / `fast`, never `ultra` / `ultimate`. The reference tools follow
the image column. A preset or length above the tier is refused, uncharged,
with the tier that opens it.

## Working with references

`generate_with_refs` covers the three reference tools, all rendered on the Gen8
image engine with the image presets of [Tiers](#tiers). Reference ids come from
earlier generations, `upload_image`, or `list_creations` — so flows compose
naturally:

> Upload `./me.jpg`, then generate a portrait of that person as an astronaut
> on the moon.

*(upload → character-ref, keeping the exact same face across a new scene)*

> Take my most recent creation and put the character in a winter forest.

*(list → character-ref again, keeping the whole character consistent — 1–6 shots:
face photos, full-body shots or a character sheet)*

> Generate a fox in the same style as this painting.

*(style-transfer — the refs are the STYLE source, extracted and applied to
the prompt; an optional `extractionDirective` narrows what to extract)*

> Remove the crowd in the background of that image, keep the lighting.

*(smart-edit — the first ref is the image to EDIT, the prompt is the edit
instruction, and up to 5 more refs can ride along as visual support: a logo
to insert, a garment to borrow…)*

TIXI always rewrites the prompt of `character-ref`, `generate_in_artistic_style` and `generate_wallpaper`; on
`generate_image` it runs only with `enhance: true`.

### Reference caps are strict

| Tool | Max refs |
|---|---|
| `generate_image` (`refCreationIds`) | 6 |
| `character-ref` | 6 |
| `style-transfer` | 6 |
| `smart-edit` | 6 (refs[0] = the image to edit) |
| `generate_in_artistic_style` subject refs | 6 |
| `generate_wallpaper` extra refs | 3 |
| `generate_video` | the first frame + 6 `refCreationIds` |

Exceeding a cap rejects the call **before anything is charged** — extras are
never silently dropped.

## Video

> Animate that image — slow camera push-in, gentle parallax.

`generate_video` animates an existing still creation into a clip **with
sound**, from the first frame (`inputCreationId`) plus up to 6
`refCreationIds` — characters, props and places that stay consistent through
the clip (each adds 5 % of the price) — with an optional `aspectRatio`
(`auto`, the default, keeps the first frame's ratio). Video opens at
**Explorer**. A clip renders for minutes, so the tool usually hands back a
ticket rather than the finished clip — see the wait behavior below; never
submit again to retry. The preview attached on completion is a still frame;
the mp4 itself comes through `download_creation` (to disk locally, as
`downloadUrl` on the hosted server).

**Lengths** are exact seconds: one of `get_account` → `videoDurations` (1, 5,
8, 10, 12, 15, 17 or 20, opened by tier — see [Tiers](#tiers); default 5). Any
other length — the retired 6 / 7 s included — is refused with
`INVALID_DURATION`, uncharged, and the reply lists the lengths the channel
renders. Clips come out at 24 fps at the length asked; `durationSeconds` on the
reply is measured on the file, a fraction of a second longer (a 1 s clip about
1.6 s, with almost no sound).

**Presets.** The recommended shot is **`high`** at 5 seconds; `ultimate` is the
highest resolution with the longest wait. `max`, `ultra` and `ultimate` finish
the clip with a model upscale, which lengthens the render, and come out at 48 fps instead of 24 (the second pass
doubles the frames; `get_account` marks them « (48 fps) »). `get_account` → `recommendation.video`
gives the best pick open to the account. Price follows the render time, which
grows faster than the length (8 s ≈ 1.7–2.2×, 10 s ≈ 2.2–3.4×, 20 s ≈ 6–12×
the 5 s price, higher presets at the top of each range), +5 % per reference
after the first frame, the audio reference included; `auto` draws the preset,
so pin it for a predictable cost — every submit returns the resolved `quality`
with `costUsd`.

**Audio reference.** The clip can follow an MP3 of the account: `upload_audio`
it (5 min max, from Explorer, like video) and pass it as `audioCreationId` with
`audioUse: "music"` (soundtrack / sound design) or `"voice"` (a voice sample the
speaking character follows) — it counts as one more reference for the price,
and TIXI writes the scenario around it when it runs.

> Make a 10-second clip with sound: open on the beach shot, the surfer from my
> portrait lands the kite and waves at the camera, gulls and surf in the audio.

> Upload `./theme.mp3`, then make an 8-second clip from the stage shot with it
> as the soundtrack: the band walks on as the intro swells.

**Styles and TIXI.** Every video style except `raw` runs TIXI on the prompt —
`auto`, the default, included — and cannot switch it off: the style guidance
only exists through that rewrite. `style: "raw"` sends the prompt verbatim; add `enhance: true` to
have TIXI write the full brief (shots, pictures, sound) from a short idea, and
start the prompt with `tixi ` for a thinking pass (the word is dropped from
what TIXI reads).

**Writing a clip yourself** (`style: "raw"`) — the shape TIXI follows:

- The first frame is the opening shot: describe the scene as it is at 0 s
  (place, light, who is there), then the changes in the order they happen.
  Do not announce the ending up front.
- About one shot per 1.7–2 s: 1 s = 1 shot, 5 s = 2–3, 8 s = 4, 10 s = 5,
  12 s = 6, 15 s = 8, 17 s = 10, 20 s = 12, at least 1.5 s each; under 3 s keep
  one continuous shot. One camera idea per shot, about one action and one
  reaction.
- Give every reference one job (identity, wardrobe, product, place, style) and
  anchor each subject with concrete details — face, hair, garments and their
  colours — rather than "the same woman"; naming the colours of the subjects
  and of the light helps keep them steady from shot to shot.
- Write each sound next to the action that makes it, spoken lines in quotes
  with their language, and music as instruments, tempo and dynamics.
- Ask for on-screen text only when you need it, in quotes; otherwise say there
  is none.

## More like this one

> I love this one — make three more like it.

`generate_similar` re-runs an existing creation: the **server** re-derives
the original parameters (prompt, style, quality, dimensions, references)
from the stored creation, so there is nothing to reconstruct and nothing to
get subtly wrong. Charged at the usual price; the new creation records its
parent. It replays on the engine that serves the source's kind today: a clip
rendered on an older engine comes back with sound at the Gen8 length nearest
to its rendered length, and a row from the `next` channel replays on the
default channel. A length or a preset the account can no longer submit is never a refusal: the clip steps down
to the longest length the tier and the key allow (`duration` on the queued reply, `durationSeconds` on the result), a locked preset replays as
`auto`. Two kinds of rows can't be re-derived and are refused: raw uploads
(nothing was generated) and wallpaper outputs (their pricing dimension isn't
stored).

## Wallpapers

> Turn this into an ultrawide wallpaper, extend the sky.

`generate_wallpaper` expands a creation into a wallpaper format, on its own
engine — the original content is preserved and the surroundings painted outward.
Sizes (`dimension`):

| Shape | Ids |
|---|---|
| Landscape (monitors) | `standard` (4:3), `photo` (3:2), `widescreen` (16:9), `ultrawide` (21:9) |
| Square | `square` (1:1) |
| Portrait | `portraitphoto` (2:3), `portraitstandard` (3:4), `portraitwidescreen` (9:16), `phonefullscreen` (9:19.5, fills a modern phone) |

Any other id is refused, uncharged. The size drives the price, and quality is
fixed at Ultra. To turn an existing picture into a phone wallpaper, use
`phonefullscreen`; to make a NEW one, generate it in `9:19.5` with
`generate_image` (see [Choosing the aspect ratio](#choosing-the-aspect-ratio)).
An optional prompt and up to 3 extra refs steer the newly painted areas.

## Wait vs ticket

Generation times range from ~10 s for a fast image to ~3 minutes for video —
but MCP hosts impose tool-call timeouts. The server resolves that tension
with an **adaptive wait**:

- Under the wait budget (45 s by default, `TWODAI_WAIT_BUDGET_MS`), the tool
  feels one-shot: it blocks and returns the finished creation. This is the
  common case for images.
- Over the budget, it degrades gracefully: you get a `queueId` and an
  explicit next step instead of a hung call. The job keeps running
  server-side.

> Still running after the wait budget — this is normal for video and
> high-quality images. Call check_generation with queueId "…" to collect it.

**A paid job is never lost.** If following it fails after the submit — a
429, a 5xx, a network error, a 401 or a 404 on the status read — or the
hosted server restarts (a deploy) while the call waits, the reply is **not an
error**: it is the same pending reply (`queueId`, `status`, `pending: true`),
and its text says so:

> Submitted, but this server stopped following it (reading its status failed:
> …). The generation keeps running and is not lost — do not submit it again.
> Call check_generation with queueId "…" to collect it.

(On a restart the parenthesis reads « the MCP server is restarting ».) Collect
it with `check_generation`, exactly like a job that outlived the budget. An
error such as « Rate limited », out of credit or a refused preset comes from
the submit itself: nothing was queued or charged.

`check_generation` is free, reports progress, and returns the finished
creation (with preview) once it lands. With `queueIds` (up to 25) it reads a
batch in one request (`GET /v1/queue?ids=` on servers 2.15.7+; one read per id
on older ones), one line per job: a job that cannot be read — unknown to the
server, or the batch read failed (a 429, a 5xx, `DB_UNAVAILABLE`) — is
reported as « could not be read », with `status: "unknown"`, `lookupFailed:
true` and an `unreadable` count — never as « failed »; check it again. Old `queueId`s keep working
indefinitely — settled jobs are archived, never deleted. Agents can also
pass `wait: false` to any generate tool to get the ticket immediately and
keep working while the job runs.

**The one rule:** collect with `check_generation`, never re-submit — a
re-submitted prompt is a **new generation and a new charge**.

## Safe retries

Transports hiccup, and hosts retry. Two layers guard against a double charge:

- **Client idempotency** — every `generate_*` submit, `generate_similar`
  included, carries a token that is stable for identical arguments within a
  ~30 s window (`TWODAI_IDEMPOTENCY_WINDOW_MS`). A host retry of the same call
  inside the window is refused by the API as an idempotent retry
  (`IDEMPOTENT_RETRY`), uncharged. On servers 2.15.7+ that refusal names the
  first job, and the tool answers with it — queued, pending or ready, with
  `duplicate: true` and « charged once, not a second time ». (An older server
  sends no `queueId`: the tool then says so and points to `list_creations` /
  `check_generation`.) The window is a time bucket, so a retry that lands just
  past its edge goes through as a new generation: it is a guard against host
  retries, not a reason to resubmit. The same request minutes later is simply
  a new generation, as it should be.

## Cancelling

> Actually, cancel that video.

`cancel_generation` withdraws a job that is still **waiting** in the queue:
the charge is refunded and the slot freed. Once a worker has picked the job
up there is no abort — the tool says so, with the current status, and the
race is benign either way: you cancelled in time and were refunded, or the
generation completes and you keep it. A generation that fails on its own is
always refunded automatically.

## NSFW

Adult content is governed by your **account-level settings** on 2dai.io, not
by this server. Each generate tool takes an `allowNSFW` flag, which works
only where the account permits it; prompts that moderation blocks come back
as a clear tool error, uncharged, with the reason (never the prompt), the
category when the content is prohibited and the Terms of Use link
([www.2dai.io/terms](https://www.2dai.io/terms)). Creation rows surface `nsfwFlagged` and `nsfwRate` on
purpose, so hosts and agents can apply their own safeguards on top of the
platform's — and content-rated creations (`nsfwFlagged`, or `nsfwRate ≥ 0.8`)
can never be published to the public feed.

The labels (`nsfwLabel`) and who they suit: SFW (`nsfwRate` 0) is safe for
everyone, children of 12 and under included. SFW 13+ (0.4) is safe for teens
and up, and safe for work like SFW — nothing changes for the creation: a little
more skin with nothing sexy, a kiss, men's swimwear, a horror image, a
realistic firearm held but not pointed, a fight with no injury, alcohol or
smoking. Suggestive (0.6) is for an adult audience but safe for
work (women's swimwear, lingerie, also a real-looking woman in nightwear or
getting ready for bed, a real-looking mermaid even covered, a cabaret,
burlesque or showgirl costume; the same covered scene drawn as anime or a
cartoon is SFW); Near-nude (0.8) and Adult NSFW (0.99) are not safe for work;
Prohibited (1.0) is refused.

A finished output is rated before it is kept. From Near-nude (`nsfwRate ≥ 0.8`)
it is normally kept and charged but restricted (`contentRestricted: true`:
masked in the drive, caption withheld from the reply). Two outcomes **discard** the render
and refund it — the job ends `failed` and the tool answers with the server's
sentence (« You weren't charged… »):

- `NSFW_MAX_EXCEEDED` — the rate reached the platform ceiling (1.0), or 0.8
  when the account has Block NSFW on;
- `VISION_UNAVAILABLE` — the moderation pass could not score the render; try
  again in a moment.
