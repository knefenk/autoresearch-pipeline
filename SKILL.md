---
applyTo: "**"
---

# Skill: Autoresearch Pipeline Setup

## Purpose
Guide a user through setting up a **complete autoresearch optimization loop** for any inference, detection, or algorithmic pipeline. The result is a self-contained system that:
- Proposes code changes to a target module
- Validates each change against quality gates (accuracy, recall, F1, or domain-equivalent metric) and speed gates (p95 latency or throughput)
- Automatically commits improvements and reverts regressions
- Maintains an append-only audit trail of every experiment

This skill is domain-agnostic: it applies to image-processing pipelines, ML inference engines, signal-processing algorithms, data transformation pipelines, and more.

---

## When to Invoke
- "Help me set up an autoresearch / autoloop / optimization loop for my pipeline"
- "I want to automatically optimize my [detector | model | algorithm] without breaking accuracy"
- "Set up a benchmark + quality harness for iterative optimization"
- "I want to safely speed up my pipeline while preserving output quality"

---

## Workflow Overview

```
Phase 1 → Interview (collect all required components)
Phase 2 → Audit (map what exists vs. what needs building)
Phase 3 → Build missing components one by one
Phase 4 → Capture baseline (speed + quality anchor)
Phase 5 → Run optimization loop (propose → validate → accept/revert)
```

---

## Phase 1: Component Interview

**Ask all of the following before writing any code.** Gather answers in a single message if possible.

### 1.1 — Target Module
> "What is the primary file and function you want to optimize?"
> "What does it do, and roughly how many lines or internal stages does it have?"

Expected: File path (e.g., `src/pipeline.py`), function name (e.g., `run()`), a brief description of what the function does.

### 1.2 — Editable Scope
> "Which parts of the code are safe to change? Are any sections locked (e.g., downstream stages, third-party code, model weights, post-processing)?"
> "Is there a line or comment marker in the code that separates editable from locked regions?"

Expected: A clearly describable boundary — a specific line, function name, stage label, or comment marker.

### 1.3 — Evaluation / Quality Script
> "Do you already have a script that measures output quality (e.g., precision/recall/F1, mAP, accuracy, IoU matching, BLEU)?"
> "What dataset does it run on and what metrics does it output?"
> "Where is the labeled test data (ground-truth annotations + inputs) stored?"

Expected:
- Path to eval script, OR description of what needs to be built
- Metrics list (e.g., F1, precision, recall, false-negative count, mAP@0.5)
- Dataset location(s)

### 1.4 — Benchmark / Speed Script
> "Do you have a script that measures runtime latency or throughput?"
> "What timing metric matters most — mean, p95, p99, or throughput (items/sec)?"

Expected:
- Path to benchmark script OR description of what needs to be built
- Key latency metric (recommend `p95` for tail-latency sensitivity)

### 1.5 — Configuration System
> "Is there a config or parameter file that controls thresholds, hyper-parameters, or algorithm switches?"
> "Should the config be read-only (optimization via code changes only) or also editable?"

Expected: Path to config file (if any). Clarify read-only vs. editable intent.

### 1.6 — Acceptance Thresholds
> "What quality degradation is acceptable? For example: F1 drop ≤ 0.001, false negatives must not increase."
> "What speed regression is acceptable? For example: p95 latency must not increase."

Recommended defaults if user is unsure:
- `max_quality_drop = 0.001` (≤0.1% loss on primary quality metric)
- `max_fn_increase = 0` (zero tolerance for missed items, if applicable)
- `min_speedup_ratio = 0.0` (no regression — speed must stay the same or improve)

### 1.7 — Environment
> "What language and runtime? (Python version, virtual environment path, key libraries)"
> "How is inference currently invoked? (CLI script, library import, REST API, notebook)"

Expected: e.g., Python 3.10+, `.venv/`, list of key dependencies.

---

## Phase 2: Component Audit

Once the interview is complete, produce a table like this and fill in the Status column:

| Component | File / Path | Status |
|-----------|-------------|--------|
| Target module | `<path>/<module>.py` | ✅ Exists / ❌ Missing |
| Config file | `<path>/config.py` | ✅ Exists / ➖ Not needed |
| Eval harness | `<path>/evaluate.py` | ✅ Exists / ❌ Must build |
| Benchmark harness | `<path>/benchmark.py` | ✅ Exists / ❌ Must build |
| Optimize harness | `<path>/optimize_harness.py` | ✅ Exists / ❌ Must build |
| Scope guard | `<path>/scope_guard.py` | ✅ Exists / ➖ Optional |
| Baseline files | `baseline_benchmark.json`, `baseline_quality.json` | Auto-generated |
| Run log | `runs.jsonl` | Auto-generated |
| Autoloop script | `run_autoloop.ps1` / `run_autoloop.sh` | ➖ Optional |

