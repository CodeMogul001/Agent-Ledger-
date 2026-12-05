# AgentLedger

**AI cost tracker and agent waste proxy.**

AI agents pay for every model call, but most builders only see one total bill. AgentLedger is an OpenAI-compatible LLM proxy with a dashboard that shows where the money goes and flags two common kinds of waste:

1. **Repeated or near-identical prompts** sent across turns or sessions.
2. **Frontier models used for short, simple work** such as classification, extraction or routing.

> **Note:** all costs and savings are estimates from a built-in price table. They are not your provider's bill.

## Contents

- [Features](#features)
- [Quick start](#quick-start)
- [Pointing an agent at the proxy](#pointing-an-agent-at-the-proxy)
- [Configuration](#configuration)
- [How waste detection works](#how-waste-detection-works)
- [Pricing and cost estimates](#pricing-and-cost-estimates)
- [API reference](#api-reference)
- [Run modes and deployment](#run-modes-and-deployment)
- [Data storage and privacy](#data-storage-and-privacy)
- [Project structure](#project-structure)
- [Limitations](#limitations)

## Features

- OpenAI-compatible proxy for chat and text completions, including streaming passthrough
- Total spend, cost per task and cost per session
- Breakdowns by session, task and model, with a session filter
- Waste flags with suggestions, estimated savings and the matching prompts
- Request logs with inline re-tagging
- Proxy setup page with Node, Python and cURL snippets and a test form
- Simulation mode that needs no API key
- Sample multi-agent run to explore the dashboard

## Quick start

**Requirements:** Node.js 22.18 or later, and npm.

```bash
git clone https://github.com/CodeMogul001/Agent-Ledger-.git
cd Agent-Ledger-
npm install
cp .env.example .env   # optional
npm run dev
```

Open http://localhost:3000. On first use, `data/logs.json` is filled with **simulated sample calls** so the dashboard is not empty. Use the clear button before measuring real traffic.

To use another port: `npm run dev -- --port 4000`, or set `PORT`.

| Command | Purpose |
|---|---|
| `npm run dev` | Proxy and dashboard with Vite |
| `npm run build` | Build the dashboard into `dist/` |
| `npm start` | Run the server (set `NODE_ENV=production` to serve `dist/`) |
| `npm run preview` | Preview the static build |
| `npm run lint` | TypeScript check |
| `npm run clean` | Remove build output |

## Pointing an agent at the proxy

Set your OpenAI SDK's base URL to `http://localhost:3000/v1`. The two headers are optional and are used to group costs.

### Node / TypeScript

```ts
import OpenAI from 'openai';

const client = new OpenAI({
  apiKey: process.env.OPENAI_API_KEY,
  baseURL: 'http://localhost:3000/v1',
  defaultHeaders: {
    'x-agent-session': 'sess_support_104',
    'x-agent-task': 'policy-lookup',
  },
});

const completion = await client.chat.completions.create({
  model: 'gpt-4o',
  messages: [{ role: 'user', content: 'What is our enterprise refund policy?' }],
});
```

### Python

```python
from openai import OpenAI

client = OpenAI(
    api_key="YOUR_API_KEY",
    base_url="http://localhost:3000/v1",
    default_headers={
        "x-agent-session": "sess_support_104",
        "x-agent-task": "policy-lookup",
    },
)
```

### Try it without an API key

```bash
curl http://localhost:3000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "x-proxy-simulate: true" \
  -H "x-agent-session: demo" \
  -H "x-agent-task: triage" \
  -d '{"model":"gpt-4o","messages":[{"role":"user","content":"Classify sentiment as JSON: Fast support!"}]}'
```

### Request headers

| Header | Purpose |
|---|---|
| `Authorization` | Your provider key, sent upstream |
| `x-agent-session` (or `x-session-id`) | Session label |
| `x-agent-task` (or `x-task-id`) | Task label |
| `x-upstream-url` | Use a different upstream for this request |
| `x-proxy-simulate: true` | Return a fake response without calling a provider |

Labels can also come from `metadata.session` / `metadata.session_id` and `metadata.task` / `metadata.task_id` in the body. The OpenAI `user` field is a fallback for the session. Unlabelled calls are `unassigned`.

## Configuration

| Variable | Default | Purpose |
|---|---|---|
| `UPSTREAM_BASE_URL` | `https://api.openai.com/v1` | OpenAI-compatible provider |
| `OPENAI_API_KEY` | empty | Used when the caller sends no `Authorization` header |
| `GEMINI_API_KEY` | empty | Same, for Gemini models |
| `PORT` | `3000` | Server port |
| `NODE_ENV` | unset | `production` serves the built dashboard |

With a Gemini key, a `gemini*` model and the default upstream, requests go to Google's OpenAI-compatible endpoint.

## How waste detection works

### Repeated prompts

- Prompts are lowercased and stripped of punctuation.
- Similarity is `0.6 × word Jaccard + 0.4 × character bigram Dice`.
- A score of 0.72 or higher joins a cluster. Two or more calls raise a flag.
- Estimated savings is the cluster's spend minus its cheapest call.
- System messages are left out of the comparison when other text exists.

### Over-provisioned models

A call is flagged when all of these are true:

- The model is in the frontier tier.
- It used at most 180 input and 140 output tokens.
- The prompt has 55 words or fewer, or matches simple-task keywords such as `classify`, `extract`, `json` or `translate`.

Flags are grouped by model and task. Savings compare the actual cost with the suggested cheaper model.

When one call triggers both rules, only the larger saving counts toward the total. These are heuristics: check output quality before changing models, and check that a repeated prompt should really return the same answer before caching it.

AgentLedger reports waste. It does not cache responses or switch models for you.

### Cost per task and session

Spend divided by the number of distinct labels. You can override both counts from the KPI bar.

## Pricing and cost estimates

Prices are in USD per 1 million tokens, hard-coded in [`src/shared/pricing.ts`](src/shared/pricing.ts). Check them against your provider's current prices.

| Model | Input | Output | Suggested cheaper model |
|---|---|---|---|
| gpt-4o | 2.50 | 10.00 | gpt-4o-mini |
| gpt-4.1 | 2.00 | 8.00 | gpt-4.1-mini |
| gpt-4-turbo | 10.00 | 30.00 | gpt-4o-mini |
| o1 | 15.00 | 60.00 | o3-mini |
| o3-mini | 1.10 | 4.40 | |
| gpt-4o-mini | 0.15 | 0.60 | |
| gpt-4.1-mini | 0.40 | 1.60 | |
| gpt-4.1-nano | 0.10 | 0.40 | |
| claude-3-5-sonnet-20241022 | 3.00 | 15.00 | claude-3-5-haiku-20241022 |
| claude-3-opus-20240229 | 15.00 | 75.00 | claude-3-5-haiku-20241022 |
| claude-3-5-haiku-20241022 | 0.80 | 4.00 | |
| gemini-2.5-pro | 1.25 | 10.00 | gemini-2.5-flash |
| gemini-2.5-flash | 0.15 | 0.60 | |
| gemini-2.0-flash | 0.10 | 0.40 | |

Other model names are matched by prefix or keyword and otherwise get a fallback price (1.00 in, 3.00 out), so their estimates can be badly wrong.

If the provider returns no token usage, tokens are estimated as characters ÷ 4. This is common for streaming unless the request asks for usage.

## API reference

### Proxy

| Method and path | Purpose |
|---|---|
| `POST /v1/chat/completions` | Chat completions, JSON or streaming |
| `POST /v1/completions` | Text completions |
| `GET /v1/models` | Models in the price table (not your provider's list) |

### Dashboard

| Method and path | Purpose |
|---|---|
| `GET /api/dashboard?session=…` | Summary, flags, breakdowns and logs |
| `PATCH /api/logs/:id` | Change `sessionLabel` or `taskLabel` |
| `POST /api/settings` | Set `manualTaskCount` or `manualSessionCount` |
| `POST /api/demo/seed` | Add sample calls; `{"mode":"replace"}` replaces all logs |
| `POST /api/demo/clear` | **Delete all logs** |

## Run modes and deployment

| Mode | How | What works |
|---|---|---|
| Full server | `npm run dev`, or `npm run build` then `NODE_ENV=production npm start` | Real proxying and dashboard |
| Static preview | Host `dist/` only | Dashboard and simulated calls, stored in the browser |

A static deployment **cannot proxy real LLM calls**. The dashboard falls back to browser storage when it finds no backend.

> **Warning:** the server has no authentication. Run it on your own machine or a private network. Do not expose it publicly, especially with provider keys in its environment.

## Data storage and privacy

- The server stores logs in `data/logs.json` and settings in `data/settings.json`.
- Logs include prompt text (a preview and a normalized full copy). Treat the files as sensitive.
- API keys are not written to the logs.
- `data/` and `.env` are ignored by Git.

## Project structure

```
server.ts           Express server: proxy, dashboard API, Vite middleware
server/             Persistence and re-exports of shared logic
src/shared/         Analysis rules, price table and sample data
src/components/     Dashboard UI
src/lib/            API client with browser-storage fallback
src/App.tsx         App shell
```

**Stack:** TypeScript, Express, React 19, Vite, Tailwind CSS.

## Limitations

- Estimates only, from a manually maintained price table
- Only chat and text completion endpoints; Anthropic models need an OpenAI-compatible upstream
- JSON file storage that is rewritten on every call, so it suits development rather than heavy traffic
- Similarity is based on text overlap, not meaning
- No automated tests yet
