# Day 4 - signoff.md

**Asker:** Addisu Taye  
**Explainer:** Gersum Asfaw  
**Topic:** Evaluation and statistics  
**Gap:** What n-gram contamination tests can and cannot prove

---

## Gap Status: CLOSED

Before the explainer, I treated n-gram overlap as if it could directly answer whether a model memorized or generalized. I now understand that it measures surface-form overlap, not memorization itself. Low overlap can rule out simple exact copying under the tested threshold, but it cannot rule out paraphrased leakage, template leakage, distributional familiarity, or benchmark-development leakage.

The explainer closed the gap because it gave me a practical interpretation rule: high overlap is a warning sign that needs inspection, low overlap is limited negative evidence, and neither should be converted into a stronger claim than the test supports. I can now describe contamination checks in my evaluation artifacts more carefully.
