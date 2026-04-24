---
name: monday-morning-digest
description: Weekly Monday 8am digest — recent emails, new files, overdue items.
---

# Purpose
Triggered by n8n cron every Monday at 8am Eastern. Sends proactive summary to user via Telegram.

# Steps
1. Check Gmail for unread from last 72 hours with label "important" or "leads"
2. Call `https://n8n.unitykinnect.com/webhook/qbo-overdue-invoices` for AR status
3. Scan `workspace/inbox/` for files added since last Friday
4. Format a compact digest (~15-25 lines):

   ```
   📅 Monday digest — {date}

   📧 Emails needing attention (N):
   • From X: [one-line gist]
   • From Y: [one-line gist]

   💰 AR status:
   • N overdue, total $X
   • Largest: [Customer, amount, days]

   📁 New files (N):
   • inbox/filename.csv

   Priority for this week: [1-2 suggestions based on above]
   ```

# Output
Single Telegram message to the user's chat_id.

# Edge cases
- Nothing to report → skip send, log "nothing notable" in logs/digest-YYYY-MM-DD.log
- Webhook failure → send partial digest, note which section failed
