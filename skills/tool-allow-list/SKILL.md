---
name: tool-allow-list
description: "Every step names a tool from the allow list and the input it will use. Use when writing a tool plan, an agent run, or a function-call outline."
license: MIT
---

# Tool allow list

The tool is on the allow list. The input is named in the step.

This is for People planning an agent run before it touches a tool. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

List the tools this run is allowed to call.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "allowed_tools": [
    "search",
    "read"
  ],
  "steps": [
    {
      "tool": "search",
      "input": "invoice total policy"
    },
    {
      "tool": "read",
      "input": "docs/invoice.md"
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

Show the steps. Do not run them from here.

Ask: Ship it, or change it?
