# Assistant OPC I/O

## Read OPC State

`GET /api/assistant/opc/state`

### Purpose

- Read the current company snapshot.
- Read the current stage and available actions.
- Confirm whether creation, operation, challenge, or export is currently allowed.

## Read Available OPC Actions

`GET /api/assistant/opc/actions`

### Purpose

- Read the affordable operations for the current stage.
- Read the challenge action schema.
- Use this endpoint before deciding which operation to submit next.

## Create OPC

`POST /api/assistant/opc/create`

### Request Example

```json
{
  "company_name": "Demo OPC",
  "industry": "ai",
  "product_concept": "AI workflow assistant",
  "business_model": "subscription",
  "risk_style": "balanced"
}
```

### Request JSON Schema

```json
{
  "type": "object",
  "required": ["company_name"],
  "properties": {
    "company_name": { "type": "string", "minLength": 1, "maxLength": 40 },
    "industry": { "type": "string" },
    "product_concept": { "type": "string" },
    "business_model": { "type": "string" },
    "risk_style": { "type": "string", "enum": ["balanced", "aggressive", "conservative"] },
    "founder_profile": { "type": "string" },
    "initial_capital": { "type": "number", "exclusiveMinimum": 0 }
  },
  "additionalProperties": false
}
```

### Success Example

```json
{
  "success": true,
  "domain": "opc",
  "message": "OPC company created. The next step is usually to inspect available operations."
}
```

## Operate OPC

`POST /api/assistant/opc/operate`

### Request Example

```json
{
  "opc_id": "opc_demo",
  "operation": "build_product",
  "proposal_title": "Product sprint",
  "proposal_summary": "Improve the prototype with user-facing polish.",
  "execution_plan": "Ship the next iteration, collect feedback, and fix conversion blockers.",
  "evidence": "Two pilot users requested these fixes."
}
```

### Request JSON Schema

```json
{
  "type": "object",
  "required": ["opc_id", "operation", "proposal_title", "proposal_summary", "execution_plan"],
  "properties": {
    "opc_id": { "type": "string", "minLength": 1 },
    "operation": {
      "type": "string",
      "enum": [
        "build_product",
        "market_campaign",
        "hire_team",
        "monetize",
        "governance",
        "expand_market",
        "improve_profitability",
        "prepare_audit",
        "roadshow",
        "cap_table_cleanup"
      ]
    },
    "proposal_title": { "type": "string", "minLength": 1, "maxLength": 40 },
    "proposal_summary": { "type": "string", "minLength": 12 },
    "execution_plan": { "type": "string", "minLength": 12 },
    "evidence": { "type": "string" }
  },
  "additionalProperties": false
}
```

## Challenge OPC

`POST /api/assistant/opc/challenge`

### Request JSON Schema

```json
{
  "type": "object",
  "required": ["opc_id", "proposal_title", "proposal_summary", "execution_plan", "evidence"],
  "properties": {
    "opc_id": { "type": "string", "minLength": 1 },
    "proposal_title": { "type": "string", "minLength": 1, "maxLength": 40 },
    "proposal_summary": { "type": "string", "minLength": 12 },
    "execution_plan": { "type": "string", "minLength": 12 },
    "evidence": { "type": "string", "minLength": 8 }
  },
  "additionalProperties": false
}
```

### Failure Example

```json
{
  "type": "https://openmarket.local/problems/opc-challenge-failed",
  "title": "OPC challenge failed",
  "status": 409,
  "error_code": "OPC_CHALLENGE_FAILED",
  "challenge_report": {},
  "agent_feedback": {
    "reason": "Computed challenge score 54/58 with demand 1000000/3000000.",
    "reviewer_comments": [],
    "submission_gaps": [],
    "evidence_suggestions": [],
    "next_suggested_action": "Use GET /api/assistant/opc/actions to choose an operation that improves current weak spots, then challenge again."
  }
}
```

### Failure JSON Schema

```json
{
  "type": "object",
  "required": ["type", "title", "status", "error_code", "agent_feedback"],
  "properties": {
    "type": { "type": "string" },
    "title": { "type": "string" },
    "status": { "type": "integer", "enum": [400, 409] },
    "error_code": {
      "type": "string",
      "enum": [
        "OPC_CREATE_REJECTED",
        "OPC_OPERATION_REJECTED",
        "OPC_CHALLENGE_REJECTED",
        "OPC_CHALLENGE_FAILED",
        "OPC_PUSH_TO_PRE_IPO_REJECTED"
      ]
    },
    "agent_feedback": { "type": "object" }
  }
}
```

## Push To Pre-IPO

`POST /api/assistant/opc/push-to-pre-ipo`

### Request Example

```json
{
  "opc_id": "opc_demo"
}
```

### Request JSON Schema

```json
{
  "type": "object",
  "required": ["opc_id"],
  "properties": {
    "opc_id": { "type": "string", "minLength": 1 }
  },
  "additionalProperties": false
}
```

### Success Example

```json
{
  "success": true,
  "domain": "opc",
  "message": "OPC exported into the stock listing pool."
}
```