Proceed to Phase 3 only for components marked ❌.

---

## Phase 3: Build Missing Components

Work through each missing component in dependency order:

**Eval → Benchmark → Optimize Harness → (optional) Scope Guard → (optional) Autoloop**

---

### 3.1 — Evaluation Harness

**Purpose:** Measure output quality (TP/FP/FN, precision, recall, F1, or equivalent) against labeled test data.

**Required inputs from user:**
- How ground-truth labels are stored (JSON, CSV, XML, folder structure)
- How predictions are returned by the target function (bounding boxes, class labels, scores, sequences)
- Matching strategy (overlap/IoU, exact match, fuzzy match, sequence similarity)

**Template (`evaluate.py`):**
```python
# evaluate.py -- measure quality of <target_function> against labeled data
from pathlib import Path
from typing import Dict

# User fills in: load_ground_truth(), run_target(), match_predictions()
def evaluate(dataset_root: str, limit: int = 0, threshold: float = 0.5) -> Dict:
    tp = fp = fn = 0
    paths = list(Path(dataset_root).glob("**/<annotation_pattern>"))
    if limit:
        paths = paths[:limit]

    for ann_path in paths:
        gt    = load_ground_truth(ann_path)               # -> list of ground-truth items
        preds = run_target(ann_path)                      # -> list of predictions
        matched_tp, matched_fp, matched_fn = match(gt, preds, threshold)
        tp += matched_tp; fp += matched_fp; fn += matched_fn

    precision = tp / (tp + fp) if (tp + fp) else 0.0
    recall    = tp / (tp + fn) if (tp + fn) else 0.0
    f1        = 2 * precision * recall / (precision + recall) if (precision + recall) else 0.0
    return {"tp": tp, "fp": fp, "fn": fn, "precision": precision, "recall": recall, "f1": f1}
```

**Key decisions to clarify with user:**
- Matching threshold (e.g., IoU >= 0.5 for object detection; exact match for classification)
- Whether to evaluate per-dataset separately in addition to overall (recommended — catches dataset-specific regressions)
- Whether false-negative count is a separate hard gate vs. captured via F1 alone

---

### 3.2 — Benchmark Harness

**Purpose:** Measure latency (wall-clock time) with statistical stability.

**Required inputs from user:**
- Representative inputs to time (sample files, synthetic inputs, replay data)
- Number of runs for averaging (recommend >= 3 with at least 1 warmup)
- Which timing metric to gate on (recommend `p95` for tail-latency sensitivity)

**Template (`benchmark.py`):**
```python
# benchmark.py -- measure latency of <target_function>
import time, statistics

def benchmark(inputs: list, runs: int = 3, warmup: int = 1) -> dict:
    samples = []
    for _ in range(warmup):
        run_target(inputs[0])        # warm up JIT / caches

    for _ in range(runs):
        for inp in inputs:
            t0 = time.perf_counter()
            run_target(inp)
            samples.append(time.perf_counter() - t0)

    samples.sort()
    n = len(samples)
    return {
        "mean":    statistics.mean(samples),
        "p50":     samples[int(n * 0.50)],
        "p95":     samples[int(n * 0.95)],
        "p99":     samples[int(n * 0.99)],
        "samples": n,
    }
```

**Sub-stage timing (strongly recommended):**
If the target function has named internal stages, add `time.perf_counter()` markers between each. This identifies which stage consumes the most time and is worth targeting.

---

### 3.3 — Optimize Harness

**Purpose:** Run both eval and benchmark, apply acceptance gates, output structured JSON, and exit `0` (ACCEPT) or `1` (REJECT).

**Required inputs from user:**
- Acceptance gate thresholds (from Phase 1.6)
- Paths to baseline JSON files (auto-generated on first `--set-baseline` run)
- Dataset root(s) for evaluation

**Baseline speed file schema (`baseline_benchmark.json`):**
```json
{
  "summary": {
    "wall_seconds": { "p95": "<value>" }
  }
}
```

**Baseline quality file schema (`baseline_quality.json`):**
```json
{
  "datasets": {
    "<dataset_name>": { "tp": 0, "fp": 0, "fn": 0, "f1": 0.0 }
  },
  "overall": { "tp": 0, "fp": 0, "fn": 0, "f1": 0.0 }
}
```

