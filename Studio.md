# Studio

AI Pro Studio chains boxes (inputs, tools, AI, conditions, outputs) into **workflows** you build in the 2DAI
dashboard. The Studio tools let an agent look at them, organise them, **run** them and manage their **tasks**. They
need an opt-in scope, **`studio`**, that no key has by default: tick « Studio » when you mint the key, with the verbs
you want:

| Verb | With `studio` |
|---|---|
| `read` | list and read workflows, quote a run, follow runs, list tasks |
| `manage` | rename, favourite, lock, file, trash, restore, delete for good; turn a task off, rename or delete it |
| `generate` | run, resume or stop a run; create a task, turn it on, change its trigger, inputs, input box or daily cap |

`inputs` (on `run_workflow` and `manage_task`) also need `read`: the server reads the workflow's input boxes to type
the values. `run_workflow` also reads the run with `read` to follow it after it starts.

Scopes are fixed at mint time. Bot, community and partner keys (keys with a policy) are refused with
`KEY_POLICY_FORBIDDEN`.

**Never:** this server does not create, duplicate or edit a workflow graph, does not send the raw graph, and has no
« Draw now » / « Keep this pick ». Workflows are built and edited in the Studio editor.

## Find a workflow — `list_workflows`

- `search` (title), `workflowFolderId` (a Studio folder, or `"none"`), `favorite`, `trashed`.
- `sort`: `az` (default), `edited`, `last-run`. `limit` 1–100 (default 25), `page` from 1.
- A row: `workflowId`, `title`, `locked`, `workflowFolderId`, `boxes`, `editedAt`, `lastRunAt`, `lastRunStatus`,
  `live` (a run is going) and its `task` (on / off, next run, pause reason).

## Read a workflow — `get_workflow`

A readable summary, never the graph:

- `boxes`: each box in order with its title (`#2` when two boxes share a title), block, category, what feeds it,
  its own prompt (cut at 300 characters) and, for Save to collection / Collection boxes, the Cloud collection (`folderId`).
- `inputs`: the input and setting boxes a run may change, each setting with `key`, `label`, `type`, current `value`,
  `required`, `options` (choices; a locked one is marked `locked`), `min` / `max`, `maxLength`.
