# Prompt Engineering Playbook

Prompt patterns I use for analytics and coding work with AI assistants, written as reusable templates with before/after examples.

The goal is simple: get a useful answer on the first or second try, in a format I can check. Every example here follows the same idea: **say who the answer is for, give the context the model cannot guess, state the output format, and ask it to show its checks.**

## Contents

| File | What it covers |
|---|---|
| [`techniques.md`](techniques.md) | The six patterns behind every example, with a checklist |
| [`prompts/01-data-analysis.md`](prompts/01-data-analysis.md) | Turning a messy dataset question into a plan, code and caveats |
| [`prompts/02-sql-from-plain-english.md`](prompts/02-sql-from-plain-english.md) | Writing and checking SQL against a schema you provide |
| [`prompts/03-code-review.md`](prompts/03-code-review.md) | Getting a prioritized review instead of a wall of nitpicks |
| [`prompts/04-structured-extraction.md`](prompts/04-structured-extraction.md) | Pulling clean JSON out of unstructured text |
| [`prompts/05-summarize-for-a-decision.md`](prompts/05-summarize-for-a-decision.md) | Summaries that end in a recommendation and open questions |
| [`testing-prompts.md`](testing-prompts.md) | A lightweight way to compare two versions of a prompt |

## How each example is laid out

1. **Weak prompt**: what most people type first.
2. **Why it falls short**: the specific things the model has to guess.
3. **Improved prompt**: a copy-and-paste template with `[PLACEHOLDERS]`.
4. **What to check in the answer**: how to catch a confident but wrong response.

## Quick start

Copy a template, fill in the placeholders, and run it in the assistant you use. Then judge the answer with the "what to check" list rather than by how fluent it sounds.

## Honest notes

- These are patterns, not benchmarks. The "weak vs improved" comparisons are illustrations of why the improved version removes guesswork; I have not run a statistical test on them. [`testing-prompts.md`](testing-prompts.md) describes how I would.
- Models and tools change, so treat the templates as starting points and adjust them.
- Never paste secrets, customer data or confidential company material into a prompt. Use made-up or anonymized examples.

## License

MIT
