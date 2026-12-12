# 01 - Data analysis

## Weak prompt

> Analyze this data and tell me what's interesting.

## Why it falls short

- No question, so the model picks one for you.
- No definitions (what counts as a "sale"? which period?).
- No format, so you get a long essay you cannot check.
- No mention of data quality, so problems are silently ignored.

## Improved prompt (template)

```text
You are helping a business analyst who is comfortable with Python and pandas.

Question: [THE SPECIFIC QUESTION, e.g. "Which acquisition channels have the best 90-day repeat rate?"]

Data (columns and meaning):
- [column_name]: [meaning, units, allowed values]
- [column_name]: [meaning, units, allowed values]
Definitions: [e.g. "repeat customer = 2+ orders within 90 days of the first order"]
Sample rows (made-up or anonymized):
[PASTE 5 ROWS]

Please respond with:
1. A short analysis plan (3-5 steps) before any code.
2. Python (pandas) code that runs on a DataFrame named `df`.
3. The result as a table with columns: [COLUMNS YOU WANT].
4. Data-quality checks I should run first (missing values, duplicates, outliers) and what to do if they fail.
5. Assumptions you made, and what would change the answer if they are wrong.

Keep the explanation under 200 words.
```

## What to check in the answer

- Run the code on a small slice where you can compute the answer by hand.
- Confirm the definitions in the code match yours (for example the 90-day window and which date it starts from).
- Look for silent row loss in joins and filters: compare row counts before and after.
- Check that percentages use the denominator you intended.
