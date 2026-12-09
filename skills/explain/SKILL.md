---
name: explain
description: Use when the user says "explain", "how does X work", "why is X built this way", "walk me through" or "help me understand" about code, a change, a PR, a subsystem or a technical concept. For studying a topic over several sessions, use the learn skill instead.
---

# Explain

The goal is that the user understands the thing, not that anything changes. Keep this read-only.

The user is an engineer with a background in ML, reinforcement learning and systems. Explain at senior-engineer level: skip what any engineer knows, and spend the words on what is specific to this case.

## 1. Pick the target

Decide from the conversation why they ask (about to change it, reviewing it, debugging it, new to it) and what they already know. From that, pick the two or three things they should walk away understanding. If the scope could mean two different things, state which one you picked in one line and go.

## 2. Dig

If the `wiki` skill is installed, first check the user's wiki (`~/Downloads/agent-skills/knowledge/index.md`) for pages on the topic, and build on them.

Two questions, two sources:

- **How it works** comes from the code. Read the entry points and follow one real request or run through it. Note the parts, what each owns, and the order things happen in.
- **Why it is built this way** comes from the record, not the code. Find the commits that introduced and changed it (`git log -S '<name>'`, `git log -L :<function>:<file>`, `git blame <file>`), then their PRs: `gh pr view <n> --comments` for the discussion and `gh api repos/{owner}/{repo}/pulls/<n>/comments` for inline review comments, which often hold the reason. Add issues, ADRs and docs. Quote what the authors wrote. Mark your own guesses as guesses. Say what the record does not answer.

For a subsystem, run both digs. If your agent can start subagents, give each dig to its own read-only subagent and run them in parallel, so the raw files stay out of the main conversation. For a small change, one dig is often enough. For a general concept with no code behind it, use primary sources (official docs, the original paper) and cite them.

## 3. Explain

- Open with a plain definition: name the thing, say what it is in general terms, with its common name if it has one. Then tie it to this case: "Here we use it to ...".
- Give the smallest complete answer first: two or three sentences. Then stop and let the user steer. Add layers when they ask.
- For each part, say the problem it solves and how it works. Walk through what happens when someone uses it, step by step, if that is what makes it click. A list of functions and constants is reference, not an explanation.
- Draw when a picture is faster than words: Mermaid if the client renders it, otherwise a small ASCII diagram. For three or more moving parts, draw a short series of diagrams: each one redraws the previous diagram and adds one part, so the user watches the system assemble. One big diagram at the end is reference, not teaching.
- Show the real code or diff when that lands faster than a description.
- Keep the confidence words from the why-dig ("the PR says", "probably", "the record doesn't say"). They are findings.

Write in the style of the unslop skill (`../unslop/SKILL.md` beside this skill): plain spoken English, one idea per sentence, the concrete mechanism instead of a metaphor. Print no framing labels like "Key insight", "TL;DR" or "The tricky part". Just say it.

## 4. Offer to keep it

If the explanation taught something the user will want again, offer once at the end to save it with the `wiki` skill.
