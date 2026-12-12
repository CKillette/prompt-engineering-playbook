# Six Prompt Patterns

Every template in this repo is built from the same six patterns.

## 1. Give the audience and the job

Say who the answer is for and what they will do with it.

> Weak: "Explain this query."
> Better: "Explain this query to a new analyst who knows basic SQL but not window functions, so they can modify it safely."

## 2. Supply the context the model cannot guess

Schemas, column meanings, date ranges, definitions ("active customer means an order in the last 90 days"), and constraints (database engine, library versions). Most wrong answers come from a missing definition, not a weak model.

## 3. State the output format

Name the structure you want: a table with these columns, JSON matching this shape, three bullets then a recommendation. A fixed format is also easier to check and to paste into the next tool.

## 4. Show one example

For anything with a specific style or schema, include one short example of a good answer. One is often enough; use a made-up example, not real data.

## 5. Ask for assumptions and checks

Add a line like: "List the assumptions you made, and say what would change the answer if they are wrong." This surfaces guesses instead of hiding them inside fluent text.

## 6. Iterate on one thing at a time

If the answer is off, change one part of the prompt (the context, the format or the example), then compare. Changing everything at once hides what helped.

## Checklist before you hit send

- [ ] Does the prompt say who the answer is for?
- [ ] Are all definitions and constraints in the prompt, not in my head?
- [ ] Is the output format named?
- [ ] Is there an example, if style or schema matters?
- [ ] Does it ask for assumptions and open questions?
- [ ] Is anything sensitive in the prompt that should not be?

## Checking the answer

Fluent does not mean correct. Run the code, rerun the SQL on a small table where you know the answer, spot-check numbers against the source, and ask for the reasoning behind any surprising claim.
