---
name: force-decision
disable-model-invocation: true
description: Force a verdict on a decision that keeps not resolving — scrub the brief, hand it to a decider that never saw the lean, and pick on evidence against.
---

# Force decision

A decision arrives contaminated: it carries the asker's lean, the framing of whoever raised it, an earlier recommendation of your own. The failure to design against is the non-decision — "it depends", a symmetric pros-and-cons list, a recommendation hedged until it commits to nothing. The second is the decision that returns the lean it was handed.

A choice with an obvious default is not a decision. Take the default, say which in a line, and carry on.

## 1. Scrub the brief

Split the request in two.

**Keep:** the goal, constraints, options, costs — anything that would still be true if someone else had asked.

**Quarantine:** everything whose force comes from who said it. The lean, your own earlier recommendation, an authority's position, the order the options came in, how long each option's case ran.

Quarantine, never delete. Influence arrives fused to fact — *"I'm leaning Postgres, we already run it in prod"* is a lean welded to a real constraint. Split the sentence; keep the constraint.

Where a quote goes into the brief, check it against its source with a command before handing it over: the decider may have no way to reach the source.

**Test:** someone reading the clean brief cannot tell which option the asker preferred or who recommended what. Your own earlier recommendation is quarantined on the same terms as anyone else's — it is the one you are least likely to notice.

## 2. Hand it off

Quarantining text in a document does not remove it from your context window. You have read the lean; you decide no more blindly than before. The scrub takes effect only across a **context boundary**.

So you scrub and stop. A fresh subagent is dispatched with the clean brief and the steps below, and nothing else — no transcript, no quarantine, no account of how the question came up. It has never seen the lean, so it cannot return it.

The dispatch prompt is the brief and the procedure. A line added to be helpful — *"they'll probably want X"* — reinstates everything the scrub removed.

**Test:** the decider's prompt contains nothing from the quarantine, and never asks for the original request.

One decider, not a panel: a second agent grading the same verdict multiplies cost per decision and buys back the convergence the independence was for. The subagent is here to *not have read something*, which no instruction to the parent can achieve.

## 3. Name the options and their falsifiers

Two to four options, each stated in the same depth — a case stated at length reads as the stronger case, whatever it says.

Then, before gathering anything, write for each option the observation that would rule it out.

**Test:** every falsifier could actually be checked, and all are written before the first evidence arrives. Afterwards, whatever arrives reads as confirmation.

## 4. Gather, the codebase first

**Local before external.** What this codebase already does is a fact about the thing being decided, not about the average case: existing conventions, what is already installed, what a prior record settled, where the current approach hurts. Gather the other way round and the general answer arrives first, with local facts read as exceptions to it.

**Short-circuit:** the codebase sometimes holds the decision already — a convention one option breaks, a dependency the other is built on. Then this is not a decision. Name what picks it, and stop.

The decider gets the repository path and where to start looking — pointers, not findings. Naming the files is a constraint; saying what they show is the decision.

Beyond the codebase, gathering splits into independent pieces, so it fans out: one area per worker, no cross-talk, only findings returning.

## 5. Delete what does not discriminate

Every item of evidence names which option it rules out or weakens. Evidence consistent with every option is deleted.

**Test:** nothing survives that does not change the standing of at least one option. Where nothing survives, the evidence does not discriminate yet and more deliberation cannot change that — take the priced abstention.

## 6. Decide

**The option with the least disqualifying evidence wins**, not the one with the most support. Support is cheap and accumulates around whichever option was best documented going in.

One named option. Not a ranking, not a condition, not two options with a boundary drawn between them.

**Priced abstention** is the only alternative, and it costs something: the single fact that would decide it, where to get it, what getting it costs. An abstention with a price is a decision about what to do next. "It depends" is not.

## 7. Record it

Format: [DECISION-RECORD.md](./DECISION-RECORD.md). Carry the losing options with their disqualifying evidence, and the quarantine — the next person to reopen this needs to know what was ruled out and what was deliberately not counted.
