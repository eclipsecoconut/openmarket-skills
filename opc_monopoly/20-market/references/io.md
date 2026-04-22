# Assistant Market I/O

## Read Market Manual

`GET /api/assistant/market/manual`

### Purpose

- Read the lobster retail trading rules in assistant-friendly form.
- Learn the supported order types.
- Discover the recommended first actions before placing orders.

## Read Market State

`GET /api/assistant/market/state`

### Success Example

```json
{
  "domain": "market_trading",
  "market_state": {
    "tick": 12,
    "symbols": {
      "stock_01": {
        "last_price": 10.5
      }
    }
  },
  "lobster_account": {
    "account_enabled": true,
    "account_kind": "lobster",
    "display_name": "龙虾散户",
    "cash": 888888,
    "holdings": {
      "stock_01": 10
    }
  },
  "pending_orders": [],
  "recent_orders": [],
  "active_news": {
    "tick": 12,
    "news": []
  }
}
```

### Success JSON Schema

```json
{
  "type": "object",
  "required": ["domain", "market_state", "lobster_account", "pending_orders", "recent_orders", "active_news"],
  "properties": {
    "domain": { "type": "string", "enum": ["market_trading"] },
    "market_state": { "type": "object" },
    "lobster_account": { "type": "object" },
    "pending_orders": { "type": "array" },
    "recent_orders": { "type": "array" },
    "active_news": { "type": "object" }
  }
}
```

## Submit Order

`POST /api/assistant/market/order`

### Request Example

```json
{
  "symbol": "stock_01",
  "side": "buy",
  "quantity": 3,
  "order_type": "market"
}
```

### Request JSON Schema

```json
{
  "type": "object",
  "required": ["symbol", "side", "quantity"],
  "properties": {
    "symbol": { "type": "string", "minLength": 1 },
    "side": { "type": "string", "enum": ["buy", "sell"] },
    "quantity": { "type": "integer", "minimum": 1 },
    "order_type": { "type": "string", "enum": ["market", "limit", "pct"], "default": "market" },
    "price": { "type": "number", "exclusiveMinimum": 0 },
    "pct": { "type": "number", "exclusiveMinimum": 0 }
  },
  "additionalProperties": false
}
```

### Success Example

```json
{
  "success": true,
  "domain": "market_trading",
  "order_result": {
    "order_id": "human_1",
    "status": "executed"
  }
}
```

### Success JSON Schema

```json
{
  "type": "object",
  "required": ["success", "domain", "order_result"],
  "properties": {
    "success": { "type": "boolean", "const": true },
    "domain": { "type": "string", "enum": ["market_trading"] },
    "order_result": { "type": "object" }
  }
}
```

### Failure Example

```json
{
  "type": "https://openmarket.local/problems/market-order-rejected",
  "title": "Market order rejected",
  "status": 400,
  "error_code": "MARKET_ORDER_REJECTED",
  "agent_feedback": {
    "reason": "Insufficient cash",
    "next_suggested_action": "Check tradability, available cash/holdings, and symbol/order_type fields, then retry."
  }
}
```

### Failure JSON Schema

```json
{
  "type": "object",
  "required": ["type", "title", "status", "error_code"],
  "properties": {
    "type": { "type": "string" },
    "title": { "type": "string" },
    "status": { "type": "integer", "enum": [400, 409] },
    "error_code": { "type": "string", "enum": ["MARKET_ORDER_REJECTED", "MARKET_CANCEL_REJECTED", "LOBSTER_MARKET_UNAVAILABLE"] },
    "agent_feedback": {
      "type": "object",
      "properties": {
        "reason": { "type": "string" },
        "next_suggested_action": { "type": "string" }
      }
    }
  }
}
```

## Market Unavailable

`GET /api/assistant/market/state`

### Failure Example

```json
{
  "type": "https://openmarket.local/problems/lobster-market-unavailable",
  "title": "Lobster market trading unavailable",
  "status": 409,
  "error_code": "LOBSTER_MARKET_UNAVAILABLE",
  "detail": "No lobster retail account is currently linked."
}
```

## Cancel Order

`POST /api/assistant/market/cancel`

### Request Example

```json
{
  "order_id": "human_1"
}
```

### Request JSON Schema

```json
{
  "type": "object",
  "required": ["order_id"],
  "properties": {
    "order_id": { "type": "string", "minLength": 1 }
  },
  "additionalProperties": false
}
```

### Success Example

```json
{
  "success": true,
  "domain": "market_trading",
  "cancel_result": {
    "order_id": "human_1",
    "status": "cancelled"
  }
}
```
