---
name: design-sensibility
description: Design principles for software, each one a test that can be failed. Use BEFORE choosing structure, components, copy or behaviour when designing, building or restyling any interface, including dashboards, admin screens, CLI output and documents. Also use to audit an interface and report Pass, Weak or Fail against each principle. Triggers include "design this", "review this UI", "does this feel right".
---

# Design sensibility

Calm competence. A quiet framework for complex work.

The framework can be restrained while the work it supports is rich, dense, complex and personal. Restraint belongs to the container, never to the content.

Rulings anyone could sign. This layer rules on form, but impersonally, and carries no brand identity: no typeface, no palette, no motif. The personal answer to it lives in `design-taste`, and the numbers that check it live in `design-verify`. Neither is published, and this layer stands on its own without them.

---

# Rooted in Dieter Rams

### 1. Good design is innovative

> Innovation serves the function. It is never pursued for its own sake.

**Test:** Name the user problem the novel element solves, in one sentence, without using the words "modern", "fresh", or "engaging". If you can't, remove it.

**In software:** A new interaction pattern costs the user learning. It must buy back more than it costs. Reinventing a select menu is almost never worth it; reinventing how a 50,000-row table is navigated might be.

---

### 2. Good design makes a product useful

> It emphasises usefulness and disregards anything that could detract from it.

**Test:** Delete the element. Ship it. If nothing breaks and nobody asks, it stays deleted.

**In software:** Every control, badge, count, icon and panel is a claim on attention. The default answer to "should we add this?" is no. Features earn their place by use, measured, not by argument.

---

### 3. Good design is aesthetic

> Only well-executed objects can be beautiful.

**Test:** Take the states enumerated in 8 and draw the ugliest plausible content into each. 8 asks whether a state was designed at all; this asks whether the composition still holds once it arrives. If any state breaks it, the design isn't finished.

**In software:** Beauty is not the happy-path screenshot. It's whether the thing holds together when real data arrives. Design with the ugliest plausible content.

---

### 4. Good design makes a product understandable

> At best, it is self-explanatory.

**Test:** A new user names what each control does, without hovering and without reading help text. A tooltip explaining a *primary* action is an automatic fail.

**In software:** Labels over icons, nearly always. Verbs over nouns on buttons ("Create report", not "Submit"). State visible, not inferred.

The mechanism is the explanation test: any copy written to make a control make sense is a request to delete that control. Constrain until it can't confuse; don't write your way out.

---

### 5. Good design is unobtrusive

> Products are tools. They are neither decorative objects nor works of art.

**Test:** Nothing in the chrome competes with the user's own content for attention. Cover the content area; what's left should be quiet enough to forget.

**In software:** This is the principle that kills gradients, hero animations, celebratory confetti, and brand colour applied to interface furniture. The tool recedes. The user's work is the thing on screen.

It is also why motion should be the exception. Movement the person didn't cause is the interface asking for attention it hasn't earned.

---

### 6. Good design is honest

> It does not make a product appear more innovative, powerful or valuable than it really is.

**Test:** Find every place the UI implies a capability or a state it doesn't have. Each one is a defect.

**In software, the usual offenders:**
- Progress bars that animate without tracking real progress
- Skeletons that don't match the shape of what actually arrives
- "Thinking" / "analysing" theatre that is a fixed delay
- Disabled controls that don't say why they're disabled
- Optimistic UI that doesn't reconcile on failure
- Placeholder data in an empty state that could be mistaken for real
- Confidence expressed where there is none
- Motion that depicts something untrue: a progress bar that doesn't track progress is a lie with an easing curve

---

### 7. Good design is long-lasting

> It avoids being fashionable and therefore never appears antiquated.

**Test:** Would this choice look dated in 2019? Would it look dated in 2031? A yes to either means it's trend-coded.

**In software:** Fails include glassmorphism, neumorphism, gradient mesh backgrounds, blob shapes, oversized rounded corners, and animated gradient borders. Passes include a grid, a hairline, a well-set type scale, and black on white, none of which have ever been in or out of fashion.

---

### 8. Good design is thorough down to the last detail

> Nothing must be arbitrary or left to chance.

