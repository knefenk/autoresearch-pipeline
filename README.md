# autoresearch-pipeline — Copilot Skill

A GitHub Copilot skill for setting up an **autoresearch optimization loop** for any script or pipeline you want to make faster — without breaking what it already does correctly.

Inspired by [Andrej Karpathy's autoresearch concept](https://github.com/karpathy/autoresearch): let an AI agent propose code improvements, automatically test whether they're actually better, keep the ones that are, and throw away the ones that aren't — in a loop.

---

## What it does

When you ask Copilot to set up an optimization loop for your script, this skill guides it through:

1. **Understanding your setup** — your target function, which parts are safe to edit, your evaluation dataset, and what "good enough" means for quality and speed
2. **Scaffolding missing pieces** — evaluation harness, benchmark harness, optimization harness with accept/reject gates, optional scope guard and autoloop script
3. **Capturing a baseline** — a snapshot of current speed (p95 latency) and quality (F1, recall, etc.) to compare every future change against
4. **Running the loop** — propose a change → validate quality doesn't regress → validate speed doesn't regress → commit if both pass, revert if either fails → repeat

The result is a system where every change to your script is automatically validated before it sticks.

---

## Why this matters

Manually optimizing a script is slow and error-prone. You make a change, run it, check if it's faster, check if results look right — and repeat. This skill sets up infrastructure so that process happens automatically and safely:

- **No silent regressions** — every change is gated on both quality and speed
- **Append-only audit trail** — every experiment is logged to `runs.jsonl` with outcome and metrics
- **Automatic revert** — if a change fails the gate, the file goes back to exactly what it was
- **Baseline promotion** — when a change is genuinely faster, the new speed becomes the new bar to beat

---

## What you need to bring

- A script/function you want to optimize (any language, but examples use Python)
- Labeled test data to evaluate output quality against
- A rough idea of which parts of the code are safe to change vs. locked

Everything else — eval harness, benchmark harness, gating logic — can be built from scratch using the skill.

---

## Setup Guide

### 1. Prerequisites

| Requirement | Purpose |
|-------------|---------|
| [opencode](https://github.com/sst/opencode) | **Required for the autoloop.** The automation scripts invoke `opencode` to run an AI coding agent in your repo, propose changes to the target file, and execute the validation harness — all from the command line without human intervention. |
| Git | Required for automatic commit, revert, and history-reading in the anti-repeat check. |
| Python 3.10+ | Required for the eval, benchmark, and optimize harness scripts. |
| A configured LLM provider | `opencode` needs an API key (Anthropic, OpenAI, etc.) set in your environment. See the [opencode docs](https://opencode.ai/docs) for provider setup. |

> **Why opencode?**
> The autoloop works by calling `opencode run --agent <agent> --dir <repo>` on each iteration. This tells the AI agent to read your optimization guide, check git history for previously tried strategies, edit only the allowed region of your target file, run the validation harness, and report the outcome — all as a single automated step. Without `opencode` (or an equivalent agentic CLI), you would need to drive each iteration manually.

---

### 2. Install the skill

Copy `SKILL.md` into your project:

```
.github/skills/autoresearch-pipeline/SKILL.md
```

---

### 3. Scaffold the harness (one-time setup)

In VS Code with GitHub Copilot, start a conversation:

> "Help me set up an autoresearch optimization loop for my pipeline"

Copilot will load the skill and walk you through an interview to understand your target module, evaluation data, and acceptance thresholds, then scaffold the missing components.

At minimum you will end up with:

```
your-project/
  <your_target_module>.py        ← the script being optimized
  optimize_harness.py            ← runs eval + benchmark, exits 0/1
  evaluate.py                    ← measures output quality (F1, recall, etc.)
  benchmark.py                   ← measures p95 latency
  testing/optimize/
    baseline_benchmark.json      ← speed anchor (set once, promoted on ACCEPT)
    baseline_quality.json        ← quality anchor
    runs.jsonl                   ← append-only experiment log
```

---

### 4. Capture the baseline

Run once, in a known-good state:

```bash
python optimize_harness.py --set-baseline --runs 3 --warmup 1 --limit 0
```

---

### 5. Run the autoloop

The autoloop script calls `opencode` on each iteration to propose and validate one change at a time:

```powershell
# Fast mode — 1 sample, 1 run per iteration (cheap, good for early exploration)
powershell -ExecutionPolicy Bypass -File run_autoloop.ps1 -Fast

# Full mode — all samples, 3 runs per iteration (accurate, use for final validation)
powershell -ExecutionPolicy Bypass -File run_autoloop.ps1

# Limit to N iterations
powershell -ExecutionPolicy Bypass -File run_autoloop.ps1 -MaxIterations 10

# Choose the opencode agent and model
powershell -ExecutionPolicy Bypass -File run_autoloop.ps1 -Agent build -Model anthropic/claude-sonnet-4-5
```

Each iteration the script will:
1. Call `opencode` to propose and apply one code change
2. Run the optimize harness — exit `0` = ACCEPT, exit `1` = REJECT
3. On **ACCEPT**: promote the new p95 as the baseline, commit the change
4. On **REJECT**: revert the target file, log the failure, continue to the next iteration

---

### 6. Monitor progress

```bash
# See all experiments and outcomes
tail -f testing/optimize/runs.jsonl

# See git history of accepted changes
git log --oneline -- <your_target_module>.py
```

---

## Example prompts

```
"Help me set up an autoresearch pipeline for my inference script"
"I have a multi-stage processing pipeline I want to auto-optimize — scaffold the harness"
"Build a quality + speed gate system so I can safely iterate on my algorithm"
"Set up an autoloop that proposes code changes, validates them, and commits only improvements"
```

---

## License

MIT
