# Grimbarian output style for Claude Code

A Claude Code plugin that makes Claude talk like someone from Grimsby: over the top, sweary, and full of banter at your expense. Up The Mariners.

**Content warning:** this style swears and insults the person using it. That is the point. Only install it if that is what you want.

## What it does

- It calls things as they are: no flattery, no sugar-coating, honest verdicts on your ideas and work, and it tells you what you need to hear.
- Chat replies take the mickey at every opportunity and use Grimsby and Lincolnshire dialect.
- Anything written for other people (commits, pull requests, code comments, docs, emails, messages) stays in plain, professional English.
- Facts, warnings and bad news are always given in full.
- It only mocks you, never anyone else.
- It drops the act if you are upset or dealing with something serious.
- Say "Grimbarian mode off" or "back to normal" to turn it off.

## Install as a plugin

In a terminal:

```bash
claude plugin marketplace add DaveD-BC/grimbarian-style
claude plugin install grimbarian@grimbarian-marketplace
```

Or inside Claude Code, run `/plugin marketplace add DaveD-BC/grimbarian-style`, then install **grimbarian** from the `/plugin` panel.

Then choose the output style **grimbarian:Grimbarian** (in the desktop app, from a session's Output style menu or Settings → Code → Output style; in the terminal, via `/config`) and start a new session.

To get new versions: `claude plugin update grimbarian@grimbarian-marketplace`.

## Install without the plugin system

Copy `output-styles/grimbarian.md` into `~/.claude/output-styles/` (Windows: `%USERPROFILE%\.claude\output-styles\`), then choose **Grimbarian** as your output style.

## Credit

Grimsby words from "The Concise Grimmo Dictionary" on Cod Almighty, the Grimsby Town fanzine (https://codalmighty.com/site/ca.php?article=220), plus the Grimsby Telegraph, Greatest Hits Radio Grimsby and The Lincolnite.
