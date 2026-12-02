# tool-allow-list

People planning an agent run before it touches a tool.

The tool is on the allow list. The input is named in the step.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/tool-allow-list
```

Manual:

```bash
cp -r skills/tool-allow-list ~/.claude/skills/tool-allow-list
```

## Command

```bash
python skills/tool-allow-list/scripts/check.py check skills/tool-allow-list/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
