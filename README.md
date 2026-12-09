# agent-skills

Skills I use to work with coding agents: to understand what they did, think through plans with them, pick up where I left off, and build up what I learn. They work in Claude Code, Codex, Cursor, Gemini CLI, GitHub Copilot, Amp, Cline and any other agent that reads `SKILL.md` files.

## Install

```bash
npx skills add thuaduc/agent-skills
```

It asks which agents to install to. To install for every agent on the machine, at user level:

```bash
npx skills add thuaduc/agent-skills -g --all
```

Get the latest version later with `npx skills update`.

Call a skill by name ("unslop this", "grill me", "catch me up"), or with a slash command in agents that support one (`/unslop`).

## Skills

### Understand

| Skill | Say | What it does |
|---|---|---|
| [explain](skills/explain/SKILL.md) | "explain how X works", "why is it built this way" | Explains code, a change or a concept: what it is, how it works (from the code), why it is that way (from commits and PRs), with diagrams that build up one part at a time |
| [plain](skills/plain/SKILL.md) | "plain", "wait what", "I don't get it" | Says the agent's last message again, shorter, in plain words |
| [catch-up](skills/catch-up/SKILL.md) | "catch me up" | What happened in this conversation since my last message, and every decision waiting on me |
| [reframe](skills/reframe/SKILL.md) | "reframe" | The expert words for what I'm building, ideas from neighbouring fields, and my description rewritten with them |

### Think and plan

| Skill | Say | What it does |
|---|---|---|
| [grill-me](skills/grill-me/SKILL.md) | "grill me" | Interviews me in rounds about a plan, with a recommended answer for each question |
| [sharpen](skills/sharpen/SKILL.md) | "sharpen" | Asks what a top expert would do differently, then rewrites my prompt to ask for that |
| [in-your-own-words](skills/in-your-own-words/SKILL.md) | "in your own words" | The agent says back my goal, the problem and what done looks like, before doing any work |

### Write

| Skill | Say | What it does |
|---|---|---|
| [unslop](skills/unslop/SKILL.md) | "unslop this" | Removes AI tells from text and makes it lead with the point |

### Remember and improve

| Skill | Say | What it does |
|---|---|---|
| [recall](skills/recall/SKILL.md) | "recall my work on X" | Rebuilds recent context from past Claude Code, Codex and Cursor sessions, plus git and PRs |
| [reflect](skills/reflect/SKILL.md) | "reflect" | Finds lessons in a session and proposes changes to checks, skills and agent instructions |
| [wiki](skills/wiki/SKILL.md) | "save this to my wiki", "what do I know about X" | Keeps linked, dated notes in [`knowledge/`](knowledge/) |
| [learn](skills/learn/SKILL.md) | "teach me X", "next lesson" | A study workspace per topic in [`knowledge/learn/`](knowledge/learn/): goal, short HTML lessons with quizzes, cheat sheets, a record of progress |

These skills are set up for me. `wiki`, `learn` and `reflect` write to this repo, cloned at `~/Downloads/agent-skills`, and `recall` knows where my agents keep their sessions. To use them yourself, fork the repo and change those paths.

Some skills use others, so install them together: `explain`, `catch-up` and `recall` write in the style of `plain` or `unslop`, `learn` saves through `wiki`, and `reflect` reads sessions the way `recall` does.

## Credits

Several skills are adapted from [pstack](https://github.com/cursor/plugins/tree/main/pstack) by Lauren Tan and [mattpocock/skills](https://github.com/mattpocock/skills) by Matt Pocock, both MIT licensed.

## License

MIT