- `issues`: what blocks a run today, e.g. `FOLDER_GONE` (« Save to collection #2: Collection deleted — pick another »).
- `task`, `activeRunId` and the 5 latest runs.

## Run a workflow — `run_workflow`

> How much would my "Product shots" workflow cost? … OK, run it, up to $1.

1. **Quote first** — `quoteOnly: true`. Free, writes nothing, needs `studio` + `read`. It gives `totalUsd` (a
   ceiling: `upTo: true` when the real charge may be lower), `minUsd`, the paid steps, the steps reused at $0, your
   credit, what the key may still spend, and the `errors` / `warnings` that would refuse or slow the run. Tell the
   user the price.
2. **Run** — with `maxCostUsd` (**required**): the run is refused, uncharged, when the quote is above it
   (`COST_ABOVE_MAX`), when the account lacks credit (`INSUFFICIENT_CREDIT`) or when the key's cap cannot cover it
   (`KEY_SPEND_LIMIT_REACHED`). Needs `studio` + `generate`.
3. The tool waits like `generate_*` (about 45 s, `TWODAI_WAIT_BUDGET_MS`), then returns the run: its `status`, each
   step (cost, `creationIds`, text, error) and the `outputs`. A run still going comes back with its **`runId`**:
   follow it with `check_run`. Never start it again — a second run while one is live is refused with the live
   `runId` (`RUN_IN_PROGRESS`), uncharged.
4. Once the run has started it is never lost: if following it fails (a 429, a 5xx, a network error, a 401 or a 404
   on the read) or the hosted server restarts while the call waits, the reply is **not an error** — it is the run
   with its `runId`, and its text says « This server stopped following it (…); the run keeps going. Call check_run
   with this runId to follow it — do not start it again. »

Options:

- `inputs`: `[{ boxId, key, value }]` from `get_workflow` → `inputs`, for **this run only** (never saved in the
  workflow). Values are text; the server's setting type decides: numbers as digits, booleans as `"true"` /
  `"false"`, a random source as its JSON object. A Collection box takes another Cloud collection here
  (`key: "folderId"`).
- `forceAll: true` runs every box again (no reuse); `forceBoxIds` regenerates only those boxes.
- `revision`: the revision you read; a newer saved workflow is refused (`STALE_REVISION`).
- `resumeRunId` (with `maxCostUsd`, counted from the resume): re-runs what failed, was skipped or cancelled in an
  ended run; done steps are kept.

**Money.** Every paid step is charged through the key that started the run: it counts against the key's spend cap
and shows in its Usage; a refund goes back to it. If the key is revoked or reaches its cap mid-run, the next paid
step fails and the run stops. `maxCostUsd` also holds during the run: a paid step that would bring the run's charges
past it is not charged — it fails `COST_ABOVE_MAX` and the run stops, resumable (`check_run` says so). A resume is
charged to the key that resumes it, and its `maxCostUsd` counts from the resume. The run shows « Started from the
API · <key label> » in Studio; a resume never changes who started it.

## Follow and stop runs — `check_run`, `cancel_run`

- `check_run` with `runId`: one run (archived runs too). Without `runId`: the recent runs, newest first
  (`workflowId`, `activeOnly`, `limit`, `before`).
- `cancel_run`: the run stops after its current step; steps still in the queue are refunded. A stopped run can be
  resumed later.

## Organise — `manage_workflow`

| Action | What it does |
|---|---|
| `rename` | New `title` (80 characters max) |
| `favorite` / `unfavorite` | Set the star |
| `lock` / `unlock` | A locked graph cannot be edited in the editor; runs and tasks still work |
| `move` | File in a Studio folder: `workflowFolderId`, or `"none"` |
| `trash` | Send to the Studio trash: a live run stops after its current step, the task pauses |
| `restore` | Back from the trash; its task stays paused until you turn it on |
| `delete` | **Permanent.** Only a workflow already in the trash, with its task, one per call |

Studio folders: `manage_item_folders` with `kind: "studio"` (same actions as the chat folders: `list`, `create`,
`update`, `reorder`, `delete` with `items: "keep" | "trash"`).

## Tasks — `list_tasks`, `manage_task`

A task runs a workflow by itself: every N minutes (`interval`, a multiple of 10 from 10 minutes to 168 hours), every
day at a time (`daily`, `HH:MM` + an IANA time zone), or on each new file in a Cloud collection (`folder-new-file` +
`inputBoxId`, the image or video input box the file goes into). One task per workflow.

Tasks open at **Holder**, with 1 task (Believer 2, Supporter 4, Founder 8). Each task has a **daily
cap** from $0.10 to $1,000, $5 by default. `list_tasks` → `limits` gives the account's own figures.

- `list_tasks`: every task with its trigger, daily cap, today's spend, next run, pause reason, last skip and last run,
  plus the limits of the account (how many tasks, shortest interval, cap range).
- `manage_task`:
  - `create` — `workflowId`, `triggerKind` and its fields (`everyMinutes`; `time` + `timeZone`; `folderId` +
    `inputBoxId`); optional `title`, `inputs`, `dailySpendCapUsd`. The task is **on by default**, like on the web:
    `enabled: false` creates it off.
  - `update` — `title`, the trigger, `inputBoxId` (`"none"` clears it), `inputs` (or `clearInputs`),
    `dailySpendCapUsd`. A rename alone needs `manage`; a change to the trigger, inputs, input box or cap needs
    `generate`; an update that does both needs both.
  - `turn-on`, `turn-off`, `delete`.
- **A task spends on its own.** It fires on the scheduler in the account's name, bounded by its **daily cap**, not
  by the key's cap. Say so to the user before creating or turning one on.
- While the account's Terms of Use are behind, a task skips its slots (`lastSkip.reason: "account"`) until the user
  accepts them on 2dai.io. The API itself never blocks on the Terms.

## FOLDER_GONE

A box uses a Cloud collection that was deleted — a Save to collection or Move to collection box files into it, a
Collection box names it, a Made from or Creations of box reads it — or a task watches one. The run or the task is
refused before any charge. The user picks another collection **in the Studio editor** (`viewUrl`); a Collection box
can also take another collection through `inputs`. This server never edits a workflow.

## Errors you may see

| Error | Meaning |
|---|---|
| « Studio needs the opt-in "studio" scope… » | Mint a new key with Studio and the verb it lacks |
| « This server stopped following it (…); the run keeps going » | **Not an error**: the run started and keeps going; follow its `runId` with `check_run`, never start it again |
| `KEY_POLICY_FORBIDDEN` | A bot, community or partner key — use a personal key |
| `RUN_IN_PROGRESS` | A run is live: follow its `runId` with `check_run`; nothing was charged |
| `COST_ABOVE_MAX` | The quote is above `maxCostUsd`; ask the user before raising it |
| `KEY_SPEND_LIMIT_REACHED` | The quote is above what the key may still spend |
| `INSUFFICIENT_CREDIT` | Not enough credit for the quote |
| `FOLDER_GONE` | Fixed in the Studio editor (see above) |
| `STALE_REVISION` | The workflow was saved again; read it and retry |
| `NOT_ACTIVE` / `NOT_RESUMABLE` | The run already ended / cannot be resumed |
| `TASK_EXISTS` | The workflow already has a task: update it |
| `TOO_MANY_SCHEDULES` | The tier's task limit is reached (`list_tasks` → `limits`): delete a task before creating one, or turn one off before turning another on |
| `STUDIO_PAUSED` | Studio is paused for a while; try again later |
| `STUDIO_NOT_ALLOWED_FOR_TIER` / `SCHEDULES_NOT_ALLOWED_FOR_TIER` | The tier has no Studio / no tasks |
| `WORKFLOW_TRASHED` | Restore the workflow first |
| `GRAPH_EDIT_NOT_ALLOWED` | Workflows are edited only in the Studio editor |
