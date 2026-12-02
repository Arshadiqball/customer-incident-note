# customer-incident-note

People writing an incident note a customer will read.

The approved impact sentence appears. Internal names are banned.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/customer-incident-note
```

Manual:

```bash
cp -r skills/customer-incident-note ~/.claude/skills/customer-incident-note
```

## Command

```bash
python skills/customer-incident-note/scripts/check.py check skills/customer-incident-note/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
