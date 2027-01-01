# Only Your PDFs

Ask your course PDFs a question, and get an answer with the exact quote and page.

- **By:** Shachar Oz
- **Stage:** idea, with a concept page
- **Name:** a working title
- **See it:** [the concept page](https://www.flux-experiences.com/projects/closed-information-ai-chat/)

![Concept preview: a question, the answer with its quote, and the same passage marked in the PDF](images/concept-preview.png)

*A concept preview with sample text. No AI is running in it. [Try it on the concept page](https://www.flux-experiences.com/projects/closed-information-ai-chat/).*

## Core concept

A study website that answers only from the files you upload. Every answer shows the words it is based on, so you can check it yourself.

## Issue it solves

Students already ask AI about their course material, but it can add outside knowledge or invent a quote. You can tell it to stay inside the documents, but you cannot force it, and nothing checks the quotes for you.

## Target user

- Students who study from lecture notes and readings in PDF
- Later, perhaps: small law and medical practices, which need private storage and answers they can check

## Innovative solution

- **Every quote is checked:** a simple text search, separate from the AI, looks for the exact words in the PDF. If they are not there, the quote is hidden, and you see a notice.
- **The quote next to its page:** select a quote, and the passage is marked in the PDF.
- **"Not found in your PDFs":** if the files do not have the answer, it says so, and does not search the web.
- **Nothing to install:** it opens in the browser.

The check catches invented quotes. It does not catch a real quote that the AI understood wrongly, so the student still needs to read it.

## Business case

*These are assumptions to test, not proven figures.*

- **Who pays:** the student, about $5 a month.
- **Cost:** estimated at $0.25 to $0.70 of AI use per student per month. About 16 paying students would cover the basic costs, before tax, support and working time.
- **Main risk:** students already have free or known options, such as Gemini Notebook (formerly NotebookLM), ChatPDF, or a prompt in ChatGPT. The difference is the check of every quote.
- **What to test first:** show the idea to about 20 students, and ask them to prepay $5 for the first month, returned if it is not built. Build it only if at least 5 pay.

## Notes

Until it exists, [this prompt](documents-only-prompt.txt) does part of the work. Attach your PDFs to an AI chat, and paste it before your question:

```text
Answer only from the attached documents. Do not search the web or use your own knowledge.
After every claim, give the file name, the page, and an exact quote in quotation marks.
If the documents do not contain the answer, reply only: "Not found in the documents."
If they answer only part of the question, say which part is missing.
Before replying, remove any claim you cannot support with a quote.
```

The AI may not always follow it, so look up the quotes yourself.

## Files

| File | What it is |
|---|---|
| [marketing-page.html](marketing-page.html) | The concept page. It is [online here](https://www.flux-experiences.com/projects/closed-information-ai-chat/) |
| [pitch-to-students.txt](pitch-to-students.txt) | The message that asks students to prepay |
| [documents-only-prompt.txt](documents-only-prompt.txt) | The prompt above, ready to copy |
| [research/research-findings.docx](research/research-findings.docx) | Existing tools, costs and competitors, December 2026 |
| [test/example-doc-bible.docx](test/example-doc-bible.docx) | A short document with invented facts, used for the test |
| [test/gpt-test-questions.txt](test/gpt-test-questions.txt) | The prompt with 20 questions about that document |
| [test/document-only-test-results.docx](test/document-only-test-results.docx) | The answers, and which bad quotes the check caught. It was not a blind test |
