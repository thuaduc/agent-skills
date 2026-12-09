---
name: catch-up
description: Use when the user says "catch me up", "ketchup", "what did I miss" or "what happened while I was away" in the current conversation, after stepping away while agents worked.
---

# Catch up

Tell the user what changed in this conversation since the last message they wrote, and lay out every call waiting on them so they can make it from your reply alone. Assume they remember their own last message and nothing after it. Tool output, notifications and subagent reports are not their messages.

Keep this turn read-only: change no code, start no jobs, post nothing.

## Gather

- Your own work since their last message, reports from subagents, and messages from anyone else in the conversation.
- The current state of each PR, CI run, branch or agent this conversation touched. Check it now with `git` and `gh`; don't trust what you remember.
- Every number you will show, checked against where it came from. If you correct one, say so.

An **action item** is a call or step only the user can take: a product choice, an approval, a merge, something that can't be undone, or access you lack. Include old ones still waiting. Work you can still do yourself is not an action item. Never invent one to fill the reply.

## Write

Write it in the style of the plain skill (`../plain/SKILL.md` beside this skill): one person catching up another. Say what changed for the user, not how you did it. "The tests pass", not "CI is green". Call each PR, branch or agent by a name the user knows.

1. **One opening sentence** that names what waits on the user, or says nothing does. If nothing happened and nothing waits, say that and stop.
2. **What happened**, under 100 words and shorter when less happened. Screenshots or videos the work produced come first, then a diagram if a change is easier to see than read: Mermaid if the client renders it, otherwise ASCII, at most six boxes with at most eight words in each. Then one line per thing the user asked for: what came of it, and whether it is done, still running, failed or not checked. Name any bug found and fixed on the way. Then one line on work left that you can do yourself.
3. **Waiting on you**, one bullet per call: the call, your pick, what it changes for users, the evidence behind your pick, and the risk (even when low: "Low risk: only colours change."). Include the PR or issue link. When several items share one call, such as five PRs to merge, write the call and your pick once, then one bullet per item, riskiest first. For a choice between options, give each option's gain and cost.

Never cut an action item to save words, and never replace items with a count or a link. A link may add depth, but the reply alone must be enough to decide.
