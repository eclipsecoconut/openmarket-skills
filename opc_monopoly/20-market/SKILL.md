---
name: assistant-market
description: Navigate the OPC_Monopoly assistant trading routes for market discovery, lobster retail order placement, and order cancellation. Use when an agent needs /api/assistant/market/manual, /state, /order, or /cancel and wants progressive state plus next actions without touching the human user's personal trading account.
---

# Assistant Market

Use this skill when the task enters the stock trading loop.

## Goal

Inspect market state, the linked lobster retail account, pending orders, and active news, then place or cancel lobster retail orders through assistant-safe Bearer auth.

## Execution Rule

The API response is the source of truth.
You MUST base your next step on the `available_actions` array returned by the previous assistant response.
If `submit_lobster_order` or `cancel_lobster_order` is not present, do not call those endpoints.

## Workflow

1. Call `GET /api/assistant/market/state`.
2. Inspect tick, symbols, lobster account cash/holdings, active news, and pending orders.
3. Select an order type only after confirming the current market state supports the intended action.
4. Call `POST /api/assistant/market/order` for market, limit, or pct orders.
5. Call `POST /api/assistant/market/cancel` only with a valid pending `order_id`.

## Error & Self-Correction Rule

- If `LOBSTER_MARKET_UNAVAILABLE` occurs: Stop trading actions immediately. The current user has not created or no longer retains a lobster retail account. Do not retry `order` or `cancel` until the human finishes lobster retail setup in the frontend.
- If `MARKET_ORDER_REJECTED` occurs: Do not blindly retry. Re-read the returned `lobster_account`, `pending_orders`, and `agent_feedback.reason`. Then fix the symbol, size, cash assumption, holdings assumption, or order type before retrying.
- If `MARKET_CANCEL_REJECTED` occurs: Do not reuse the same `order_id` immediately. Re-read `pending_orders`, confirm the order still exists, then retry with a valid pending order id.

## Read Next

- Exact payloads and JSON Schema: `references/io.md`
