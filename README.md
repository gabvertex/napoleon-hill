# Napoleon Hill Skill

An agent skill that turns Napoleon Hill's ideas about goals, persistence and drifting into routines an AI agent can run inside your own productivity app: a written aim, dated tasks, a daily check and a weekly review.

It works with any agent that supports skills (Claude Code, Cursor, Codex and others). Connect the agent to Notion, Todoist, Google Calendar or a similar app and it saves the results there. Without a connected app, it gives you text to paste.

## Install

```bash
npx skills add gabrieleforestieri0912-lab/Napoleon-Hill-Skill
```

To install it by hand, copy `skills/napoleon-hill` into your agent's skills folder, for example `~/.claude/skills/` for Claude Code.

## Use

- "Help me turn this goal into a definite aim and save it in Notion"
- "What should I do today for my aim?"
- "Run my weekly review from my Todoist tasks"
- "My launch failed, help me make a new plan"
- "I keep postponing this. Do a drift check"

The agent shows you what it will create, and where, before the first time it writes in your app.

## What it covers

| Routine | Idea it comes from | Book |
|---|---|---|
| 1. Define the aim | Exact amount, deadline, what you give in exchange, written statement | Think and Grow Rich |
| 2. Build the plan | Organised planning, specialised knowledge | Think and Grow Rich |
| 3. Daily | Reading the statement morning and evening | Think and Grow Rich |
| 4. Weekly review | The seven principles | Outwitting the Devil |
| 5. Setback | Temporary defeat is not failure | Both |
| 6. Drift check | Drifting and the six basic fears | Both |
| 7. Decision | Decide promptly, change slowly | Think and Grow Rich |
| 8. Mastermind | Coordinated effort between people | Both |

The number checks, the time limits, the drift signals and the safety rules are additions made for this skill.

## What it leaves out

Hill mixed practical advice with claims that have no evidence behind them, such as thoughts attracting money through vibrations. The skill does not use them, promises no results, and does not blame people for poverty or illness. It is not financial, medical or psychological advice.

## Credits

Based on personal study notes on two books by Napoleon Hill: *Think and Grow Rich* and *Outwitting the Devil*. The text here is original and contains no excerpts. This project is not affiliated with or endorsed by the Napoleon Hill Foundation or the publishers.

## License

[MIT](LICENSE)
