---
name: customer-incident-note
description: "The note includes the approved impact sentence and does not include internal hostnames. Use when writing a customer incident email or a public incident note."
license: MIT
---

# Customer incident note

The approved impact sentence appears. Internal names are banned.

This is for People writing an incident note a customer will read. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the impact sentence you already approved and the internal names that must stay out.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "impact": "Checkout was down for 20 minutes.",
  "internal_names": [
    "db-prod-3",
    "10.0.0.8"
  ],
  "note": "Checkout was down for 20 minutes. We have recovered."
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the note.

Ask: Ship it, or change it?
