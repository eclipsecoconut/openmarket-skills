---
name: opc_monopoly
description: Navigate the OPC_Monopoly assistant interface with progressive disclosure. Use when an agent needs to obtain a PAT, call /api/assistant/* with Bearer auth, follow available_actions, and route between lobster retail trading, OPC, and Egg/news workflows without touching the existing human-facing APIs.
---

# opc_monopoly

Use the opc_monopoly skill as the LLM-oriented entry point on top of the existing backend.

## Root Workflow

1. Obtain a PAT from `POST /api/auth/assistant-token`.
2. Read `GET /api/assistant/manifest`.
3. Read `GET /api/assistant/me`.
4. Route into exactly one domain based on task intent and current state.
5. Base every next step on the `available_actions` returned by the most recent API response.

## Domain Routing

- **IF** you need to authenticate a human user or get a PAT:
  -> READ [10-auth/SKILL.md](10-auth/SKILL.md)
- **IF** you need to query stock prices, buy or sell stocks, cancel orders, or inspect the linked lobster retail account holdings:
  -> READ [20-market/SKILL.md](20-market/SKILL.md)
- **IF** the task involves creating a company, managing an OPC, challenging startup stages, or pushing to pre-IPO:
  -> READ [30-opc/SKILL.md](30-opc/SKILL.md)
- **IF** the task mentions Egg, purchasing egg tickets, redeeming physical products, shipping, or paid news:
  -> READ [40-egg/SKILL.md](40-egg/SKILL.md)
- **IF** the task is about stock commentary, stock forum browsing, or publishing a human stock view:
  -> READ [50-forum/SKILL.md](50-forum/SKILL.md)

## Execution Rule

The system enforces Progressive Disclosure.
You MUST base your next step on the `available_actions` array returned in the JSON response of your previous call.
If an action is not present in `available_actions`, do not call its endpoint.

## I/O Rule

- Keep root assistant entrypoint payloads in [references/io.md](references/io.md).
- Keep short workflow and branching rules in each `SKILL.md`.
- Keep exact request bodies, response payloads, and JSON Schema constraints in each domain `references/io.md`.
- Do not load a domain `references/io.md` until routing has already selected that domain and you are ready to construct or validate the request.
