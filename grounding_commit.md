# Day 4 - grounding_commit.md

## Grounding Commit Target

**Portfolio artifact:** Week 11 `tenacious-bench` contamination report and model-card evaluation limitations.

## What Should Change

Add a contamination-claim footnote wherever the benchmark currently says the contamination check passed. The wording should distinguish exact overlap evidence from stronger cleanliness claims:

```text
The contamination check found no exact n-gram overlap under the implemented threshold. This rules out simple surface copying under that test, but it does not rule out paraphrased leakage, template leakage, answer-schema leakage, or distributional familiarity. We therefore treat this as one contamination screen, not proof that the benchmark is fully clean.
```

## Why This Change Is Grounded in Today's Learning

The explainer for Addisu clarified that n-gram overlap tests measure surface-form reuse. They are useful for finding exact or near-exact copied strings, but they do not directly prove memorization, generalization, or complete cleanliness. That changes how evaluation claims should be written in `tenacious-bench`: the artifact should report what the test actually rules out, and name what remains untested.

## Concrete Follow-Up Checklist

- Keep exact/hash or n-gram overlap checks for copied strings.
- Add near-duplicate or embedding similarity checks for paraphrases.
- Separate boilerplate/schema overlap from task-specific fact or answer overlap.
- Track provenance dates for benchmark items and source materials.
- Compare performance on flagged vs unflagged examples when possible.
- Use cautious model-card language: "no evidence of exact overlap under this test," not "clean."
