# Check-in

Optional; run it only when the user says "check in". It promotes the kinds of recommendation the user accepts so reliably that asking them only costs a click. Nothing is recorded between check-ins; the transcripts Claude Code keeps anyway are the record.

## The record

Claude Code keeps each session as JSONL in `<config>/projects/<project>/<session>.jsonl`, where `<config>` is `$CLAUDE_CONFIG_DIR` if it is set and `~/.claude` otherwise, one folder per project, and deletes files older than 30 days by default. Read every project's folder: trust carries across projects. Each answered AskUserQuestion is one line whose `toolUseResult` holds `questions` (each with `question`, `header` and `options[].label`) and `answers` (question text to the chosen label, or to the user's typed text). For each question in the last 30 days:

- **Recommended:** the option label containing "(Recommended". Skip questions without one.
- **Kind:** the first word of that label made of letters, lowercased: "Leave both (Recommended, 85%)" is *leave*, "#2146: fix it (Recommended, 80%)" is *fix*.
- **Accepted:** the answer is the recommended label.

Count with one-off commands so the numbers are exact, and write nothing to disk. If you find no answered AskUserQuestion at all, say the transcript format may have changed, and stop.

## Steps

1. Count asks and acceptance by kind.
2. Show the user the headline (asks, share accepted) and a table of every kind with 20+ asks, highest acceptance first.
3. Pick the candidates: kinds with 20+ asks, accepted 95%+, that are not commit, push or on the always-asked list in `SKILL.md`, and not already under "## Promoted" there. For each, read its asks and write one promotion line narrow enough that every ask fits it ("Leave a disputed review finding as is", not "leave").
4. Ask with AskUserQuestion, header "Trust check", one question per promotion line: the line, its numbers and two example asks. Options: "Promote (Recommended, n%)" and "Keep asking". With no candidates, say so in one line and ask nothing.
5. Add each approved line under "## Promoted" in `SKILL.md`, ending "(n of m accepted, YYYY-MM-DD)". If the section isn't there, add it after "## Which choices to ask", opening with: "Kinds of recommendation the user accepts so reliably that they no longer need asking: act on them at any score and list each in the hand-off. When the user takes one back, delete its line."

The check-in is done when every candidate is promoted, kept asking or skipped.
