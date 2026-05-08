# What N-Gram Contamination Tests Can and Cannot Prove

**Written by:** Gersum Asfaw  
**For:** Addisu Taye  
**Topic:** Evaluation and statistics  
**Subtopic:** Contamination tests and what they can and cannot prove; the limits of n-gram overlap

## The Short Answer

An n-gram contamination test measures **surface-form overlap**. It asks: "Does this benchmark example share an exact sequence of tokens with a training document, another benchmark example, or a model output?" That is useful, but narrow. It can flag possible copying or near-duplicate benchmark leakage. It cannot prove memorization, and it cannot prove a benchmark is clean.

The right mental model is: **n-gram overlap is a smoke alarm, not a forensic report.** A high score says "inspect this." A low score says "we did not find simple string reuse." Neither result, by itself, tells you whether the model generalized.

## What Low Overlap Can Prove

Low n-gram overlap can rule out one specific failure mode: long exact copying. If your evaluation example has no shared 13-gram with known training/evaluation material, then it probably was not copied verbatim in that exact form.

That is valuable. The GPT-3 paper used n-gram overlap to create "clean" subsets of benchmarks and compare performance on clean vs full sets. Lee et al. also show that near-duplicates and repeated substrings in training data can affect memorization and evaluation reliability.

But low overlap does **not** rule out:

- paraphrased leakage;
- translated leakage;
- answer-schema leakage;
- task-template leakage;
- solution-strategy leakage;
- distributional familiarity from pretraining.

For example, if the model saw "A startup raised Series B and posted 12 ML roles; write cautious outreach" but your benchmark says "A company closed a growth round and listed several AI roles; draft restrained sales copy," the exact n-gram overlap may be low. The task pattern may still be familiar.

## What High Overlap Can Prove

High overlap is also not proof of memorization. It can happen for harmless reasons:

- benchmark tasks share boilerplate instructions;
- domain terms repeat naturally;
- JSON schemas force repeated keys;
- outputs reuse required rubric language;
- two examples describe the same common public fact.

In your Week 10/11 work, this matters because benchmark examples may share terms like "public-signal restraint," "bench-capacity honesty," or "scheduling handoff." High overlap on those phrases does not mean the model memorized the answer. It may mean the benchmark has a consistent rubric vocabulary.

So high overlap means: inspect the overlap location. If the overlap is in boilerplate, schema keys, or required labels, it is weak evidence. If it is in the specific input facts, answer wording, or hidden ground-truth rationale, it is stronger evidence of contamination.

## Four Concepts to Keep Separate

**Direct memorization** means the model reproduces a specific example or answer because it saw that example during training. N-gram overlap is best at detecting this when the reproduction is verbatim.

**Benchmark leakage** means test information entered the training, prompt, fine-tuning, retrieval, or eval-development process. It can happen without exact copying. A developer may tune prompts against held-out examples, or synthetic generation may reuse a hidden answer pattern.

**Distributional familiarity** means the model has seen many examples of the same kind of task. This is not automatically contamination. A sales agent can legitimately learn the style of cautious outreach without memorizing your benchmark.

**Generalization** means the model applies a learned rule to a new instance whose specific facts and labels were not exposed. The hard part is that good generalization can look similar to contamination when the task family is narrow.

## Better Checks Than N-Gram Alone

A stronger contamination protocol layers several tests:

```text
1. Exact string / hash match:
   catches copied examples.

2. N-gram overlap:
   catches long shared substrings.

3. Near-duplicate search with embeddings or MinHash:
   catches paraphrased or lightly edited examples.

4. Metadata provenance:
   checks whether examples were created before or after training/evaluation boundaries.

5. Template audit:
   separates repeated boilerplate from leaked task-specific facts.

6. Performance comparison:
   evaluates whether flagged examples produce higher scores than clean examples.
```

The last step is crucial. Contamination only matters for evaluation reliability if it plausibly changes measured performance. A flagged overlap that does not affect score is a documentation concern. A flagged overlap that inflates performance is a model-card risk.

## A Concrete Interpretation Rule

For your benchmark, write contamination claims like this:

- **Low overlap:** "No evidence of exact or near-exact string reuse under this test."
- **High boilerplate overlap:** "Overlap appears concentrated in shared rubric/schema text; not evidence of answer memorization."
- **High fact/answer overlap:** "Potential contamination; inspect provenance and exclude or quarantine."
- **Low overlap but high semantic similarity:** "Possible paraphrase/template leakage; requires embedding or manual audit."

Avoid saying:

- "Low overlap proves the benchmark is clean."
- "High overlap proves memorization."

Those are stronger claims than the test supports.

## Bottom Line

N-gram overlap is a useful first-pass contamination test because it is simple, reproducible, and good at catching exact surface reuse. Its limitation is that modern LLM leakage is not only surface reuse. It can be paraphrased, templated, semantic, or procedural. So the defensible evaluation claim is not "clean because overlap is low." It is: "we checked exact overlap, near-duplicates, provenance, template leakage, and performance impact; within those limits, we found no evidence that contamination explains the reported result."

## Sources

1. Brown et al., "Language Models are Few-Shot Learners."  
   https://arxiv.org/abs/2005.14165

2. Lee et al., "Deduplicating Training Data Makes Language Models Better."  
   https://aclanthology.org/2022.acl-long.577/

3. Yang et al., "Rethinking Benchmark and Contamination for Language Models with Rephrased Samples."  
   https://arxiv.org/abs/2311.04850
