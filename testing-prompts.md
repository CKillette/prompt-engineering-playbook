# Testing Prompts

A prompt is only better if it does better on examples you did not tune it on. This is a lightweight way to check, with no special tools.

## 1. Build a small test set

Collect 10 to 20 realistic inputs. Include a few awkward ones: missing fields, very long text, contradictory information. Use made-up or anonymized data.

## 2. Write the pass/fail rule first

Decide before you look at outputs. Examples:

| Task | Pass rule |
|---|---|
| Extraction | Valid JSON, enum values allowed, quote appears in source |
| SQL | Query runs and returns the expected rows on a tiny test table |
| Summary | Every key fact traces to the source; under the word limit |
| Code review | Each flagged bug can be reproduced |

## 3. Run both versions on the same inputs

Run prompt A and prompt B on every input and record the result in a table:

| Input | Prompt A | Prompt B | Notes |
|---|---|---|---|
| 1 | pass | pass | |
| 2 | fail (bad JSON) | pass | |
| 3 | pass | fail (guessed a value) | |

## 4. Compare and change one thing

Count passes. If B is better, find out which change helped before adding more. If the difference is small with a set this size, treat it as a tie: 15 examples cannot reliably separate small differences.

## 5. Re-test when something changes

Re-run the set when you switch models, edit the prompt or change the data. Save the test set in the repo so the next change is easy to check.

## Limits

- A small test set catches obvious failures, not rare ones.
- Model output can vary between runs, so run important cases more than once.
- Passing the rule does not prove the answer is true. Check facts against the source.
