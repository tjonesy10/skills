---
name: ludicrously-ambitious
description: >-
  Use when the user wants the most extreme version of a goal: it reframes the
  goal from first principles, runs a portfolio of moonshot approaches in
  parallel, judges them with outside tournaments, and makes itself better after
  every run.
---
# Ludicrously ambitious

This is maximally-ambitious applied to itself. That skill sees one goal through to a 10x result. This one is a system that gets better with each goal. It finds the physical limit of what's possible, runs many approaches at once, keeps the winners, and rewrites its own recipe from the evidence.

What the self-application found:
- **Summit:** asking "and then what?" three times went from "do one 10x thing" to "keep doing impossible things" to "become a person and team for whom the impossible is routine". The real goal is to keep raising the user's ceiling.
- **Commander's intent:** every run should both reach for the outer limit on this goal and leave the user, their tools, and this skill measurably more capable for the next one.
- **Unreasonable target:** maximally-ambitious aims for 10x. This aims for the physical or theoretical limit, then works backward to see how close you can get.
- **Crew it was missing:** first-principles engineering, Apollo-style program management, evolutionary search, venture portfolio thinking, chess-engine search, Amazon-style working backward, Formula 1 pit crews for cycle time, and forecasters for calibration.

## 1. Find the limit (first principles)
1. Ask "and then what?" until you reach the user's real goal. Write the commander's intent as the end state and why it matters.
2. Strip the goal to its physics. Ask what the true limits are: time, energy, information, money, attention, or law.
3. **Compare cost to the limit.** Measure the floor with real tools before you forecast. Time the parts that can't be removed, such as one round trip, one write, or framework overhead, rather than guessing them. Then divide current cost or time by that measured floor. A big ratio is a big opportunity. A small one tells you early which targets can't be reached.
4. Set three targets: **floor** (2x, near certain), **moonshot** (10x), and **ludicrous** (near the limit). All three are real, measured targets.
5. **Write the future press release first.** Draft the announcement of the ludicrous version as if it had shipped, including its FAQ. Whatever it would claim becomes the spec.

## 2. Build a portfolio, not a plan
- Assume the payoffs follow a power law, where most bets fail and one or two pay for everything. Write five to ten approaches that differ in kind, not degree, such as a different mechanism, field, data source, or who does the work.
- For each approach, use the crew method from maximally-ambitious: specialists' methods and instruments, plus a red team role.
- Run the deeper-not-bigger prompt on each one:
  > I want a deeper version of this task, not a bigger one. Before rewriting it: (1) say what a top professional in this field would do here that I'm not asking for; (2) name the rawest material they would start from instead of what has already been digested for me; (3) name the specific methods and tools they would use; (4) say what, other than you or me, would show the result is right. Then rewrite my prompt to ask for exactly that.
- **Forecast each approach.** Give its probability of reaching floor, moonshot, and ludicrous, with reasons. When steps stack, forecast each one given the steps before it, because earlier fixes take away later fixes' gains.
- **Save the forecasts to a dated file**, such as `forecasts-YYYY-MM-DD.md`, next to the work. Include the baseline, the targets, the probabilities, and the date to score them, so they can be checked against what happens.
- Run a **pre-mortem** (it failed, so why?) and a **pre-parade** (it succeeded 100x, so what breaks first: capacity, approvals, cost, or attention?). Design for both.

## 3. Run a tournament
- **Always run at least one real pilot**, even a small one, before you deliver. A plan with no measured pilot isn't finished.
- Run several approaches at once as cheap, small pilots, using subagents, parallel threads, or arenas. Give each the same outside judge: a test, metric, benchmark, held-out data, or real user signal. Never let the model grade itself.
- **Prove the judge catches cheating.** Send at least one deliberate cheat through it, such as a cache keyed to the test inputs or a smaller dataset, and show that the judge rejects it.
- **Use two input mixes.** Report the headline result on two independent input mixes, and say which one matches real use. If they disagree, report both.
- **When the real system can't run here** (no engine, license, or access), do all three of these:
  1. Build a mirror of the logic in Python.
  2. Check the mirror against at least two independent sources, such as a library and plain math. Cross-checking catches bugs in the checker too.
  3. Hand the user a short paste-in checklist with exact expected numbers and spot values.

  Say plainly that the real system was untested.
- **Shorten the cycle.** The team that learns fastest wins, so measure the time for each try-and-measure round, record it in the forecast file, and cut it like an F1 pit crew. Build the harness, data access, and checks before scaling effort.
- **Search, then go deep.** Prune losers early, combine the strongest parts of the survivors, and add effort to the winners. Repeat until a winner is found or the limits are reached.
- **Produce new knowledge.** Reproduce the past with a simulation or model, find a signal nobody has, and prove it predicts on held-out data.
- Starting from raw material and real instruments is the default for every approach.

## 4. Compound
- **Score the forecasts.** Compare what was predicted with what happened, and track calibration over time.
- **Rewrite the recipe.** After each run, propose edits to this skill backed by that run's evidence, such as which steps paid off and which were theater. Apply them only with the user's yes.
- **Turn every win into a tool.** Save repeatable steps as skills, and propose routines or monitors, created only with the user's yes, so the gain keeps working without them.
- **Keep a ledger of things that once seemed impossible.** Record what the user didn't think possible and then did. Use it as precedent next time, since seeing something done is the strongest unlock.

## 5. Deliver
Keep the report short, with these parts:
1. **Intent and limit:** the real goal, the theoretical limit, and the cost-to-limit ratio.
2. **Targets:** floor, moonshot, and ludicrous, each with its forecast probability and the forecast file's path.
3. **Portfolio:** the approaches, each with its crew methods, outside judge, and kill criterion.
4. **Tournament results:** the pilot that ran, the winners and losers, what was learned, and the next raised target.
5. **Where it's not better:** always include the cases where the idea loses to, or only ties, the plain or existing way, and say why.
6. **What's needed:** access, data, budget, and approvals, with which are missing.
7. **Today's first move:** the cheapest pilot they can start now.
8. **Proposed self-upgrades:** edits to this skill and to their setup, waiting on their yes.

## Guardrails
Ambition raises the target, never the risk the user accepts. Keep their constraints on approvals, privacy, safety, legality, budget, and any pauses on scheduled work. Confirm before anything that sends, spends, deletes, deploys, schedules, or contacts people. Run pilots cheap and reversible first. Report honest measurements: a missed ludicrous target with a clean score beats an inflated success, because the forecasting and compounding steps depend on true numbers.

## Why it works
People aim where they believe they can land. Hard, specific goals beat "do your best" (Locke and Latham). Precedent unlocks performance, as with Bannister and the sub-two-hour marathon. Believing a problem is solvable helps solve it (Dantzig). Permission to fail frees up the best work (The Inner Game of Tennis, Linux as "just a hobby"). This skill adds a portfolio, so failure is expected and cheap, plus a ledger, so every success becomes precedent for the next one.
