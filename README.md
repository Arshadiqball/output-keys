# output-keys

People writing the JSON an agent must return.

Every key is on the answer schema.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/output-keys
```

Manual:

```bash
cp -r skills/output-keys ~/.claude/skills/output-keys
```

## Command

```bash
python skills/output-keys/scripts/check.py check skills/output-keys/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
