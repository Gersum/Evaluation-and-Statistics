# Day 4 - Addisu Taye's Sharpened Question

**Asker:** Addisu Taye  
**Explainer:** Gersum Asfaw  
**Topic:** Evaluation and statistics  
**Subtopic:** Contamination tests and what they can and cannot prove; the limits of n-gram overlap  
**Date:** Day 4, Week 12

## The Gap

In my Week 10/11 benchmark evaluation work, I used or inspected simple contamination checks based on n-gram/string overlap. The confusing part is that the signal is not stable enough to interpret confidently:

- some model outputs look suspiciously close to known benchmark phrasing, but n-gram overlap does not flag them;
- some outputs get high overlap even though the model appears to be legitimately solving a structurally similar task;
- a low overlap score can make a benchmark look "clean" even if leakage happened through paraphrase, instruction pattern, answer schema, or distributional familiarity.

So my gap is not "how do I compute n-gram overlap?" It is: **what kind of contamination claim can an n-gram test support, and what kinds of memorization or leakage remain invisible even when overlap is low?**

## Final Research Question

For my Week 10/11 benchmark evaluation work, what can n-gram overlap contamination tests realistically prove or rule out about memorization, benchmark leakage, and generalization? Specifically, how should I interpret a low-overlap result versus a high-overlap result when model outputs may share structure, paraphrased content, answer schemas, or distributional familiarity with benchmark examples, and what additional checks should I use before calling an evaluation set "clean"?

## Connection to Existing Work

- Week 10/11 benchmark examples and evaluation outputs: the model sometimes produced outputs that looked close to known examples or benchmark phrasing.
- Contamination checking code or reports: overlap-style tests were used as evidence that examples were or were not suspicious.
- Model-card / evaluation write-up: reliability claims depend on not overstating what contamination tests prove.

## Why This Matters Beyond My Work

Many FDE evaluations rely on small custom benchmark sets. If I over-trust low n-gram overlap, I may claim an evaluation is clean when leakage happened through paraphrase or task-template familiarity. If I over-interpret high overlap, I may accuse a model of memorization when it is using legitimate shared terminology or solving a repeated structure. Closing this gap helps me write more careful evaluation claims across future client-facing benchmarks.

## Four-Property Check

| Property | Status |
|---|---|
| Diagnostic | Names the specific gap: what n-gram contamination tests can and cannot prove |
| Grounded | Tied to Week 10/11 benchmark examples, contamination reports, and evaluation reliability claims |
| Generalizable | Applies to many FDE benchmark/evaluation settings |
| Resolvable | A colleague can close it in one explainer with examples of low-overlap leakage, high-overlap false alarms, and better complementary checks |
