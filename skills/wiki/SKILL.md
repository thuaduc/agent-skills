---
name: wiki
description: Use when the user says "wiki", "save this to my wiki", "add this to my knowledge", "what do I know about X" or "check my wiki", or wants a concept, tool, technique or lesson from the conversation kept for later. Not for personal-life facts.
---

# Wiki

The user's wiki is a folder of linked Markdown pages that grows as they learn. It lives in the `knowledge/` folder of their skills repo, `thuaduc/agent-skills`, cloned at `~/Downloads/agent-skills`. Read `~/Downloads/agent-skills/knowledge/README.md` before the first write in a session: it holds the layout and what may and may not be saved. **The repo is public.**

Facts about the user's personal life (career, money, visa, health, people) never go here. They belong to the `second-brain` skill if it is installed, and otherwise stay out of files.

## 1. Sync

```bash
K=~/Downloads/agent-skills
[ -d "$K" ] || gh repo clone thuaduc/agent-skills "$K"
git -C "$K" status --short
git -C "$K" branch --show-current
```

If there are uncommitted changes outside `knowledge/`, or the branch is not `main`, ask the user before writing. Otherwise run `git -C "$K" pull --rebase --autostash --quiet`. If the pull fails and `git -C "$K" status` shows a rebase in progress, run `git -C "$K" rebase --abort`. Then work read-only and tell the user.

## 2. Look things up (query)

Read `knowledge/index.md`, then only the pages the question needs. Answer from them and link the pages you used. Say what the wiki doesn't cover. If you then answer from other sources and the answer is worth keeping, offer to save it.

Before explaining a topic or briefing a subagent on it, check the wiki first.

## 3. Save (ingest)

When the user asks to save something, or agrees to your offer:

1. Strip anything the README forbids. From work, keep the general lesson and drop the employer's specifics. If you can't tell whether something is allowed, ask.
2. Find every page the new knowledge touches. Update those pages instead of starting a near-duplicate. Create a new page only for a new thing.
3. A page covers one thing. Start it with `# Title`, then `Updated: YYYY-MM-DD`, then the content: what it is, how it works, when to use it, one small example, and sources. End with `Related:` links to other pages.
4. Date facts that can change, and cite sources, as the README says.
5. Add or update the page's line in `knowledge/index.md`, under a `###` category heading inside `## Wiki`: `- [Title](wiki/slug.md): one-line summary`.
6. Show the user the full new or changed text (`git -C "$K" diff`, plus any new files). The repo is public, so push only after the user says yes:

```bash
git -C "$K" add knowledge
git -C "$K" commit -m "wiki: <what changed>"
git -C "$K" push
```

Save on request or after the user agrees. Don't save small talk or one-off answers.

## 4. Clean up (lint)

When the user says "lint my wiki" or "clean up my wiki", check for:

- pages missing from `index.md`, and index lines pointing at missing pages,
- broken relative links, and pages with no links in or out,
- two pages about the same thing (propose a merge),
- claims that contradict each other, or that newer sources have overtaken,
- anything the README forbids.

Report what you found, propose fixes, and apply the ones the user approves. Commit and push as above.
