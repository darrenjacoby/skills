# Agent Skills

Fourteen design principles for software, each one a test that can be failed.
Dieter Rams' ten restated for software, plus four expanded for it.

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

### Install

```sh
git clone https://github.com/darrenjacoby/skills.git
ln -s "$PWD/skills/design-sensibility" ~/.claude/skills/design-sensibility
```

### Usage

Audits come back as a table: Principle · Verdict · What to change, verdicts
Pass / Weak / Fail. Honest, thorough, environmentally friendly, forgiving and
colocated get no partial credit. They are correctness, not taste.

The goal is not compliance with the stack. The goal is better software.
