# secret-log

People choosing fields a log line may include.

Every field is on the safe list.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/secret-log
```

Manual:

```bash
cp -r skills/secret-log ~/.claude/skills/secret-log
```

## Command

```bash
python skills/secret-log/scripts/check.py check skills/secret-log/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
