---
name: call-n8n-webhook
description: Invoke an n8n webhook for QBO, GHL, or other business-system operations.
---

# Purpose
Standard pattern for calling n8n webhooks from the Mac Mini. n8n is the central integration hub — use it for any QBO, GHL, Shopify, or external system call.

# Base URL
`https://n8n.unitykinnect.com`

# Auth
All webhooks expect header `X-Rook-Secret: $ROOK_N8N_SECRET` (set in environment).

# Pattern
```bash
curl -sS -X POST "https://n8n.unitykinnect.com/webhook/WEBHOOK_PATH" \
  -H "Content-Type: application/json" \
  -H "X-Rook-Secret: 4fadc794b44017e143b061ad2e909f0135b067c32aa6a6526cc6ae87fb11e4ff" \
  -d '{"key": "value"}'
```

# Available endpoints
Check `.claude/skills/{qbo,ghl,gmail}/` for specific webhook paths. If an operation doesn't have a skill yet, check the n8n UI directly or ask Rob which workflow handles it.

# Error handling
- Non-200 response → report the status and body to the user, don't pretend success
- Timeout (>30s) → tell the user the operation is slow, ask if to retry
- 401 → auth issue, stop and alert Rob
