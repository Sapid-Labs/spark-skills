---
name: spark-benchmark
description: Use when the user wants to run, measure, or submit a How To Spark community benchmark ("bench card") for a recipe on a DGX Spark — e.g. "benchmark this recipe", "measure decode speed on the Spark", "submit throughput numbers for <recipe>", or "report a bench card". Requires the howtospark MCP server and an API key from howtospark.com/profile.
---

# spark-benchmark

Run a How To Spark recipe on a DGX Spark, measure its throughput/latency, and
submit the result as a "bench card" through the site's MCP server. This skill
is self-contained — it assumes nothing about the site's private repo, only
the public MCP tool contracts below.

## Prerequisites

- The `howtospark` MCP server added to your agent (Streamable HTTP JSON-RPC,
  no SSE). See the repo root `README.md` (Sapid-Labs/spark-skills) for the `claude mcp add`
  command.
- An API key (`hts_…`) from `/profile`, sent by the MCP client as
  `Authorization: Bearer hts_…`, for the write call at the end. The read
  tools below work without a key.
- Shell access to the DGX Spark(s) that will serve the model, and an
  OpenAI-compatible HTTP client capable of streaming (`curl`, `httpx`,
  `openai` SDK, etc.) with usage accounting on.

## MCP tools this skill uses

| Tool | Auth | Purpose |
|---|---|---|
| `list_recipes` | keyless | Browse `{slug, name, model, hfId, quantization, sparks}` to find a recipe to benchmark. |
| `get_recipe {slug}` | keyless | Full recipe: model, quantization, `weightsHfId`, `contextTokens`, `software`, `steps` (the serve commands), `keyParams`, `apiExamples`. |
| `report_benchmark` | **API key** | Submit the finished bench card. |

## Procedure

### 1. Pick and load the recipe

- If the user didn't name a recipe, call `list_recipes` and ask, or pick the
  one matching what's currently being served.
- Call `get_recipe {slug}` and read `steps`, `software`, `keyParams`, and
  `contextTokens` (the recipe's *served* context ceiling — this bounds which
  canonical context lengths you can measure; see step 3).

### 2. Serve the recipe exactly as written

- Follow `steps` verbatim: same engine, same engine version, same flags. Do
  not "improve" the serve command — numbers are only comparable if the
  serving config matches what's published.
- Once the server is up, **warm up** with one throwaway generation (any
  prompt, any length) before measuring anything. This absorbs JIT/kernel
  compile warmth and CUDA graph capture so it doesn't pollute the first real
  measurement.

### 3. Measure each canonical context length

The canonical context set is fixed: **2048, 8192, 32768, 131072** tokens.
Only measure the ones that are ≤ the recipe's served `contextTokens` — a
partial bench card (e.g. just 2048 + 8192) is fine, report what fits.

For each context length `C` in that set:

1. Build a prompt of ~`C` tokens. **Cache-bust**: vary the prompt content
   between repeats (e.g. shuffle filler text, randomize a prefix) so prefix
   caching can't fake a fast prefill on repeat runs.
2. Request exactly **256 output tokens**, `temperature 0`, streaming, with
   `stream_options.include_usage` set so the response carries
   `prompt_tokens` / `completion_tokens`.
3. Time the stream:
   - `t_start` — when the request is sent.
   - `t_first_token` — when the first *content* token arrives (not the
     first SSE frame — see gotcha below).
   - `t_last` — when the stream closes.
4. Compute:
   - `ttftMs` = `(t_first_token - t_start)` in milliseconds.
   - `decodeTps` = `(completion_tokens - 1) / (t_last - t_first_token)`
     (seconds). Subtract 1 because the first token's latency is prefill-bound
     and already counted in TTFT — dividing by frame count instead of
     `completion_tokens - 1` is the #1 way contributors overstate speed.
   - `prefillTps` = `prompt_tokens / (ttftMs / 1000)`.
   - `avgPowerWatts` (optional) = mean of `nvidia-smi --query-gpu=power.draw
     --format=csv,noheader,nounits -l 1` samples collected during the decode
     window.
5. Repeat **3+ times** per context length, take the **median** of each
   metric (not the mean — one slow repeat from a thermal blip or background
   process shouldn't move the number).

### 4. Submit one `report_benchmark` call

Submit **once**, with all measured contexts in the `measurements` array —
not one call per context. Re-reporting (same recipe, same contributor)
updates your existing row rather than duplicating it.

```json
{
  "recipe": "bonsai-27b-awq",
  "measurements": [
    { "contextTokens": 2048,  "ttftMs": 412,  "decodeTps": 38.2, "prefillTps": 5850 },
    { "contextTokens": 8192,  "ttftMs": 1530, "decodeTps": 36.9, "prefillTps": 6010 },
    { "contextTokens": 32768, "ttftMs": 6104, "decodeTps": 33.1, "prefillTps": 6320, "avgPowerWatts": 71.4 }
  ],
  "concurrency": 1,
  "hardware": "dgx-spark",
  "engine": "vllm",
  "engineVersion": "0.11.0",
  "setting": "default flags from recipe steps",
  "resultsUrl": "https://gist.github.com/you/raw-run-log",
  "notes": "single Spark, ambient ~24C"
}
```

Rules for the payload:

- `recipe` is the slug from `get_recipe`/`list_recipes`.
- Each entry in `measurements` needs `contextTokens` from the canonical set
  plus **at least one** metric (`decodeTps`, `prefillTps`, `ttftMs`, or
  `avgPowerWatts`) — don't submit an empty measurement just to claim a
  context was attempted.
- `hardware` should be `"dgx-spark"` (or `"dgx-spark x2"` etc. if the recipe
  spans multiple Sparks — match what the recipe's `sparks`/`sparkCount`
  says).
- `engine` / `engineVersion` should match what you actually served with.
- `setting` is a short free-text note of anything **non-default** you did
  (e.g. custom `--max-num-seqs`, a different quantization variant) — leave
  it out or say "default" if you followed `steps` exactly.
- There is **no recipe-submission tool**. If the model/recipe you want to
  benchmark doesn't exist yet in `list_recipes`, you can't add it yourself —
  that's curated by the site owner. Benchmark an existing recipe instead, or
  flag it to the maintainers.

## Gotchas

- **Never count SSE frames as tokens.** Some engines (especially with
  speculative decoding) bundle multiple accepted tokens into a single SSE
  chunk. Always divide by `completion_tokens` from the usage payload, never
  by the number of chunks/frames you received.
- **Cache-busting matters.** Reusing the exact same prompt across repeats at
  a given context length lets prefix caching short-circuit prefill, making
  `prefillTps`/`ttftMs` look artificially good on the 2nd+ repeat.
- **Cold start pollutes the first data point.** Always warm up before the
  first *measured* context, not just before the first repeat of it.
- **Respect the recipe's context ceiling.** Don't request a context longer
  than the recipe's served `contextTokens` — the server will either reject
  it or silently degrade (truncation, OOM, swap), producing garbage numbers.
- **Report the median, not the mean or best-of.** Cherry-picking the fastest
  run defeats the purpose of a comparable, crowdsourced number.
