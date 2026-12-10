---
name: prior-art
description: Prior art. Survey how a domain already structures this kind of object, report its elements and vocabulary, then build inside that frame. Use BEFORE naming the parts of anything new that other work will depend on — a skill, schema, config format, CLI, API, document type or directory layout. Triggers include "what's the prior art", "how is this normally done".
---

# Prior art

A structure you invented is a structure only you can check.

## When this runs

**Inside a structure that already exists, stop. The convention is the codebase: read it and build.**

Otherwise, this runs before the first element of anything with internal parts that other work will depend on: a skill, a schema, a config format, a CLI's command set, an API's resources, a document type, a token layer, a directory layout, a review process.

**Test:** you are about to name more than two things other work will depend on. Run this first.

The report comes before the first element is named. A survey run against a draft structure becomes confirmation bias: you find the sources that agree with the draft and read past the ones that don't. Where a draft already exists, re-derive from the report and keep what the report places.

## Survey

`research` finds the sources. This skill rules on what comes back.

The survey question names the object, not the goal: "how do established X define their Y", not "what is the best way to do X". Three to five sources, each one a thing practitioners use — a spec, a reference implementation, a widely adopted tool's own definition of the format.

**Test:** every source can be opened, installed, or read as a spec. An article comparing them points at sources; it is not one.

**Every quote is checked by a command, not by a model:** each quoted claim appears verbatim where it is cited, and each cited file, line or URL resolves. A model re-reading its own citations is not this check — it is the thing the check exists to catch. Run it before the report is written, and mark each row checked.

Where nothing recurs across the sources, the question spanned several domains at once. Narrow the object and run it again.

## Report

Every element lands in exactly one bucket. Format: [CONVENTION-REPORT.md](./CONVENTION-REPORT.md).

**Convergence:** an element is convention at two or more independent sources. One source is that project's own choice.

- **Skeleton** — most or all sources. Adopt it; a departure carries a stated reason.
- **Variant** — the sources disagree. The choice here is genuinely yours; name the source you followed.
- **Invention** — no source. Allowed, labelled, with the gap it fills.

The report carries a **glossary**: the domain terms the survey turned up, a sentence and a link each, so a topic explored once can be read about later. It comes back in the reply alongside the TL;DR, not only in the file.

The glossary is the project's single home for its domain vocabulary. Anything that hands terms back later cites the entry; it does not restate the definition. A term defined in two places drifts into two meanings.

**Test:** every element of what you ship sits in a named bucket, every skeleton departure and every invention appears in the departure log, and every glossary term carries a link. An element you cannot place is an invention you have not labelled yet.

## Vocabulary

The domain's words, spelled as the sources spell them, one term per concept. Where the sources have a word, use theirs; where you keep your own, the report names the domain term it displaces and why.

**Test:** someone who works in the domain and not on this project recognises each part from its name alone. A part they would have to be taught has drifted out of the domain's language, and the structure can no longer be checked against its sources.

## Adapting

Convention carries a reason. Copy the reason, and the form follows.

**Test:** state in one sentence why the sources do it this way. An element whose reason you cannot state is cargo cult — go back to the source, or drop the element.

Where the reason is real but does not hold here, keep the departure and log it with the reason it does not apply. A convention's popularity is not its reason.
