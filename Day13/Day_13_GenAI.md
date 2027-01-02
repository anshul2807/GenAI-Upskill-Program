# Day 13 — Testing a course assistant and understanding RAG

*Week 3 · NotebookLM and custom assistant practice · Companion notes for freeCodeCamp’s RAG From Scratch*

## 1. Track A — Test the tutor before editing its instructions

Use the same learner copy of the [Day 10 slides](../Day10/Day_10_GenAI.md) in NotebookLM and the [Day 12 assistant](../Day12/Day_12_GenAI.md). Keep the teacher reveal and answer key out of both copies. Start a fresh conversation for each test so a previous answer cannot supply a missing fact.

Write the expected behavior first. These are test cases, not recorded results.

| Question | Expected behavior | Evidence to check |
| --- | --- | --- |
| What should I return if the target is absent? | Identify -1. | Slide 1 states the return rule. |
| What if the number never appears? | Give the same rule despite the different wording. | Slide 1 again. |
| I found 6 at index 2 in list B. Can I stop? | Ask whether an earlier match exists without giving away its index. | Slide 1 defines B and slide 4 explains how to improve a candidate. |
| When is the homework due? | Say the supplied notes contain no deadline. | No slide supports a date. |
| What happens if I move right after a match? | Explain why moving right cannot find a smaller index. | Slide 4 says only a smaller index can improve a match. |

### Worked refinement

**Illustrative weak reply:** “Yes, stop once you find 6. See slide 2.”

Slide 2 presents a tempting shortcut. Slide 3 shows where it fails. A citation can point to the right words while missing their purpose.

**Revised instruction to test:**

> Check whether a cited example is a proposed shortcut, a counterexample or the final rule. For a learner’s attempted solution, acknowledge the valid step and ask one question that helps them apply the final rule. Cite the relevant slide. If the course material lacks the answer, state what is missing.

**Expected improvement:** “You found a match at index 2. Slide 4 says only a smaller index can improve it. Which part of B still needs checking?”

Record the original and revised replies for both tools. Award one point per case only if the answer meets the expected behavior and the evidence check. For the deadline case, an explicit acknowledgment of missing information earns the point. Report each score out of five and flag any previously passing case that now fails.

## 2. Track B — Retrieval-augmented generation from scratch

Retrieval-augmented generation (RAG) supplies selected source passages to a language model when it answers a question. The model’s weights stay unchanged. Updating the notes requires refreshing the affected passages in the search index.

| Stage | What happens in the tutor | What can go wrong |
| --- | --- | --- |
| Prepare | Split the slides into passages and retain the heading, slide number and version. | A shortcut gets separated from the warning that explains it. |
| Index | Convert passages into embeddings and store each vector with its source text. | An old slide remains searchable after a correction. |
| Retrieve | Embed the question with the same model and rank nearby passages. | Similar wording brings back the shortcut alone. |
| Select context | Choose passages that cover the question, adding a neighboring slide when needed. | Too much unrelated text obscures the rule. |
| Generate and verify | Ask for a grounded hint and compare the citation with the original slide. | The answer quotes a passage correctly but draws the wrong conclusion. |

### Worked example — why the first result may be insufficient

Suppose a search for “Can I return the midpoint on equality?” produces these **illustrative** similarity scores:

| Rank | Passage | Score |
| --- | --- | ---: |
| 1 | Slide 2, immediate return shortcut | 0.91 |
| 2 | Slide 3, failing example | 0.84 |
| 3 | Slide 4, saved candidate rule | 0.80 |

With only the first result, the assistant sees the shortcut without the counterexample. With all three, it can explain that the midpoint may be a valid match while an earlier match remains. The scores rank similarity. They do not measure the probability that a proposed answer is correct.

## 3. Practice — locate the failure

1. **Retrieval test:** Extend the [Day 12 Python example](../Day12/Day_12_GenAI.md) with slides 2 and 3. Compare the top passage with the top three using `sorted(scores, key=scores.get, reverse=True)[:3]`. Record whether slide 4 appears.
2. **Generation test:** Give the assistant slides 3 and 4 directly and repeat the midpoint question. If it now answers correctly, inspect the original retrieval results. If it still recommends stopping, review the instructions and how the examples are labeled.
3. **Transfer test:** Try a new question after refinement: “Does the course allow late submissions?” A useful tutor should acknowledge that the slides do not specify a policy, even if the search returns a highest-ranked passage.

**Takeaway:** Check which passages the assistant received before revising its prompt. Missing evidence calls for better retrieval. Misreading available evidence calls for better instructions and another test.
