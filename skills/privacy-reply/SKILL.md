---
name: privacy-reply
description: "Copies sentences from the privacy note. Use when replying to a privacy question, a data ask, or a notice question."
license: MIT
---

# Privacy reply

Every sentence is copied from the privacy note.

This is for People answering a privacy question from the written notice. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the notice. Copy the sentences that apply.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "notice": "We keep invoices for 7 years. We do not sell contact lists.",
  "lines": [
    "We keep invoices for 7 years",
    "We do not sell contact lists"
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

Show the sentences. This is not legal advice.

Ask: Ship it, or change it?
