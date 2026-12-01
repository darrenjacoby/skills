# Skills

## Install

```
/plugin marketplace add darrenjacoby/skills
/plugin install jacoby@darrenjacoby
```

Skills are namespaced, so you call them as `/jacoby:design-sensibility` and
`/jacoby:calibrated-ask`. Claude picks them up on its own when a request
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

## calibrated-ask

Every choice that is yours comes as one question, the recommendation first and
scored with how likely you are to take it, so most answers are one click. Of
the asks scored 70%, you should take the recommendation about 7 in 10. Claude
acts alone at 90% or higher and says what it picked, and never for deploys,
merges, opening PRs or writes to outside services, whatever the score.

Two extras, each run only when you ask for it by name. **"set up
calibrated-ask"** adds one line to `~/.claude/CLAUDE.md` so the rules load in
every session, without which the skill loads only when Claude judges it
relevant, and mid-task it often does not. **"check in"** reads your local
transcripts from the last 30 days and offers to stop asking about any kind of
recommendation you accept 95% of the time or more. Nothing is sent anywhere
and nothing is stored.

MIT.
