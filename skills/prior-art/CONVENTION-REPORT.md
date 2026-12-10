# Convention report format

One Markdown file, written before any structure, and written **outside version control** — a scratch location, not the repository. `research` saves its notes in the repo by default; for this report, override that and say where the file is.

The report is build-time working material with nobody on a maintenance rota for it, so committing it would leave stale layers in the tree to be cored through later. Its findings reach people through the reply instead, which is why the TL;DR and the glossary come back there rather than only in the file.

**The exception:** where the repository already keeps maintained records of this kind — a `docs/adr/`, a decision log with entries that have been revised since they were added — match that convention and commit to it. A live convention outranks this default; an empty directory is not one.

```markdown
# Prior art: <the object, in the domain's words>

**Question surveyed:** <how do established X define their Y>

## TL;DR

**Structure:** <the object in the domain's words> is <its skeleton parts, named>.
**Skeleton:** <n> adopted, <n> departed from.
**Variants:** <n> open choices, mostly following <source>.
**Invented:** <n> — <names, or none>.
**Push back on:** <the single call the sources support least>

## Sources

| Source | What it is | Why it counts |
|---|---|---|
| <name + link> | spec / reference implementation / tool definition | <who uses it> |

Three to five rows. Each one openable, runnable or installable.

## Glossary

- **<term>** — <one sentence, under fifteen words>. <link, or the source above by name> · used here as <same / displaces <term>, because <reason>>

## Elements

### Skeleton

| Element | In | The reason | Adopting |
|---|---|---|---|
| <element> | 4/4 sources | <why they do it> | yes / departure: <reason it doesn't hold here> |

### Variant

| Element | How they differ | Our pick | Followed |
|---|---|---|---|
| <element> | A does X, B does Y | X | <source A>, because <reason> |

### Invention

| Element | Gap it fills | Why nothing covers it |
|---|---|---|
| <element> | <what breaks without it> | <searched for, not found> |

## Departures

Every skeleton element not adopted, and every invention, in one list with its reason. This is the list a reviewer reads first.

```

Empty sections stay in with "none" — an absent section reads as unexamined.

## The TL;DR

First to read, last to write. Five lines, derived from the finished report and holding no claim the body does not — counts and pointers, not a second pass at the argument.

`Push back on` is the exception, and the reason the section is worth its space: name the one call a reviewer should attack first, usually a variant pick with a thin reason or an invention that a better survey might have placed. Choosing it is a judgement the body does not contain.

A TL;DR drafted before the survey is a conclusion the survey will go on to confirm. Write it from the report, not from memory.

## The glossary

Sources are the artifacts you surveyed. The glossary is the words they are written in. A survey of how CLIs structure commands has Git, Docker and kubectl as its sources, and `subcommand`, `flag`, `POSIX-style` and `verb-noun order` as its glossary: different sets, different jobs.

They collide only at the link, so: where a term's best explanation is a source already listed above, name that source instead of repeating its URL. A term carries its own link only when its explainer is not something you surveyed. Every term carries one or the other — a term nobody can follow up defeats the section.

The glossary also carries the mapping, which is why it sits third rather than last: `used here as` says whether the structure took the domain's word or displaced it, and the reader sees the term, its meaning and its fate on one line.

Every term the report uses that a reader would not already hold, including terms that did not survive into the structure — often the interesting ones, since they are what the domain does that you chose against. One sentence each, under fifteen words, ordered by what it costs the reader not to know it.

[LEARN-MORE.md](./LEARN-MORE.md) is a worked example at greater length: this skill's own glossary, a paragraph per term instead of a sentence.
