# Decision record format

One Markdown file, written **outside version control** — a scratch location, not the repository — with the verdict and its evidence coming back in the reply. Nobody is on a maintenance rota for these, so committing them by default leaves stale layers in the tree.

**The exception:** where the repo already keeps maintained decision records — a `docs/adr/`, a decision log whose entries have been revised since they were added — match that convention and commit to it. A live convention outranks this default; an empty directory is not one.

```markdown
# Decision: <the question, in neutral words>

**Decided:** <option> · **Date:** <date> · **Decided by:** <user / agent>

## Clean brief

**Goal:** <what the choice is in service of>
**Constraints:** <what must hold whichever option wins>

## Quarantined

| Set aside | Where it came from | Fact salvaged from it |
|---|---|---|
| <the lean, the recommendation, the ordering> | <asker / an earlier turn / a source> | <the constraint kept, or none> |

What the asker should check: whether anything here was load-bearing.

## Options and falsifiers

| Option | Would be ruled out by | Observed? |
|---|---|---|
| <option> | <pre-committed falsifier> | yes / no / not checked |

## Diagnostic evidence

| Evidence | Rules out / weakens | Source | Verified |
|---|---|---|---|
| <finding> | <option(s)> | <file:line or URL> | quote checked / link resolves |

Evidence consistent with every option was deleted and is not listed.

## Decision

**<option>**, because it carries the least disqualifying evidence: <the surviving evidence against it, stated plainly>.

**Reverses if:** <the observation that would change this>

## Abstention (only if no option won)

**Deciding fact:** <the one thing that would settle it>
**Where to get it:** <source, experiment, or spike>
**Cost:** <time, money, or risk>
```

The losing options stay in the record with their evidence. A record that lists only the winner cannot stop the decision being reopened on grounds already settled.

**Reverses if** is not a hedge: it is the falsifier from step 3 that survived, written where the next reader will find it.
