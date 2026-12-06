# skills

A small collection of reusable AI agent skills. Each skill is a folder with a `SKILL.md` that Cursor, Claude Code, and other agents can load.

## Ambition skills

These three are a lineage. Each later skill was made by running the one before it on itself.

- **[be-more-ambitious](be-more-ambitious/)** — based on Felix Rieseberg's [How to be more ambitious: A tutorial for humans with models](https://felixrieseberg.com/how-to-be-more-ambitious-a-tutorial-for-humans-with-models/), it rewrites any task along altitude, depth, and range.
- **[maximally-ambitious](maximally-ambitious/)** — came from running be-more-ambitious on itself; it owns the outcome with 10x targets, working backward, pre-mortems, and outside judges.
- **[ludicrously-ambitious](ludicrously-ambitious/)** — came from running maximally-ambitious on itself; it adds a portfolio of parallel approaches, tournaments, forecasting, and self-improvement.

They work on non-AI goals too. The guardrail in all three is the same: ambition raises the target, never the risk.

## How to use

Copy a skill folder into your agent's skills directory, for example `.cursor/skills/` or `~/.claude/skills/`. Or paste the `SKILL.md` into any AI chat as instructions.

Thanks to Felix Rieseberg for the post these skills start from: [How to be more ambitious](https://felixrieseberg.com/how-to-be-more-ambitious-a-tutorial-for-humans-with-models/).
