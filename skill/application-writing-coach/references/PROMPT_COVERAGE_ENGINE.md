# Application prompt coverage engine

## Method

1. Copy each prompt question and criterion accurately, splitting compound requirements into checkable items.
2. Label each as **mandatory**, **optional**, or **not established** from the official instructions.
3. Map it to the document section/paragraph and exact supporting evidence.
4. Rate coverage **covered**, **partial**, **missing**, or **not applicable**. Explain the reason in one sentence.
5. Identify the smallest useful next action: clarify, add applicant-provided evidence, verify a source, shorten, or leave out. Do not rewrite other sections unnecessarily.
6. Recheck word/page/character limits and any required order after an approved change.

Use `templates/PROMPT_COVERAGE_MATRIX.md`. If an element such as faculty interest is not requested or relevant, mark it **not applicable** rather than treating its absence as a weakness. Never invent a hidden criterion.
