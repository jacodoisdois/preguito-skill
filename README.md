# preguito-skill

A Claude Code skill that teaches Claude about [preguito](https://github.com/jacodoisdois/preguito) — a lazy Git CLI with commit templates and shortcode expansion.

## Install

### Via skills CLI (recommended)

```bash
npx skills add jacodoisdois/preguito-skill -g
```

### Manual

```bash
git clone https://github.com/jacodoisdois/preguito-skill \
  ~/.claude/skills/preguito-skill
```

## What This Skill Does

### `SKILL.md` — Core knowledge (always active in preguito projects)

Teaches Claude the full `guito c` argument syntax, template rendering rules, all default shortcodes, and every guito command. When Claude detects a `.preguitorc` file, it will automatically:

- Use `guito c` instead of `git commit`
- Use `guito p` instead of `git push`
- Read your config to determine the correct shortcodes and card ID format

### `/guito-commit` — Interactive commit command

Run `/guito-commit [card_id] "description"` for a guided commit session:

1. Reads your `.preguitorc` config
2. Suggests the appropriate type shortcode
3. Shows a dry-run of the generated commit message
4. Executes after confirmation
5. Optionally pushes

### `rules/` — Auto-applied preferences

When `.preguitorc` or `.preguitorc.json` is detected in the project, Claude automatically prefers `guito` commands over raw `git` equivalents.

## Example Interactions

After installing, in a preguito project:

```
You: commit these changes, it's a fix for the login bug, card 99
Claude: reads .preguitorc → guito c 99 x "fix login bug" -d
        → [99] fix: fix login bug
        Run this commit? [y/n/edit]
```

```
You: /guito-commit 42 "add payment integration"
Claude: reads config, suggests feat → guito c 42 f "add payment integration" -d
        → [42] feat: add payment integration
        Run this commit? [y/n/edit]
```

## Requirements

- [preguito](https://www.npmjs.com/package/preguito) installed (`npm install -g preguito`)
- Claude Code with skills support

## License

MIT
