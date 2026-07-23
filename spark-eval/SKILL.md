---
name: spark-eval
description: Use when the user wants to run, measure, or submit a How To Spark community eval score (accuracy/quality benchmark, e.g. GSM8K, HumanEval) for a recipe served on a DGX Spark — e.g. "run the missing evals for <recipe>", "score this recipe on gsm8k", "submit an eval result". Requires the howtospark MCP server and an API key from howtospark.com/profile.
---

# spark-eval

Run a pinned lm-evaluation-harness eval against a How To Spark recipe served
on a DGX Spark, and submit the score through the site's MCP server. This
skill is self-contained — it assumes nothing about the site's private repo,
only the public MCP tool contracts below.

## Prerequisites

- The `howtospark` MCP server added to your agent (Streamable HTTP JSON-RPC,
  no SSE). See the repo root `README.md` (Sapid-Labs/spark-skills) for the `claude mcp add`
  command.
- An API key (`hts_…`) from `/profile`, sent by the MCP client as
  `Authorization: Bearer hts_…`, for the write call at the end. The read
  tools below work without a key.
- The recipe already served and reachable over its OpenAI-compatible HTTP
  API on the DGX Spark.
- `pip install "lm-eval[api]"` (or whatever `get_eval_task`'s `setup` says —
  always defer to that over this list, it's pinned per-eval).

## MCP tools this skill uses

| Tool | Auth | Purpose |
|---|---|---|
| `list_recipes` | keyless | Find the recipe slug you're scoring. |
| `get_recipe {slug}` | keyless | Confirm the recipe is served correctly (model, quantization, `contextTokens`, `steps`). |
| `list_missing_evals {recipe}` | keyless | Evals with no coverage yet for this recipe — pick one from here. |
| `get_eval_task {eval}` | keyless | The pinned, self-contained run procedure for that eval. |
| `report_eval_score` | **API key** | Submit the finished score. |

## Procedure

### 1. Serve the recipe

- Call `get_recipe {slug}` and follow its `steps` verbatim — same engine,
  version, and flags as published. Confirm the server is up and answering
  on its OpenAI-compatible endpoint before starting an eval run.

### 2. Pick an eval

- Call `list_missing_evals {recipe}` to see which evals this recipe has no
  community score for yet. Pick one.
- Call `get_eval_task {eval}` to get its run procedure: `lmEvalTask`,
  `sampleCount`, `setup`, `runCommand`, `standardSettings`, `reportMetric`,
  and `gotchas`.
- **If the task comes back `runnable: false`**: it needs a dedicated
  agentic/scaffolded harness (e.g. SWE-bench, OSWorld, HLE-style evals) that
  a single `lm_eval` invocation can't drive. Don't attempt to improvise a
  harness for it — pick a different, runnable eval from
  `list_missing_evals` instead.

### 3. Run it exactly as instructed — never improvise settings

- Run `setup` to install whatever's needed.
- Run `runCommand` **verbatim** against your served endpoint (this is
  lm-evaluation-harness in API mode, pointed at the recipe's
  OpenAI-compatible server). Do not change:
  - few-shot count / prompt template
  - sample limits (`--limit`, `--num_fewshot`, etc.) — run the full task
    unless `standardSettings` explicitly says otherwise
  - the thinking-model token budget (`max_gen_toks`) baked into the command
    — cutting it short under-scores reasoning/thinking models
- **Memory safety on unified-memory hardware**: some evals execute
  model-generated code (e.g. code-execution tasks) or otherwise spike host
  memory, which can OOM the whole Spark since GPU and system memory are
  unified. Run the eval under a memory-capped scope:

  ```bash
  systemd-run --user --scope -p MemoryMax=48G -p MemorySwapMax=0 -- \
    <the runCommand from get_eval_task>
  ```

  Pick `MemoryMax` comfortably below the box's total unified memory (leave
  headroom for the serving process). If the eval OOMs even inside the
  scope, don't loosen the cap to "make it pass" — report it as a gotcha
  instead of a score.

### 4. Read the result and submit

- Pull the value named by `get_eval_task`'s `reportMetric` from the
  harness's output (e.g. a specific filter/metric column in the results
  JSON — read `reportMetric` carefully, some tasks have multiple filters and
  only one is the standard one to report).
- Submit with `report_eval_score`:

```json
{
  "recipe": "bonsai-27b-awq",
  "eval": "gsm8k",
  "score": 91.0,
  "quantization": "AWQ",
  "hardware": "dgx-spark",
  "engine": "vllm",
  "engineVersion": "0.11.0",
  "sampleCount": 1319,
  "setting": "gsm8k_cot, 8-shot CoT, chat template, temp 0, max_gen_toks 8192, full 1319",
  "resultsUrl": "https://gist.github.com/you/raw-results.json",
  "notes": "ran under systemd-run MemoryMax=48G"
}
```

Rules for the payload:

- `recipe` / `eval` are the slugs from `get_recipe`/`list_missing_evals`.
- `score` is the value pulled per `reportMetric`, in the units it
  specifies (often a percentage).
- `sampleCount` should match `get_eval_task`'s `sampleCount` — if you ran a
  smaller subset for any reason, say so honestly and expect the number to
  be treated as lower-confidence.
- `setting` should be **exactly** `standardSettings` from `get_eval_task`
  unless you deviated (and if you deviated, say how — deviations make the
  score not directly comparable to others).
- One score per recipe+eval per contributor: re-reporting (same recipe,
  same eval, same contributor) updates your existing row rather than
  duplicating it.
- There is **no recipe-submission tool** — you can only score recipes that
  already exist in `list_recipes`/`get_recipe`.

## Gotchas

- **Never hand-tune shots, limits, or prompt templates.** The whole point of
  a pinned `get_eval_task` is that every contributor's number is the same
  procedure — deviating (even to "improve" accuracy) breaks comparability
  and should be called out in `setting`/`notes`, not silently done.
- **Thinking models need their full token budget.** Truncating
  `max_gen_toks` cuts reasoning off mid-thought and craters the score for
  reasons that have nothing to do with model quality.
- **Watch for OOM from generated-code execution.** Run under a
  `systemd-run --user --scope -p MemoryMax=… -p MemorySwapMax=0` cap on
  unified-memory hardware; don't let a stray eval task take down the shared
  box.
- **Read `reportMetric` precisely.** Some harness outputs have multiple
  metrics/filters per task (e.g. strict-match vs. flexible-extract) —
  submitting the wrong one silently corrupts the comparison even though the
  run itself was correct.
- **`runnable: false` means skip it, not "wing it."** Don't build a custom
  scaffold for an agentic eval just to get a number in — pick a runnable one.
