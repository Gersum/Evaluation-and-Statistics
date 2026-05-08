# Day 4 Thread - What N-Gram Contamination Tests Actually Prove

1. N-gram overlap is useful, but it is narrower than people think. It measures surface-form reuse: did this benchmark example share an exact token sequence with training data, eval data, or model output?

2. Low overlap does not prove a benchmark is clean. It only says you did not find simple string copying under that test. Leakage can still happen through paraphrase, translated examples, answer schemas, templates, or task patterns.

3. High overlap does not prove memorization either. It might come from boilerplate instructions, shared JSON keys, domain terms, or required rubric phrases. In a benchmark, repeated structure is not automatically contamination.

4. The key distinction: direct memorization, benchmark leakage, distributional familiarity, and legitimate generalization are different claims. N-gram overlap is strongest for direct surface reuse and weakest for semantic/template leakage.

5. A better contamination audit layers checks: exact/hash match, n-gram overlap, near-duplicate or embedding search, provenance review, template audit, and performance comparison on flagged vs clean subsets.

6. The model-card language should be careful: "no evidence of exact string reuse under this test" is defensible. "low overlap proves the benchmark is clean" is not.
