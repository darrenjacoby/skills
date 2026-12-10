---
name: translate-source
description: Translate a source into the user's own work — what applies, what does not, and the change each claim implies. Use when the user brings an article, thread, paper or talk from another domain and asks what it means for their work, whether it applies to a project, or asks for it in their own terms. Triggers include "what does this mean for my work", "does this apply", "translate this".
---

# Translate source

A concept you can only restate is a concept you have not understood. The read is finished when a file the user owns would change.

## When this runs

**When the source already names what to do in the user's own stack, stop. It is documentation: read it and build.**

This runs on the other kind — a source whose domain, scale or stack is not the user's, whose value is in the shape of what it says rather than in its instructions. The user cannot attach it to anything they build, so a summary leaves them exactly where they started.

## The two sides

**Source and target.** The target is a project the user owns, and it is **a project you can open**: its files, its commits, its own words. A description of the target cannot be checked against. It is whichever project the user names, or the repository at hand; with neither, spend one question on it — see `easy-ask`.

**Read the target first, then the source whole.** The swap test below runs on the target's nouns, and nouns you have not read cannot be swapped in.

**When the source cannot be read whole, stop and say so.** A paywall, a captcha or a quotation cap leaves you translating an abstract, and an abstract is already a summary of the thing the user brought to be translated. Ask for the text.

## Claims, not topics

A topic cannot be wrong, so it cannot be translated. Break the source into **claims**: each one a sentence with a subject and a verb that could turn out to be false.

**Where the source enumerates its own claims, take its enumeration.** Numbered points, section headings, a thesis per paragraph — splitting or merging them to hit a count damages the source. Five to a dozen carries an article that enumerates nothing; a source that yields two was a source about one thing.

Mark each claim by what the source does with it: **measured** (it shows the result and how it got it), **argued** (it reasons from premises it states), **asserted** (it says so). The mark sets what has to be verified here, never whether to act: any claim may propose a change, and only a measured one may settle whether the change was right. An argued claim that proposes a change carries the check that would settle it in the target.

**Test:** every claim cites where it appears in the source, and each citation resolves. Quote it where quoting is allowed; a source that caps quotation is cited by its own number or heading.

## Structure, not surface

Transfer the relation, never the attribute. A source's words that also appear in the target are the **false friends** of this translation: same spelling, different referent, and the whole reason a read can feel productive and move nothing.

**Test:** state the claim with every noun from the source's domain replaced by the target's. What survives the swap is structure. What does not was surface, and it comes out.

## The verdict

Every claim lands in exactly one bucket:

- **Applies** — the condition the claim needs holds in the target. Carries the file, and the smallest change that would prove the claim there.
- **Applies changed** — it holds once something is substituted. Name the substitution, and what it costs.
- **Already true** — the target does this, and did it before the source was read. Name the file that proves it, and the source's word for the thing the user built. This is the row the user learns fastest from, and the row that an invented change displaces.
- **Does not apply** — name the condition in the source that the target does not meet. This is the row that makes the others worth reading.

Where several claims fall for one reason — the target's scale, its consequence class, who uses it — state that condition once and list the rows it kills. One condition written four times reads as four findings.

**Test:** if every claim applies, the claims are too vague to fail. Go back and sharpen them against the source.

A claim in no bucket is one you could not place, which is a finding: report it with the fact that would place it.

## What comes back

By default, in chat: the one thing that changes, then the verdict as a table, then the vocabulary. Nothing written to disk.

**On `--visual`, or when the user asks to see it**, hand the material over and rule on what comes back — `visual-report` for a page that answers one question, `create-canvas` when the user wants a surface to keep moving things around on. The required figure is the **mapping**: each claim beside the thing in the target it lands on, linked both ways, never a table of sentences. The page ends on the one change to make next.

## Vocabulary

Hand back the source's terms, spelled as the source spells them, one line each. Where the target already has a word for the same thing, say which one displaces which, and keep one term per concept from then on.

When these terms need a home that outlives the reply, `prior-art` carries the glossary; cite the entry rather than defining the term twice.

## Done

The translation is finished when the user states a claim in their own vocabulary and points at the file it changes. Say so, drop the posture, and make that change.
