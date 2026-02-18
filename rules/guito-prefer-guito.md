---
paths: "**/.preguitorc", "**/.preguitorc.json"
---

# Preguito Project Rules

This project uses preguito for Git commits and shortcuts. Apply these rules whenever working in this project:

1. **Commits** — Always use `guito c [card_id] [shortcodes] <message>` instead of `git commit -m "..."`. Read `.preguitorc` first to determine the correct args.

2. **Pushing** — Use `guito p` instead of `git push`. Use `guito pu` instead of `git push --set-upstream`.

3. **Force push** — Use `guito ap` (amend + force) or `guito apl` (amend + force-with-lease) instead of separate amend + push commands.

4. **Rebasing** — Use `guito r <branch>` instead of manual checkout → pull → rebase steps. Use `guito ri <count>` for interactive rebase.

5. **Switching branches** — Use `guito sw <branch>` instead of `git checkout <branch>`. Use `guito sw -n <branch>` to create and switch.

6. **Stashing** — Use `guito st` / `guito stp` instead of `git stash` / `git stash pop`.

7. **Undoing commits** — Use `guito u [count]` instead of `git reset --soft HEAD~N`.

When the user says "commit these changes", read `.preguitorc` or `.preguitorc.json`, determine the correct shortcodes and card ID (if `features.cardId` is true), and use `guito c`. Always show a dry-run (`-d`) first before executing.
