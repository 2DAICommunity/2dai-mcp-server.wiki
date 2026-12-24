# About the models

> 2DAI runs its own models, and unlike others, we don't resell model access.
> All our models originate from the open-source community or our own R&D — we
> then disassemble, modify, fine-tune and optimize them to align with our
> legacy and **2DAI❤️ART** lines. They also run on our own private cloud
> network.

> **The engine behind each channel** is reported by `get_account`, never
> hard-coded in the tools: `platform.engines` says what each one takes (per
> channel an object with a `summary` sentence, a `state` — `open`, `same` or
> `closed` — and, from server 2.9.0, the facts the server sends:
> `maxRefCreationIds`, `sound`, `audioReference`, `aspectRatio`, `outputFps`,
> `allowed`…), and `modelLabels` / `modelChannels` carry the raw names (`{ engine: "gen8",
> family: "Gen8", label: "Gen8.3" }`). Today `generate_image` and
> `generate_video` run **Gen8.3** on their default channel: images with up to 6
> references kept natively, legible text and long literal prompts; video
> **with sound**, from a first frame plus up to 6 references, an optional ratio
> and an optional audio reference. `generate_wallpaper` keeps its own engine.

> **The `next` channels** (`videoModel: "next"`, `imageModel: "next"`) are
> kept for the next engine. They closed on 2026-11-11: they answer
> `VIDEO_MODEL_UNAVAILABLE` / `IMAGE_MODEL_UNAVAILABLE`, uncharged, until an
> engine opens them (`get_account` → `modelChannels`). Leave both parameters
> unset.

## What that means in practice

- **Same weights everywhere.** The images and videos you generate through
  this MCP server come off the exact same stack as the ones you get
  from the 2DAI studio at [2dai.io](https://2dai.io) — no watered-down
  "developer tier", no throttled model.
- **In-house LLM rewriter.** Prompt enhancement (the "TIXI" pass that expands
  short prompts) runs on a proprietary rewriter we operate — not a re-sold
  third-party LLM.
- **Private cloud.** Both the image/video generator and the rewriter run on
  network infrastructure we own end-to-end. Your prompts and outputs never
  transit through a public multi-tenant model API.

## Runtime signal for agents

Every `get_account` response carries a `platform` block, built from what the server reports:

```json
{
  "platform": {
    "model": "Gen8.3",
    "engines": {
      "video": {
        "default": {
          "summary": "Gen8.3 — clips with sound at 24 fps, the first frame plus up to 6 refCreationIds, aspectRatio and an optional audio reference",
          "state": "open",
          "engine": "gen8",
          "label": "Gen8.3",
          "displayName": "Gen8.3 video",
          "allowed": true,
          "maxRefCreationIds": 6,
          "negativePrompt": true,
          "sound": true,
          "audioReference": true,
          "audioUses": ["music", "voice"],
          "aspectRatio": true,
          "outputFps": 24,
          "defaultDuration": 5,
          "traits": "clips with sound at 24 fps, a first frame plus up to 6 references, an optional audio reference"
        },
        "next": { "summary": "closed — kept for the next engine", "state": "closed" }
      },
      "image": {
        "default": {
          "summary": "Gen8.3 — up to 6 refCreationIds, negativePrompt applied at every preset; long, literal prose prompts; renders quoted text reliably",
          "state": "open",
          "engine": "gen8",
          "label": "Gen8.3",
          "displayName": "Gen8.3 images",
          "allowed": true,
          "maxRefCreationIds": 6,
          "negativePrompt": true,
          "traits": "long, literal prose prompts; renders quoted text reliably; up to 6 references read natively"
        },
        "next": { "summary": "closed — kept for the next engine", "state": "closed" }
      }
    },
    "privateCloud": true,
    "about": "2DAI runs its own Gen8.3 models, and unlike others, we don't resell model access. …",
    "links": { "website": "https://www.2dai.io", "terms": "https://www.2dai.io/terms", "privacy": "https://www.2dai.io/privacy", "socials": [{ "id": "telegram", "name": "Telegram", "description": "…", "url": "https://t.me/Token2dAI" }] }
  }
}
```

`allowed` is the account's access (video opens at Explorer). The `next` entries read "closed — kept for the next
engine", `state: "closed"`, since the next channel closed on 2026-11-11. `socials` lists every community network
(Telegram, X, Instagram, YouTube, Reddit, TikTok); the sample shows the first.
Generation replies add `aiModel` (`"gen8.3"`) and the engine that rendered the job (`videoEngine` / `imageEngine`);
a wallpaper carries those of the wallpaper engine.

Server-level MCP instructions also mention the stack, so an agent that reads
its briefing at connect time can answer "what powers you?" without an extra
tool call.

## Versioning

The model version bumps forward when we retrain — `get_account.platform.model`
and the `aiModel` of each creation are always authoritative. The MCP server itself follows its own semver
independently of the model version.
