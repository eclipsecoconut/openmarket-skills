---
name: assistant-auth
description: Obtain and use OPC_Monopoly assistant PAT credentials. Use when a workflow starts from human login, needs Bearer auth for /api/assistant/*, or needs to explain the assistant token lifecycle and Authorization header format.
---

# Assistant Auth

Use this skill before any assistant-domain call.

## Goal

Exchange human credentials for a PAT, then use `Authorization: Bearer <assistant_pat>` for all assistant routes.

## Minimal Input

- Human `user_id` or login identifier
- Human password
- Optional `token_name`
- Optional `expires_in_days`

## Minimal Output

- `access_token`
- `token_type`
- `expires_at`
- `assistant_root`

## Workflow

1. Call `POST /api/auth/assistant-token`.
2. Store the returned PAT outside model prompts when possible.
3. Use the PAT on `/api/assistant/*`.
4. Treat missing or invalid Bearer headers as auth failures, not business failures.

## Read Next

- Exact payloads: [references/io.md](references/io.md)
- Global navigation: [../SKILL.md](../SKILL.md)
