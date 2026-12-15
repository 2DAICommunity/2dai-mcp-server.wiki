# TIXI chats

TIXI is the 2DAI assistant. Your conversations with it are **private**, so the three chat tools need an opt-in
scope, **`chats`**, that no key has by default: tick « TIXI chats » when you mint the key (with **Read** to list and
read, **Manage** to organise). Scopes are fixed at mint time: an older key needs to be replaced, not edited.

**Read and organise only.** This server never writes a message, never creates or branches a chat, never changes a
chat's mode, NSFW setting, auto-launch or Extra Thinking (TIXI reasons before each answer, the same reasoning as a
prompt that starts with « tixi » in the tools; set on the web), and never launches a prompt card (that would spend). Reading a chat writes
nothing: it stays « unseen » on the web, no note is posted.

Bot, community and partner keys (keys with a policy) are refused with `KEY_POLICY_FORBIDDEN`.

## Find a chat — `list_chats`

> Show my last 10 TIXI chats about foxes.

- `search` matches the **title and the summary** (case-insensitive), not the message texts.
- Filters: `chatFolderId` (a chat folder, or `"none"` for the chats in no folder), `favorite`, `mode` (`free`,
  `image`, `video`), `trashed` (the conversations trash), `excludeNsfw`.
- NSFW chats are listed like on the web, with `nsfw: true`. `excludeNsfw: true` leaves them out.
- `sort`: `last-message` (default), `updated`, `created`, `az`, `trashed-at` (default in the trash).
- `limit` 1–100 (default 20), `page` from 1. The reply has `total`, `hasMore` and the account's `counts` (`active`,
  `trashed`, and `max`, the chat limit — 0 = unlimited).

A row: `chatId`, `title`, `summary` (first 240 characters), `mode`, `favorite`, `nsfw`, `chatFolderId`,
`messageCount`, `lastMessageAt`, `trashed` / `trashedAt` in the trash, `busy` while TIXI is writing a reply and
`generating` while generations launched from its cards are still in the queue.

## Read a chat — `get_chat`

> Read my chat "Neon fox" and list the images it made.

- One page of messages, **oldest first within the page**. Default: the latest 20.
- Older messages: pass `before` = the `nextBefore` of the previous page. Reading forward: `from` = an index (then
  `nextFrom`). Not both.
- Texts are cut at `maxChars` (default **1000**; `0` = full; 1–99 count as 100; 20000 at most). A cut message has
  `truncated: true`. One message in full: `from=<index>, limit=1, maxChars=0`.
- A user message has `text`; a TIXI message has `reply` and, when it acted, a `card`: the tool, the prompt, the
  settings, its `status` (`draft`, `running`, `generated`, `failed`) and the **`creationIds`** it made. Open them
  with `get_creation` or `download_creation` — `get_chat` never sends an image.
- `system` notes say when a card's generation finished or failed; `blocked` when moderation refused a reply.
- The chat block carries the `references` (index, creationId, kind, role, caption) and the current `draft`.
- A trashed chat can be read.

## Organise — `manage_chat`

| Action | What it does |
|---|---|
| `rename` | New `title` (80 characters max). Works on a trashed chat |
| `favorite` / `unfavorite` | Set the star |
| `move` | File in a chat folder: `chatFolderId`, or `"none"` to take it out. A trashed chat must be restored first (`CHAT_TRASHED`) |
| `trash` | Send to the conversations trash. Refused while TIXI is writing a reply (`TURN_IN_PROGRESS`) |
| `restore` | Back from the trash, into its folder if it still exists |
| `delete` | **Permanent.** Only a chat already in the trash (`NOT_IN_TRASH` otherwise), one chat per call |

There is no « empty the trash » or bulk purge in the MCP; the SDK has them.

## Chat folders — `manage_item_folders` with `kind: "chats"`

- `list` (needs `chats` + `read`): the folders in their manual order, at most 100.
- `create` (`title` up to 40 characters, optional `color`), `update` (`title`, `color`, `sortIndex`), `reorder`
  (`chatFolderIds` first, in that order), `delete` (`items: "keep"` puts the chats back in no folder, `"trash"` sends
  them to the trash first, restorable). These need `chats` + `manage`.
- Colours: `violet`, `indigo`, `blue`, `sky`, `teal`, `green`, `amber`, `orange`, `pink`, `red`.

These folders are not the Cloud collections of `list_folders`.

## Errors you may see

| Error | Meaning |
|---|---|
| « TIXI chats needs the opt-in "chats" scope… » | Mint a new key with TIXI chats (and Read / Manage), put it in your app |
| `KEY_POLICY_FORBIDDEN` | A bot, community or partner key — use a personal key |
| `TURN_IN_PROGRESS` | TIXI is replying in that chat; try again when it is done |
| `CHAT_TRASHED` | Restore the chat before filing it |
| `NOT_IN_TRASH` | Trash the chat before deleting it for good |
| `CHAT_NOT_FOUND` | No such chat on this account (or it was deleted) |
| `ASSISTANT_DISABLED` | TIXI is switched off on the server for now |
| `DB_UNAVAILABLE` | The chat's card results could not be read right now; retry in a moment |
| `UNSUPPORTED_FIELD` | The API never changes `mode`, `nsfw`, `autoLaunch`, `thinking` (Extra Thinking) or `pinned` |
