# Day 4 Question - Evaluation and Statistics

**Asker:** Gersum Asfaw  
**Partner:** Addisu Taye  
**Topic:** Evaluation and statistics 
**Subtopic:** Bootstrap CIs for agent benchmarks; when paired-bootstrap matters and when it does not. 
**Date:** Day 4, Week 12

## The Gap

My Week 11 `tenacious-bench` work reports benchmark score differences for sales-agent behavior, but I cannot yet defend how much confidence a reviewer should place in a measured difference. In `ablations/ablation_results.json`, the held-out scaffold has `42` tasks, baseline average score `0.619`, critic average score `0.8571`, reported lift `0.2381`, and paired-bootstrap `p_value=0.031`.

The specific gap is statistical defensibility: I can report the paired bootstrap result, but I cannot explain exactly what was resampled, whether the confidence interval is correct, or how to turn `p=0.031` into a careful model-card claim. One red flag is that the saved `ci_95=[0.08, 0.18]` does not obviously contain the reported lift `0.2381`, which means I do not yet trust my own statistical artifact.

## Final Research Question

For my `tenacious-bench` evaluation, given a paired result of `lift=0.2381`, `p=0.031`, `ci_95=[0.08, 0.18]` computed on scaffolded (not live) scores across `42` tasks, how should I audit whether the CI is correctly constructed for paired bootstrap on average-score lift, diagnose the apparent mismatch between the point estimate and the interval, and determine what claims (if any) this result can legitimately support in a model-card deployment recommendation?

## Connection to Existing Work

- `tenacious_bench_v0_1/held_out/tasks.jsonl` - the sealed held-out evaluation slice used for final claims.
- `eval/tenacious_bench/scoring_evaluator.py` - deterministic evaluator that turns outputs into pass/fail and dimension-level checks.
- `model_card.md` - reports trained adapter vs baseline outcomes and uses those numbers to shape the deployment recommendation.
- `ablations/ablation_results.json` - reports baseline average `0.619`, critic average `0.8571`, lift `0.2381`, and `ci_95=[0.08, 0.18]`.
- `ablations/statistical_test_output.json` - records `test=paired bootstrap`, `iterations=10000`, `p_value=0.031`, and `status=scaffolded_from_deterministic_scores_pending_live_training`.

## Why This Matters

If I cannot audit uncertainty, I risk turning a scaffolded statistical output into an overconfident production claim. Closing this gap would let me write model-card recommendations that distinguish "statistically supported held-out scaffold result" from "deployment-ready live model result." That generalizes to many FDE engagements where evaluation sets are small, task-specific, paired by task, and expensive to label.