**Test:** Before building, enumerate the states: empty · loading · partial · error · offline · unauthorised · zero · one · few · many · too many · too long · stale. Any state that exists in production but not in the design is a bug, not an edge case.

**In software:** Also: focus order, keyboard paths, what happens on paste, what happens when the view is zoomed or narrowed, and what a screen reader announces.

---

### 9. Good design is environmentally friendly

> It makes an important contribution to the preservation of the environment.

Translated for software: it conserves the user's attention, battery, bandwidth and data.

**Test:** Every notification is actionable. Every poll is necessary. Nothing autoplays. Nothing animates that the user didn't cause. `prefers-reduced-motion` is honoured. No data is collected that isn't used. The page is light.

This is the principle most often dropped in translation, and the one most relevant to current software, where the default failure is extractive attention design. Hold the translation loosely: "environmentally friendly" was written before the attention economy, and reading it as the user's attention, battery and bandwidth is an interpretation, not a transcription.

---

### 10. Good design is as little design as possible

> Less, but better: because it concentrates on the essential aspects.

**Test:** The final pass before delivery only removes. You must be able to name what came out.

**In software:** Run it as a real step, not a sentiment. Candidates: a divider that whitespace already implies, a label the structure already states, a count nobody acts on, a confirmation nobody needs, a colour doing a job that weight could do, a container around content that didn't need containing.

If a pass finds nothing to remove, the pass wasn't honest.

---

# Expanded for software

### 11. Good design is forgiving

> A spare surface is only kind if being wrong is cheap.

Physical products have no undo; you cannot ⌘Z a razor. This is what pays for restraint everywhere else.

**Test:** For any action, ask what it costs to be wrong. If the answer is more than a keystroke, that is the thing to fix, not a warning to add.

**In software:** Rams' honesty principle gets you to "say what will be lost". It does not get you to "make losing it reversible". Prefer undo to confirmation. The affordance stays quiet, a keystroke and a brief note after the fact, unless history *is* the product.

---

### 12. Good design is colocated

> Errors have a location.

**Test:** Does the error appear attached to the thing that failed, and persist until it is resolved?

**In software:** A message floated away from its cause asks the person to remember it and then hunt for where. A toast in the corner for a field-level error is a fail, and so is any error that dismisses itself before it has been acted on.

---

### 13. Good design is distinct

> Resemblance is a claim. Sameness must be earned, not inherited.

Things that look or move alike are read as related before conscious thought, so unintended resemblance asserts a relationship that does not exist. Shared motion is the strongest form of the claim: common fate overrides every other grouping cue, so whatever moves together is read as one object. The claim runs both ways, so reuse is the default: things that are alike must be drawn alike, and an unearned difference is as false as an unearned sameness.

**Test:** Find two elements that look or behave alike. Ask whether they *are* alike. For any transition, name everything it moves: if that set is not one object, the motion is making a false claim.

**In software:** A status pill and a filter chip drawn the same way claim a kinship they do not have. A page-wide shimmer across the nav, the panel and the table says those three are one thing. The reader resolves it eventually, and pays for it every time. The fix is never a one-off: separate them by role, through position, scale, weight or space, or through a variant on the shared component. A bespoke style at the call site means the component boundary is wrong, not the styling.

---

### 14. Good design is focused

> Emphasis is a budget. It is spent, never spread.

**Test:** Name the one thing on the screen that matters most. If you can't choose, there is no primary action and emphasis is being spread rather than spent.

**In software:** Three buttons at equal weight are three claims on the same glance. One primary, the rest plain.

---

## Review output

Run every principle. Report only the ones that came back Weak or Fail, as a table and nothing else:

| # | Principle | Verdict | What to change |
|---|---|---|---|
| 6 | Honest | Fail | Loading skeleton shows 3 cards; API returns a table. Match the shape or show a spinner. |

Close with one line naming the principles that passed, so the reader can see all fourteen were run. A principle with nothing to say passes; a row written to fill the table is worse than no row, and the usual tell is a finding that belongs to a neighbouring principle.

Verdicts are Pass / Weak / Fail. No partial credit on honest, thorough, environmentally friendly, forgiving or colocated; those are correctness, not taste.
