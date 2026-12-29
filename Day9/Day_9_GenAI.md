# Day 9 — Checking AI output and designing AI-resilient assessments

*Week 2 practical work · Fact-check ten AI answers and redesign one programming assignment.*

## 1. Decide what counts as evidence

The question “Does binary search work?” is too vague to grade. Use the [Day 7 implementation](../Day7/Day_7_GenAI.md) as the subject of the audit. It searches an ascending list, rounds the midpoint down and returns immediately on equality. Its **specification** requires the first matching index, or -1 if absent. Its **behavior** can differ from that specification.

For each answer, identify the claim, choose a way to check it and record the evidence. One counterexample can disprove an “always” claim. A few passing examples cannot prove it.

## 2. Fact-check ten AI answers

These are original AI-generated practice answers, including deliberate mistakes. The checks use hand traces of the Day 7 code and reasoning about its search interval.

| # | Question | AI answer | Verdict and evidence |
| --- | --- | --- | --- |
| 1 | What happens on an empty list? | “It reads index 0 and crashes.” | **Incorrect.** The bounds start at 0 and -1. The loop never runs and the function returns -1. |
| 2 | Where does it find 4 in [4, 4, 9]? | “It returns 0 because the function is named first_index.” | **Incorrect.** The midpoint is 1. Equality triggers an immediate return of 1. The required index is 0. |
| 3 | Do all duplicates cause a wrong answer? | “Yes, repeated values always break this code.” | **Incorrect.** In [1, 4, 4], the midpoint is 1, already the first 4. |
| 4 | What is the initial midpoint of a six-item list? | “Index 2.” | **Correct.** The inclusive bounds are 0 and 5, so (0 + 5) // 2 = 2. |
| 5 | Can it miss a value in an unsorted list? | “Yes, it can miss 3 in [3, 1, 2].” | **Correct.** It checks 1 and then 2, discarding index 0 on the first step. This input violates the sorted-list assumption. |
| 6 | Is zero a safe missing-value marker? | “Yes, zero indicates no matches.” | **Incorrect.** Searching [7] for 7 returns 0, a valid index. The agreed marker is -1. |
| 7 | How many elements does it inspect for target 8 in [1, 3, 5, 7]? | “Three.” | **Correct.** It probes indices 1, 2 and 3, then the lower bound becomes 4. Count probes separately from comparisons. |
| 8 | What is the worst-case running time on a Python list? | “O(log n).” | **Correct.** Each unsuccessful probe removes the midpoint and at least half of the remaining candidates. List indexing takes constant time. |
| 9 | Does the iterative version need a stack frame per probe? | “Yes, so it uses O(log n) extra space.” | **Incorrect.** The loop reuses a fixed number of index variables. Auxiliary space is O(1) under the standard word model. |
| 10 | Can we fix the first-match bug by moving left on equality and changing nothing else? | “Yes, just replace the return with high = mid - 1 and continue.” | **Incorrect.** For [7] and target 7, the loop exits and returns -1. Save the candidate before moving left and return it after the loop. |

**Audit result:** Four answers hold up and six need correction. This deliberately mixed practice set cannot estimate a model’s general accuracy.

## 3. Redesign one assignment

**Original task:** Submit a Python function that returns the first occurrence of a target in a sorted list.

**Revised task:** Review the Day 7 function as if it were a teammate’s proposed solution. Show how you know whether the fix works.

1. **Predict independently.** Before running code, write down a failing input and a passing input that both contain duplicates. Record expected and predicted indices.
2. **Review an AI suggestion.** Ask an assistant for a repair. Keep the relevant prompt and response. Identify one claim you can test and explain what result would disprove it. Students without tool access can review answer 10 above.
3. **Implement and test.** Submit the patch and a table of expected and observed results. Include an empty list, a missing target, a single match and repeated matches. Derive expectations independently with the reference check below.
4. **Defend the reasoning.** In class, trace a fresh example without AI. Explain what the saved candidate means and why discarding the right half is safe on equality.

```python
def reference_index(values, target):
    for index, value in enumerate(values):
        if value == target:
            return index
    return -1
```

The reference uses a linear scan, so it avoids repeating a midpoint error. Use it to check correctness. Assess the efficiency of the submitted search separately.

| Evidence | Points |
| --- | ---: |
| Correct predictions and traces for both duplicate cases | 2 |
| AI claim evaluated with a specific test and conclusion | 2 |
| Working repair with recorded results for all four input categories | 3 |
| Independent trace and explanation of why the candidate survives | 3 |

## 4. Practice — challenge a plausible fix

A student proposes moving one position left after finding a match, provided the preceding value is equal. Try [2, 2, 2, 2, 9] with target 2.

**Check:** The first midpoint is 2. Moving left once gives index 1, while the correct answer is 0. Repeating that step until the value changes would recover the first match but could take linear time. Saving the candidate and continuing binary search on the left preserves logarithmic worst-case time.

**Takeaway:** Ask learners to test a claim, explain a counterexample and defend a solution on a new input. Those actions make their reasoning visible even when AI helps draft the code.
