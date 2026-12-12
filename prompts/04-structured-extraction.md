# 04 - Structured extraction

Turn messy text (emails, notes, reviews) into clean JSON you can load into a spreadsheet or database.

## Weak prompt

> Pull out the important details from this email.

## Why it falls short

- "Important" is undefined, so fields change from run to run.
- Free-text output cannot be parsed by code.
- Missing values get guessed rather than marked as missing.

## Improved prompt (template)

```text
Extract the fields below from the text. Return only valid JSON, with no commentary and no markdown fence.

Schema:
{
  "customer_name": string or null,
  "order_number": string or null,
  "issue_category": one of ["shipping", "billing", "product_defect", "other"],
  "requested_action": one of ["refund", "replacement", "information", "none"],
  "urgency": one of ["low", "normal", "high"],
  "quote": string   // the single sentence that best shows the problem, copied exactly
}

Rules:
- If a value is not stated in the text, use null. Do not guess.
- Choose exactly one category, using the closest match.
- "high" urgency only if the writer states a deadline or says it is urgent.

Example (made-up):
Text: "Hi, order A-1042 never arrived and I need it by Friday. Can you send another? - Sam"
JSON: {"customer_name": "Sam", "order_number": "A-1042", "issue_category": "shipping", "requested_action": "replacement", "urgency": "high", "quote": "order A-1042 never arrived and I need it by Friday."}

Text:
[PASTE TEXT]
```

## What to check in the answer

- Parse the output with a JSON parser; reject anything that fails.
- Validate the enum fields against the allowed values in code, not by eye.
- Check that every "quote" appears verbatim in the source text.
- Test on 10 or more varied examples, including ones with missing fields, before trusting it.
