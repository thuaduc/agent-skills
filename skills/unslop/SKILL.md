---
name: unslop
description: Use when the user says "unslop", asks to make text sound less like AI or more human, or when writing prose someone else will read, such as a PR description, README, doc, Slack message, email or post.
---

# Unslop

Edit the text so it reads like a careful engineer wrote it. Scan for every rule below, then rewrite. Keep the meaning, the facts and the intended tone. When the user gave you text, return only the edited text, with no commentary, unless they asked for notes.

## Rules

1. Lead with the point. The first sentence says the answer, the result or the ask.
2. One idea per sentence. Split any sentence the reader has to read twice.
3. Subject, verb, object. Keep the small linking words: "because", "so", "which means".
4. Active voice. Name who does the thing unless it is unknown or doesn't matter.
5. Use the plain word: "use", not "utilize" or "leverage". "To", not "in order to".
6. Use the concrete word for abstract nouns like substrate, surface, primitive, harness, paradigm, landscape, flywheel, north star.
7. Say what it does, with the mechanism or the number. A sentence that could appear unchanged in another project's docs gets cut.
8. Give an abstract point one small example with real numbers. Skip analogies and metaphors.
9. One name per thing. Once you call it "the import job", keep calling it that.
10. Every label the reader never saw gets explained or cut: names invented during the work ("run B", "the fast path"), bare numbers ("the 14"), internal codes ("E312"), ids. Write "14 of the 200 test files failed", not "the 14".
11. Use these words only when nothing plainer fits: additionally, crucial, delve, enhance, foster, pivotal, robust, seamless, showcase, testament, underscore, vibrant, comprehensive.
12. Write "is" or "has", not "serves as", "stands as", "boasts".
13. State the point directly instead of "not just X, but Y" or "it's not X, it's Y".
14. List as many items as there are. Three is not a default.
15. "From X to Y" only when X and Y sit on a real scale.
16. Cut a trailing "-ing" clause that adds no fact ("..., ensuring reliability").
17. Name the source of a claim, or delete the claim. No "experts say".
18. Commas and periods instead of em dashes, en dashes, or hyphens used as dashes. Parentheses only for a short aside.
19. A colon introduces a list or an example. It never joins two clauses.
20. Bold only what the reader must not miss. A bold label never repeats its own line.
21. Sentence case headings. Straight quotes. No decorative emojis.
22. Start with the content. No "Great question", "Certainly", "I hope this helps", "Let me know if".
23. At most one hedge per paragraph. State a doubt once, where it applies: "Not checked: X."
24. End on the last fact or the next step. No summary paragraph that repeats the text.
25. Whole sentences with their articles and verbs. Spell out arrows and shorthand.

## Check before you hand it back

Read it as someone arriving from other work with none of your context. Can they say the point after the first two lines? Is there any name, number or id they would have to ask about? Fix those, then stop.
