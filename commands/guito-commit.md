---
description: Craft and execute a guito commit from a description of your changes
argument-hint: [card_id] "<description of changes>"
allowed-tools: Read, Glob, Bash
---

# /guito-commit

Interactively craft and run a properly-formatted `guito c` commit based on your description of changes. Uses the project's `.preguitorc` to determine the template and shortcodes.

## Arguments

The user invoked this command with: $ARGUMENTS

## Instructions

### Step 1 — Read the project config

Check for `.preguitorc` or `.preguitorc.json` in the current directory:

```bash
cat .preguitorc 2>/dev/null || cat .preguitorc.json 2>/dev/null
```

If neither file exists, use the default config:
- `template`: `{{type}}: <message>`
- `features`: `{ cardId: false, type: true, environment: false }`
- `types`: f=feat, x=fix, c=chore, t=test, r=refactor, o=docs

### Step 2 — Parse the arguments

From `$ARGUMENTS`:
- If `features.cardId` is true → first token is the card ID
- Remaining text is the user's description of the change

If no arguments were given, ask: _"What did you change? (Include card ID if your config requires it)"_

### Step 3 — Determine the commit type

Based on the description, pick the most appropriate type shortcode from the config's `types` array.

Reasoning guide:
- New capability, endpoint, or user-facing behavior → **f** (feat)
- Something was broken and is now fixed → **x** (fix)
- Dependencies, config, tooling, no behavior change → **c** (chore)
- Adding or updating tests → **t** (test)
- Moving/renaming/splitting code without changing behavior → **r** (refactor)
- README, docs, comments only → **o** (docs)

Briefly explain your choice. If ambiguous, ask the user to confirm.

### Step 4 — Determine the environment (if applicable)

If `features.environment` is true, ask which environment this targets. Show the available environment shortcodes from the config's `environments` array.

Environment is always optional — if the user doesn't want to specify one, skip it.

### Step 5 — Build and dry-run

Construct the command based on features:

```
# features.cardId=true, features.type=true, features.environment=true
guito c <card_id> <type_key><env_key> "<message>" -d

# features.cardId=true, features.type=true, features.environment=false
guito c <card_id> <type_key> "<message>" -d

# features.cardId=false, features.type=true, features.environment=false (default)
guito c <type_key> "<message>" -d
```

Run it and show the user the rendered commit message output.

### Step 6 — Confirm and execute

Ask: _"Run this commit? [y/n/edit]"_

- **y** → run the same command without `-d`
- **n** → stop, no commit created
- **edit** → ask what to change (type, message, card ID) and repeat from step 3

### Step 7 — Offer to push

After a successful commit, ask: _"Push now? [y/n]"_
- **y** → run `guito p`
- **n** → done

## Error Handling

| Error | Action |
|-------|--------|
| `guito` not found | Inform: `npm install -g preguito` |
| Not in a git repo | Inform: `guito c` requires a git repository |
| No staged changes after commit | Note: `guito c` auto-stages by default. If using `-S`, run `git add` first |
| Unknown shortcode | Re-read config's `types` array and show valid options |
