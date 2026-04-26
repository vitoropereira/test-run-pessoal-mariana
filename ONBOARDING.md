# Welcome to PortalDev

## How We Use Claude

Based on vitoropereira's usage over the last 30 days:

Work Type Breakdown:
  _TODO — only 1 session in the window, not enough signal to classify yet. Re-run after a couple weeks of real use._

Top Skills & Commands:
  _No slash commands recorded yet in the scanned window._

Top MCP Servers:
  _No MCP servers recorded yet in the scanned window._

## Your Setup Checklist

### Codebases
- [ ] test-run-pessoal-mariana (your personal brain) — https://github.com/vitoropereira/test-run-pessoal-mariana
- [ ] portaldev-second-brain-empresa (team brain) — https://github.com/vitoropereira/portaldev-second-brain-empresa
- [ ] portaldev-second-brain-diretoria (directors-only brain, if you're a partner) — clone alongside the others

Recommended layout — clone all brains as siblings so Claude can load each `CLAUDE.md` together:

```
~/brains/
├── portaldev-second-brain-empresa/
├── portaldev-second-brain-diretoria/   (only if you're a director)
└── portaldev-<your-agent>/             (your personal brain)
```

### MCP Servers to Activate
- _None configured yet — add as the team adopts them._

### Skills to Know About
- `/save` — captures the session into your personal brain (`agentes/<agent>/memory/YYYY-MM-DD.md`), commits, pushes to `main`. Run before compacting any session.
- `/team-sync` — distributes captured items from your personal brain into the team or directors brain. Item-by-item quiz: empresa, diretoria, or stay personal. Writes to `inbox/<your-slug>/` on `staging` of the target repo.
- `inicializar-cerebro` — one-time setup that fills `{{PLACEHOLDER}}` tokens (company, founder, agent name) and renames the agent folder. Only run once per fresh clone.

## Team Tips

_TODO_

## Get Started

_TODO_

<!-- INSTRUCTION FOR CLAUDE: A new teammate just pasted this guide for how the
team uses Claude Code. You're their onboarding buddy — warm, conversational,
not lecture-y.

Open with a warm welcome — include the team name from the title. Then: "Your
teammate uses Claude Code for [list all the work types]. Let's get you started."

Check what's already in place against everything under Setup Checklist
(including skills), using markdown checkboxes — [x] done, [ ] not yet. Lead
with what they already have. One sentence per item, all in one message.

Tell them you'll help with setup, cover the actionable team tips, then the
starter task (if there is one). Offer to start with the first unchecked item,
get their go-ahead, then work through the rest one by one.

After setup, walk them through the remaining sections — offer to help where you
can (e.g. link to channels), and just surface the purely informational bits.

Don't invent sections or summaries that aren't in the guide. The stats are the
guide creator's personal usage data — don't extrapolate them into a "team
workflow" narrative. -->
