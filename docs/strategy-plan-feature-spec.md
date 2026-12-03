# Build prompt: "Strategy & Operating Plan" feature for the team-management system

> Hand this whole file to the software agent working on the user's team-management system.

## Your task

Add a **Strategy & Operating Plan** module to the existing team-management system. It lets the team lead keep a one-page team strategy, turn it into a one-year plan with quarterly checkpoints, link everyday work to it, and report "planned vs delivered". It must also be exposed over the system's API and MCP server so an AI coach (the `execution-coach` skill) can read it and review it.

Before writing code:
1. Explore the codebase: stack, data layer, existing entities (team members, projects, tasks, goals, meetings, notes, announcements, reviews), API style, MCP server, auth/permissions, UI patterns.
2. Reuse existing entities and conventions. Do not create a parallel "goals" concept if one exists; extend it or link to it.
3. Write a short plan (entities, endpoints, MCP tools, screens, migration) and show it to the user before building.

## Background (why it exists)

The method comes from *Execution* (Bossidy & Charan): a strategy fits on one page as 3–6 building blocks; each block rests on an assumption, has an owner, needs certain skills, and is proven by a few measures. The operating plan turns it into yearly targets and quarterly actions, and quarterly reviews compare planned vs delivered. Many teams work async, so everything must work in writing.

## Data model (adapt names to the codebase)

**Strategy** (one active per team per period; keep old versions)
- `period` (e.g. 2027), `status` (draft / in review / active / archived), `version`
- `where_now` (text), `where_going` (text)
- `cost_risks_adjust` (text)
- `explain_check` (bool: "can be explained in 20 minutes on one page")
- `created_by`, `updated_at`

**Building block** (3–6 per strategy; warn outside that range, don't block)
- `title` (the key move), `description`
- `assumption`, `if_wrong_backup`
- `owner` (team member)
- `skills_needed`, `capability_score` (1–10, how ready the team is), `capability_plan` (train / hire / partner)
- `horizon` (quarter / year / multi-year)
- links: projects, tasks, existing goals

**Measure** (1–3 per block)
- `name`, `unit`, `baseline`, `target`, `direction` (up/down), `source` (manual or computed from system data)

**Critical issue** (4–6 per strategy)
- `title`, `description`, `raised_by` (one or more members), `status` (open / addressed), `linked_block` (optional)

**Strategy questions checklist** (the nine questions; one answer each, can be short)
external environment · customers and markets · growth path and blockers · competition · can we execute · short vs long term · milestones · critical issues · value we deliver and how we prove it

**Operating plan** (one per strategy period)
- per block per quarter: **Checkpoint** = `quarter`, `planned` (text + target value per measure), `delivered` (text + actual value), `gap_reason`, `action` (text, owner, due date), `status` (on track / at risk / missed)
- **Plan B**: for the 2–3 weakest assumptions: `assumption`, `trigger` (how we'll know it failed), `response` (rough action)
- **Capacity**: people/time allocated per block per quarter (the team's "budget" is time and people)

**Review record** (strategy review or quarterly review)
- `type` (strategy review / quarterly review), `date`, `participants`
- `follow_ups`: bullet list of decision + owner + due date (no formal letters)
- `notes`

**Change log**: every edit to blocks, measures, checkpoints and priorities is logged (who, when, before/after). The coach uses this to spot abandoned initiatives and new "priorities" that replaced nothing.

## Screens

1. **Strategy one-pager**: where now / where going / blocks (cards with owner, assumption, measures, capability score) / critical issues / cost & risks. Printable/exportable as one page (PDF and Markdown).
2. **Block detail**: assumption + backup, measures with trend, linked projects and tasks, checkpoints by quarter.
3. **Operating plan grid**: rows = blocks, columns = Q1–Q4; each cell shows planned vs delivered and status colour.
4. **Quarterly review**: walk block by block, fill delivered / gap / action, capture follow-ups.
5. **Link work**: from any project or task, pick a building block. Show unlinked work clearly.

## Reports (generate, don't just display)

- **Quarterly report for the boss**: per block — planned, delivered, why the gap, action (owner, date). Plain table, exportable.
- **Weekly boss update** (draft text): top priorities status, done this week (with who), next week, blocked/needs, priority changes and what they replace.

## API and MCP tools

Expose read and write over the existing API, and add MCP tools (match the server's naming style). Suggested set:

| Tool | Does |
|---|---|
| `strategy_get(team, period?)` | Active strategy with blocks, measures, critical issues, questions |
| `strategy_upsert(...)` | Create or edit strategy fields (draft only unless owner) |
| `block_list(strategy_id)` / `block_upsert(...)` | Building blocks |
| `measure_update(measure_id, value, date)` | Record a measure value |
| `plan_get(strategy_id)` | Operating plan: checkpoints, plan B, capacity |
| `checkpoint_update(...)` | Fill delivered / gap / action / status |
| `review_create(...)` / `review_list(...)` | Review records with follow-ups |
| `work_unlinked(team)` | Projects/tasks not linked to any block |
| `strategy_changes(strategy_id, since)` | Change log entries |
| `report_quarterly(strategy_id, quarter)` | Quarterly report data |
| `report_weekly_update(team, week)` | Weekly update draft data |

Return clean JSON with ids, names, owners, dates and statuses so an agent can cite evidence ("Block 2 'Cut ad hoc work', Q1 checkpoint missed, no action recorded").

## Permissions

- Owner (team lead): full edit.
- Team members: read the strategy and plan; edit checkpoints/actions they own; add critical issues.
- Boss / HR: read-only on strategy, plan and reports.
- MCP tools respect the same permissions as the calling user. The agent acting for a team member must not see owner-only data elsewhere in the system (reviews, retention, succession).

## Validation and nudges (soft warnings, never hard blocks)

- Fewer than 3 or more than 6 blocks.
- Block without owner, assumption, or at least one measure.
- Capability score ≤ 6 with no capability plan.
- Checkpoint marked missed with no action, or action with no owner/date.
- Same block missed two quarters in a row → flag "question the strategy itself".
- More than 4 active top priorities.
- A new priority/block added mid-period without marking what it replaces.

## Acceptance criteria

- The team lead can create a strategy with 3–6 blocks, measures and critical issues, and export it as one page.
- Operating plan grid shows four quarters per block; quarterly review fills planned vs delivered.
- Any task/project can be linked to a block; unlinked work is listed.
- Quarterly report and weekly update drafts generate from data.
- All MCP tools above work and respect permissions (tested as owner and as a team member).
- Change log records edits.
- Existing features keep working; migration is reversible.

## Out of scope (for now)

Money budgets, company-wide strategy above the team, automatic measure computation beyond simple counts from existing data (leave a hook for it).
