# Syl Pulse MCP

<!-- mcp-name: io.sylai/pulse -->

Syl Pulse is causal analytics for business questions. Give your agent a dataset and a
question like "Does ad spend drive sales?" and get back the full Pulse report: the
adjusted causal effect with its confidence interval, a by-channel breakdown, caveats and
assumptions, and charts (causal graph, effect, trend). When the question asks about sample
size or test duration, it also returns a spend-cut test design.

All numbers are deterministic statistics. They are never computed by an LLM, and the
figures in the report prose are checked against the computed numbers. Optional LLM help
(dataset cleaning, causal-graph pruning, estimator choice, report prose) is controlled per
step with `config`; see [Engine config](#engine-config).

This repository holds the public listing metadata and connection instructions for the
hosted Pulse MCP server. Pulse itself is a hosted service.

- Endpoint: `https://pulse.sylai.io/mcp` (stateless streamable HTTP)
- Auth: `X-API-Key` header on every request. It is the same key as Syl Guardian; get a
  trial key at <https://sylai.io/guardian>.
- Product page: <https://sylai.io/pulse>
- Docs: <https://sylai.io/guardian/docs> (MCP connector section)

## Connect

Claude Code:

```bash
claude mcp add --transport http syl-pulse https://pulse.sylai.io/mcp \
  --header "X-API-Key: <your key>"
```

Claude Desktop (via `mcp-remote`):

```json
{
  "mcpServers": {
    "syl-pulse": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://pulse.sylai.io/mcp",
               "--header", "X-API-Key:${SYL_API_KEY}"],
      "env": { "SYL_API_KEY": "<your key>" }
    }
  }
}
```

Then ask your agent: *"Use pulse_analyze on this data: does ad_spend drive new_customers,
adjusting for seasonality? How long would a spend-cut test need to run?"*

Every request needs the key, including tool listing. Each successful analysis counts
against your Pulse quota or trial.

## Tool: `pulse_analyze`

Estimates a causal effect from a dataset and answers a business question.

Provide exactly one of `csv` or `data`.

| Argument | Type | Required/default | Description |
|---|---|---|---|
| `question` | string (non-empty) | required | The business question in plain English. Also used to infer cause and effect when omitted, and to decide on optional sections (test design, subgroups, robustness checks). |
| `csv` | string | null | Dataset as CSV text with a header row. |
| `data` | array of objects | null | Dataset as row objects (alternative to `csv`). |
| `cause` | string | null | Treatment column. Inferred from the question if omitted. Must exist. |
| `effect` | string | null | Outcome column. If omitted, the first of `outcomes` is used, otherwise inferred from the question. Must exist. |
| `confounders` | array of string | null | Columns always adjusted for, in addition to those discovered automatically. On Pulse this is `confounders`, not Guardian's `known_confounders`. |
| `outcomes` | array of string | null | Several outcome columns scored with the same causal graph and adjustment set. Results returned per outcome in `channels`. |
| `time_col` | string | null | Date or period column, used for row order and test-design cadence. Must exist. |
| `include_guardian_verdict` | bool | false | Also return `guardian_verdict` `{verdict: pass\|caution\|hold, reason}`. Computed locally with Guardian's rule; uses no Guardian quota. `verdict` is null if the estimate is unavailable. |
| `include_charts` | bool | true | Attach PNG charts (DAG, effect, trend) as image blocks. `false` omits them and keeps the report from referring to charts. |
| `include_test_design` | bool or null | null | `true`/`false` forces the spend-cut test design section on or off. `null` includes it only when the question asks about sample size, power or test duration. |
| `estimator` | `rule` \| `llm` \| `ols_adjusted` \| `aipw` \| `ipw` \| `psm` \| `dml_forest` \| null | null | `null` follows `config.estimator` (default `rule`). `llm` lets the model pick from the supported set (falls back to the rule choice without an LLM). A named estimator forces that method, falling back if the data can't support it. Unknown values are rejected. |
| `config` | object `{cleaning, discovery, estimator, summary}`, each `rule`\|`llm` | defaults `llm` / `llm` / `rule` / `llm` | Same mechanism as Guardian's, but Pulse's `summary` defaults to `llm`. Unknown keys or values are rejected. All `rule` makes no LLM calls. See [Engine config](#engine-config). |

The result's first content block is the report text, followed by chart images. The
structured result has the effect size with its confidence interval, per-channel effects,
confidence, caveats, and the optional verdict and test design. It also reports the
`estimator_used`, the resolved `config`, and `engine_steps`. An invalid `config` (unknown
key or a value other than `rule` or `llm`) comes back as a tool error, and unknown
argument names are ignored, so check spelling. Guardian's `known_confounders` is not a
Pulse argument and would be silently ignored; use `confounders`.

### Engine config

`config` lets you choose, per step, whether the engine uses fixed rules or an LLM. Each
value is `"rule"` or `"llm"`. Omitted keys use the defaults:

| Step | Default | What it controls |
|---|---|---|
| `cleaning` | `llm` | Dataset cleaning: derived columns and null imputation. The LLM only picks a strategy per column; the values are computed deterministically, and your cause and effect columns are never imputed. |
| `discovery` | `llm` | Pruning and orienting the causal graph, naming cause and effect from your question when you omit them, and reading your question to decide on optional extras such as a subgroup breakdown, a robustness check or a test design. |
| `estimator` | `rule` | Choosing the estimator. With `llm`, the model picks from the supported set based on each method's documentation, and may also choose a matching method. With `rule`, the deterministic default is used. |
| `summary` | `llm` | `llm` writes the report prose; `rule` uses a fixed template. |

The model key is provided by the service; you never supply one. `rule` always works. If an
`llm` step cannot run, it falls back to `rule`, and `engine_steps` reports
`{requested, used, fallback_reason}` for each step. Setting all four to `rule` makes no LLM
calls.

Example: `{"config": {"estimator": "llm", "summary": "rule"}}`.

Which settings can change a number: `cleaning: llm` (imputation strategy, derived-column
drops), `discovery: llm` (the adjustment set) and `estimator: llm` (the method).
`summary: llm` changes prose only. For results that don't depend on an LLM at all, set
`cleaning`, `discovery` and `estimator` to `rule`.

For a quick pass/caution/hold check on a single claim, see the sibling server
[Syl Guardian MCP](https://github.com/connor274/syl-guardian-mcp).

## Support

Questions or issues: <https://sylai.io> or connor@sylai.io.

## License

The files in this repository (metadata and documentation) are MIT licensed; see
[LICENSE](LICENSE). The Syl Pulse service is proprietary.
