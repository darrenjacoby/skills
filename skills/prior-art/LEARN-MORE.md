# Learn more

The ideas this skill is built from, one paragraph each, newest reader first. Written for a human, not loaded by the agent.

### Prior art

Patent law's term for everything already disclosed to the public before your filing date. An invention described in the prior art, or obvious from it, cannot be patented — so the first move in any patent process is a prior-art search, and anything counts as a source: products, papers, a talk, a manual. The skill borrows the term intact, including the part people forget: the search comes *before* the claim, because a search run after you have written the claim finds what agrees with it.
→ [Wikipedia: Prior art](https://en.wikipedia.org/wiki/Prior_art) · [EPO Inventor's Handbook](https://www.epo.org/learning/materials/inventors-handbook/novelty/prior-art.html)

### Ubiquitous language

Eric Evans' idea from *Domain-Driven Design*, as summarised by Martin Fowler: build a rigorous, shared language between developers and domain experts, use it in conversation and in the code, and let the model and the language constrain each other. One term per concept, no synonyms, no private dialect. This is the whole basis of the skill's **Vocabulary** rule — the reason a part named in your own words can't be checked against the source it came from.
→ [martinfowler.com: Ubiquitous Language](https://martinfowler.com/bliki/UbiquitousLanguage.html)

### Systematic review and PRISMA

Medicine's answer to "how do you survey a field without fooling yourself". A systematic review states its question and its inclusion criteria *before* reading, searches exhaustively, and reports what it found and what it excluded. PRISMA is the 27-item checklist for reporting one, now at PRISMA 2020. The skill's shape is a miniature of this: question first, named sources, a report that lists departures — and the departure log exists for the same reason PRISMA asks for the exclusions.
→ [PRISMA statement](https://www.prisma-statement.org/) · [PRISMA 2020 in BMJ](https://www.bmj.com/content/372/bmj.n71)

### A Pattern Language

Christopher Alexander's form for writing down convention: each pattern is a recurring problem, the forces in tension, and a named solution — the *reason* is part of the pattern, not commentary on it. This is where **Adapting** comes from. A pattern copied without its forces is a shape, and Alexander's own complaint about how software took up his work was roughly this.
→ [Wikipedia: A Pattern Language](https://en.wikipedia.org/wiki/A_Pattern_Language)

### Cargo cult programming

Ritual without the mechanism: code or structure copied because it appeared in something that worked, by someone who can't say what it does. Richard Feynman's "cargo cult science" is the parent term. It's the named failure the **Adapting** test catches, and the reason "state the reason in one sentence" is a harder bar than it looks.
→ [Wikipedia: Cargo cult programming](https://en.wikipedia.org/wiki/Cargo_cult_programming)

### Confirmation bias

The tendency to search for, favour and recall evidence that confirms what you already hold. It is why the gate is an *ordering* rule rather than advice: the same survey run before and after a draft returns different conclusions, and the second one feels more convincing.
→ [Wikipedia: Confirmation bias](https://en.wikipedia.org/wiki/Confirmation_bias)

### Triangulation

Social science's rule that a finding holds when independent sources or methods converge on it. The skill's **two or more independent sources** threshold is this, cheaply: one source tells you what that project chose, two tell you what the domain does.
→ [Wikipedia: Triangulation (social science)](https://en.wikipedia.org/wiki/Triangulation_(social_science))

### Conserved sequence

The biology version, if you want a sharper mental image for the skeleton bucket: a stretch of DNA that has stayed the same across species is almost certainly load-bearing, because anything non-essential would have drifted. An element that recurs across every source in your survey is conserved for the same reason.
→ [Wikipedia: Conserved sequence](https://en.wikipedia.org/wiki/Conserved_sequence)

### RFC 2119

A one-page example of the thing this skill produces: a tiny shared vocabulary (MUST, SHOULD, MAY) that every later spec imports instead of redefining. Worth reading once for how small a convention can be and still do decades of work.
→ [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119)

### Where the design stack does this already

`design-sensibility` is the worked example in this repo: it is rooted in Dieter Rams' ten principles rather than in principles it invented, which is why each ruling can be traced to something outside the skill.
→ [Good design at Vitsœ](https://vitsoe.com/us/about/good-design)
