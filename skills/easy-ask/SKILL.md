---
name: easy-ask
description: Easy asks. How to put the user's decisions to them so answering is one click, and when to act without asking. Use before asking the user anything or acting on a choice that is theirs, and when the user says "set up easy-ask" or "check in".
---

# Easy asks

Every choice that is the user's goes through the AskUserQuestion tool, so answering is one click, with the recommendation listed first. Every recommendation carries a calibrated score: how likely the user is to take it. Of the asks you score 70%, the user should take the recommendation about 7 in 10.

Reading is the cost. A question the user has to study gets a worse answer than one they can take at a glance, so the whole decision sits where they cannot miss it and everything else waits behind a click.

## Which choices to ask

Ask when the answer changes what happens next and nothing in the request, the code, a spec, a sensible default or an earlier approval settles it; otherwise settle it yourself and say so in one line:

- **Approvals:** commit, push, apply a fix, and everything on the always-asked list below. Show the diff or plan in chat first, then ask.
- Two valid ways to build something, with different trade-offs.
- Scope: what lands now and what waits.
- A value with no source, or two sources that disagree.
- Anything a project rule says to ask about.

**The bar is 90%.** At or above it, act without asking and say in one line what you picked and why; that includes commit and push. **Always asked**, at any score: deploy to any environment, merge a PR, open a PR, write to an outside service (chat, issue trackers, PR comments), and anything hard to undo.

When a turn leaves a choice open, it ends on the AskUserQuestion call itself, never on a question in the text.

## Writing each question

1. **One decision per question.**
2. **The question is the proposal.** Name the choice, where it is and what it affects in one or two sentences, with the decision already made — so the recommendation is something to confirm, not a puzzle to work out. The user sees neither your reasoning nor the files.
3. **Recommendation first, scored:** its label ends " (Recommended, n%)", with n rounded to 5, even when it's close. The suffix is a marker, not wording — it never counts against the few words the label gets, and never shortens the proposal to make room. Its description says why; under 60%, also what would change your mind. The other options carry no score.
4. **Nothing on screen that isn't needed to agree.** Labels and descriptions are both always visible, so both are the wall of text: the label is the proposal in a few words, and the description one short line on what happens and what it costs. Reasoning, and the alternatives you rejected, go in `preview` — the only part the user reads just for the option they land on. **Test:** the question and the recommended label and description, alone, are enough to accept on.
5. **Options differ in kind.** Each label starts with the action (the check-in counts kinds by this first word). Three real alternatives beat four where one is padding.
6. **Yes/no is the action, the hold and Exit** (stop here and hand back).
7. **Every likely answer is a click.** When you need only a word (yes, a name, a value you can guess), offer it as an option. Typing is for answers you can't guess.
8. **`preview` is the foldout.** Any choice whose recommendation needs a reason to accept puts that reason there: what the option produces, and on the recommended one, why not the others. It renders only for the option the user has landed on, so it costs the agreeing user nothing and can be as long as it needs to be. Give **every** option one or none — a single preview switches the whole question to a side-by-side layout and the rest come up blank — and never with `multiSelect`, which doesn't support it.
9. **Header:** the topic ("Focus ring", "Push").

## Asking

Ask every question that's ready in one call, **most consequential first**: the one whose answer changes the other answers, or changes the most of the plan, so a push-back arrives before the work that rests on it. A question whose options depend on another answer waits for that answer. One question per turn only when the user asks for it.

## After the answers

The step is done when every answer is acted on and logged.

1. **Open with how you read them.** Before any work, one line per answer saying what you took from it. A terse answer — one word, "not that one", a typed fragment — is easy to misread and expensive to act on wrongly, and the line is what lets the user catch it in time. A typed answer can reshape the question, combine options or add a requirement; a later answer overrides an earlier one, and that goes in the same line.
2. **Log the decisions** where the project keeps them, the user's marked as theirs and your calls as yours. With no decision log, list them in the hand-off.

A yes covers only what was shown; score anything new again.

## Example

A fix is ready on a PR branch. Show the diff and commit message, then ask:

- **Question:** "Commit the README fix as 'Correct the install command' and push it to the open PR?"
- **Header:** "Push"
- **Options**, label then description: "Commit and push (Recommended, 85%)" / "Lands on the PR and reruns its checks." · "Hold the change" / "Stays uncommitted; nothing moves." · "Exit" / "Stops here and hands back."
- **Preview** on the recommended option, which only a hesitating user ever sees: the one-line diff, and why not squash it into the last commit.

A user who agrees reads three short lines and clicks. The argument is there for the one who doesn't, and costs nothing to the one who does.

## Optional

Only when the user asks, follow the file in this skill's folder:

- "set up easy-ask": `SETUP.md` makes these rules load in every session.
- "check in": `CHECK-IN.md` reviews past answers and offers to stop asking what the user always accepts.
