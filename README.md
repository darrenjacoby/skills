# Skills

## Install

```
/plugin marketplace add darrenjacoby/skills
/plugin install jacoby@darrenjacoby
```

Skills are namespaced, so you call them as `/jacoby:design-sensibility` and
`/jacoby:easy-ask`. Claude picks them up on its own when a request
matches.

## design-sensibility

Rulings anyone could sign. The skill carries no brand identity: no typeface,
no palette, no motif. It rules on form, but impersonally, so a grid and a
hairline pass while glassmorphism fails, and no typeface or palette is named.

Every principle is stated as a test with an observable outcome. A principle
you cannot fail is not doing any work, and an audit returns the rows that came
back Weak or Fail with the change to make, not an opinion.

This is the shareable layer of a three-layer stack. The other two hold one
person's visual identity, and the values and checks that verify it; they are
not published, because they are not rulings anyone could sign. The skill names
them where it hands work over.

## easy-ask

Every choice that is yours comes as one question, the recommendation first and
scored with how likely you are to take it, so most answers are one click. Of
the asks scored 70%, you should take the recommendation about 7 in 10. Claude
acts alone at 90% or higher and says what it picked, and never for deploys,
merges, opening PRs or writes to outside services, whatever the score.

Reading is the cost. The dialog stays bare — a question, a few words per
option, one line of description — and everything a label cannot hold goes in
the chat above it, where prose and diffs render at full width instead of
inside a cramped monospace pane. You read the argument on the way past, or you
skip it and click.

The score decides how much argument there is. At 75% or higher you get one
line on why; below it you get the two leading options head to head, what each
costs, and the one fact that would settle it — so the writing grows only as
the call gets closer, and a confident recommendation never arrives dressed up
as a dilemma. Several questions arrive in one call, most consequential first,
so a push-back lands before the work resting on it, and the turn after you
answer opens with one line per answer saying how it was read, because a
one-word reply is cheap to send and easy to misread.

Two extras, each run only when you ask for it by name. **"set up easy-ask"**
adds one line to `~/.claude/CLAUDE.md` so the rules load in every session,
without which the skill loads only when Claude judges it relevant, and
mid-task it often does not. **"check in"** reads your local transcripts from
the last 30 days and offers to stop asking about any kind of recommendation
you accept 95% of the time or more. Nothing is sent anywhere and nothing is
stored.

## prior-art

A structure Claude invented is a structure only Claude can check. Before
anything new gets its parts named — a skill, a schema, a config format, a
CLI, a document type, a directory layout — the domain's existing version of
it gets surveyed and reported, element by element, and that becomes the frame
the work happens inside.

Every element lands in one of three buckets: **skeleton** (two or more
sources do it, so adopt it), **variant** (the sources disagree, so the choice
is genuinely yours and you name the one you followed), or **invention**
(nothing does it, which is allowed as long as it says so out loud). An
element in no bucket is an invention that hasn't admitted it yet. Names come
from the domain's vocabulary, spelled as the sources spell them, so the
structure can be checked against the thing it came from.

The survey itself is handed to a research skill if you have one. This skill
rules on what comes back, and on the order: the report is written before the
first element is named, because research run against an existing draft finds
the sources that agree with it.

Every report carries a glossary: the domain terms the survey turned up, one
sentence and one link each, ordered by what it costs you not to know them, and
a note on whether the structure took that word or displaced it. It comes back
in the reply along with the TL;DR, not just the file, so a topic you explore
once is a topic you can go and read about. `LEARN-MORE.md` beside the skill is the
worked example — this skill's own glossary at greater length, covering prior
art as patent law means it, ubiquitous language, systematic review and PRISMA,
pattern languages, cargo cults and triangulation.

## force-decision

For a decision that keeps not resolving. The failure it targets is the
non-decision: "it depends", a symmetric pros-and-cons list, a recommendation
hedged until it commits to nothing — and the decision that merely returns the
lean it was handed.

The brief is scrubbed first. The goal, the constraints and the costs are kept;
the lean, the earlier recommendation, the option ordering and the length each
case was argued at are quarantined, never deleted, since influence arrives
fused to fact. Then the scrubbed brief goes to a **fresh subagent** that has
never read the original, because quarantining text in a document does not
remove it from the window — only a context boundary does. One decider, not a
panel.

It decides on **evidence against**, not evidence for: support is cheap and
accumulates around whichever option was best documented going in. Evidence
consistent with every option is deleted. The codebase is read before any
external source, and sometimes holds the decision already, which ends it. The
output is one named option, or an abstention with a price on it — the single
fact that would settle it and what getting it costs.

User-invoked: type its name. You know when you are stuck better than Claude
does, and a description loaded on every turn is rent for something that fires
rarely.

## guide-me

For a topic you are still exploring, where you know what you want to be true
at the end but not yet enough of the subject to ask for the thing that gets
you there. Every prompt is read for the destination behind it rather than
taken literally, so the answer is the thing you were reaching for, not the
thing you managed to ask for.

Questions back to you get spent carefully: at most one a turn, and only on
taste, scope or what finished looks like — never on a detail you came here
to learn. Everything else is decided, built at its smallest and put in front
of you to react to, since reacting teaches and answering does not. That one
question arrives as three or four options, each built rather than described,
differing in kind rather than in degree, and one of them recommended — a
menu with no lean hands the work straight back to you. A "can we X?" is
treated as a proposal holding its own decision: it gets built if it holds
up, and if it doesn't, you get the one constraint that killed it and the
nearest thing that survives.

Each turn hands back the terms the work just used, spelled the way the field
spells them, because the vocabulary is what compounds — your next prompt is
written with it. Changing your mind is the skill working, not a correction to
argue with. It ends when you can state the destination yourself and the only
thing left is to build it.

User-invoked: type its name. The posture then holds for the rest of the
session.

## translate-source

For an article, thread, paper or talk from somewhere else, whose ideas you
cannot yet attach to anything you build. A summary leaves you where you
started, so the read is only finished when a file you own would change.

The source is broken into **claims** — sentences that could turn out to be
false — and each one is marked by what the source actually did with it:
measured, argued, or merely asserted. An asserted claim is allowed to change
what you think; only a measured one is allowed to change a file. Then every
claim lands in exactly one bucket against a project Claude can open: it
**applies** (with the file, and the smallest change that would prove it),
**applies changed** (with the substitution and its cost), or **does not
apply** (with the condition the source needs that your work does not meet).
That last bucket is what makes the other two worth reading, and a read where
everything applies means the claims were too vague to fail.

Transfer is structural, never surface. The source's words that also appear in
your work are the **false friends** of the translation — same spelling,
different referent, and the reason a read can feel productive and move
nothing. The test is blunt: restate the claim with every noun from the
source's domain swapped for yours, and keep only what survives.

It answers in chat by default. `--visual` hands the material to a visual
skill and rules on what comes back, where the required figure is the mapping
— each claim beside the thing in your work it lands on, linked both ways.
Either way you get the source's vocabulary back, spelled the way the source
spells it, with a note on which word displaces which where your project
already had one.

MIT.
