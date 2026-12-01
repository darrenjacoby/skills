# Setup

Only when the user says "set up calibrated-ask". It makes the skill always-on: Claude Code loads `CLAUDE.md` from the Claude config directory (`~/.claude`, or `$CLAUDE_CONFIG_DIR` when it is set) at the start of every session, and an import line there brings these rules with it. Without it the skill loads only when Claude judges it relevant, and mid-task it often doesn't.

1. Find the config directory: `$CLAUDE_CONFIG_DIR` if it is set, otherwise `~/.claude`. Read `CLAUDE.md` there (it may not exist). If a line already imports this skill's `SKILL.md`, say so and stop.
2. Ask with AskUserQuestion, header "Setup": add `@<skill folder>/SKILL.md` to that `CLAUDE.md`, with the exact line shown and `~` for the home folder. Options: "Add it (Recommended, n%)" and "Not now".
3. On "Add it", append the line, creating the file if needed. It takes effect in the next session, or after `/clear`.

Setup is done when the line is in place or declined. To switch it off, delete the line.
