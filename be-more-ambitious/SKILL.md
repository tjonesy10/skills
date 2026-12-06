---
name: be-more-ambitious
description: >-
  Use when the user wants to push an AI task or prompt further, asks to 'be more
  ambitious', or hands over a routine task that could aim higher: rewrites it
  along altitude (outcome over task), depth (expert methods), and range (other
  fields).
---
# Be more ambitious

Based on Felix Rieseberg's [How to be more ambitious: A tutorial for humans with models](https://felixrieseberg.com/how-to-be-more-ambitious-a-tutorial-for-humans-with-models/) (Oct 13, 2026). This skill takes a task or prompt and makes it more ambitious, then shows what changed and why.

Rieseberg describes four kinds of ambition. **Speed** is doing the same work faster, which is the baseline, so skip it. The other three are what this skill uses:
- **Altitude:** aim at the outcome behind the task.
- **Depth:** do the task the way a field-leading expert would.
- **Range:** bring in fields the task wouldn't normally touch.

## 1. Restate the task
Write the user's task in one line, and name what it produces today, such as a deck, a fix, a report, or an email.

## 2. Altitude: go up a level
- Ask what they want to happen next, and what the goal behind the goal is. For example, "fix this crash" becomes "keep the app crash-free".
- Climb in steps, each a little more ambitious than the last:
  1. Explain what changed and why, and what to do about it. Use as much raw input as possible, not just the template numbers.
  2. Identify the most urgent decisions, and draft options with arguments for and against each.
  3. Ask what the artifact exists to achieve. Then design a better mechanism than the artifact, use history to show it would have worked sooner, and run it alongside the current one.
- A good sign to use altitude is that people will hold meetings about this work. It fits creative work less well.
- List what the model would need to own the outcome without a human in the loop: data access, mappings, environments to reproduce and verify in, and connectors. Missing access is usually the real blocker.

## 3. Depth: go one level down
- **Use real instruments.** Insist on the tools the best professionals actually use, such as databases, statistical models, profilers, and simulations, not just expert vocabulary.
- **Set unreasonable targets and call them reasonable.** If the goal is 5s, ask for 200ms. When the model says something is impossible, tell it the problem is solvable and to keep going.
- **Challenge beliefs.** Give the model raw data and have it adversarially try to reproduce what the team believes. For example: "We believe churn is an onboarding problem. Try to reproduce that from the raw data."
- **Produce new knowledge.** Once the model is deep in the data, have it find blind spots, build a simulation that reproduces the past, find a signal nobody knows about yet, and show that the signal predicts on held-out data.
- **Use an outside judge.** Never let the model grade its own work. Use a test, metric, tool, benchmark, or real-world check it can run for fast feedback.
- Run this prompt from the article on the task:

> I want a deeper version of this task, not a bigger one. Before rewriting it: (1) say what a top professional in this field would do here that I'm not asking for; (2) name the rawest material they would start from instead of what has already been digested for me; (3) name the specific methods and tools they would use; (4) say what, other than you or me, would show the result is right. Then rewrite my prompt to ask for exactly that.

## 4. Range: bring in other fields
- **Turn nouns into verbs.** A QBR isn't "a deck". It is "getting busy people to believe a story about cause and effect, and to decide under uncertainty, in 30 minutes". The verbs show which fields can help.
- **Assemble the crew.** Imagine the stakes are absurdly high, then list the specialists you'd recruit. For example, an analyst, a journalist, and an editor for quality, a motion or audio designer if it's presented, and a short seller or forensic accountant as a red team.
- **Borrow methods, not voices.** Don't ask the model to write like a short seller. Ask it to do the research a short seller does. Role-play makes transcripts weirder without improving the result.
- Where the platform supports it, give fields to subagents or parallel threads.

## 5. Output
Give the user:
1. **The ambitious version.** A rewritten prompt or plan ready to run, with an outside check built in.
2. **What changed.** Short notes under altitude, depth, and range, with each one saying what it adds.
3. **What it needs.** The access, data, tools, or environments the more ambitious version requires, and which are missing.
4. **A step ladder.** If the full jump is too big, give a safer middle step so they can build up to it.

Keep the user's real constraints, such as approvals, safety, privacy, and budget. Ambition raises the goal, not the risk the user accepts. Confirm before any action that sends, spends, deletes, or deploys.

## Why it works
People are held back by what they believe is possible. Specific hard goals beat "do your best" (Locke and Latham's goal-setting research). Records fall soon after someone proves they can be broken, as with the four-minute mile. Giving yourself permission to fail helps too, as Linux started "just a hobby". Use these ideas to encourage the user when the bigger version feels out of reach.
