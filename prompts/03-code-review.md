# 03 - Code review

## Weak prompt

> Review my code.

## Why it falls short

- No priorities, so a missing semicolon and a security hole get equal weight.
- No context about what the code is for or who runs it.
- No limit, so you get twenty nitpicks and miss the one real bug.

## Improved prompt (template)

````text
Review the [LANGUAGE] code below. It is [WHAT IT DOES] and runs [WHERE: a web page / a nightly job / a CLI]. The team standard is [STYLE GUIDE OR "none"].

Review it in this order and stop at the first level that has serious findings:
1. Correctness bugs and unhandled edge cases (empty input, null, very large input).
2. Security and data-safety problems (untrusted input, secrets, injection).
3. Maintainability (naming, duplication, missing tests).

For each finding give: severity (high / medium / low), the line or function, why it matters, and a minimal fix as a code snippet.
Limit to the 5 most important findings. Then list up to 3 tests I should add.
If the code looks fine for its purpose, say so rather than inventing issues.

Code:
```[LANGUAGE]
[PASTE CODE]
```
````

## What to check in the answer

- Reproduce each "bug" before changing anything. Reviews can be confidently wrong.
- Make sure suggested fixes do not change behavior you rely on.
- Ask for the failing input for any correctness claim: "Give me an input that triggers this."
- Run the suggested tests and see whether they fail on the original code and pass on the fix.
