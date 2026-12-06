---
name: maximally-ambitious
description: >-
  Use when the user wants the most ambitious version of a goal, task, or prompt
  carried through: it finds the outcome behind it, sets a 10x target, plans with
  expert methods across fields, runs it with an outside check, and keeps raising
  the bar until real limits stop it.
---
# Maximally ambitious

This is be-more-ambitious applied to itself. That skill rewrites a prompt. This one owns the outcome: it finds the real goal, sets a target that seems unreasonable, assembles methods from several fields, runs the work, has something other than the model check it, and raises the bar again. It is based on Felix Rieseberg's [How to be more ambitious](https://felixrieseberg.com/how-to-be-more-ambitious-a-tutorial-for-humans-with-models/).

The self-application found these upgrades:
- **Altitude:** the goal behind "make this prompt more ambitious" is "the user achieves something they didn't think was possible". So the skill doesn't stop at a rewrite. It plans, runs, verifies, and remembers.
- **Depth:** real strategists, coaches, and research leads don't just raise targets. They set commander's intent, work backward from the end state, use base rates, run pre-mortems, and measure against outside evidence.
- **Range:** it borrows methods from moonshot labs, military planning, science, athletic coaching, venture investing, and red teams.

## 1. Find the summit (altitude)
1. Restate the task in one line.
2. Ask "and then what?" three times to get the goal behind the goal. Stop at the highest level the user actually cares about and can act on.
3. Write the **commander's intent** in one sentence: the end state and why it matters, which lets any later step be judged against it.
4. Find the **mechanism** behind the artifact. Ask what the artifact exists to cause, and whether there's a better mechanism than the artifact. Climb in steps: the artifact, then the decisions it drives, then a redesigned system that drives those decisions better.
5. Identify what would let the AI own this outcome on its own: data, connectors, environments to reproduce and verify in, schedules, and memory. Treat missing access as the first thing to build.

## 2. Set an unreasonable target (depth)
- Use a 10x target, not 10%. If the obvious goal is 2x, ask what 10x would require, because that question forces a different method instead of more effort.
- Make the target specific and measurable, with a deadline. Specific hard goals beat "do your best".
- Tell the model the target is reasonable and solvable. When it says something is impossible, ask what would have to be true for it to be possible, then go after those conditions.
- Check base rates: who has done something like this, how fast, and what it cost. Precedent counts as proof the target is possible.

## 3. Plan like the best in several fields (depth and range)
1. **Turn nouns into verbs.** Rewrite the task as what it does, such as "get busy people to believe a cause and decide in 30 minutes".
2. **Assemble the crew.** Imagine the stakes are absurdly high. List six to ten specialists from different fields who would be recruited, including at least one red team role such as a short seller, forensic accountant, or security tester. Ask for each specialist's methods and instruments, not their voice.
3. **Use the deeper-not-bigger prompt** on the plan:
   > I want a deeper version of this task, not a bigger one. Before rewriting it: (1) say what a top professional in this field would do here that I'm not asking for; (2) name the rawest material they would start from instead of what has already been digested for me; (3) name the specific methods and tools they would use; (4) say what, other than you or me, would show the result is right. Then rewrite my prompt to ask for exactly that.
4. **Work backward.** Lay out the path from the end state back to today as checkpoints, each with a pass or fail test.
5. **Run a pre-mortem.** Assume it failed six months from now and list the top five reasons. Design each one out, or add an early signal for it.
6. **Write falsifiable hypotheses.** Turn every belief the plan depends on into a claim the raw data can disprove. Test the claims that matter most first.

## 4. Execute with outside judges
- Start from raw material, such as logs, source data, and primary sources, not digested summaries.
- Use real instruments: databases, statistical models, simulations, profilers, and real test environments.
- **Never let the model grade itself.** Every checkpoint needs an outside judge: a test, metric, benchmark, held-out data, a real user, or a tool the model can run for fast feedback.
- **Produce new knowledge.** Build a simulation or model that reproduces the past, then find a signal nobody knows about yet, and show it predicts on held-out data.
- Split independent strands across subagents or parallel threads. Keep one coordinator that holds the commander's intent.

## 5. Climb the ladder (progressive overload)
- When a checkpoint passes, raise the target again before moving on.
- When it fails, find the binding constraint, whether that's access, data, method, or belief, and fix that instead of retrying harder.
- After each cycle, record what was learned and which upgrades worked, so the next task starts higher. Save a repeatable win as a skill or routine.

## 6. Deliver
Give the user:
1. **The summit and commander's intent:** the real goal, in one line.
2. **The target:** the 10x number, with the base rate or precedent behind it.
3. **The plan:** checkpoints, the crew's methods, pre-mortem risks, and the outside judge for each step.
4. **What's needed:** access, data, tools, budget, and approvals, with which are missing.
5. **A starting rung:** the first step they can run today, so ambition becomes action.
6. If it was run, **the results:** what the outside judges said and the next raised target.

## Guardrails
Ambition raises the goal, not the risk the user accepts. Keep their constraints on approvals, privacy, safety, legality, and budget. Confirm before anything that sends, spends, deletes, deploys, or contacts people. Don't let "unreasonable targets" turn into fabricated results. A missed 10x target, honestly measured, beats a faked one.

## Why it works
Self-efficacy drives results. Specific hard goals outperform "do your best" (Locke and Latham). Precedent unlocks performance, as with Bannister's four-minute mile and the sub-two-hour marathon. Believing a problem is solvable helps solve it, as in Dantzig's "homework". Giving yourself permission to fail frees up your best work, as with The Inner Game of Tennis and Linux as "just a hobby". Use these ideas to encourage the user when the bigger version feels out of reach.
