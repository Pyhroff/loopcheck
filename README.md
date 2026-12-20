# loopcheck

[![CI](https://github.com/Pyhroff/loopcheck/actions/workflows/ci.yml/badge.svg)](https://github.com/Pyhroff/loopcheck/actions/workflows/ci.yml)
[![PyPI](https://img.shields.io/pypi/v/loopcheck.svg)](https://pypi.org/project/loopcheck/)
[![Python](https://img.shields.io/badge/python-3.10%2B-blue.svg)](https://github.com/Pyhroff/loopcheck/blob/master/pyproject.toml)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](https://github.com/Pyhroff/loopcheck/blob/master/LICENSE)

**Zero-instrumentation waste and regression auditor for hand-rolled AI agent loops.**

Hand-rolled tool-calling loops rarely crash when they degrade — they silently burn tokens on repeated successful calls, stuck query refinements, or identical failing retries. `loopcheck` reads plain JSON traces (no SDK hooks, no OpenTelemetry collector) and flags wasted calls and regressions between runs.

It is also integrated as the **behavior module inside [aisec-suite](https://github.com/Pyhroff/aisec-suite)** (`aisec behavior`).

## Install

```bash
pip install loopcheck
```

Optional LLM-backed semantic redundancy judge (Groq):

```bash
pip install "loopcheck[judge]"
```

## Example output

Running against the bundled sample traces (`samples/wasteful_trace.json` vs `samples/wasteful_trace_v2.json`):

```text
$ loopcheck analyze samples/wasteful_trace.json
loopcheck -- research-bot (6 step(s), goal: 'Summarize the top 3 causes of the 2026 chip shortage.')

MEDIUM   loop_thrash      Tool called far more than expected for a single trace
          Tool 'web_search' was called 5 times in one trace (steps [0, 1, 2, 3, 4]) --
          past 4 calls to the same tool in a single agent run usually means it's stuck
          refining/retrying rather than making progress.
          est. wasted cost: $0.0001

LOW      duplicate_calls  Repeated tool call with identical arguments
          Tool 'web_search' was called with the same arguments {'query': '2026 chip shortage causes'}
          at steps [0, 4], after already succeeding earlier in the trace. Repeat call(s) at [4]
          produced no new information.
          est. wasted cost: $0.0001

Total trace cost: $0.0005  |  Estimated wasted: $0.0001 (32.1%)
```

Legitimate error recovery is not mislabelled as duplicate waste (`samples/error_retry_trace.json`):

```text
$ loopcheck analyze samples/error_retry_trace.json
loopcheck -- file-bot (3 step(s), goal: 'Read config.yaml and summarize it.')

No waste detected. Every tool call in this trace looks necessary.
Total trace cost: $0.0001  |  Estimated wasted: $0.0000 (0.0%)
```

Regression checks compare stable `(check, tool, title)` fingerprints across runs so step indices can shift without breaking CI:

```text
$ loopcheck compare samples/wasteful_trace.json samples/wasteful_trace_v2.json
loopcheck compare -- research-bot -> research-bot

Regressions (new since the before run):
  + duplicate_calls  Repeated tool call with identical arguments (tool=read_config)

Resolved (present before, gone now):
  - loop_thrash      Tool called far more than expected for a single trace (tool=web_search)

Wasted cost: $0.0001 -> $0.0001 (-$0.0001)  REGRESSION
```

## Deterministic checks

| Check | What it catches | How it avoids false alarms |
|---|---|---|
| `duplicate_calls` | Identical `(tool, args)` called again after already succeeding (including same-turn parallel duplicates) | Skips retries that immediately follow an error on the same call |
| `stale_retry` | Identical `(tool, args)` failing two or more times in a row | First failure is never counted as waste; only repeated identical failures after it |
| `loop_thrash` | Single tool called past the threshold (default `4`) even with varying arguments | Configurable; suppress accepted refinement loops via `--policy` |
| `semantic_redundancy` *(opt-in)* | Same-tool calls with different arguments chasing the same already-answered sub-goal | Requires `--judge groq`; skips exact-duplicate pairs; bounded by `max_pairs` (default `20`); fails closed on unparseable output |

## CLI & CI gates

| Command | Purpose |
|---|---|
| `loopcheck analyze trace.json [--json out.json] [--fail-on LEVEL] [--policy policy.json]` | Audit a single trace; fail CI if any finding meets `--fail-on` |
| `loopcheck compare before.json after.json [--json out.json] [--fail-on-regression] [--policy policy.json]` | Detect new findings or higher wasted cost after a prompt/model/tool change |
| `loopcheck report traces/ [--json rollup.json] [--fail-on LEVEL] [--top N] [--policy policy.json]` | Roll up total/wasted cost and worst offending traces across a directory |

`--fail-on` is validated before any trace is parsed (invalid severities exit `2`).

## Recording traces

`TraceRecorder` writes the flat trace JSON schema with zero collector setup. Adapters accept both SDK response objects and plain dicts for single and parallel tool-call turns (`openai_adapter`, `anthropic_adapter`, `groq_adapter`):

- Token usage on parallel tool-call turns is attributed once to the first step so summing trace cost never double-counts.
- Older traces without a `turn` field remain backward compatible (`turn` defaults to step `index`).

## Umbrella integration

```bash
aisec behavior trace.json --json behavior-findings.json
```

The `aisec-suite` adapter normalizes `loopcheck` findings into the shared SARIF/JSON finding format.

## Opt-in LLM judge

```bash
GROQ_API_KEY=... loopcheck analyze trace.json --judge groq
```

All deterministic checks run offline with no model or API key.

## Limitations

- Cost figures depend on trace token counts and per-1K pricing fields (`input_cost_per_1k`, `output_cost_per_1k`).
- The semantic judge is bounded to `max_pairs` candidate pairs per trace (sampling, not exhaustive) and depends on the judge model's verdict.
- Static post-run trace analysis does not interrupt a live runaway loop in flight.

## Development & tests

```bash
pip install -e ".[dev]"
pytest -q    # 125 passed
```

## License

MIT
