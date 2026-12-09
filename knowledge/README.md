# Knowledge

Duc's knowledge base, written by agents through the `wiki` and `learn` skills.

**This repo is public.** Everything here is visible to anyone.

## Layout

- `index.md`: one line per wiki page and per learning topic. Every page is listed.
- `wiki/<slug>.md`: one page per thing worth knowing again: a concept, a tool, a technique, a how-to, a comparison, a decision and its reasons.
- `learn/<topic>/`: one folder per topic being studied with the `learn` skill.
- `learn/assets/`: the stylesheet and widgets shared by all lessons.

## What may go here

General knowledge, written so a stranger could use it. Write "how Postgres advisory locks work", not "how our billing service uses them".

Never write here:

- passwords, tokens, keys, or anything from a `.env` file,
- facts about Duc's personal life (those go in the private `second-brain` repo),
- anything from an employer or customer that isn't already public: internal code, system or project names, customer names, data, metrics, plans.

When a note comes from work, keep the general lesson and drop the specifics. When unsure, ask Duc before saving.

## Writing rules

- Date facts that change: "As of 2026-12-09, `uv` resolves ...". When a fact changes, add the new dated fact and mark the old one `(superseded 2026-12-20)`. Don't delete history.
- Cite sources with links: docs, papers, PRs, talks. A claim with no source is marked as Duc's or the agent's own conclusion.
- Link related pages with relative Markdown links, `[Advisory locks](advisory-locks.md)`, so they work on GitHub and in Obsidian.
- Write in the style of the `unslop` skill.
