<div align="center">

# n8nWorkflows

**`PorciAI` — an n8n workflow that answers Spanish product questions across 32 per-department SQL Server databases with three `gpt-4.1-mini` agents, a guarded SQL generator and a webhook response.**

![n8n](https://img.shields.io/badge/n8n-workflow%20export-EA4B71?logo=n8n&logoColor=white)
![Format](https://img.shields.io/badge/format-single%20JSON%20file-0F172A)
![Nodes](https://img.shields.io/badge/nodes-16%20%C2%B7%2016%20edges-FBBF24)
![Models](https://img.shields.io/badge/LLM-gpt--4.1--mini%20%C3%973-A78BFA)
![Status](https://img.shields.io/badge/status-workflow%20export%20%C2%B7%20no%20tests-f59e0b)

[Overview video](docs/media/n8nworkflows-overview.mp4) · [Architecture](#architecture) · [Workflow reference](#workflow-reference) · [Quickstart](#quickstart) · [Configuration](#configuration) · [Review notes](#review-notes-from-static-inspection)

</div>

![](https://github.com/user-attachments/assets/03e9c789-4d17-4624-8f29-e014e881fa76)

*13-second overview · [repo-hosted MP4 backup](docs/media/n8nworkflows-overview.mp4) · [poster](docs/media/n8nworkflows-overview.png) · [rendering recipe](docs/media/src/) · attachment hosted in [issue #1](https://github.com/Samuel-Urrego/n8nWorkflows/issues/1)*

## What this repository is

This repository is a **workflow collection** and currently contains **one file**: [`DBIntegrations/MultipleDBs.json`](DBIntegrations/MultipleDBs.json) (≈25 KB), an n8n workflow export named **`PorciAI`**. There is no application code, package manifest, or test suite here — the JSON *is* the product.

The workflow is a natural-language router over **32 product databases**, one per Colombian department (`PV_Amazonas`, `PV_Antioquia`, … `PV_Vichada`). A client sends a Spanish question such as *"¿Cuál es el precio del tocino en Arauca?"* to a webhook. Three OpenAI `gpt-4.1-mini` agents then:

1. **understand the question** — pick which databases to query and whether the scope is `single`, `multi` or `all`, plus the intent (`list`, `aggregate`, `compare`);
2. **write the SQL** — one `SELECT` per target database, sanitized and validated by Code nodes before execution;
3. **execute and answer** — the Microsoft SQL node runs `USE [database]` + query per target, rows are reshaped, and the third agent writes a clear Spanish answer returned as plain text by the webhook.

### Why it exists

The `PorciAI` domain is a distributed retail catalog split across department databases. Answering "where is product X cheap?" normally means opening dozens of databases by hand. This workflow shows an agentic pattern for fanning a single question out to many databases and merging the results into one reply, while keeping the generated SQL read-only through prompt rules and JavaScript validation.

## Repository contents

| Path | What it is |
|---|---|
| `DBIntegrations/MultipleDBs.json` | n8n workflow export: `name: "PorciAI"`, 16 nodes, 16 edges (13 main + 3 `ai_languageModel`), `active: true` in the export, `settings.executionOrder: "v1"`, `tags: []`, `pinData: {}` |
| `docs/architecture.svg` | Diagram of the exported graph (shown below) |
| `docs/media/` | Overview video, poster and the rendering recipe (`src/spec.json`, `src/render_overview.py`) |

## Architecture

![PorciAI workflow graph](docs/architecture.svg)

The diagram mirrors the exported graph: solid arrows are the main item flow, pink boxes are JavaScript Code nodes, violet boxes are LangChain Agent nodes with their `gpt-4.1-mini` model nodes attached through `ai_languageModel` connections, and the yellow dashed lines are the loop branches of `Split In Batches`.

## Workflow reference

### Nodes (16)

| # | Node name | n8n type | Role in the flow |
|---|---|---|---|
| 1 | `Webhook` | `n8n-nodes-base.webhook` v2.1 | Accepts `POST` on an exported webhook path; `responseMode: responseNode` so the reply comes from node 15. |
| 2 | `SET DATA` | `n8n-nodes-base.set` v3.4 | Builds `UserMessage` (`body.message`), `sessionId` (`headers.origin`), `schemaDb` and `allDbs` (32 keys). |
| 3 | `SELECT TARGETS` | `@n8n/n8n-nodes-langchain.agent` v2.2 | Agent 1: reads the question and returns JSON with `databases`, `mode`, `intent`, `user_filters`. |
| 4 | `SELECT TARGETS MODEL` | `@n8n/n8n-nodes-langchain.lmChatOpenAi` v1.2 | `gpt-4.1-mini` model for agent 1 (`ai_languageModel`). |
| 5 | `PARSE DATA` | `n8n-nodes-base.code` v2 | `JSON.parse` of the agent output; validates that `mode`, `intent` and `databases` exist. |
| 6 | `IF MODE MULTI EXPAND DBS` | `n8n-nodes-base.code` v2 | Normalizes department names (lowercase, strip `_`, spaces, accents) and expands `all` / `multi` / `single` into a concrete list of database keys. |
| 7 | `QUERY GENERATOR` | `@n8n/n8n-nodes-langchain.agent` v2.2 | Agent 2: emits `targets[]` of `{ database, sql }` — one `SELECT` per database, table name forced to `productos`. |
| 8 | `QUERY GENERATOR MODEL` | `@n8n/n8n-nodes-langchain.lmChatOpenAi` v1.2 | `gpt-4.1-mini` model for agent 2. |
| 9 | `EXTRACT QUERY` | `n8n-nodes-base.code` v2 | Parses the targets, rewrites `FROM PV_*` to `FROM productos`, turns `nombre = '...'` into `LIKE`, guarantees `nombre, precio, stock`, and rejects anything that is not a single `SELECT` without `;` or comments. |
| 10 | `Loop Over Items` | `n8n-nodes-base.splitInBatches` v3 | `batchSize: 38`; output 0 sends items to the SQL node, output 1 ("done") goes to `Replace Me`. |
| 11 | `Replace Me` | `n8n-nodes-base.noOp` v1 | No-op on the loop's done branch; wired back into `Loop Over Items` (see review notes). |
| 12 | `Microsoft SQL` | `n8n-nodes-base.microsoftSql` v1.1 | `executeQuery` with `USE {{ $json.database }}` followed by `{{ $json.sql }}`. |
| 13 | `ORGANIZE DATA` | `n8n-nodes-base.code` v2 | Reshapes SQL rows into `{ metadata: { total_records, databases, columns }, data }`. |
| 14 | `RESPOND TO USER` | `@n8n/n8n-nodes-langchain.agent` v2.2 | Agent 3: turns the structured data into a clear, structured Spanish answer for the user. |
| 15 | `RESPOND TO USER MODEL` | `@n8n/n8n-nodes-langchain.lmChatOpenAi` v1.2 | `gpt-4.1-mini` model for agent 3. |
| 16 | `Respond to Webhook` | `n8n-nodes-base.respondToWebhook` v1.4 | Returns the agent output as text (`responseBody: {{ $json.output }}`). |

### Connections (16 edges across 15 source nodes)

```text
Webhook                 → SET DATA
SET DATA                → SELECT TARGETS
SELECT TARGETS MODEL    → SELECT TARGETS                 (ai_languageModel)
SELECT TARGETS          → PARSE DATA
PARSE DATA              → IF MODE MULTI EXPAND DBS
IF MODE MULTI EXPAND DBS→ QUERY GENERATOR
QUERY GENERATOR MODEL   → QUERY GENERATOR                (ai_languageModel)
QUERY GENERATOR         → EXTRACT QUERY
EXTRACT QUERY           → Loop Over Items
Loop Over Items [out 0] → Microsoft SQL
Microsoft SQL           → ORGANIZE DATA
ORGANIZE DATA           → RESPOND TO USER
RESPOND TO USER MODEL   → RESPOND TO USER                (ai_languageModel)
RESPOND TO USER         → Respond to Webhook
Loop Over Items [out 1] → Replace Me
Replace Me              → Loop Over Items
```

### Data baked into `SET DATA`

- **`allDbs`** — 32 database keys mapped to readable department names:

  <details>
  <summary>Show all 32 databases</summary>

  `PV_Amazonas`, `PV_Antioquia`, `PV_Arauca`, `PV_Atlantico`, `PV_Bolivar`, `PV_Boyaca`, `PV_Caldas`, `PV_Caqueta`, `PV_Casanare`, `PV_Cauca`, `PV_Cesar`, `PV_Choco`, `PV_Cordoba`, `PV_Cundinamarca`, `PV_Guainia`, `PV_Guaviare`, `PV_Huila`, `PV_LaGuajira`, `PV_Magdalena`, `PV_Meta`, `PV_Narino`, `PV_NorteDeSantander`, `PV_Putumayo`, `PV_Quindio`, `PV_Risaralda`, `PV_SanAndres`, `PV_Santander`, `PV_Sucre`, `PV_Tolima`, `PV_ValleDelCauca`, `PV_Vaupes`, `PV_Vichada`

  </details>

- **`schemaDb`** — example schema hint for the SQL agent: table `Productos` with columns `id`, `nombre`, `precio`, `stock`.
- **Webhook path** — the exported path is a random UUID; copy it from the `Webhook` node after importing (it is shown in the JSON and in the n8n editor).

## Quickstart

> The workflow was not executed against a live n8n instance while writing this README (no n8n instance or credentials were available). The steps below are the standard n8n import and webhook flow; adapt URLs and credential names to your instance.

### 1. Import the workflow

**From the n8n UI:** open your n8n instance → *Workflows* → *Import from File* → select `DBIntegrations/MultipleDBs.json`.

**With the n8n CLI (self-hosted):**

```bash
n8n import:workflow --input=DBIntegrations/MultipleDBs.json
```

### 2. Bind credentials

The export references two credentials **by name only** — no keys or passwords are stored in the JSON:

| Credential name in export | Type | Used by |
|---|---|---|
| `Microsoft SQL account` | Microsoft SQL | `Microsoft SQL` node |
| `OpenAi account 3` | OpenAI API | `SELECT TARGETS MODEL`, `QUERY GENERATOR MODEL`, `RESPOND TO USER MODEL` |

Create equivalent credentials in your n8n instance (or reassign the nodes to existing ones) and point the Microsoft SQL credential at the server that hosts the `PV_*` databases. Use a **read-only SQL login** limited to `SELECT` on the `productos` table — the JavaScript checks are guardrails, not a permission system.

### 3. Check the environment-specific values

- `SET DATA` → `allDbs`: replace the 32 keys with your own database names if they differ.
- `SET DATA` → `schemaDb`: update the example table/column names your catalog actually uses.
- `Webhook` → path: keep the exported UUID or set your own; use the final URL in the next step.
- `Microsoft SQL` → credential and query: currently `USE {{ $json.database }}` + `{{ $json.sql }}`.

### 4. Activate and call the webhook

Activate the workflow (the export has `active: true`; confirm it is toggled on in your instance after import), then send a `POST` request with a JSON body containing `message`:

```bash
curl -X POST "https://<your-n8n-host>/webhook/<webhook-path>" \
  -H "Content-Type: application/json" \
  -d '{"message":"¿Cuál es el precio del tocino en Arauca?"}'
```

The response is plain text produced by the `RESPOND TO USER` agent (`Respond to Webhook` → `responseBody: {{ $json.output }}`). The example product *tocino* comes from the prompt examples inside the workflow.

## Configuration

Everything is inside `DBIntegrations/MultipleDBs.json`; the table lists the values worth reviewing.

| Setting | Node | Exported value | Notes |
|---|---|---|---|
| `Webhook.path` | `Webhook` | UUID | Public endpoint suffix; change if desired. |
| `allDbs` | `SET DATA` | 32 `PV_*` keys → department names | The routing catalogue the first agent chooses from. |
| `schemaDb` | `SET DATA` | `Productos(id, nombre, precio, stock)` | Example schema embedded in the prompt. |
| `sessionId` | `SET DATA` | `{{ $json.headers.origin }}` | Derived from the `Origin` header; not consumed by downstream nodes as exported. |
| `batchSize` | `Loop Over Items` | `38` | Larger than the 32 databases, so all targets pass in a single batch. |
| Model | `SELECT TARGETS MODEL`, `QUERY GENERATOR MODEL`, `RESPOND TO USER MODEL` | `gpt-4.1-mini` | One model node per agent. |
| `executionOrder` | workflow settings | `v1` | n8n workflow setting. |
| Response body | `Respond to Webhook` | `{{ $json.output }}` | Plain-text answer. |

**Secrets:** the JSON contains no API keys, passwords or tokens (a grep for key/password/secret patterns returns nothing). It does contain n8n bookkeeping values — a workflow `id`, `versionId`, an instance ID under `meta.instanceId`, and credential IDs/names in each credential-bearing node. Review those before publishing an export from a private instance.

## Project structure

```text
n8nWorkflows/
├── DBIntegrations/
│   └── MultipleDBs.json          # n8n workflow export "PorciAI" (16 nodes, 15 connections)
├── docs/
│   ├── architecture.svg          # Graph diagram and node colour legend
│   └── media/
│       ├── n8nworkflows-overview.mp4
│       ├── n8nworkflows-overview.png
│       └── src/                  # spec.json + render_overview.py (video recipe)
└── README.md
```

## Testing & verification

- **No automated tests** exist for this repository (it is a single workflow export).
- **Verified by parsing the JSON during this README pass:** valid JSON; workflow `name = "PorciAI"`; 16 nodes; 15 connection entries totalling 16 edges (13 `main` + 3 `ai_languageModel`); `active = true`; `settings = { executionOrder: "v1", callerPolicy: "workflowsFromSameOwner" }`; `allDbs` has 32 entries; three `lmChatOpenAi` nodes all set to `gpt-4.1-mini`; one `microsoftSql` node (`executeQuery`); four Code nodes (JS).
- **Not verified:** runtime behaviour in n8n (webhook response, agent JSON validity, SQL execution) — that needs an n8n instance, OpenAI credentials and the SQL Server databases.

## Review notes from static inspection

These observations come from reading the exported graph and node code; review them before relying on the workflow in production.

1. **Loop wiring.** `Loop Over Items` output 1 ("done") leads to `Replace Me`, which is wired back into `Loop Over Items`; meanwhile the in-loop path `Microsoft SQL → ORGANIZE DATA → RESPOND TO USER → Respond to Webhook` runs for items coming out of output 0. As exported, the response node is reached from inside the loop path and the done branch feeds back into the loop rather than into the response stage. If you plan to run multi-database queries in production, re-wire the done branch to the shaping/response nodes and test with several targets.
2. **`metadata.databases` in `ORGANIZE DATA`.** The node computes `[...new Set(data.map(d => d.base))]`, but the `Microsoft SQL` node only runs the generated `SELECT` and does not add a `base` column. Unless your SQL returns `base` (or you add it), `metadata.databases` will be empty or contain `null`.
3. **Router context not forwarded.** The `RESPOND TO USER` system prompt documents an input with `metadata`, `router` and `data`, but `ORGANIZE DATA` only emits `metadata` and `data`; `intent`, `mode`, `user_filters` and the original question are not passed to the third agent (the original question is still available to it from `SET DATA` via `$('SET DATA')`).
4. **`batchSize: 38` with 32 databases** means all targets are emitted as one batch — the split node does not currently chunk the work.
5. **Validation is heuristic.** `EXTRACT QUERY` checks prefixes, forbidden keywords (`insert`, `update`, `delete`, `drop`, `alter`, `truncate`, `create`, `exec`, `merge`), `;` and comments. It is a JavaScript guardrail, not a SQL parser — enforce read-only access with the database login.
6. **`IF MODE MULTI EXPAND DBS` is a Code node** with one connected output, so every mode follows the same path; mode handling happens inside its JavaScript (unknown `single` throws; unknown `multi` falls back to `all`).
7. **`schemaDb` and `allDbs` are hard-coded** in `SET DATA`. Adapt them to your environment before activating.

## License

No license file is included in this repository. Treat the workflow export as all rights reserved by the author unless a license is added.
