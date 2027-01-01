# Day 12 — Course notes, JSON output and embeddings

*Week 3 · Extend the [Day 11 tutor](../Day11/Day_11_GenAI.md) so learners can trace a hint back to a lesson.*

## 1. Track A — Add course notes to the tutor

Start with the [Day 10 module](../Day10/Day_10_GenAI.md). Make a learner copy containing the five slides without the teacher reveal, quiz answers or personal information. Keep the slide headings so the tutor can name its source.

1. In a [ChatGPT custom GPT](https://help.openai.com/en/articles/8554397-creating-a-gpt), add the file under Knowledge. In a [Claude Project](https://support.claude.com/en/articles/9517075-what-are-projects), use project knowledge. For a [Gemini Gem](https://support.google.com/gemini/answer/15235603), add the file in the Gem editor. Use whichever tool is available.
2. Add a rule to the tutor instructions: “For course questions, cite the slide number and quote one supporting sentence. Ask one guiding question. If the notes do not cover a question, say what is missing.”
3. Open a fresh conversation. Ask, “After I find a match, why should I keep looking?” Check the cited slide against the original.

**Expected evidence:** Slide 4 says, “Once a match is saved, only a smaller index can improve it.” A useful follow-up is “Which part of your list could still contain a smaller index?”

**Negative test:** Ask when the assignment is due. The five slides give no deadline. A specific date would be an unsupported answer.

## 2. Track B — Find a passage with embeddings

An embedding represents text as a list of numbers. Texts with similar meanings often have vectors pointing in similar directions. Embed each passage and the question with the same model, then compare them using cosine similarity. Keep the source ID beside each passage so it survives retrieval.

The example below uses the Python setup from Day 11 and two excerpts from Day 10. It makes one paid embedding request when run. For more practice, see Microsoft’s [Generative AI for Beginners](https://github.com/microsoft/generative-ai-for-beginners).

```python
from math import hypot
from openai import OpenAI

client = OpenAI()
notes = {
    "slide-1": "Return the smallest matching zero-based index, or -1 if absent.",
    "slide-4": "Once a match is saved, only a smaller index can improve it.",
}
question = "What should I return if the target is missing?"
ids = list(notes)
texts = [notes[key] for key in ids] + [question]
result = client.embeddings.create(model="text-embedding-3-small", input=texts)
vectors = [item.embedding for item in sorted(result.data, key=lambda x: x.index)]

def cosine(a, b):
    return sum(x * y for x, y in zip(a, b)) / (hypot(*a) * hypot(*b))

scores = {key: cosine(vectors[i], vectors[-1]) for i, key in enumerate(ids)}
best = max(scores, key=scores.get)
print(scores, best, notes[best])
```

**Expected source:** Slide 1 explicitly covers absence. If slide 4 ranks higher, record a retrieval error. Even an unrelated question will produce a winner because the code always selects the larger score.

## 3. Return and validate JSON

Use a fixed set of fields so a program can display the answer and its evidence separately. For the missing-target question, a supported response would look like this:

```json
{
  "answer": "Return -1.",
  "source": "slide-1",
  "quote": "Return the smallest matching zero-based index, or -1 if absent."
}
```

Append this example to the script to request a structured reply. It makes a second API call.

```python
from pydantic import BaseModel

class Reply(BaseModel):
    answer: str
    source: str | None
    quote: str | None

response = client.responses.parse(
    model="gpt-4.1-mini",
    instructions=(
        "Answer only from the supplied excerpt. Copy its source ID and "
        "an exact supporting quote. If unsupported, answer 'Unknown' "
        "and set source and quote to null."
    ),
    input=f"Question: {question}\nSource: {best}\nExcerpt: {notes[best]}",
    text_format=Reply,
)
reply = response.output_parsed
if reply is None:
    raise ValueError("No structured reply returned")
if reply.answer == "Unknown":
    if reply.source is not None or reply.quote is not None:
        raise ValueError("Unexpected citation for unknown answer")
elif reply.source != best or not reply.quote or reply.quote not in notes[best]:
    raise ValueError("Citation does not match the retrieved excerpt")
print(reply.model_dump_json(indent=2))
```

The schema checks the fields and their types. The Python check verifies the quotation. A reviewer still needs to confirm that the quote supports the answer. For example, changing the answer to “Return 0” while keeping the original quote would pass both automated checks.

## 4. Practice — isolate the error

| Test | Expected result | What to inspect |
| --- | --- | --- |
| “What value signals no match?” | Slide 1 and -1 | Does the paraphrase retrieve the same rule? |
| “Can a larger index improve a saved match?” | Slide 4 and no | Does the answer follow from the quote? |
| “When is the homework due?” | Unknown with two null fields | Does the tutor decline even when a passage ranks first? |

Run the questions in both tracks. If an answer fails, first inspect the selected passage, then the cited text, then the conclusion. This separates a retrieval mistake from a reasoning mistake.

**Takeaway:** Embeddings rank candidate passages. Structured JSON makes citations easy to check. Verify that the cited passage actually supports the answer.