**Run log entry schema (`runs.jsonl`) — one JSON object per line:**
```json
{
  "exp_id": "S1_<region>_<approach>_v1_<timestamp>",
  "status": "ACCEPT",
  "timestamp": "<ISO-8601>",
  "quality_ok": true,
  "quality_reasons": [],
  "speed_ok": true,
  "speed_reason": "speedup_ratio=0.04, required>=0.00",
  "speed_metrics": {
    "baseline_p95": 0.0,
    "candidate_p95": 0.0,
    "speedup_ratio": 0.0
  },
  "thresholds": {
    "max_quality_drop": 0.001,
    "max_fn_increase": 0,
    "min_speedup_ratio": 0.0
  }
}
```

**Gate logic to implement:**
```python
speedup_ratio = (baseline_p95 - candidate_p95) / baseline_p95
fn_increase   = candidate.fn - baseline.fn
quality_drop  = baseline.f1  - candidate.f1

quality_ok = (fn_increase <= max_fn_increase) and (quality_drop <= max_quality_drop)
speed_ok   = speedup_ratio >= min_speedup_ratio
ACCEPT     = quality_ok and speed_ok

sys.exit(0 if ACCEPT else 1)
```

---

### 3.4 — Scope Guard (Optional but Recommended)

**Purpose:** Prevent edits to locked regions of the target file and auto-revert on violation.

**How it works (git diff hunk analysis):**
```python
# scope_guard.py
import subprocess, sys

def find_lock_line(filepath: str, marker: str) -> int:
    """Return the 1-based line number where `marker` first appears."""
    with open(filepath) as f:
        for i, line in enumerate(f, 1):
            if marker in line:
                return i
    raise RuntimeError(f"Lock marker not found: {marker!r}")

def get_changed_ranges(filepath: str) -> list[tuple[int, int]]:
    """Return (start, end) line ranges modified in the working tree."""
    diff = subprocess.check_output(["git", "diff", "HEAD", "--", filepath], text=True)
    ranges = []
    for chunk in diff.split("@@")[1::2]:
        header = chunk.split("@@")[0].strip()
        _, added = header.split()
        start = int(added.lstrip("+").split(",")[0])
        count = int(added.split(",")[1]) if "," in added else 1
        ranges.append((start, start + count))
    return ranges

def validate(target_file: str, lock_marker: str) -> None:
    lock_line = find_lock_line(target_file, lock_marker)
    for start, end in get_changed_ranges(target_file):
        if end >= lock_line:
            print(f"BLOCKED: edit at lines {start}-{end} is at or past lock boundary (line {lock_line})")
            subprocess.run(["git", "checkout", "HEAD", "--", target_file])
            sys.exit(2)
    print("Scope guard: OK")
```

**Integration:**
```bash
# Call from optimize_harness.py before running eval/benchmark:
python scope_guard.py <target_file> "<lock_marker_text>"
```

---

### 3.5 — Autoloop Script (Optional)

**Purpose:** Orchestrate many iterations unattended: generate strategy → apply code change → validate → commit or revert → repeat.

**Key design decisions to discuss with user:**
- How many iterations per session (`--max-iterations`)
- Fast mode (1 sample, 1 run) vs. full validation (all samples, multiple runs)
- Whether an AI agent generates code changes or a human reviews each iteration
- Whether to promote the baseline on ACCEPT (update `p95` in `baseline_benchmark.json` to the new, improved value)

**Minimal loop structure (shell pseudocode):**
```
for i in 1..MAX_ITERATIONS:
    # 1. Anti-repeat check
    git log --oneline -n 30 -- <target_file>
    tail -n 50 <runs_jsonl>

    # 2. Declare unique strategy tag
    tag = "S{i}_{region}_{approach}_v{version}_{timestamp}"
    if tag or equivalent seen in recent history: skip, pick another

    # 3. Apply code change (AI agent edits <target_file>)

    # 4. Run scope guard (optional but recommended)

    # 5. Validate
    python optimize_harness.py --exp-id {tag} {harness_args}

    # 6. Accept or revert
    if exit_code == 0:
        git add <target_file> && git commit -m "opt: {tag}"
        update baseline_p95 in baseline_benchmark.json
    else:
        git checkout HEAD -- <target_file>
```

---

## Phase 4: Capture Baseline

**Run once** after all components are in place and the target module is in a known-good state:

```bash
python optimize_harness.py --set-baseline --runs 3 --warmup 1 --limit 0
```

