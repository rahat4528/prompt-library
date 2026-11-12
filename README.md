# Prompt Library

This repository serves as a centralized, version-controlled library of curated system prompts. Each prompt is preserved character for character to ensure reproducible, high-quality AI agent workflows.

## Prompts Index

| File | Purpose | Inputs to fill |
| :--- | :--- | :--- |
| [`prompts/01-c-os-build.md`](prompts/01-c-os-build.md) | build a small x86 OS kernel in C only, in a brand-new GitHub repository. | REPO_NAME, VISIBILITY, GITHUB_OWNER, LOCAL_PATH, OS_NAME |
| [`prompts/02-c-os-update-in-place.md`](prompts/02-c-os-update-in-place.md) | improve the existing C OS repo without duplicating work or breaking what already works. | LOCAL_PATH, REPO, TASK, BRANCH |
| [`prompts/03-prompt-reviewer.md`](prompts/03-prompt-reviewer.md) | review one or many prompts, solve every issue itself, and deliver the fixed prompts. | none (paste the prompt or prompts to review after it) |

## How to use

1. Open the desired prompt file in the `prompts/` directory.
2. Copy the entire code block containing the prompt body.
3. Paste it into a new chat session.
4. Fill in the `INPUTS` section first before executing or running.

## Note

All prompts are stored exactly as written, and edits, updates, and additions are tracked transparently in Git history.
