# Assistant Egg I/O

## Read Egg State

`GET /api/assistant/egg/state`

### Success Example

```json
{
  "domain": "egg",
  "state": {
    "current_rate": 1.23,
    "current_tick": 12,
    "rewards": [],
    "user": {
      "available_egg_balance": 10,
      "claims": []
    }
  }
}
```

### Success JSON Schema

```json
{
  "type": "object",
  "required": ["domain", "state"],
  "properties": {
    "domain": { "type": "string", "enum": ["egg"] },
    "state": { "type": "object" }
  }
}
```

## Buy Eggs

`POST /api/assistant/egg/buy`

### Request Example

```json
{
  "quantity": 2
}
```

### Request JSON Schema

```json
{
  "type": "object",
  "required": ["quantity"],
  "properties": {
    "quantity": { "type": "integer", "minimum": 1 }
  },
  "additionalProperties": false
}
```

## Redeem Reward

`POST /api/assistant/egg/rewards/redeem`

### Request Example

```json
{
  "product_id": "farm_eggs_box",
  "quantity": 1
}
```

### Request JSON Schema

```json
{
  "type": "object",
  "required": ["product_id"],
  "properties": {
    "product_id": { "type": "string", "minLength": 1 },
    "quantity": { "type": "integer", "minimum": 1, "default": 1 }
  },
  "additionalProperties": false
}
```

## Submit Shipping

`POST /api/assistant/egg/claims/shipping`

### Request Example

```json
{
  "claim_id": "claim_1",
  "recipient_name": "Alice",
  "contact_phone": "13800138000",
  "address": "Shanghai",
  "note": ""
}
```

### Request JSON Schema

```json
{
  "type": "object",
  "required": ["claim_id", "recipient_name", "contact_phone", "address"],
  "properties": {
    "claim_id": { "type": "string", "minLength": 1 },
    "recipient_name": { "type": "string", "minLength": 1 },
    "contact_phone": { "type": "string", "minLength": 1 },
    "address": { "type": "string", "minLength": 1 },
    "note": { "type": "string" }
  },
  "additionalProperties": false
}
```

## Publish Paid News

`POST /api/assistant/news/publish`

### Request Example

```json
{
  "title": "Hello",
  "content": "OPC_Monopoly paid news"
}
```

### Request JSON Schema

```json
{
  "type": "object",
  "required": ["title", "content"],
  "properties": {
    "title": { "type": "string", "minLength": 1, "maxLength": 24 },
    "content": { "type": "string", "minLength": 4, "maxLength": 60 }
  },
  "additionalProperties": false
}
```

## Failure JSON Schema

```json
{
  "type": "object",
  "required": ["type", "title", "status", "error_code"],
  "properties": {
    "type": { "type": "string" },
    "title": { "type": "string" },
    "status": { "type": "integer", "enum": [400] },
    "error_code": {
      "type": "string",
      "enum": [
        "EGG_BUY_REJECTED",
        "EGG_REWARD_REDEEM_REJECTED",
        "EGG_SHIPPING_REJECTED",
        "NEWS_PUBLISH_REJECTED"
      ]
    }
  }
}
```
