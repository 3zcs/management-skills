# Reviewing the strategy and operating plan in the team system

Use this when your team system has a strategy and operating plan module (a reference spec is in `docs/strategy-plan-feature-spec.md` of this repo). Tool names below are the suggested ones; use the real names from this installation's data map.

## When to run
- User asks: "review my strategy", "how is the plan going?", "prep the quarterly review", "write my quarterly report / weekly update".
- At the start and end of each quarter.
- As part of the "what are we missing today?" audit (pick only the top findings).

## Data to pull
`strategy_get` → blocks, measures, critical issues, nine-question answers.
`plan_get` → checkpoints per quarter, plan B, capacity.
`work_unlinked` → projects/tasks not linked to any block.
`strategy_changes(since: last review)` → edits, new priorities, abandoned items.
`review_list` → last review's follow-ups.

## A. Strategy review (the one-pager)

Check, in this order, and report only what fails:

| Check | Fails when | Book |
|---|---|---|
| Size | < 3 or > 6 building blocks | p. 182 |
| Clarity | `explain_check` false, or where-now / where-going empty or vague | pp. 184–185 |
| Assumptions | Block with no assumption or no backup | pp. 179–181 (AT&T) |
| Owners | Block with no owner | pp. 185–187 |
| Measures | Block with no measure, or measure with no baseline/target | pp. 205–206 |
| Capability | `capability_score` ≤ 6 with no train/hire/partner plan | pp. 195–197, 220 |
| Balance | All blocks multi-year, nothing paying off this quarter ("bathtub") | pp. 198–200 |
| Focus | Too many fronts; more blocks than the team's capacity can fund ("fund 2 of 4") | pp. 213–217 |
| Critical issues | Fewer than 4, none raised by team members, or "unmentionables" missing (e.g. wasted effort) | pp. 201–203 |
| Customers | Block's value never checked with real users | pp. 190–192 |
| Nine questions | Any of the nine left blank | pp. 188–205 |

Then run the **challenge questions** on the 2 weakest blocks: "What are we assuming?" and "What could go wrong, and what's our backup?"

## B. Operating plan review (quarterly)

| Check | Fails when | Book |
|---|---|---|
| Route | A block has no planned checkpoint for the coming quarter | pp. 226–227 |
| Planned vs delivered | Delivered empty after the quarter ended | p. 244 |
| Gaps | Missed or at-risk checkpoint with no gap reason or no action (owner + date) | pp. 253–254 |
| Repeated miss | Same block missed 2 quarters in a row → raise "question the strategy" | pp. 197–198 |
| Hope-based | Plan relies on a late-year jump with no stated cause ("why a Q4 spike?") | pp. 238, 258–259 |
| Plan B | No plan B for the weakest assumptions | p. 257 |
| Capacity | Capacity allocated doesn't match the blocks' plans; one person on too many blocks | pp. 234–236, 126 |
| Linked work | Large share of tasks/projects not linked to any block (ad hoc creep) | p. 68, p. 255 |
| Silent change | New block/priority added mid-period without saying what it replaces; blocks quietly dropped | pp. 128, 68 |
| Follow-ups | Last review's follow-ups not done | pp. 71, 103 |

Coaching stance for a miss (pp. 258–262): "Assume you don't catch up. What do we do now?" Trim early, let the user of the work choose what stays, give back on recovery.

## C. Output formats

**Review findings** (max 5):
```
⚠ <title>
Evidence: <block / checkpoint / dates from the system>
Why: <one line> (Execution p. <n>)
Action: <one action> — owner: <name>, by: <date>
```
Plus one line on what's working.

**Quarterly report** (from `report_quarterly`), for the boss:
```
Q<n> | Building block | Planned | Delivered | Why the gap | Action (owner, date)
```
Add 2–3 lines of plain summary: wins, biggest gap, the one decision needed from the boss.

**Follow-ups to save** (via `review_create`): bullets of decision + owner + date. Ask the user before writing to the system.

## Rules
- Read-only by default. Write (checkpoint updates, review records) only after the user confirms.
- Separate book ideas from your suggestions.
- Respect permissions: team members see the strategy and their own checkpoints, nothing owner-only.
