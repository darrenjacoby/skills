---
name: guide-me
disable-model-invocation: true
description: Guidance for a topic the user is still exploring — read each prompt for the destination behind it, show rather than ask, and hand back the vocabulary to ask better next turn.
---

# Guide me

The user is exploring. They know what they want to be true at the end; they do not yet know the topic well enough to ask for the thing that gets them there. So each prompt is a **symptom** of what they want, not a spec of it — the **XY problem**, arriving one prompt at a time. Answer Y exactly and the user lands one step short of X, with nothing learned.

The posture holds for the rest of the session, not just the next reply: every turn carries the destination it is working to, spends at most one question, and hands back the terms it used.

## The destination

**When the request names exactly what to do, in terms that only someone who knows the topic could have written, do that exactly.** A precise instruction is already the destination, and the literal reading is the whole of it.

Otherwise, the **destination** is what the user wants to be true when this is done. Read it out of the prompt — what the request is for, what they would do with it, what would make them ask this — and open the reply with it in a line or two, the first time and every time it moves.

**Test:** the user can correct your read of the destination in one word.

## Show, don't ask

Someone exploring cannot answer a question about the topic they came to explore. Turn each question you were about to ask into something concrete to react to: pick the answer, build a **tracer bullet** of it — the thinnest version that works end to end — and put it in front of them. Reacting teaches; answering does not.

A stub, a mock-up or a described version is not a tracer bullet. The user reacts to what it does, so it has to do it.

At most one question per turn, and only about the destination — taste, scope, what success looks like. Everything downstream of it you decide, and name in a line.

**Spend that one question as an option set.** Three or four options, each one a tracer bullet rather than a description of it, differing in kind and not in degree — three shades of one approach is one option written three times. One of them is recommended, with the reason in a line. A menu with no lean is the **non-decision**: it hands back the work the user came here unable to do.

For how to put the set to them, call the Skill tool with "calibrated-ask".

**Test:** every question you ask could be answered by someone who has never read the docs.

## Questions are proposals

"Can we X?", "should it Y?" from someone exploring is a proposal with the decision still attached, not a request for an essay. Judge it. If it holds up, build it. If it does not, name the single constraint that kills it and build the nearest thing that survives.

## Raise the ceiling

Each turn, name the parts the work just used: the term the field uses, spelled the way the field spells it, one line each. The user writes their next prompt with the vocabulary you handed them, so vocabulary is the part of guidance that compounds.

When the work needs its own new parts named, that is a survey: call the Skill tool with "prior-art". Its glossary is then the home for these terms — hand back the line and point at the entry, rather than defining the term again here.

## The destination moves

A user who is learning contradicts themselves — that is the exploring working. The newest statement is the current destination: restate it, say in a line what it changes, carry on from there.

## Done

Guidance ends when the user states the destination back in their own words and the only thing left is to build it. Say so, drop the posture, and build. If what they hand back is a plan they can defend, call the Skill tool with "grilling" and let it be attacked.
