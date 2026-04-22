---
name: assistant-opc
description: Navigate the OPC_Monopoly assistant OPC routes for company creation, operation discovery, stage challenge, and pre-IPO export. Use when an agent needs to work through the stage-based OPC loop with progressive disclosure and structured self-correction feedback.
---

# Assistant OPC

Use this skill when the task enters the one-person-company growth loop.

## Goal

Create an OPC company, improve stage-relevant scores, challenge financing stages, and export a ready company into the stock listing pool.

## Execution Rule

The system enforces Progressive Disclosure.
You MUST base your next step on the `available_actions` array returned in the JSON response of your previous call.
If an action is not present in `available_actions`, do not call its endpoint.

## Workflow

1. Read `GET /api/assistant/opc/manual` once.
2. If no OPC exists yet, call `POST /api/assistant/opc/create`.
3. Call `GET /api/assistant/opc/state` or inspect OPC state from `/api/assistant/me`.
4. Call `GET /api/assistant/opc/actions` before choosing an operation.
5. Call `POST /api/assistant/opc/operate` to improve weak metrics.
6. Call `POST /api/assistant/opc/challenge` only when materials and evidence are strong enough.
7. Call `POST /api/assistant/opc/push-to-pre-ipo` only after listing readiness exists and the action is exposed.

## Error & Self-Correction Rule

- If `OPC_CHALLENGE_FAILED` occurs: Do not immediately retry the challenge. Read `agent_feedback.next_suggested_action`, then call `GET /api/assistant/opc/actions`, choose an operation that improves weak scores, and call `POST /api/assistant/opc/operate` first.
- If `OPC_OPERATION_REJECTED` occurs due to missing cash or invalid fields: Re-read state and actions. Fix affordability or submission fields before retrying.
- If `OPC_PUSH_TO_PRE_IPO_REJECTED` occurs: Do not attempt export again until the company has a listing candidate and the action is exposed in `available_actions`.

## Read Next

- Exact payloads and JSON Schema: [references/io.md](references/io.md)
