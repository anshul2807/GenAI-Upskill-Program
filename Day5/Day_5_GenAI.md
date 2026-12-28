# Day 5 — Prompt practice and Week 1 assignment

*Prompt Engineering Interactive Tutorial wrap-up · One-page review and 15 reusable prompts*

## 1. Week 1 review

A language model predicts a continuation from the context it receives. Training changes model weights. A prompt tells the trained model what to do with this particular input. If evidence is missing, a more detailed instruction can help the model flag the gap, but it cannot supply the missing fact.

### How to improve a prompt

1. **Define the decision.** Who will use the answer, and what must they be able to do with it?
2. **Separate instructions from data.** Put source material inside labeled delimiters. Remove sensitive information first. Delimiters help readability but cannot guarantee that embedded instructions will be ignored.
3. **Specify the output.** Name the fields, permitted labels and fallback for missing evidence. Give an example when the boundary between labels is subtle.
4. **Test one change at a time.** Keep the inputs fixed. Compare the original and revised answers against expected results, including a case where the right answer is “unknown”.

### Worked example

**Before:** “Did the fix work?”

**After:** “Using only the log, return the first successful health check after the failure. If none appears, return unknown. A rollback alone does not count.”

```text
09:00 Health check HTTP 200
09:03 Health check HTTP 503
09:05 Rollback started
```

**Expected:** `unknown`. The only success occurred before the failure. Adding `09:08 Health check HTTP 200` changes the expected answer to `09:08`. Even then, one successful check does not establish sustained recovery.

### Before sharing

Apply the four Ds from [Day 3](../Day3/Day_3_GenAI.md). **Delegate** a bounded task, **describe** success, use **discernment** to check the evidence and exercise **diligence** by protecting private data and reviewing the final decision.

## 2. Assignment — 15-prompt library

Replace each bracketed placeholder with sanitized input. Copy one prompt at a time.

### Read and extract

1. **Timeline** — From [log], list observed events in time order. Use columns Time, Event and Exact source line. Put entries without timestamps in a separate list.
2. **Missing evidence** — Compare [claim] with [source]. Label it supported, contradicted or unknown. Quote the decisive phrase or name the missing evidence.
3. **Action items** — Extract tasks from [meeting notes] as a JSON array with task, owner and due_date. Use null for missing fields and an empty array if no task was assigned.
4. **Ticket routing** — Classify [ticket] as billing, access, reliability or unclear. “Charged twice” is billing. “Cannot sign in” is access. If two categories fit equally well, choose unclear and ask one question.
5. **Document changes** — Compare [old policy] with [new policy]. List added, removed and changed requirements with a quote from each applicable version. Ignore wording changes that preserve meaning.

### Write and explain

6. **Customer update** — Turn [verified events] into two plain-language sentences about impact and current status. Omit internal identifiers. Do not promise a recovery time unless explicitly supplied.
7. **Technical explanation** — Explain [concept] to a junior developer in under 100 words. Include one concrete example and one limitation of the example.
8. **Decision memo** — Compare [option A] and [option B] against [criteria]. Give one row per criterion. Mark missing evidence unknown and identify what could reverse the recommendation.
9. **Clarification** — Read [request]. Identify the one ambiguity most likely to change the result. Ask a single question with two plausible answers. If the request is clear, restate its acceptance criterion.
10. **Handoff** — Convert [project notes] into Done, Pending and Blocked sections. Use one bullet per item. Include owners only when named and flag conflicting updates.

### Test and review

11. **Boundary tests** — Given [function specification], propose normal, empty, boundary and duplicate-input cases. For each, show input, expected output and the rule that determines it. Flag unspecified behavior.
12. **Bug isolation** — Compare [expected behavior] with [observed output]. Propose two possible causes and one test that distinguishes them. Predict the result under each hypothesis.
13. **Calculation check** — Recalculate [worked example] independently. Show the first incorrect step and its correction. If inputs are missing, list them before attempting a total.
14. **Response audit** — Check [draft] against [source]. Quote each unsupported assertion and suggest the smallest edit that makes it accurate. Preserve supported details.
15. **Prompt comparison** — Score [answer A] and [answer B] against [expected answer] and [format rules]. Award one point each for factual accuracy, valid format and correct handling of missing information. Explain each lost point.

## 3. Practice — try the library

- **Prompt 2:** Test “The rollback failed” against the worked log. Expect **unknown**. No outcome is recorded.
- **Prompt 3:** Use “Priya will review the patch.” Expect one task owned by Priya with a null due date. Then try “Should we review the patch?” Expect an empty array.
- **Prompt 15:** Use [Day 4’s JSON exercise](../Day4/Day_4_GenAI.md). Compare a response that uses null for missing recovery with one that invents a timestamp. Check the JSON with a parser before accepting the score.

**Takeaway:** Save the expected result alongside each reusable prompt. It gives you a quick way to catch regressions when you revise the wording.

## Suggested resources

- [Prompting Best Practices – Anthropic](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)
- [Metaprompt: Creating Reusable Prompt Templates – Claude Cookbook](https://platform.claude.com/cookbook/misc-metaprompt)
- [How Do I Create a Good Prompt for an AI Model? – OpenAI](https://help.openai.com/en/articles/4936848-how-do-i-create-a-good-prompt-for-an-ai-model)