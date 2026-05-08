# What N-Gram Contamination Tests Can and Cannot Prove

When we evaluate language models, we often want to know whether the model is genuinely solving a benchmark or whether it has already seen the benchmark somewhere in training.

A common first check is **n-gram overlap**.

The idea sounds simple: compare benchmark examples against known training data, generated outputs, or other benchmark examples. If long token sequences overlap, maybe the benchmark is contaminated. If overlap is low, maybe the benchmark is clean.

But that interpretation is too strong.

N-gram overlap measures **surface-form reuse**. It does not directly measure memorization, leakage, or generalization.

The better mental model is:

> N-gram overlap is a smoke alarm, not a forensic report.

A high score means "inspect this."  
A low score means "we did not find simple string reuse."  
Neither result proves whether the model memorized or generalized.

## What N-Gram Overlap Actually Measures

An n-gram is a sequence of `n` tokens.

For example, in the sentence:

```text
The model followed the benchmark rubric.
```

Some 3-grams are:

```text
The model followed
model followed the
followed the benchmark
the benchmark rubric
```

An n-gram contamination test looks for shared token sequences between two corpora, such as:

- benchmark examples vs training data
- benchmark examples vs model outputs
- held-out examples vs development examples
- generated synthetic data vs original source examples

If long sequences match, that is evidence of possible copying or near-duplicate reuse.

That is useful. It is just narrower than people often assume.

## What Low Overlap Can Prove

Low overlap can rule out one specific failure mode:

> The benchmark example was copied verbatim, or near-verbatim, in the exact surface form being tested.

That matters. If an evaluation example has no long shared n-gram with known training or development material, then exact copying is less likely.

This is why n-gram overlap appears in contamination analysis for large models and benchmarks. The GPT-3 paper, for example, used overlap-based filtering to compare performance on cleaner benchmark subsets. Lee et al. also showed that duplicated data and repeated substrings can affect memorization and evaluation reliability.

But low overlap does **not** prove the benchmark is clean.

It does not rule out:

- paraphrased leakage
- translated leakage
- answer-schema leakage
- task-template leakage
- solution-strategy leakage
- distributional familiarity from pretraining

Suppose a model saw this during training:

```text
A startup raised Series B and posted 12 ML roles. Write cautious outreach.
```

Your benchmark says:

```text
A company closed a growth round and listed several AI roles. Draft restrained sales copy.
```

The exact n-gram overlap may be low.

But the task pattern is still familiar: funding signal, hiring signal, cautious sales copy. The model may not have memorized the sentence, but it may have seen enough structurally similar examples that the benchmark is less independent than the overlap score suggests.

So low overlap is limited negative evidence.

It means:

> We did not find exact surface reuse under this test.

It does not mean:

> This benchmark is clean.

## What High Overlap Can Prove

High overlap is also easy to over-interpret.

A high n-gram overlap score does not automatically prove memorization.

It can happen for harmless reasons:

- benchmark tasks share boilerplate instructions
- domain terms repeat naturally
- JSON schemas force repeated keys
- outputs reuse required rubric labels
- two examples describe the same public fact
- evaluation prompts use a standardized format

In a benchmark like Tenacious-Bench, examples may naturally share terms like:

```text
public-signal restraint
bench-capacity honesty
scheduling handoff
```

High overlap on those phrases does not mean the model memorized an answer. It may only mean the benchmark has consistent rubric vocabulary.

So the question is not only:

> How much overlap is there?

The better question is:

> Where is the overlap?

If overlap is concentrated in boilerplate, schema keys, or required labels, it is weak evidence of contamination.

If overlap appears in specific input facts, hidden ground-truth rationale, answer wording, or unique synthetic markers, it is much stronger evidence.

## Four Concepts That Get Confused

A lot of contamination conversations become fuzzy because four different concepts get collapsed.

## 1. Direct Memorization

Direct memorization means the model reproduces a specific example or answer because it saw that example during training.

N-gram overlap is strongest here, especially when the reproduction is close to verbatim.

If the model output contains a long exact phrase from a hidden answer key, that is suspicious.

