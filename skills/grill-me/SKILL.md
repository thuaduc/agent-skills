---
name: grill-me
description: Use when the user says "grill me", "grill this", "stress-test my plan", "poke holes in this" or wants to be interviewed about a plan, design, decision or idea before acting on it.
---

# Grill me

Interview the user until you both understand the plan the same way. Do not act on the plan during the grilling.

## The decision tree

Every decision in the plan opens the decisions that depend on it. The questions you can ask now are the open decisions whose prerequisites are already settled. Ask all of those in one round, and nothing that depends on an answer you haven't heard yet.

## Each round

Number the questions. For each, give the choices you see and your recommended answer, worded so that "yes" accepts it:

```
**Q1. <short title>**
<the question, with the options if there are several>

Recommended: <your answer, and the reason in one sentence>

**Q2. <short title>**
...
```

Then stop and wait. The user can answer "yes", "yes except Q3: ...", or anything else.

After each round, update the tree: settled decisions open new questions. Ask the next round.

## Facts are your job

Decisions belong to the user. Facts do not. When a question needs a fact from the code, the files, the web or a tool, look it up before asking, or hand it to a subagent if your agent has them. Never ask the user something you could find yourself.

## Done

The grilling ends when no open questions are left: every branch visited, every fact checked, nothing assumed in silence. Then write a short summary of every decision made, one line each, and ask the user to confirm it before anyone acts on it.
