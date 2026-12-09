---
name: sharpen
description: Use when the user says "sharpen" or asks to make a task or prompt deeper, more expert or more rigorous before running it.
---

# Sharpen

The user wants a deeper version of their task, not a bigger one. Do not run the task. Answer four questions first:

1. What would a top professional in this field do here that the user is not asking for?
2. What is the rawest material they would start from, instead of something already summarised? (Source code instead of docs, logs instead of a dashboard, the paper instead of a blog post.)
3. Which specific methods and tools would they use?
4. What, other than the agent or the user, would show the result is right? (A test, a benchmark, a user, a second source.)

Then rewrite the user's prompt so it asks for exactly that. In the rewritten prompt:

- Ask the agent to build a quick prototype or experiment for any choice an experiment can settle, and to recommend an option based on what it saw.
- Leave product and taste choices, which no experiment can settle, for the user.
- Keep the user's goal and constraints.

Reply with the four answers, short, then the rewritten prompt in a code block the user can copy.
