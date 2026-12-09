# Learn file formats

## MISSION.md

One mission per topic. Keep it to one screen. Push for a concrete outcome: "ship a Rust CLI to my team" beats "learn Rust". If the user can't say why, ask before writing. When the goal changes, confirm with the user, update this file, and write a learning record about the change.

```md
# Mission: <topic>

## Why
<1 to 3 sentences: the real-world goal, and what changes when the user has this skill.>

## Success looks like
- <something specific the user will be able to do>

## Constraints
- <time, budget, tools, how the user likes to learn>

## Out of scope
- <nearby topics the user doesn't want to chase now>
```

## RESOURCES.md

High-trust sources only: primary sources, recognised experts, peer-reviewed work, well-moderated communities. Every entry gets one line on what it covers and when to use it. Remove sources that turn out wrong, shallow or off-mission.

```md
# <topic> resources

## Knowledge
- [<type>: <title> by <author>](<url>)
  <what it covers>. Use for: <when to reach for it>.

## Communities
- [<name>](<url>)
  <why it is good>. Use for: <what to ask there>.

## Gaps
- <something the mission needs that no good source covers yet>
```

## Learning records

`records/0001-<slug>.md`, numbered one past the highest existing number. One short paragraph is enough:

```md
# <what was learned or established>

<1 to 3 sentences: what the user now knows, and why it changes what to teach next.>
```

Optional, only when useful: `Status: superseded by 0007` when a later record replaces this one, `Evidence:` how the user showed it, `Implications:` what it unlocks or rules out.

Write a record when the user:

1. shows real understanding of something non-trivial (an answer, an exercise, a real task),
2. says they already know something (record how deeply),
3. has a misconception corrected (these predict later mistakes),
4. changes their mission.

Material that was only covered does not get a record.
