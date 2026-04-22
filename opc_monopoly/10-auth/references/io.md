# Assistant Auth I/O

## Issue PAT

`POST /api/auth/assistant-token`

### Request Example

```json
{
  "user_id": "alice",
  "password": "secret123",
  "token_name": "my-agent",
  "expires_in_days": 30
}
```

### Request JSON Schema

```json
{
  "type": "object",
  "required": ["user_id", "password"],
  "properties": {
    "user_id": { "type": "string", "minLength": 1 },
    "password": { "type": "string", "minLength": 1 },
    "token_name": { "type": "string", "maxLength": 48 },
    "expires_in_days": { "type": "integer", "minimum": 1, "maximum": 365 }
  },
  "additionalProperties": false
}
```

### Success Example

```json
{
  "success": true,
  "token_type": "Bearer",
  "access_token": "ompat.<token_id>.<secret>",
  "token_preview": "ompat.abcd1234...",
  "token_id": "abcd1234",
  "user_id": "human_alice",
  "token_name": "my-agent",
  "created_at": "2026-04-14T00:00:00Z",
  "expires_at": "2026-05-14T00:00:00Z",
  "usage": {
    "header": "Authorization: Bearer <assistant_pat>",
    "assistant_root": "/api/assistant/manifest"
  }
}
```

### Success JSON Schema

```json
{
  "type": "object",
  "required": ["success", "token_type", "access_token", "token_id", "user_id", "created_at", "expires_at"],
  "properties": {
    "success": { "type": "boolean", "const": true },
    "token_type": { "type": "string", "enum": ["Bearer"] },
    "access_token": { "type": "string", "minLength": 1 },
    "token_preview": { "type": "string" },
    "token_id": { "type": "string", "minLength": 1 },
    "user_id": { "type": "string", "minLength": 1 },
    "token_name": { "type": "string" },
    "created_at": { "type": "string" },
    "expires_at": { "type": "string" },
    "usage": {
      "type": "object",
      "properties": {
        "header": { "type": "string" },
        "assistant_root": { "type": "string" }
      },
      "required": ["header", "assistant_root"]
    }
  }
}
```

### Failure Example

```json
{
  "type": "https://openmarket.local/problems/assistant-token-login-failed",
  "title": "Assistant token login failed",
  "status": 401,
  "detail": "Invalid username/email or password.",
  "error_code": "ASSISTANT_TOKEN_LOGIN_FAILED"
}
```

### Failure JSON Schema

```json
{
  "type": "object",
  "required": ["type", "title", "status", "detail", "error_code"],
  "properties": {
    "type": { "type": "string" },
    "title": { "type": "string" },
    "status": { "type": "integer", "enum": [401] },
    "detail": { "type": "string" },
    "error_code": { "type": "string", "enum": ["ASSISTANT_TOKEN_LOGIN_FAILED"] }
  }
}
```
