# Spark Skills

Agent skills for contributing measured LLM inference data to
[How To Spark](https://howtospark.com) — a crowdsourced benchmark and eval
registry for NVIDIA DGX Spark hardware. Point a coding agent (Claude Code,
GitHub Copilot, Cursor, Cline, and 15+ others) at the site's MCP server, and
these skills teach it the exact procedure for running and reporting:

- **`spark-benchmark`** — run and submit a community "bench card" (decode
  throughput, prefill throughput, time-to-first-token, power draw at the
  canonical context lengths) for a published recipe.
- **`spark-eval`** — run and submit a pinned lm-evaluation-harness eval score
  for a published recipe.

Both skills exist so contributor-submitted numbers stay comparable: same
canonical context lengths (2048 / 8192 / 32768 / 131072 tokens), same output
length (256 tokens), same formulas, same pinned eval settings, every time —
regardless of who runs it or which agent they use.

## Install

Install both skills with the [skills CLI](https://skills.sh):

```bash
npx skills add Sapid-Labs/spark-skills
```

Or install one at a time:

```bash
npx skills add Sapid-Labs/spark-skills --skill spark-benchmark
npx skills add Sapid-Labs/spark-skills --skill spark-eval
```

Manual install works too — each skill is a self-contained directory; copy it
into your agent's skills folder (e.g. `~/.claude/skills/` for Claude Code).

## Prerequisites

1. **An API key.** Sign in at [howtospark.com/profile](https://howtospark.com/profile)
   and mint a key (`hts_…`). Read-only tools (`list_recipes`, `get_recipe`,
   `list_missing_evals`, `get_eval_task`) work without one; submitting a
   benchmark or eval score requires it so the numbers are credited to you.
2. **The MCP server added to your agent.** For Claude Code:

   ```bash
   claude mcp add --transport http howtospark https://howtospark.com/api/mcp \
     --header "Authorization: Bearer hts_your_key_here"
   ```

   The server speaks MCP "Streamable HTTP" (JSON-RPC 2.0 over plain HTTP POST,
   no SSE) — any MCP-compatible agent can add it the same way.

3. **A DGX Spark** (or pair) to actually run the recipe on.

Once the skills and the MCP server are set up, just ask your agent to
"benchmark `<recipe-slug>` on the Spark" or "run the missing evals for
`<recipe-slug>`" and it will follow the procedure in the relevant `SKILL.md`.

## Notes

- Recipes themselves are curated by the How To Spark maintainers — there is no
  recipe-submission tool. These skills report *measurements* for recipes that
  already exist.
- Outlier and impossible values are flagged automatically server-side; the
  community number shown on the site is the median over valid submissions.
