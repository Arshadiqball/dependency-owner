---
name: dependency-owner
description: "Every dependency has an owner on the roster and a date on or after today. Use when writing dependencies, blockers, or a waiting-on list."
license: MIT
---

# Dependency owner

Every dependency has an owner on the roster and a date on or after today.

This is for People naming who clears a blocker. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Name the dependency and who can clear it.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "roster": [
    "Sam",
    "Nia"
  ],
  "today": "2026-04-01",
  "items": [
    {
      "task": "Legal reads the export clause",
      "owner": "Sam",
      "due": "2026-04-03"
    }
  ]
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the owner and the date.

Ask: Ship it, or change it?
