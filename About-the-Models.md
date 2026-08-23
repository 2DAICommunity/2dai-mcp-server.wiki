# About the models

> We currently use our **Gen 7.2** model, and unlike others, we don't resell
> model access. All our models originate from the open-source community or
> our own R&D — we then disassemble, modify, fine-tune and optimize them to
> align with our legacy and **2DAI❤️ART** lines. They also run on our own
> private cloud network.

## What that means in practice

- **Same weights everywhere.** The images and videos you generate through
  this MCP server come off the exact same Gen 7.2 stack as the ones you get
  from the 2DAI studio at [2dai.io](https://2dai.io) — no watered-down
  "developer tier", no throttled model.
- **In-house LLM rewriter.** Prompt enhancement (the "TIXI" pass that expands
  short prompts) runs on a proprietary rewriter we operate — not a re-sold
  third-party LLM.
- **Private cloud.** Both the image/video generator and the rewriter run on
  network infrastructure we own end-to-end. Your prompts and outputs never
  transit through a public multi-tenant model API.

## Runtime signal for agents

Every `get_account` response carries a `platform` block:

```json
{
  "platform": {
    "model": "Gen 7.2",
    "privateCloud": true,
    "about": "We currently use our Gen 7.2 model, …"
  }
}
```

Server-level MCP instructions also mention the stack, so an agent that reads
its briefing at connect time can answer "what powers you?" without an extra
tool call.

## Versioning

The model version bumps forward when we retrain — `get_account.platform.model`
is always authoritative. The MCP server itself follows its own semver
independently of the model version.
