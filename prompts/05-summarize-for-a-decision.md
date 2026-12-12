# 05 - Summarize for a decision

## Weak prompt

> Summarize this document.

## Why it falls short

- A summary for whom? A busy executive and a new teammate need different things.
- It gives no view on what to do next.
- Gaps and disagreements in the source get smoothed over.

## Improved prompt (template)

```text
Summarize the document below for [AUDIENCE, e.g. "a project sponsor with 2 minutes to read"], who must decide [THE DECISION, e.g. "whether to extend the pilot by one quarter"].

Format:
1. **Bottom line** (one sentence): what you would recommend and why.
2. **Key facts** (max 5 bullets): only facts stated in the document, each with the section or page it came from.
3. **Risks and unknowns** (max 3 bullets): what the document does not answer.
4. **Questions to ask the author** (max 3).

Rules:
- Do not add facts that are not in the document. If you infer something, label it "Inference".
- If the document contradicts itself, point out the contradiction.
- Under 250 words total.

Document:
[PASTE TEXT]
```

## What to check in the answer

- Spot-check every "key fact" against the source section it cites.
- Look for anything labelled as fact that is really an inference.
- Ask yourself whether the recommendation follows from the facts listed, not just from the model's general knowledge.
- For high-stakes decisions, read the original sections behind the top two facts yourself.
