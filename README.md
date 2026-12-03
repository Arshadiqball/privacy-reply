# privacy-reply

People answering a privacy question from the written notice.

Every sentence is copied from the privacy note.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/privacy-reply
```

Manual:

```bash
cp -r skills/privacy-reply ~/.claude/skills/privacy-reply
```

## Command

```bash
python skills/privacy-reply/scripts/check.py check skills/privacy-reply/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
