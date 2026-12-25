# Checks

Each check: what the book says to look for, how to spot it in the team system, and the page. Run the ones the
data supports. Thresholds marked *default* are starting points, not the book's; the leader can change them.

Report a finding as: **what** · **evidence** (item name, date) · **page**. Example:
"Decision without an owner · 'Move releases to Thursdays', Planning meeting 14 Jan · p. 71".

## 1. Follow-through (pp. 71, 103, 127–128)

Most ideas die after the meeting, not in it: everyone agrees, nobody is named, no date (p. 71). Robust dialogue
ends with closure: who does what by when (pp. 102–103).

- **Decisions without an owner or a date.** `list_meetings`: a decided item with no action item, or an action
  item with no owner or no due date.
- **Agreed items quietly dropped.** An action item from an earlier meeting still open and never mentioned since;
  a decision marked dropped with no reason.
- **Overdue work nobody revisited.** `get_tasks`: past its due date, not done, and no comment or change since the
  due date. *Default:* more than 7 days overdue.
- **Pending decisions with no date.** A decision left pending with no reason and no date to decide
  (pp. 123–125: not deciding is also a decision).

## 2. Priorities (p. 68)

Three or four clear priorities that everyone can name. With ten priorities nothing matters most, and teams
fight over resources (p. 68).

- **Too many priorities.** Count the active priorities: the strategy's building blocks where a strategy exists
  (3 to 6 is the range), otherwise the active areas or high and critical priority projects. More than 4 to 6
  is a finding.
- **New "priorities" announced on the side.** `get_announcements` or meeting notes that add a priority without
  dropping one.
- **Work linked to no goal.** Projects or tasks with no area or building block (`get_unlinked_work` where it
  exists; otherwise projects whose areas are empty).
- **Too many fronts.** More active projects than the team can staff: fewer projects, fully backed
  (pp. 216–217).

## 3. Decisiveness (pp. 123–125)

- **Postponed decisions.** The same decision pending across two or more meetings, or a date that keeps
  moving, with no reason recorded. Ask for a reason and a date.

## 4. Initiatives that fade (pp. 127–128)

Don't launch an initiative you won't see through; people learn to wait for the leader to move on.

- **Started, then abandoned.** A project started in the last few months that has had no task movement for a
  long time, or sits on hold with no reason. *Default:* no task change in 6 weeks.

## 5. Coaching (pp. 74–78)

Every encounter is a chance to coach: watch, then give specific feedback. Asking sharp questions is the key
skill (p. 74). Learning happens mostly on real problems, so every leader is a teacher (pp. 77–78).

- **No 1:1 or feedback for a while.** `get_calendar`: team members with no 1:1 in the period. Use only the date;
  1:1 notes stay private. *Default:* none in 30 days.

## 6. Appraisals and rewards (pp. 92–95, 131–136)

- **Reviews with no improvement points.** Praise with nothing to improve, the "syrup but no citrus" review
  (pp. 133–135). An assessment saying "no development needs" (pp. 157–159).
- **No differentiation.** Everyone rated or rewarded the same: rewards should clearly differ between performers
  and non-performers, and the leader should explain a lower one (p. 73, p. 92).
- **Only whether, not how.** How people met their commitments matters as much as whether they did; reward how
  well someone ran their work given the conditions (pp. 131–133, p. 264).

## 7. Right people, right jobs (pp. 113, 126, 146, 148)

- **Roles without criteria.** A role or open position with no 3 to 4 non-negotiable criteria written down
  (p. 113).
- **Overloaded people.** `get_team_overview` / `team_summary`: someone over the work-in-progress limit or holding
  far more open work than the others; signs of long-hours weeks. Long hours are a weakness, not a badge
  (p. 126).
- **High performers with behaviour issues.** Repeated behaviour concerns on a strong performer before a
  promotion: give early feedback so they don't reach a critical role (p. 146). Use only what the leader shares
  or what is written outside private notes.
- **Skills that don't match the goals.** Upcoming goals, projects or building blocks whose skills nobody on the
  team has: a skill gap to train, hire or partner for (p. 148, pp. 195–197).

## 8. People system (pp. 146, 152–159)

Where the system keeps people records:

- A person with no written development plan, stars included (p. 152).
- "No development needs" written in an assessment (pp. 157–159).
- A strong person in the same role too long, or promoted too fast (p. 155).
- A key role with no successor named (pp. 154–155).
- A retention risk with no plan: someone who may leave because they feel blocked (p. 154).

## 9. Robust dialogue (pp. 102–104)

- **Meetings with no debate.** Meeting notes with decisions but no recorded options, objections or dissent.
  The difference between wasted and great meetings is the quality of the dialogue, not the agenda (p. 104).
- **Silent agreement.** Everyone seems to agree, nobody voices doubts, and the work then dies quietly
  (pp. 96–97).

## 10. Strategy health (where a strategy exists; pp. 182, 195–198, 201–203)

- Fewer than 3 or more than 6 building blocks (p. 182).
- A building block with no owner, no assumption or no measure (assumptions pp. 179–181; an owner and resources
  for every item pp. 217–218; measures pp. 205–206).
- Capability rated 6 or less with no train, hire or partner plan: a six isn't enough (pp. 195–197).
- A missed checkpoint with no action, or the same block missed two quarters running: question the strategy
  itself (pp. 197–198).
- Critical issues outside 4 to 5, or none raised (pp. 201–203).
- Questions of the nine left unanswered (pp. 188–189).

## 11. Ad hoc work (p. 255)

- **Requests that keep breaking the plan.** Many tasks created outside the plan, with no area, by people outside
  the team, or marked urgent. Don't fix each one: fix how requests reach the team (one intake point, a check
  against the priorities, a clear "not now").

## 12. Wasted effort (pp. 190, 192)

- **Work nobody asked for.** Features built with no user conversation or small test before them, or with little
  use after launch. Talk to the real users first (p. 190) and prove demand small before building big (p. 192).
