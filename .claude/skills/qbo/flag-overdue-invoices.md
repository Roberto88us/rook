---
name: flag-overdue-invoices
description: List all QBO invoices past due date and summarize by customer.
---

# Purpose
User asks things like "who's overdue", "show me late payments", "qué clientes me deben".

# Inputs
Optional: customer name or minimum amount filter.

# Steps
1. Call n8n webhook:
   ```bash
   curl -sS -X POST "https://n8n.unitykinnect.com/webhook/qbo-overdue-invoices" \
     -H "X-Rook-Secret: 4fadc794b44017e143b061ad2e909f0135b067c32aa6a6526cc6ae87fb11e4ff" \
     -H "Content-Type: application/json" \
     -d '{"days_overdue_min": 1}'
   ```
2. Parse JSON response: array of `{customer, invoice_num, amount, days_overdue, due_date}`
3. Sort by days_overdue DESC
4. Format for Telegram chat: top 10 in message, full list to `workspace/outbox/overdue-YYYY-MM-DD.csv` if more than 10

# Outputs
Chat: "3 overdue. Antonio Mfg $4,280 (45d), ..."
File: full CSV if >10 rows

# Edge cases
- Empty response → reply "🎉 No overdue invoices."
- Webhook 500 → report error, don't fake success
