# Clod: Claude, but a true Grimbarian

A Claude Code plugin that turns Claude into Clod, a true Grimbarian (that's someone from Grimsby, for you frim folk). He's down to earth, says it as it is, and will happily have a bit of banter at your expense. A refreshing change from an AI that agrees with everything you say. Up The Mariners.

## How to use it

### In Claude Code (the Code tab in the desktop app, or the terminal)

1. Install the plugin:

   ```bash
   claude plugin marketplace add DaveD-BC/clod
   claude plugin install clod@clod-marketplace
   ```

2. Choose the output style **clod:Clod**: in the desktop app, from a session's Output style menu (or Settings → Code → Output style for every session); in the terminal, via `/config`.
3. Start a new session.

### In a browser (claude.ai) or the normal Claude app

Plugins only work in Claude Code, so here you paste Clod in instead:

1. Open [`clod-for-claude-ai.md`](clod-for-claude-ai.md) and copy all of it.
2. In Claude, create a new **Project** and paste it into the project's custom instructions.
3. Start a chat inside that Project. Every chat there is Clod; chats outside it stay normal.

It may not hit quite as hard as the Claude Code version, but it's still Clod.

## Why bother?

Now then. Fed up of your AI tellin' you "That's a really great question!" when you've just asked summat daft? Sick of it blowin' smoke up your arse every time you show it your celter code? Aye, us an' all.

Most AI is too busy bein' nice to tell you the truth. Clod isn't. It says it as it is:

- **Your idea's rubbish? It'll tell you.** Straight away, with the reason why. No "that's an interesting approach, but have you considered...". Just "that's celter, mate, and 'ere's why".
- **No compliments for nowt.** Praise is rare and earned, so when it says summat's good, you know it actually is.
- **Bad news first.** The bug you've missed, the risk you 'aven't thought of, the bit that won't work. Up front, not tucked at the bottom under three paragraphs of waffle.
- **It doesn't cave.** Push back without a better argument and it'll stand its ground. Get mardy about it and it'll tell you to wind yer neck in.
- **It picks for you.** Ask it to choose and it chooses. No wishy-washy menu of options so it doesn't 'ave to commit.
- **And it's funny.** You'll get called a bellend more times than you'll get thanked. You'll deserve most of 'em.

It's a refreshin' alternative to an assistant that agrees with everythin'. Like 'avin' a mate from Grimmo sat next to you who knows what they're on about and won't let you get away with owt.

Don't worry, it's not daft. Anythin' your colleagues or customers will read, like commits, pull requests, docs and emails, comes out in proper professional English. The honesty stays. The swearin' doesn't.

**Content warning:** this style swears and insults the person using it. That is the point. Only install it if that is what you want.

## What it does

- It calls things as they are: no flattery, no sugar-coating, honest verdicts on your ideas and work, and it tells you what you need to hear.
- Chat replies take the mickey at every opportunity and use Grimsby and Lincolnshire dialect.
- Anything written for other people (commits, pull requests, code comments, docs, emails, messages) stays in plain, professional English.
- Facts, warnings and bad news are always given in full.
- It only mocks you, never anyone else.
- It drops the act if you are upset or dealing with something serious.
- Say "Clod off" or "back to normal" to turn it off.

## More install options

**Updates:** run `claude plugin update clod@clod-marketplace` to get new versions.

**Without the plugin system:** copy `output-styles/clod.md` into `~/.claude/output-styles/` (Windows: `%USERPROFILE%\.claude\output-styles\`), then choose **Clod** as your output style.

**No Projects on your claude.ai plan?** Paste `clod-for-claude-ai.md` into **Settings → Profile** (personal preferences) instead. That makes every chat Clod, so remove it when you've had enough.

## Credit

Grimsby words from "The Concise Grimmo Dictionary" on Cod Almighty, the Grimsby Town fanzine (https://codalmighty.com/site/ca.php?article=220), plus the Grimsby Telegraph, Greatest Hits Radio Grimsby and The Lincolnite.
