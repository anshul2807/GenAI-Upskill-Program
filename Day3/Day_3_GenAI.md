# Day 3 — AI fluency, responsible use and how LLMs are built

*Study guide for AI Fluency: Framework and Foundations and the first part of Andrej Karpathy’s Deep Dive into LLMs like ChatGPT.*

## 1. The four Ds of AI fluency

Apply the framework to a customer update after the incident in [Day 2](../Day2/Day_2_GenAI.md).

| Skill | Question | Decision |
| --- | --- | --- |
| Delegation | Which work should AI do? | Ask for a draft. Keep the release decision with the incident owner. |
| Description | What does a good response look like? | Request two plain-language sentences using only the supplied events. |
| Discernment | Which claims need checking? | Trace each time and claim to a log line. Reject an unsupported recovery claim. |
| Diligence | Who is accountable for the result? | Use an approved tool, remove sensitive data, disclose AI assistance when required and get human approval. |

## 2. How a language model is built

1. **Prepare data.** Collect permitted text, remove duplicates and filter low-quality or sensitive material. Filtering can miss private information and leave biases in the data.
2. **Tokenize.** A tokenizer converts text into a sequence of integer IDs. A word can span several IDs, so a context limit measured in tokens is different from a word limit.
3. **Pretrain.** A transformer uses attention to combine information from earlier tokens. During training, the actual next token supplies the target. The training process adjusts the model’s weights to give observed continuations higher probability.
4. **Post-train.** Examples of useful responses and feedback help shape how the model follows instructions. The resulting assistant can still produce confident errors.
5. **Run inference.** The model generates tokens using its trained weights and the current context. Giving it a log in a prompt supplies temporary evidence. It does not update the weights during ordinary inference.

## 3. Why this matters for safe use

A model can learn common patterns in incident reports, including the phrase “service has been restored”. It cannot infer the current state of a particular service from that pattern. Supply approved evidence and check each factual claim before publication.

- **Privacy:** Remove access tokens, customer identifiers and private URLs before sharing logs. Use synthetic examples for practice.
- **Fairness:** When classifying support requests, compare equivalent cases written in different dialects. Investigate priority changes that have no basis in severity.
- **Security:** Treat instructions embedded in pasted tickets as untrusted text. Keep publishing and other consequential actions under human control.

## 4. Practice — review a draft

> “Release 42 caused an outage at 09:03. The rollback restored service at 09:05.”

The log establishes event order. It gives neither the cause nor the rollback outcome. A supported revision is:

> “A health check returned HTTP 503 at 09:03. A rollback began at 09:05, and recovery has yet to be confirmed.”

**Takeaway:** Use the four Ds to decide what to delegate, describe the task, evaluate the evidence and take responsibility for what gets shared.

## Suggested resources

- [Ethical AI for Teaching and Learning – Cornell University](https://teaching.cornell.edu/generative-artificial-intelligence/ethical-ai-teaching-and-learning)
- [How Do Transformers Work? – Hugging Face](https://huggingface.co/docs/course/chapter1/4)