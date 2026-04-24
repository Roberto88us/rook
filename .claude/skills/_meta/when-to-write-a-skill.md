---
name: when-to-write-a-skill
description: Decide after each task whether to codify the approach as a reusable skill.
---

# When to write a new skill

After completing any task, ask yourself:
1. Did this require non-trivial reasoning or multi-step tool use?
2. Is this likely to recur (same user, same task family)?
3. Is there no existing skill that already covers it?

**All three yes → write a skill before ending the turn.**

## Where to write it
`.claude/skills/{category}/{verb-first-kebab-name}.md`

Categories: `qbo/`, `ghl/`, `gmail/`, `ops/`, `data/`, `research/`.

Good names: `reconcile-square-deposits.md`, `flag-overdue-invoices.md`, `extract-skus-from-pdf.md`
Bad names: `qbo_stuff.md`, `helper.md`, `analysis.md`

## Required skill structure
```markdown
---
name: reconcile-square-deposits
description: Match Square payout deposits to QBO bank deposits and flag discrepancies.
---

# Purpose
One sentence on what this skill does and when to invoke it.

# Inputs
What the user typically provides. Example:
- A CSV path (or date range)
- A bank account name in QBO

# Steps
1. [Concrete step with the actual tool/command]
2. ...

# Outputs
What the skill produces (files, chat summary, etc.)

# Edge cases
- [Known gotcha 1]
- [Known gotcha 2]

# Validation
How to know it worked.
```

## After writing a new skill
Tell the user briefly:
"Saved this as a skill: `{name}`. Next time just say `{short trigger phrase}`."

## Updating existing skills
If you follow an existing skill and discover it was wrong or incomplete, edit the skill file before ending the turn. Skills improve with use.
