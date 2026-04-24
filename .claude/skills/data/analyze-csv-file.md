---
name: analyze-csv-file
description: Quick exploratory analysis of any CSV the user drops in workspace/inbox.
---

# Purpose
User drops a CSV and says "analyze this" or "what's in this file" or asks a specific question about it.

# Steps
1. Locate file. Default search: `workspace/inbox/` for most recent `.csv`. If user mentions a name, match that.
2. Run a quick Python probe:
```python
   import pandas as pd
   df = pd.read_csv(PATH)
   print(df.shape)
   print(df.dtypes)
   print(df.head())
   print(df.describe(include='all'))
```
3. Summarize in chat: row count, column names, date range if any, any obvious anomalies
4. If user asked a specific question, answer it with follow-up pandas ops
5. Save detailed output to `workspace/outbox/{filename}-analysis.md` if analysis is non-trivial

# Outputs
Short chat summary. File only if user asks for detail or analysis is >10 findings.

# Edge cases
- File isn't actually CSV (Excel, TSV) → detect and switch loader
- Encoding errors → try latin-1 as fallback
- Huge file (>500MB) → chunk read and warn user

# After completing
If the CSV shape/content matches a recurring pattern (e.g. same inventory export every week), write a more specific skill.
