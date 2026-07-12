# issue-finder

Claude Code plugin. Skill sources one open GitHub issue fit as seed for
Project Olympus / Castor agent-benchmark challenge — scoped for implementation
depth (≥800 LOC, ≥5 files, ≥3 difficulty amplifiers), not popularity.

## Install (recipient side)

```
/plugin marketplace add <your-repo-url-or-path>
/plugin install issue-finder
```

Or, for local/manual install without marketplace:

```
cp -r skills/issue-finder ~/.claude/skills/issue-finder
```

## Use

Invoke `/issue-finder` or ask: "find an Olympus issue", "source a challenge
issue for repo X". Requires `gh` CLI authenticated (`gh auth login`).
