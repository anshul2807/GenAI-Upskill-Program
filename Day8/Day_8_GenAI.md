# Day 8 — Building study material with NotebookLM and using LLMs well

*NotebookLM practice and a companion exercise for Andrej Karpathy’s How I Use LLMs.*

## 1. Build a small source collection

Use [Day 6’s guided lesson](../Day6/Day_6_GenAI.md) and [Day 7’s quiz](../Day7/Day_7_GenAI.md) to answer a specific question: **When does a successful binary search give the wrong answer?**

1. Create a NotebookLM notebook named “Finding the first match”.
2. Add the two notes as separate sources using copied text. Give each a descriptive title and check that the code indentation and list examples survived the import.
3. Select only Day 6. Ask for the rule that lets a search discard part of the list. Then select both sources and ask for a counterexample to returning immediately on a match.
4. Open each citation. Check that the passage supports the exact claim, including the input, the target and the indexing convention.

Source selection matters. Day 6 explains how to keep a candidate. Day 7 provides code that deliberately omits this step. Combining the two without identifying their roles could turn a demonstration of a bug into a recommendation.

## 2. Generate a study sheet

**Prompt to try in NotebookLM**

> Using only the two selected sources, create a revision sheet for beginners. State the search contract, contrast one passing test with one failing test, and explain how to repair the bug. Cite the source for each example. Separate any new examples you invent from the source examples. If a detail is absent, say so.

**Reference answer for checking the output**

The input is sorted, indices start at zero and a missing target returns -1. The required answer is the smallest matching index.

| Day 7 input | Target | First midpoint | Required index | Immediate return |
| --- | --- | --- | --- | --- |
| [1, 4, 4] | 4 | 1 | 1 | Pass |
| [4, 4, 9] | 4 | 1 | 0 | Fail |

Both lists contain duplicates. The decisive difference is whether a matching value appears before the midpoint. As Day 6 explains, save a match as a candidate and continue searching to its left. If no earlier match appears, return the saved index.

## 3. Use an LLM as a tutor and a reviewer

A useful habit when working with LLMs is to choose the tool and the context for each step. A model cannot inspect a notebook in another app unless you provide the relevant content or connect it explicitly.

- **For recall**, close the study sheet and explain the repair from memory. Then ask a tutor to identify one missing idea without revealing the answer.
- **For alternative explanations**, provide the verified rule and ask for a diagram or analogy. Check where the analogy stops working.
- **For verification**, trace the algorithm or run a test. A second model agreeing with the first is weak evidence if both received the same mistaken premise.

**Tutor prompt**

> I will explain how to find the first match. Ask one question at a time. If I forget to save the current match, give me a case where searching left finds nothing. Wait for my prediction before explaining.

## 4. Practice — turn notes into retrieval questions

Use NotebookLM’s quiz feature or ask in chat for three questions with a separate answer key. Try these before opening the answers.

1. Why can a test containing duplicates still pass with the flawed code?
2. For [1, 3, 5, 5, 7] and target 5, what information must survive the search of indices 0 and 1?
3. A generated summary says, “Day 7 proves binary search fails whenever duplicates exist.” Which source example disproves that claim?

<details>
<summary>Check your answers</summary>

1. The first midpoint checked may already be the earliest occurrence.
2. Keep index 2 as the candidate. Neither earlier element is 5, so the answer remains 2.
3. Day 7’s [1, 4, 4] with target 4 returns index 1 correctly. The problem is the early return when an earlier match exists.

</details>

**Extension:** Generate an Audio Overview from both sources. Listen for how it describes the flawed function. Write down one claim, locate the original passage and correct any lost qualification before adding it to your study sheet.

**Takeaway:** Build study material from selected sources, check claims against the cited passages and test understanding with a fresh example.

## Suggested resources

- [8 Expert Tips for Getting Started with NotebookLM – Google](https://blog.google/innovation-and-ai/products/notebooklm-beginner-tips/)
- [Get Started with NotebookLM – University of Alberta](https://www.ualberta.ca/en/information-services-and-technology/news/2025/get-started-with-notebooklm.html)
- [AI in Assignment Design – Cornell University](https://teaching.cornell.edu/generative-artificial-intelligence/ai-assignment-design)