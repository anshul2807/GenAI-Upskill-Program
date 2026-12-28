# Day 6 — Using AI in teaching

*Week 2 study guide for AI Fluency for Educators (Anthropic, Coursera)*

## 1. Start with the learning objective

Ask what the learner should be able to do independently by the end of the lesson. That determines which work to give the AI and which work to leave with the student.

For example, if the objective is to **explain why a search returns the first matching index**, a complete solution can hide a gap in understanding. A tutor can instead ask the learner to trace one iteration and explain which positions remain possible.

## 2. Apply the four Ds in the classroom

| Skill | Teaching decision | Example |
| --- | --- | --- |
| Delegation | Decide who does each part. | AI drafts practice cases. The teacher checks them. Students predict the results. |
| Description | Specify the audience, objective and limits. | Ask for one question at a time using zero-based indexing and no solution code. |
| Discernment | Check the teaching value and accuracy. | Trace the example by hand. Check whether a hint gives away the answer. |
| Diligence | Protect learners and explain how AI was used. | Use synthetic responses, follow school policy and keep grading decisions with the teacher. |

## 3. Worked lesson — finding the first match

**Objective:** Given a sorted list with duplicate values, students can explain why finding a match may be insufficient and justify the next search interval.

**Warm-up (3 minutes).** Show `[2, 4, 4, 4, 9]` and target `4`. A search checks index 2 first. Ask students to write down whether it can stop and why.

**Guided practice (7 minutes).** Use the following prompt with a fictional student response.

> Act as a tutor for a beginner learning binary search. We need the first occurrence using zero-based indexing. The list is [2, 4, 4, 4, 9] and the target is 4. The student says, “I found 4 at index 2, so I’m done.” Acknowledge what is correct, then ask one question that tests their reasoning. Do not give the final index or write code. Wait for a reply.

**Example feedback:** “You found a matching value. What would you have to check before you could say it was the earliest match?”

**Teacher’s check:** Index 2 is a valid candidate. Save it and search indices 0 through 1 for an earlier match. Index 1 contains 4, and index 0 contains 2. The first match is therefore index 1. Keeping the candidate matters when the left side contains no match.

**Independent exit ticket (5 minutes).** Without AI, trace the same decision for `[1, 3, 5, 5, 7]` and target `5` after checking index 2. Explain what to retain and what to search next.

**Answer key:** Retain index 2 and search indices 0 through 1. Neither value matches, so return 2. This case tests whether the student can explain why the original candidate must be kept.

## 4. Give feedback without replacing assessment

Use a short rubric to review an explanation. Award one point per demonstrated skill.

- Identifies the current match as a candidate.
- Explains why only earlier positions can improve the answer.
- Retains the candidate if the remaining search finds no match.

A response such as “Go left because there might be another 5” addresses the second criterion. Ask what the learner would return if no other 5 appears. A teacher can use that answer to distinguish an incomplete explanation from a misunderstanding.

## 5. Practice exercises

1. **Adapt the lesson.** Ask AI for a screen-reader-friendly version of the warm-up. Check that each index is paired with its value and that the activity works without color or a diagram.
2. **Audit a hint.** A tutor says, “The answer is index 1. Can you see why?” Rewrite it as a question that preserves the student’s work. Compare your version with the guided example.
3. **Check transfer.** Create a case with no match. Specify the return convention first. For example, if the rule is to return -1, searching for 6 in [1, 3, 5, 7] should return -1. Ask the learner why no candidate was saved.

**Takeaway:** Use AI to prepare examples and ask targeted questions. Check learning with a fresh problem that students explain independently.

## Suggested resources

- [Teaching with AI – OpenAI](https://openai.com/index/teaching-with-ai/)
- [AI in Teaching and Learning – Cornell University](https://teaching.cornell.edu/generative-artificial-intelligence)