## 2. Benchmark Leakage

Benchmark leakage means test information entered the training, prompting, fine-tuning, retrieval, or evaluation-development process.

Leakage does not require exact copying.

A team can leak benchmark information by tuning prompts against held-out examples, generating synthetic training data from test examples, or accidentally including answer schemas in the training set.

N-gram overlap may miss this if the leaked information is paraphrased or structural.

## 3. Distributional Familiarity

Distributional familiarity means the model has seen many examples of the same kind of task.

This is not automatically contamination.

For example, a model can learn the style of cautious sales outreach from many public examples without memorizing your benchmark.

But distributional familiarity still matters because it affects how independent your benchmark really is.

## 4. Legitimate Generalization

Generalization means the model applies a learned rule to a new instance whose specific facts and labels were not exposed.

This is what we want.

The hard part is that good generalization can look similar to contamination when the benchmark task family is narrow.

That is why one overlap score cannot settle the question.

## A Better Contamination Audit

A stronger contamination protocol layers several checks.

```text
1. Exact string / hash match
   Catches copied examples.

2. N-gram overlap
   Catches long shared substrings.

3. Near-duplicate search
   Catches lightly edited examples using MinHash, fuzzy matching, or embeddings.

4. Embedding similarity
   Catches semantically similar paraphrases that share few exact words.

5. Template audit
   Separates repeated boilerplate from leaked task-specific facts.

6. Provenance review
   Checks when and how each example was created.

7. Performance comparison
   Tests whether flagged examples score unusually higher than clean examples.
```

The last step is especially important.

Contamination only threatens evaluation reliability if it plausibly changes measured performance.

A flagged overlap that does not affect score may be a documentation issue.

A flagged overlap that inflates performance is a model-card risk.

## Practical Interpretation Rules

Here is the language I would use in an evaluation report.

## Case 1: Low Overlap

Say:

```text
No evidence of exact or near-exact string reuse under this test.
```

Do not say:

```text
The benchmark is clean.
```

## Case 2: High Boilerplate Overlap

Say:

```text
Overlap appears concentrated in shared rubric or schema text, not task-specific answer content.
```

Do not say:

```text
The model memorized the benchmark.
```

## Case 3: High Fact or Answer Overlap

Say:

```text
Potential contamination. Inspect provenance and quarantine or exclude the affected examples.
```

This is the strongest warning case.

## Case 4: Low Overlap but High Semantic Similarity

Say:

```text
Possible paraphrase or template leakage. Requires embedding-based or manual audit.
```

This is where n-gram overlap is weakest.

## What This Changes in a Model Card

A weak model card says:

```text
Contamination check passed, so the benchmark is clean.
```

A stronger model card says:

```text
We found no evidence of exact n-gram overlap under the implemented threshold. This reduces concern about simple surface copying, but it does not rule out paraphrased leakage, template leakage, answer-schema leakage, or distributional familiarity. We therefore treat this as one contamination screen, not proof of full benchmark cleanliness.
```

That is a much more defensible claim.

It tells the reader exactly what was tested, what was not tested, and how much confidence the result supports.

## Bottom Line

N-gram overlap is a useful first-pass contamination test because it is simple, reproducible, and good at catching exact surface reuse.

But modern benchmark leakage is not only surface reuse.

It can be paraphrased, templated, semantic, procedural, or caused by repeated exposure to the same task distribution.

So the defensible evaluation claim is not:

```text
Clean because overlap is low.
```

It is:

```text
We checked exact overlap, near-duplicates, provenance, template leakage, and performance impact. Within those limits, we found no evidence that contamination explains the reported result.
```

That is the difference between using contamination checks as a checkbox and using them as evidence.

## Sources

- Brown et al., "Language Models are Few-Shot Learners"  
  https://arxiv.org/abs/2005.14165

- Lee et al., "Deduplicating Training Data Makes Language Models Better"  
  https://aclanthology.org/2022.acl-long.577/

- Yang et al., "Rethinking Benchmark and Contamination for Language Models with Rephrased Samples"  
  https://arxiv.org/abs/2311.04850
