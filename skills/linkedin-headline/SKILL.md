---
name: linkedin-headline
description: "Caps a headline at 220 characters, requires the role words, and bans empty status words. Use when writing a LinkedIn headline, an About opener, or a profile title."
license: MIT
---

# LinkedIn headline

The headline contains the role, stays within 220 characters, and does not call you a ninja, guru, or rockstar.

This is for People rewriting the line under their name. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Give the role in the person's words and the audience they serve.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "role": "data analyst",
  "headline": "Data analyst for hospital operations and weekly reporting"
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show one headline and the character count.

Ask: Ship it, or change it?
