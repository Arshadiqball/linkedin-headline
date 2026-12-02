# linkedin-headline

People rewriting the line under their name.

The headline contains the role, stays within 220 characters, and does not call you a ninja, guru, or rockstar.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/linkedin-headline
```

Manual:

```bash
cp -r skills/linkedin-headline ~/.claude/skills/linkedin-headline
```

## Command

```bash
python skills/linkedin-headline/scripts/check.py check skills/linkedin-headline/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
