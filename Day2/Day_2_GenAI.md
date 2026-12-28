# Day 2 — How generative AI works, its uses and limits

*Study guide for Generative AI for Everyone, part 2, and the opening of AI Fluency: Framework and Foundations.*

## 1. How a language model generates an answer

A language model splits the prompt into tokens. A token can be a word, part of a word or punctuation. Given the tokens so far, the model estimates a probability for each possible next token. The system selects one, adds it to the context and repeats until it reaches a stopping condition.

Consider “The deployment failed because …”. Both “the database was unavailable” and “the build timed out” sound plausible. Without logs, the model has no evidence for either cause. A more specific prompt can guide the format, but only evidence can establish the cause.

## 2. Where does it help?

| Task | Useful output | How to check it |
| --- | --- | --- |
| Summarize an incident | Timeline with supporting log lines | Compare timestamps and distinguish observations from guesses |
| Generate tests | Edge cases and expected results | Derive expected values from the specification, then run the tests |
| Classify feedback | Suggested category for each comment | Compare with human labels, especially for ambiguous comments |

For exact totals, use a spreadsheet formula or a program. A model can help write the formula. Check the selected range and try a small example with a known answer.

## 3. Practice — extract facts from a short log

```text
09:00  Release 42 started
09:03  Health check returned HTTP 503
09:05  Rollback started
```

> Use only these lines. Give the first observed failure and its timestamp. State the root cause and recovery time only if supported. Write “unknown” for missing facts.

**Expected answer:** The first observed failure was HTTP 503 at 09:03. Root cause and recovery time are unknown.

A rollback starting does not establish that service recovered. Look for a successful health check before reporting recovery. As a second test, add “09:08 Health check returned HTTP 200”. The first observed success is now 09:08, but the root cause is still unknown.

## 4. First steps in AI fluency

Start by deciding what to delegate. Here the model can extract events, while the engineer checks the evidence and decides what to communicate. Describe the desired output and the rule for missing information before asking for a draft.

**Takeaway:** A fluent answer can contain unsupported claims. Give the model evidence and test whether it leaves gaps visible.

## Suggested resources

- [What is Generative AI? – IBM](https://www.ibm.com/think/topics/generative-ai)
- [Introduction to Large Language Models – Google Developers](https://developers.google.com/machine-learning/crash-course/llm/index)