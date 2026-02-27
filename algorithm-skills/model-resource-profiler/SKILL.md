---
name: model-resource-profiler
description: Analyze model training or inference resource behavior from profiler artifacts, with focus on GPU memory (VRAM) and CPU hotspots. Use when users provide PyTorch memory snapshot pickles, profiler trace json/json.gz files, ask why OOM happens, need memory fragmentation diagnosis, or want actionable optimization guidance from CPU profiling.
---

# Model Resource Profiler

Use this skill to produce a reproducible resource report from one or both inputs:
- Torch CUDA memory snapshot pickle (from `torch.cuda.memory._snapshot()` or equivalent capture pipeline)
- PyTorch profiler trace JSON/JSON.GZ (Chrome trace format with `traceEvents`)

## Workflow

1. Confirm artifacts and optimization objective.
- Ask for target phase if ambiguous: forward, backward, optimizer, dataloader, communication.
- Capture run context when available: model, batch size, sequence length, precision, and parallelism strategy.

2. Run deterministic analysis script.
- Use `scripts/analyze_profile.py` for summary extraction.
- Generate both markdown and JSON outputs.

3. Interpret with fixed rubric.
- Use `references/interpretation.md`.
- Prioritize by largest CPU total duration and memory slack/fragmentation indicators.

4. Deliver ranked action plan.
- For each suggestion include observation, hypothesis, action, and validation metric.
- Mark low-confidence conclusions as hypotheses and request missing artifacts.

## Commands

Run memory + CPU together:

```bash
python3 scripts/analyze_profile.py \
  --memory-pickle /path/to/memory_snapshot.pickle \
  --cpu-trace /path/to/trace.json.gz \
  --md-out /tmp/profile_report.md \
  --json-out /tmp/profile_report.json
```

Run CPU-only:

```bash
python3 scripts/analyze_profile.py \
  --cpu-trace /path/to/trace.json.gz \
  --md-out /tmp/cpu_report.md
```

Run memory-only:

```bash
python3 scripts/analyze_profile.py \
  --memory-pickle /path/to/memory_snapshot.pickle \
  --md-out /tmp/memory_report.md
```

## Output Contract

Always provide:
- Resource summary (reserved/allocated/active memory, CPU trace window, event counts)
- Top bottlenecks (top CPU ops, top threads, largest segments, allocator action counts)
- Diagnosis (fragmentation risk, allocator churn, dominant operator families)
- Prioritized actions with expected impact and verification signals

## References

- Interpretation rubric: `references/interpretation.md`
- Analyzer implementation: `scripts/analyze_profile.py`
