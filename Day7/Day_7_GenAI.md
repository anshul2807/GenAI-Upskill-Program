# Day 7 — Lesson plans, rubrics and quizzes with AI

*Hands-on practice with ChatGPT · Computer science · Beginner programming*

## 1. Design the assessment first

Build on [Day 6’s binary search lesson](../Day6/Day_6_GenAI.md). Today the learner acts as a tester. Given a function that should return the first matching index, can they design an input that exposes a bug and explain why it works?

An AI assistant can draft activities quickly. The teacher’s job is to check that the lesson gives students practice in the same skill the rubric rewards. A quiz about the definition of binary search alone would miss the testing objective.

## 2. Reusable planning prompt

> Design a 30-minute beginner lesson on testing a search function. Inputs are sorted integer lists, indices start at zero, and a missing target returns -1. Students must construct a failing test for a function that returns the first midpoint match it encounters. Use the lower midpoint for even-length intervals. Include a worked example, pair practice, an independent quiz and a four-point rubric. Keep answers separate. Trace each example to verify that it behaves as claimed.

## 3. Worked lesson plan

Use this deliberately flawed implementation throughout the lesson.

```python
def first_index(values, target):
    low, high = 0, len(values) - 1
    while low <= high:
        mid = (low + high) // 2
        if values[mid] == target:
            return mid
        if values[mid] < target:
            low = mid + 1
        else:
            high = mid - 1
    return -1
```

| Minutes | Activity | Evidence of learning |
| --- | --- | --- |
| 0–5 | Ask whether a search can find the correct value at the wrong index. | Each student predicts an example. |
| 5–12 | Trace the two examples below on the board. | Students label expected and actual indices. |
| 12–22 | In pairs, design two lists with duplicates. Make one pass and one fail for the same target. | Partners exchange lists and verify each trace. |
| 22–30 | Complete the quiz individually without AI. | Collect the written explanation for question 3. |

**Worked comparison:** Search for 4 in both lists.

- In `[1, 4, 4]`, the first midpoint is index 1. The function returns 1, which is correct.
- In `[4, 4, 9]`, the first midpoint is also index 1. The function returns 1, but the first 4 is at index 0.

Both lists contain duplicates. Only the second exposes the bug because an earlier match exists to the left of the midpoint.

## 4. Student quiz

1. What does the function return for an empty list and target 7? Explain whether the loop runs.
2. For `[1, 2, 2, 8]` and target 2, does the test expose the bug? Show the first midpoint.
3. Create a sorted list of five integers that exposes the bug for target 6. Give the expected index, trace the actual return and explain the difference.

### Teacher’s answer key

1. **-1.** The initial bounds are 0 and -1, so the loop condition is false.
2. **No.** The lower midpoint is index 1, already the first 2.
3. **One valid answer** is `[1, 6, 6, 8, 9]`. The first 6 is at index 1. The midpoint is index 2, where the function immediately returns 2. It never checks whether another 6 appears earlier. Accept any example that satisfies the question.

## 5. Four-point rubric for question 3

Award one point for each observable criterion. Use questions 1 and 2 as ungraded checks.

| Criterion | Evidence for one point |
| --- | --- |
| Test design | A sorted five-element list makes the function return a later 6. |
| Expected output | The student identifies the first 6 using zero-based indexing. |
| Actual output | The student shows the midpoint calculation and the returned index. |
| Explanation | The student links the early return to the missed earlier occurrence. |

**Calibration exercise:** A student writes, “For [1, 6, 6, 8, 9], I expected 1. The midpoint is (0 + 4) // 2 = 2, so it returns 2.” Score **3/4**. The response needs a causal explanation. Ask, “Which part of the list did the return statement prevent you from checking?”

## 6. Practice reviewing AI output

Give the assistant this follow-up prompt:

> A proposed failing test is [1, 2, 6, 6, 9] with target 6. Trace the code before accepting the test. If it passes, change exactly one element to make it fail while preserving sorted order. Show both expected and actual indices.

**Check:** The original returns 2, the correct first index. Changing the second element from 2 to 6 produces `[1, 6, 6, 6, 9]`. The expected index becomes 1 while the actual return stays 2.

**Takeaway:** Start with an observable skill, use it to design the activity and rubric, and verify each AI-generated quiz answer against the actual code.

## Suggested resources

- [Integrating AI into Your Classroom and Assignments – University of Nevada, Reno](https://www.unr.edu/ai/teaching-with-ai/curriculum)
- [AI Fluency: Designing Assessments and Summarizing Student Work – NC State University](https://teaching-resources.delta.ncsu.edu/ai-designing-assessments/)
- [Practical AI Guidance for Educators – George Brown Polytechnic](https://www.georgebrown.ca/teaching-and-learning-exchange/educational-technology/teaching-with-ai/generative-ai/practical-ai-guidance)