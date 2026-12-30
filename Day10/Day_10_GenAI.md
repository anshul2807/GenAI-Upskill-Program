# Day 10 — Week 2 module pack and quiz

**Module:** Finding the first occurrence with binary search  
**Audience:** Beginning Python students who can trace a loop and index a list  
**Goal:** Students will expose an early-return bug, repair it and explain why the repair still takes logarithmic time.

## 1. Lesson plan · 45 minutes

| Minutes | Teacher action | Student evidence |
| --- | --- | --- |
| 0–5 | Show slide 1 and collect predictions before revealing the midpoint. | Two expected indices |
| 5–15 | Model the first probe with slides 2 and 3. | A trace separating actual and required results |
| 15–25 | Use slide 4 to introduce a saved candidate. | Partners explain what each variable represents |
| 25–35 | Give pairs the slide 5 challenge. Have them swap and check traces. | A table of bounds, midpoint and candidate |
| 35–45 | Give the individual quiz with the answer key hidden. | Five independent responses |

**Teaching decision:** If students return -1 after a successful match, revisit the saved candidate with a single-element list. If they can explain the candidate, ask why scanning left one step at a time can be expensive.

## 2. Slide deck · Five classroom slides

### Slide 1 — Which index counts?

Search for 6 in each sorted list. Return the smallest matching zero-based index, or -1 if absent.

- A = `[1, 3, 6, 6, 9]`
- B = `[1, 6, 6, 8, 9]`

Write your answers before calculating the midpoint.

---

### Slide 2 — A tempting shortcut

```python
mid = (low + high) // 2
if values[mid] == target:
    return mid
```

Both lists start with bounds 0 and 4. Both have 6 at index 2. Which answer would this shortcut get wrong?

---

### Slide 3 — Same probe, different result

| List | First probe | Required index | Verdict |
| --- | ---: | ---: | --- |
| A | 2 | 2 | Correct |
| B | 2 | 1 | Misses the earlier 6 |

One passing example with duplicates cannot establish that the shortcut is correct.

---

### Slide 4 — Keep the best match so far

Initialize `best = -1`. While the inclusive interval is nonempty, check its midpoint.

- Smaller than target → move the lower bound to `mid + 1`.
- Greater than target → move the upper bound to `mid - 1`.
- Equal → save `mid` in `best`, then move the upper bound to `mid - 1`.

Return `best` after the loop. Once a match is saved, only a smaller index can improve it.

---

### Slide 5 — Trace it with a partner

Search B for 6. One partner updates the bounds. The other tracks the candidate. Explain why the first probe alone was insufficient.

<details>
<summary>Teacher reveal</summary>

| Low | High | Mid | Value | Best after probe |
| ---: | ---: | ---: | ---: | ---: |
| 0 | 4 | 2 | 6 | 2 |
| 0 | 1 | 0 | 1 | 2 |
| 1 | 1 | 1 | 6 | 1 |

The next interval is empty. Return 1.

</details>

## 3. Day 10 practice quiz · 5 points

Answer individually before opening the key. Each question is worth one point.

1. What does the repaired search return for an empty list?
2. For `[2, 2, 5, 7]` and target 2, give the initial midpoint and the required result.
3. Why must the algorithm save a match before continuing left?
4. An AI tutor says, “Finding any duplicate proves the earliest one was found.” Give a counterexample with the actual and expected indices.
5. Why does the repaired algorithm still take O(log n) time on a Python list?

<details>
<summary>Answer key and marking guidance</summary>

1. **-1.** The initial interval is empty.
2. **Midpoint 1, result 0.** Both numbers are required.
3. The remaining interval might contain no match. The saved index then supplies the answer.
4. For example, searching [4, 4, 9] for 4 immediately finds index 1, but index 0 is required. Accept any valid counterexample with both indices.
5. Every probe leaves at most half the interval to search, including when equality occurs. Index access takes constant time.

For any missed question, explain the correction using a different list before attempting the assignment.

</details>

## 4. Assignment — Review a proposed repair

Start from the [Day 7 function](../Day7/Day_7_GenAI.md). A reviewer proposes returning the midpoint and then adjusting one position left if the preceding element also matches. Interpret this as checking the preceding element **before** returning, with a guard against negative indices.

1. Predict the result of this proposal for `[3, 3, 3, 3, 8]` and target 3. Explain the failure.
2. Implement the saved-candidate approach. Submit the function and one trace showing a candidate changing twice.
3. Record expected and observed results for an empty list, a missing target, a unique match and repeated matches. Compare your function with [Day 9’s linear reference](../Day9/Day_9_GenAI.md).
4. Explain any AI assistance and how you checked it. If you worked independently, evaluate the reviewer’s proposed repair instead.
5. Be ready to trace a new input without assistance.

**Instructor check:** The proposed one-step adjustment moves from index 2 to 1 and misses index 0. For a trace with two improvements after the initial match, use seven identical values. The saved indices should be 3, 1 and 0.

## 5. Assignment rubric · 10 points

| Criterion | Full-credit evidence | Points |
| --- | --- | ---: |
| Counterexample | Correct prediction and explanation of the missed index | 2 |
| Implementation | Saves a match, shrinks the interval correctly and returns the saved result | 3 |
| Testing | All four categories with expected and observed results checked against the reference | 2 |
| Critical review | Identifies a specific suggestion and checks it with evidence | 1 |
| Independent explanation | Traces a fresh input and justifies the logarithmic bound | 2 |

Award one point per implementation behavior. For testing, award one point for coverage and one for comparison. For the other two-point criteria, award one point per stated component.

**Week 2 takeaway:** A lesson, quiz and assignment can assess the same skill at increasing depth. Students first predict an outcome, then explain it, and finally defend a repair on unfamiliar data.