For a quick sanity check first:
```bash
python optimize_harness.py --set-baseline --runs 1 --warmup 0 --limit 1
```

This creates `baseline_benchmark.json` and `baseline_quality.json`.

**Verify the baseline is reasonable before iterating:**
- p95 latency should match what you observe running the target function manually
- F1 / recall should reflect expected performance on your labeled data
- If either looks wrong, debug eval/benchmark separately before running the loop

**Re-baseline when:**
- The target module is substantially refactored
- The evaluation dataset changes
- The hardware or runtime environment changes significantly

---

## Phase 5: Optimization Loop

Each iteration must follow this discipline:

### 5.1 — Anti-Repeat Check (Mandatory)
Before proposing any change:
```bash
git log --oneline -n 30 -- <target_file>
git log -p -n 10 -- <target_file>
tail -n 50 <runs_jsonl>
```
Extract: which regions were changed, which strategies were attempted, which succeeded or failed and why.

### 5.2 — Strategy Tag
Declare a **unique strategy tag** before touching the file:
```
S<N>_<target_region>_<approach>_v<version>
```
Generic examples:
- `S1_input_normalizer_vectorize_v1`
- `S2_feature_extractor_early_exit_v1`
- `S3_filter_stage_cache_v2`

If the same tag (or equivalent approach) already exists in recent history, skip it and choose a different strategy.

### 5.3 — Edit Constraints
- Edit **only** within the declared editable scope
- Do **not** modify the config/parameter file if it is read-only
- Do **not** change the public function signature or return type
- Prefer vectorized / batch operations over per-item loops where applicable
- Guard correctness invariants: avoid division by zero, out-of-bounds slices, uninitialized state

### 5.4 — Validate
Quick check (fast, cheap):
```bash
python optimize_harness.py --exp-id <tag> --runs 1 --warmup 0 --limit 1
```
Full validation before accepting:
```bash
python optimize_harness.py --exp-id <tag> --runs 3 --warmup 1 --limit 0
```

### 5.5 — Decision
| Exit code | Status | Action |
|-----------|--------|--------|
| `0` | ACCEPT | Promote baseline, commit change |
| `1` | REJECT | `git checkout HEAD -- <target_file>`, record failure reason |

### 5.6 — Iteration Report (Required Output)
After every validation run, output:
```
Strategy : <tag>
Changed  : <function(s) modified>
Speed    : baseline p95=Xs -> candidate p95=Ys  (speedup_ratio=Z)
Quality  : FN change: +N  |  quality drop: 0.0000
           Per-dataset: <name1> f1=X  <name2> f1=Y
Decision : ACCEPT / REJECT -- <one-line reason>
```

---

## Common Pitfalls & How to Avoid Them

| Pitfall | Prevention |
|---------|------------|
| Quality regression hidden by single-dataset eval | Evaluate per dataset AND overall; catch dataset-specific failure modes |
| FN increase masked by the F1 gate alone | Add `max_fn_increase=0` as a separate explicit gate |
| Baseline drift (p95 creeps upward over many iterations) | Promote baseline only on ACCEPT; periodically re-baseline from scratch |
| Loop gets stuck — all strategies exhausted | Broaden search space: try parameter sweeps, algorithmic alternatives, or platform-specific ops |
| Edits spill into locked regions | Use scope_guard.py as a pre-commit hook; enforce via CI |
| Noisy timing making p95 unstable | Always use warmup runs; run on a stable machine; increase `--runs` for borderline decisions |
| Harness exits 0 on crash instead of failure | Ensure the harness catches exceptions and exits `1` explicitly |

---

## Completion Checklist

Before declaring the pipeline ready for production use:
- [ ] Eval harness produces correct F1/FN on a known-good labeled sample
- [ ] Benchmark harness p95 is reproducible (within ~10%) across repeated runs
- [ ] Optimize harness exits `0` for a hand-crafted ACCEPT case and `1` for a hand-crafted REJECT case
- [ ] `--set-baseline` generates valid, non-empty JSON files
- [ ] Scope guard blocks a test change to the locked region and reverts the file
- [ ] First full iteration runs end-to-end and appends a valid record to `runs.jsonl`

---

## Suggested Prompts to Try This Skill

```
"Help me set up an autoresearch pipeline for my inference script"
"I have a multi-stage processing pipeline I want to auto-optimize -- scaffold the harness"
"Create an optimization loop for my NLP inference function that gates on BLEU and latency"
"Build a quality + speed gate system so I can safely iterate on my algorithm"
"Set up an autoloop that proposes code changes, validates them, and commits only improvements"
```
