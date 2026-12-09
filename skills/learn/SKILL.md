---
name: learn
description: Use when the user says "learn", "teach me <topic>", "I want to learn X", "next lesson" or "quiz me", to study a topic over several sessions with lessons, practice and a record of progress.
---

# Learn

The user wants to learn a topic over several sessions. Each topic gets a workspace folder that holds the goal, the lessons and a record of what the user has learned, so the next session picks up where this one ended.

Workspaces live in `~/Downloads/agent-skills/knowledge/learn/<topic>/`. Read `~/Downloads/agent-skills/knowledge/README.md` first: it holds what may be saved there. **The repo is public.** Sync it at the start (pull) and save at the end (show the diff, push after the user says yes) exactly as the wiki skill does (`../wiki/SKILL.md` beside this skill, steps 1 and 3.6), with commit messages starting `learn:`.

Write every file about the subject, not about the user's life. Personal reasons for learning (a job interview, an employer's project, a deadline) stay in the conversation; if they should be kept, save them with the `second-brain` skill if it is installed. `MISSION.md` then says the skill-level goal: "Write and profile CUDA kernels for PyTorch models", not "Pass the interview at X in March".

File formats for `MISSION.md`, `RESOURCES.md` and learning records are in [formats.md](formats.md).

## The workspace

```
learn/<topic>/
  MISSION.md            why the user is learning this, and what success looks like
  RESOURCES.md          trusted sources, each with one line on when to use it
  NOTES.md              how the user likes to be taught
  records/0001-<slug>.md   what the user has shown they know
  lessons/0001-<slug>.html one short lesson each
  reference/<slug>.html    cheat sheets, glossaries, syntax, algorithms
learn/assets/           stylesheet and widgets shared by every topic
```

Create folders and files when first needed. Add the topic to `knowledge/index.md` under `## Learning`.

## Each session

1. **Read the state.** Read `MISSION.md`, `NOTES.md`, the records and the list of lessons. Without a mission, the first job is to ask why the user wants to learn this, then write `MISSION.md` with them. Don't teach before the mission exists.
2. **Find sources.** Until `RESOURCES.md` has good entries, search for high-trust primary sources first: official docs, the original paper, a recognised textbook or course. Don't teach from memory.
3. **Pick the next thing.** If the user named something, teach that. Otherwise pick the most useful step toward the mission that is just beyond what the records show they know.
4. **Write one lesson** (below), open it with `open <file>` on macOS or `xdg-open <file>` on Linux, and give the user its path.
5. **Practise.** Questions in the lesson, or the user tries a real task and you give feedback right away.
6. **Record.** Write a learning record only when the user has shown they understand something, said they already know something, or corrected a misconception. Covering a topic is not learning it. Note teaching preferences in `NOTES.md`.
7. **Save.** Show the diff, then commit and push after the user says yes.

## Lessons

A lesson is one self-contained HTML file that teaches one small thing tied to the mission, finished in about ten minutes, with one clear win at the end.

- Clean typography that prints well. Link `../../assets/style.css`; create that stylesheet with the first lesson, and reuse it so all lessons look the same.
- Put anything a second lesson could reuse (quiz widget, simulator, diagram helper) in `learn/assets/` and link it.
- Teach only the knowledge the skill needs, then practise it right away with a tight feedback loop. Quizzes check answers in the page, instantly.
- In quizzes, make every option the same length and vary where the right answer sits, so the format gives nothing away.
- Build long-term memory, not a feeling of fluency: make the user recall from memory, bring back earlier material in later lessons, and mix related topics in practice.
- Cite a source for every claim. Recommend one primary source to read or watch next.
- Link related lessons and reference pages.
- End with a reminder that the user can ask follow-up questions in the chat.

Write a reference page when a lesson produces something the user will look up again. Once a topic has a glossary, use its terms in every lesson. A concept the user will need outside this course also gets a `wiki` page that links back to the lesson.

## Beyond the workspace

Real skill comes from using it with other people. When a question needs real-world experience, answer as well as you can, then suggest a good community (a forum, a subreddit, a meetup), unless `NOTES.md` says the user doesn't want that.
