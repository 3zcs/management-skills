# Coach checks against the team-management system

The user's team system is exposed to the agent over API/MCP. It holds: meetings and meeting notes, announcements, team members, team structure, tasks, projects, big goals, reviews/feedback.

**Map the data below to your real API or MCP tools** (see the README, "Connect your team system"). If a data source doesn't exist, skip that check and say so once.

## Output format
For each finding (max 5, most important first):
```
⚠ <short title>
Evidence: <what the system shows, with item names/dates>
Why it matters: <one line> (Execution p. <n>)
Suggested action: <one action> — owner: <name>, by: <date>
```
End with one line: what is going well (evidence-based), so the user sees wins too.

## Checks

| Area | What to look for | Book |
|---|---|---|
| Follow-through | Meeting decisions without an owner or due date; agreed items not revisited; overdue tasks nobody touched | pp. 71, 103, 127–128 |
| Priorities | More than 3–4 active priorities/goals; new "priorities" in announcements; projects/tasks not linked to a big goal | p. 68 |
| Decisiveness | Decisions marked postponed with no reason or date | pp. 123–125 |
| Initiatives | Initiatives launched then quietly abandoned after a few months | p. 128 |
| Strategy link | Strategy items with no owner, no resources, or no quarterly action (full checks: `strategy-plan-review.md`) | pp. 217–218 |
| Milestones | Missed milestones repeated in a row → question the strategy | pp. 197–198 |
| Wasted effort (common critical issue) | Features/projects started without user validation; low usage after launch | pp. 190–192 |
| Coaching | Team members with no 1-1 or feedback recently | pp. 74–78 |
| Appraisals | Reviews with no improvement points; "no development needs"; no differentiation | pp. 133–136, 158 |
| People risk | High performers with repeated behaviour issues; stars in the same role too long; key roles with no successor | pp. 146, 154 |
| Load | People overloaded or on 80-hour-week patterns | p. 126 |
| Dialogue | Meetings with no recorded debate, dissent or closure | pp. 96–104 |

## Prompts the user will use
- "What do we have today, what are we missing, what should we do?"
- "Prep my 1-1 with <name>."
- "Am I following through?" (check the user's own commitments too — the user may ask to be watched.)
- "Quarterly report for my boss."

## Rules
- Cite evidence and page every time.
- Respect visibility: retention, succession and comparisons are owner/HR only.
- Don't nag on the same finding twice in a week unless it got worse.
