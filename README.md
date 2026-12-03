# Management Skills for AI Agents

Two [Agent Skills](https://agentskills.io/specification) that turn classic management books into working playbooks for AI agents (Pi, Claude Code, Codex, Cursor and other Agent Skills–compatible tools).

| Skill | Based on | Use it for |
|---|---|---|
| [`execution-coach`](skills/execution-coach/SKILL.md) | *Execution: The Discipline of Getting Things Done*, Larry Bossidy & Ram Charan | Performance reviews, one-page team strategy, one-year operating plan with quarterly checkpoints, 1-1s on critical issues, and auditing your team system ("what are we missing today?") |
| [`team-topologies-advisor`](skills/team-topologies-advisor/SKILL.md) | *Team Topologies* (2nd ed.), Matthew Skelton & Manuel Pais | Team interaction maps, cognitive-load checks, choosing interaction modes, async teams, shielding a team from shifting priorities, running a tooling team as a platform, SPACE-style 1-1s, weekly update to your boss |

They're written for **team leads and middle managers**, not CEOs: practical, short, and candid. Every recommendation cites the book page, and the skill's own suggestions are labelled as such.

## What makes them different

- **Workflows, not summaries.** Each skill routes a request to a concrete workflow (review prep, strategy draft, quarterly review, interaction map) with output templates.
- **Evidence + page rule.** Findings must cite evidence from your data and the book page.
- **Works with your team system.** `execution-coach` can audit meetings, tasks, goals and reviews over your system's API or MCP tools: missing owners and dates, too many priorities, abandoned initiatives, reviews with no development points.
- **Strategy & plan module spec.** [`docs/strategy-plan-feature-spec.md`](docs/strategy-plan-feature-spec.md) is a ready-to-hand spec for a coding agent to add a strategy/operating-plan module to your own team system, which the coach can then review.

## Install

With the [skills CLI](https://github.com/vercel-labs/skills):
```bash
npx skills add 3zcs/management-skills
```

Manually:
```bash
git clone https://github.com/3zcs/management-skills
# Pi
cp -R management-skills/skills/* ~/.pi/agent/skills/
# Claude Code (one level deep)
cp -R management-skills/skills/* ~/.claude/skills/
# Codex
cp -R management-skills/skills/* ~/.codex/skills/
```

## First use

1. Each skill has `references/user-context.md`, a short template. Fill it in, or let the agent ask you on first use.
2. Try:
   - `execution-coach`: "Prep my year-end review for a team member." · "Help me draft my team strategy on one page." · "What are we missing today?"
   - `team-topologies-advisor`: "Map my teams." · "My team feels overloaded." · "Draft my weekly update to my boss."

## Connect your team system (optional)

`execution-coach/references/coach-checks.md` lists checks in generic terms. To run them against real data, add a data map at the end of that file:
```
## Data map
| Data | Tool / endpoint | Key fields |
| Meeting notes | <tool> | decisions, owners, due dates |
| Tasks | <tool> | owner, status, due, linked goal |
| Goals / priorities | <tool> | ... |
| Team members / structure | <tool> | ... |
| Reviews / feedback | <tool> | ... |
```
Checks without data are skipped. Keep sensitive data (retention, succession, comparisons) restricted to managers, ideally enforced in the system's permissions, not just the prompt.

## Structure
```
skills/
  execution-coach/
    SKILL.md
    references/ people-process · strategy · strategy-plan-review · operations
                leader-behaviours · coach-checks · user-context (template)
  team-topologies-advisor/
    SKILL.md
    references/ model · playbooks · user-context (template)
docs/
  strategy-plan-feature-spec.md
```

## Notes

- Content is paraphrased from the books, with page numbers so you can go back to the source. Quotes are kept short. Buy the books; these skills are a companion, not a replacement.
- Not affiliated with the authors or publishers.
- Skills instruct your agent; review them before installing, as with any skill.
- Contributions welcome: open an issue or PR, especially for playbooks you've tested with your own teams.

## License

MIT © 2026 Abdulaziz Alawshan
