# Day 1 — Orientation, account setup and generative AI

**Anshul Singh** · Mentor GenAI Upskill Program · Week 1 · 4.5 hours

## 1. What is generative AI?

Generative AI learns patterns from examples and uses them to create content such as text, code, images or audio. A **prompt** is the instruction or input that guides what the system produces.

Imagine you have a collection of solved DSA problems. You can use it for two different tasks.

| Task | Example |
| --- | --- |
| Classification | Assign a problem to one category from a fixed list, such as graphs, trees or arrays. |
| Generation | Write a new graph problem for beginners, including a sample input and the expected output. |

### How the terms fit together

- **Artificial intelligence (AI)** covers systems that perform tasks such as planning, prediction and language generation.
- **Machine learning (ML)** is a branch of AI in which systems learn patterns from data. For example, a spam filter can learn from labelled emails.
- **Deep learning** is a form of machine learning that uses neural networks with multiple layers. Many generative models use it.
- **Large language models (LLMs)** learn patterns in language. They can generate explanations, code and questions.

GPT is a family of models. ChatGPT is an application through which you can interact with models and tools.

## 2. How an LLM generates text

During **training**, a model adjusts numerical values called *weights* as it learns from examples. During **inference**, the model uses its learned weights to generate a response to your prompt.

### Follow one prediction

1. **Split the input.** A tokenizer breaks the prompt into tokens. A token might be a word, part of a word or a punctuation mark.
2. **Use context.** A transformer uses attention to weigh which parts of the available context matter for the next prediction.
3. **Predict.** The model assigns probabilities to possible next tokens. A decoding rule selects one of them.
4. **Repeat.** The selected token joins the context. Generation continues until a stopping condition or length limit is reached.

For example, a model might complete a sentence in these steps. The exact token boundaries depend on the tokenizer.

| Current text | Possible continuation |
| --- | --- |
| The capital of India is | New |
| The capital of India is New | Delhi |

### Why a convincing answer can still be wrong

A **hallucination** is a plausible claim that is false or unsupported. A model can generate a convincing explanation without checking the facts or running the code.

> False claim — “Binary search works on any unsorted array.”

Try standard ascending-order binary search on `[2, 3, 1]`. The middle value is `3`.

- **Search for 2.** The algorithm moves left and finds it at index 0. This test passes.
- **Search for 1.** The algorithm again moves left and discards the right side, where `1` sits. This test fails.

**Teaching takeaway:** A single passing test can hide a broken assumption. Check that the input is sorted before using standard binary search.

## 3. Day 1 setup and practice

### Course study — 2.5 hours

Work through the first study block of [Generative AI for Everyone by Andrew Ng](https://www.deeplearning.ai/courses/generative-ai-for-everyone/). Write down one use of GenAI in your classes and one limitation you would explain to students.

### Account setup and first prompts — 2 hours

Choose [ChatGPT](https://chatgpt.com), [Claude](https://claude.ai) or [Gemini](https://gemini.google.com). Sign in or create an account, then open a new chat. Use sample data and keep student names, IDs and private submissions out of the prompt.

#### First prompt

```text
Write binary search in C++.
```

#### Revised prompt

```text
Write a C++17 function that returns the first index of a target
in a sorted vector of integers, or -1 if absent. Use zero-based
indexing and O(log n) time. Explain how you handle duplicates
and an empty vector.
```

### Check the generated code

Run both versions against the following cases. The expected results follow the revised prompt.

| Input vector | Target | Expected first index |
| --- | ---: | ---: |
| `[1, 2, 2, 2, 5]` | 2 | 1 |
| `[1, 3, 5]` | 4 | -1 |
| `[]` | 7 | -1 |

If the first version returns index 2 for the first test, it found a valid match. Only the revised prompt specifies the **first** occurrence. Check whether the revised solution keeps searching to the left after finding a match.

## 4. Daily tracker

- [ ] Record the date, actual hours spent and status.
- [ ] Write one sentence about what you learned.
- [ ] Add a proof link to your notes, screenshots or test results.
