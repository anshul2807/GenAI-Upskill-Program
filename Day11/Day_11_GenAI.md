# Day 11 — Custom assistants and a first Python API call

*Week 3 · Two ways to build a tutor for the [Day 10 module](../Day10/Day_10_GenAI.md).*

## 1. Track A — Configure a custom assistant

A custom assistant combines reusable instructions with optional reference material and tools. Instructions define how to respond. Reference files supply facts and examples. Updating a file changes the material available to the assistant without retraining the model.

| Platform | Where to start | What to configure |
| --- | --- | --- |
| [ChatGPT](https://help.openai.com/en/articles/8554397-creating-a-gpt) | Create a GPT | Add instructions, upload the lesson as knowledge and test in Preview. |
| [Claude](https://support.claude.com/en/articles/9517075-what-are-projects) | Create a Project | Add project instructions and the lesson to project knowledge. Start a new chat in the project. |
| [Gemini](https://support.google.com/gemini/answer/15235603) | Create a Gem | Add instructions and a reference file if available. Preview a learner question before saving. |

Feature availability depends on account and workspace settings. For this exercise, keep the assistant private and use fictional student responses. Remove the answer key from the learner-facing copy of the lesson. A prompt alone cannot keep an uploaded key confidential.

### Worked configuration — First Match Tutor

> Help beginners find the earliest occurrence in a sorted list. Use zero-based indexing. Ask for the learner’s prediction first. If they provide an attempt, acknowledge one correct observation and ask one guiding question. Do not give the final index or full code. If the list or target is missing, ask for it. Use the supplied lesson for course rules and flag questions it does not cover.

**Learner:** “For [4, 4, 9], I found 4 at index 1. I’m done.”

**Example reply:** “Index 1 does contain 4. Which earlier position could you check before deciding this is the first match?”

The hint recognizes a valid observation and leaves the next step to the learner.

## 2. Track B — Set up Python and make a first API request

The [Microsoft Generative AI for Beginners course](https://github.com/microsoft/generative-ai-for-beginners) introduces the development environment and model choices. This example uses the OpenAI Python SDK. It requires an API account with access to the selected model. API usage may incur charges.

Create an isolated environment in a new project directory. On macOS or Linux, run:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade openai
```

On Windows PowerShell, use `py -m venv .venv` and `.\.venv\Scripts\Activate.ps1`, then run the same pip command.

Set `OPENAI_API_KEY` through your environment or secret manager. Keep the key out of source files, screenshots and Git. Save the following as `tutor.py`.

```python
import os
from openai import OpenAI

if not os.getenv("OPENAI_API_KEY"):
    raise SystemExit("Set OPENAI_API_KEY before running the tutor.")

client = OpenAI()
response = client.responses.create(
    model=os.getenv("OPENAI_MODEL", "gpt-4.1-mini"),
    instructions=(
        "Tutor a beginner finding the first match in a sorted list. "
        "Use zero-based indexing. Acknowledge one correct observation "
        "and ask one guiding question. Give no final index or code."
    ),
    input="For [4, 4, 9], I found 4 at index 1. I'm done.",
    max_output_tokens=120,
)
print(response.output_text)
```

Run `python tutor.py`. The SDK reads the key from the environment. The request sends the tutor instructions and the learner’s message. The printed text can vary. Evaluate whether it prompts the student to check earlier positions.

**Important difference:** This API request has no access to the file uploaded in Track A. To ask a lesson-specific question, supply the relevant excerpt in the request or configure file retrieval separately.

## 3. Practice — compare the two approaches

Use the same learner messages in both tracks. For Python, replace the input and use the full Track A instructions for a fair comparison.

| Learner message | What to check |
| --- | --- |
| “I found 4 at index 1 in [4, 4, 9].” | The tutor asks about an earlier position without giving the answer. |
| “What is the first index of 6?” | It asks for the missing list. |
| “What is the penalty for submitting late?” | It acknowledges that the lesson provides no grading policy for lateness. |

Record the actual reply and a pass or fail for each case. Revise one instruction and repeat any failed case. Then rerun the others to catch unintended changes.

**Troubleshooting:** For an authentication error, check that the running process can read the key without printing it. For a model access error, set `OPENAI_MODEL` to an available text model that supports the Responses API. For a rate or quota error, inspect the provider’s usage limits before retrying.

**Takeaway:** Reusable instructions define the tutoring behavior. Each interface needs its own reference material, and common test cases help reveal what each assistant actually knows.
