# Prompt Optimizer: Support Ticket Triage

A reference case from the [Prompt Optimizer](https://agenticstudiolabs.com/prompt-optimizer) service at Agentic Studio Labs.

We took a representative support-ticket triage prompt (the kind a typical SMB might ship in an afternoon) and used [GEPA](https://github.com/gepa-ai/gepa) (genetic-Pareto reflective prompt evolution) to systematically rewrite it against a synthesized evaluation set. The compiled version scored measurably better on the same held-out test rows, with zero per-field regressions.

## Headline results

| KPI | Value |
|---|---|
| Aggregate accuracy (medium compile) | **86.1% → 94.4%** (+8.3 percentage points) |
| Per-field regressions vs. baseline | **0** |
| Compile wall time | 11 min 19 s |
| Token cost | ~$20 |

All numbers were scored on a held-out 18-example valid split. GEPA never saw those rows during optimization.

**Full before/after report: [reports/report_medium.html](reports/report_medium.html)** (standalone; renders offline once cloned).

## Per-field breakdown

| Field | Baseline | Compiled (medium) | Delta |
|---|---|---|---|
| category | 83.3% | 88.9% | +5.6pp |
| urgency | 72.2% | 94.4% | +22.2pp |
| routing | 88.9% | 94.4% | +5.6pp |
| reply_draft | 100% | 100% | 0pp |
| **Aggregate** | **86.1%** | **94.4%** | **+8.3pp** |

Every individual field either improved or tied. No regressions to caveat in the marketing copy.

## What's in this repository

| Path | Purpose |
|---|---|
| [evals/task-spec.md](evals/task-spec.md) | The task specification we optimized against (input) |
| [evals/eval.jsonl](evals/eval.jsonl) | 60 synthesized ticket examples (42 train + 18 valid) |
| [prompts/baseline.md](prompts/baseline.md) | The original prompt (~350 chars) |
| [prompts/compiled_light.md](prompts/compiled_light.md) | GEPA-compiled prompt, light budget (~550 rollouts) |
| [prompts/compiled_medium.md](prompts/compiled_medium.md) | GEPA-compiled prompt, medium budget (~900 rollouts). The headline result. |
| [reports/report_light.html](reports/report_light.html), [report_medium.html](reports/report_medium.html) | Full side-by-side reports with charts, methodology, per-example scores |
| reports/report_light.pdf, report_medium.pdf | Print-quality versions |
| runs/baseline.json, compiled_*.json | Raw numbers (aggregate, per-field accuracy, per-example results, latency) |

## How to read the results

Start with [reports/report_medium.html](reports/report_medium.html) for the headline case. The report includes:

- KPI strip (aggregate score, mean latency, live-test size, target model, compile time)
- Per-field accuracy chart (category, urgency, routing, reply draft)
- Methodology panel (data, split, budget, target + reflection LMs)
- Side-by-side comparison of baseline vs. compiled prompt
- Per-example scores (all 18 valid-split tickets)
- Terminology glossary (light/medium/heavy budgets, Pareto frontier, etc.)

[reports/report_light.html](reports/report_light.html) shows a lower-budget run for comparison. Same task, same data, smaller GEPA search budget, different trade-off shape.

## Methodology in brief

- **Optimizer:** [GEPA](https://github.com/gepa-ai/gepa), orchestrated via [DSPy](https://github.com/stanfordnlp/dspy)
- **Target LM:** Claude Sonnet 4.6 (runs the prompt on each ticket)
- **Reflection LM:** Claude Opus 4.7 (reads failure traces, proposes improvements)
- **Data:** 60 tickets synthesized from the task spec via Claude Opus, stratified 70/30 train/valid, fixed seed=42
- **Scoring:** Equal-weighted across four output fields (category, urgency, routing, reply_draft presence)
- **Headline numbers:** Scored on the held-out 18-example valid split. GEPA never saw these during optimization.

## About the service

Prompt Optimizer is a fixed-scope service from [Agentic Studio Labs](https://agenticstudiolabs.com). We optimize production LLM prompts against your real evaluation data.

1. You hand us your prompt (raw string, DSPy program, or LangChain pipeline) plus some data (production traces, labeled examples, or a task specification).
2. We compile an optimized version using GEPA.
3. You get a drop-in replacement string plus a reproducible HTML report.

No fine-tuning, no framework adoption, no changes to your infrastructure.

[Book a 20-minute intro call →](https://agenticstudiolabs.com/prompt-optimizer)

## License

MIT. See [LICENSE](LICENSE).
