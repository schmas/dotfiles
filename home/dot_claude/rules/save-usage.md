# Save usage

Every call re-reads the whole context. Use these rules to keep calls few and results small.

- If tool calls are independent, issue them in one response. Do not use one turn per call.
- Never `Read` Claude session logs (`~/.claude/projects/*.jsonl`). Run home-hub `scripts/claude-usage.py`, or a script with compact output.
- To read code, use `peek` (several file ranges, or `--grep` with context, in one call) instead of many `sed -n`, `cat` or `grep` calls.
- To read a skill, use `skill-cat NAME [--refs a,b]` (SKILL.md and references in one call, with a size cap).
- To check a repo, use `git-brief` (branch, ahead/behind, status, last commits). For large diffs, use `git-brief diff` or `git-brief show` (line cap, then file list).
