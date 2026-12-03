# Playbooks (from the user's reading notes)

## 1. Team interaction map
Output a table and, if the harness can render it, a Mermaid diagram:
```
| Team | Type | Talks to | Mode | Healthy? | Signal to watch |
```
```mermaid
graph LR
  A[Team A<br/>stream-aligned] -- X-as-a-Service --> P[Tooling<br/>platform]
  E[Enabling] -. facilitating .-> A
```
Then max 2 proposed changes.

## 2. Async / flexible-hours team (skill author's angle)
Pains: people don't know what others are doing; wins go unseen.
- Short written check-in at the start of each work session: done, next, blocked.
- One shared board; every task has an owner and status.
- Weekly wins post from the lead naming who did what.
- Celebrate big milestones right away.
- Write everything down; handover notes; two possible reviewers per item; clear ownership areas; maybe one short weekly sync.
Remote teams need ground rules on hours, response times and tone, not just tools (p. 55).

## 3. Shock absorber (priorities change from above)
- Batch priority changes; pass them to the team once or twice a week.
- Ask trade-off questions upward: "Should this replace X, or come after it?"
- Protect at least one piece of work so the team still finishes things.
- Propose a weekly priority check-in with the boss, framed as keeping the team on his top priorities.

## 4. Tooling team as a platform
- Run tooling like a product; other teams are customers.
- Clear Team API, shared roadmap, request/ticket intake, push to self-service.
- "Restaurant menu" of services instead of custom work for every request (EBSCO, pp. 189–190).
- Application inventory: list every tool and its owner first (p. 191).
- Dogfood: the team uses its own tools daily (p. 195).
- Golden path over mandates: make the preferred way the easiest (p. 196).
- 50/50: half supporting users, half improving the platform (Adidas, pp. 238–239).
- Measure time to first success for a new user (Trade Me, p. 235).

## 5. SPACE 1-1s (Forsgren, p. 194)
Light guide; first answers are a baseline before changing anything.
1. Satisfaction: "What do you enjoy here, and what drains you?"
2. Performance: "What work are you proudest of lately?"
3. Activity: "Where does most of your time actually go?"
4. Communication: "Who do you work with easily, and who's hard to reach?"
5. Efficiency & flow: "What blocks or interrupts you most?"

## 6. Measuring an enabling team (skill author's angle)
Agree a goal and a time box up front. Measure outcomes for the stream teams (e.g. faster deployments) plus learning shared. Missing the target isn't failure if real lessons were shared; failure is no goal, no time box, nothing learned.

## 8. Weekly update to the boss (skill author's plan)
Goal: keep the boss's priorities and the team's work in sync, and make wins visible upward. Send it on a fixed day, in writing (fits an async team).
```
Weekly update — <date>
Top priorities (3–4, same list every week unless agreed): <status per item>
Done this week: <wins, with who did them>
Next week: <planned>
Blocked / need from you: <decision or help, with a date>
Priority changes received: <what changed, and the trade-off: "replaces X" or "after X">
```
Rules: no new "priority" without saying what it replaces; numbers where possible ("planned X, delivered Y"). Pairs with execution-coach's quarterly report.

## 7. Before reorganising (Creditas, pp. 212–213)
Assess cognitive load first — team members **and** leaders — with conversations and a short survey. Warn the team that load may feel worse before it gets better.
