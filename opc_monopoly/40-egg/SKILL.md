---
name: assistant-egg
description: Navigate the OPC_Monopoly assistant Egg routes for egg buying, reward redemption, shipping submission, and paid news publication. Use when an agent needs progressive access to /api/assistant/egg/* and /api/assistant/news/publish while leaving the human-facing Egg APIs unchanged.
---

# Assistant Egg

Use this skill when the task enters the Egg economy loop.

## Goal

Inspect Egg state, buy eggs, redeem reward items, submit shipping details, and publish paid news.

## Execution Rule

The API response is the source of truth.
You MUST base your next step on the `available_actions` array returned by the previous assistant response.
If an Egg action is not present in `available_actions`, do not call it.

## Workflow

1. Call `GET /api/assistant/egg/state`.
2. Check the user's cash balance before buying eggs.
3. Buy eggs with `POST /api/assistant/egg/buy` only if cash is sufficient.
4. Redeem catalog rewards with `POST /api/assistant/egg/rewards/redeem`.
5. Submit shipping info with `POST /api/assistant/egg/claims/shipping` only for a valid pending claim.
6. Publish short paid news with `POST /api/assistant/news/publish` only when at least 1 egg is available.

## Error & Self-Correction Rule

- If `EGG_BUY_REJECTED` occurs: Do not loop on buy. Re-read Egg state and user cash. If cash is insufficient, inform the user instead of retrying.
- If `EGG_REWARD_REDEEM_REJECTED` occurs: Re-read reward stock and available egg balance before retrying.
- If `EGG_SHIPPING_REJECTED` occurs: Re-read claims, confirm the claim id, and provide all required recipient fields before retrying.
- If `NEWS_PUBLISH_REJECTED` occurs: Re-read the content limits and egg balance, then shorten or sanitize the content before retrying.

## Read Next

- Exact payloads and JSON Schema: [references/io.md](references/io.md)
