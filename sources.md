# Day 4 - sources.md

**Explainer question:** What can n-gram overlap contamination tests prove or rule out about memorization, benchmark leakage, and generalization?

---

## Source 1 - Language Models are Few-Shot Learners

**Citation:** Brown et al., "Language Models are Few-Shot Learners." NeurIPS 2020.  
**URL:** https://arxiv.org/abs/2005.14165  
**Type:** Primary research paper  
**Why it is load-bearing:** The GPT-3 paper includes a benchmark contamination analysis using n-gram overlap and compares performance on clean subsets. It supports the explainer's claim that overlap tests can identify potentially dirty examples but do not automatically prove performance inflation or memorization.

## Source 2 - Deduplicating Training Data Makes Language Models Better

**Citation:** Lee et al., "Deduplicating Training Data Makes Language Models Better." ACL 2022.  
**URL:** https://aclanthology.org/2022.acl-long.577/  
**Type:** Primary research paper  
**Why it is load-bearing:** This paper shows that near-duplicates and repeated substrings in language-model datasets can increase memorization and train/test overlap. It grounds the explainer's distinction between exact string reuse, near-duplicate contamination, and evaluation reliability.

## Source 3 - Rethinking Benchmark and Contamination for Language Models with Rephrased Samples

**Citation:** Yang et al., "Rethinking Benchmark and Contamination for Language Models with Rephrased Samples." 2023.  
**URL:** https://arxiv.org/abs/2311.04850  
**Type:** Research paper  
**Why it is load-bearing:** This paper argues that string-matching decontamination is insufficient because paraphrasing or other transformations can bypass simple overlap checks. It supports the explainer's warning that low n-gram overlap cannot rule out semantic or paraphrased leakage.

## Hands-On Pattern Used

**Pattern:** Layered contamination audit.  
**Checks:** exact/hash match, n-gram overlap, near-duplicate search, embedding similarity, template audit, provenance review, and performance comparison on flagged vs clean subsets.
