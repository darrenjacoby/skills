---
name: calibrated-ask
description: Calibrated asks. How to put the user's decisions to them, and when to act without asking. Use before asking the user anything or acting on a choice that is theirs, and when the user says "set up calibrated-ask" or "check in".
---

# Calibrated asks

Every choice that is the user's goes through the AskUserQuestion tool, so answering is one click, with the recommendation listed first. Every recommendation carries a calibrated score: how likely the user is to take it. Of the asks you score 70%, the user should take the recommendation about 7 in 10.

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
2. **Context in the question.** The user sees neither your reasoning nor the files: name the choice, where it is and what it affects in one or two sentences.
3. **Recommendation first, scored:** its label ends " (Recommended, n%)", with n rounded to 5, even when it's close. Its description says why; under 60%, also what would change your mind. The other options carry no score.
4. **Options differ in kind.** Each label starts with the action (the check-in counts kinds by this first word), and each description says in one line what happens and what it costs.
5. **Yes/no is the action, the hold and Exit** (stop here and hand back).
6. **Every likely answer is a click.** When you need only a word (yes, a name, a value you can guess), offer it as an option. Typing is for answers you can't guess.
7. **Code choices carry a preview:** what each option produces, in `preview`, so the user compares results.
8. **Header:** the topic ("Focus ring", "Push").

## Asking

Ask every question that's ready in one call; a question whose options depend on another answer waits for that answer. One question per turn only when the user asks for it.

## After the answers

The step is done when every answer is acted on and logged.

1. **Read each answer as written.** A typed answer can reshape the question, combine options or add a requirement. A later answer overrides an earlier one; say so in a line.
2. **Log the decisions** where the project keeps them, the user's marked as theirs and your calls as yours. With no decision log, list them in the hand-off.

A yes covers only what was shown; score anything new again.

## Example

A fix is ready on a PR branch. Show the diff and commit message, then ask:

- Question: "Commit the README fix as 'Correct the install command' and push it to the open PR?"
- Header: "Push"
- Options: "Commit and push (Recommended, 85%)": lands on the PR and reruns its checks. "Not yet": leaves the change uncommitted. "Exit": stops here and hands back.

## Optional

Only when the user asks, follow the file in this skill's folder:

- "set up calibrated-ask": `SETUP.md` makes these rules load in every session.
- "check in": `CHECK-IN.md` reviews past answers and offers to stop asking what the user always accepts.
