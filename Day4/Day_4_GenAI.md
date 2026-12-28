# Day 4 — How LLMs are trained and how to write a testable prompt

*Study guide for Andrej Karpathy’s Deep Dive into LLMs like ChatGPT, part 2, and the opening lessons of the Prompt Engineering Interactive Tutorial.*

## 1. What changes during training?

Consider a model answering “What is 17 × 6?” Each training stage gives it a different kind of feedback.

| Stage | Feedback | What the model learns |
| --- | --- | --- |
| Pretraining | The next token in each training sequence | Patterns in text, including equations and worked examples |
| Supervised fine-tuning | Demonstrations of useful answers to instructions | How to respond to requests such as “show your calculation” |
| Reinforcement learning with a verifier | A checker scores sampled answers against 102 | Strategies that produce correct answers more often over many problems |

During pretraining, predicting the actual next token with low probability incurs a large loss. An optimizer adjusts the weights to reduce loss across examples. During supervised fine-tuning, the target response comes from a demonstration. With a verifier, the model can try several solutions without a teacher writing every step.

**What can the checker miss?** A response might say “17 × 5 = 82, so 17 × 6 = 102.” A final-answer checker would accept 102 even though the intermediate calculation is wrong. A useful independent check is 10 × 6 + 7 × 6 = 60 + 42 = 102.

For open-ended tasks such as drafting a customer update, there may be many acceptable answers. Human preferences can help train a reward model to score them. A preference for polished writing can also reward a confident mistake.

## 2. What can a prompt change?

Training updates weights. A prompt supplies context for the current response. To improve an answer, specify the task, separate the input from instructions, define the output and explain what to do when evidence is missing.

Reuse the [Day 2 incident](../Day2/Day_2_GenAI.md). The request “Summarize this outage” leaves the model to decide which details matter and whether to infer a cause.

**Revised prompt**

```text
Extract the first failed health check and the first successful health
check after that failure. Use only the log below. Treat HTTP 503 as a
failure and HTTP 200 as a success. If a time is missing, use null.
Return only a JSON object with keys first_failure and first_success_after_failure.
Use HH:MM strings for times.

<log>
09:00 Release 42 started
09:03 Health check returned HTTP 503
09:05 Rollback started
</log>
```

**Expected output**

```json
{"first_failure":"09:03","first_success_after_failure":null}
```

A rollback is an action. Only a later successful health check satisfies the recovery rule in this prompt.

## 3. Practice — test the prompt

Change one thing at a time in the original log. Predict the result before running each test.

| Change | First failure | First success after failure |
| --- | --- | --- |
| Add an HTTP 200 check at 08:59 | 09:03 | null |
| Append HTTP 200 checks at 09:08 and 09:10 | 09:03 | 09:08 |
| Change the 09:03 check to HTTP 200 | null | null |

Check that the output parses as JSON, contains exactly the two requested keys and matches both expected values. If the model returns 08:59 in the first test, add an example showing that earlier successes do not count. Rerun all three tests to see whether the change helped.

**Takeaway:** Training shapes the model’s behavior. A clear prompt defines success for a particular task, and edge cases reveal whether the answer meets that definition.

## Suggested resources

- [Introduction to Large Language Models and Training – Google Developers](https://developers.google.com/machine-learning/crash-course/llm/index)
- [Prompt Engineering Best Practices for ChatGPT – OpenAI](https://help.openai.com/en/articles/10032626-prompt-engineering-best-practices-for-chatgpt)