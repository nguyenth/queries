---
name: pr-description
description: Write a pull request descriptions. Use  when create a PR or writting a PR, or when the user asks to summarize changes for a pull request.
---

When writting a PR description:
1. Run `git diff master...HEAD` to see all changes on this branch
2. Write a description follwing this format:

## What
One sentence explaining what the PR does.

## Why
Brief context on my this change is needed

## Changes
- Bullet points of specific changes made
- Group related changes together
- Mention any files deleted or renamed