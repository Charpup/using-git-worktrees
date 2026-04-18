# using-git-worktrees

Isolated git worktrees for AI-driven development. Smart directory selection + .gitignore safety check + baseline test verification.

**Core principle**: Systematic directory selection + safety verification = reliable isolation.

## Why

When an AI agent takes on a brownfield refactor, breaking API change, or parallel branch work, the default pattern — modifying files on the current branch — creates three risks:

1. **Main branch pollution**: Half-done refactor gets committed to main by accident
2. **Context confusion**: Mixing review of someone else's PR with your own feature
3. **Can't roll back cleanly**: Without baseline test verification, you can't distinguish "I broke this" from "this was already broken"

`git worktree` solves these at the git level — multiple branches checked out into separate directories, sharing the same `.git` — but naive worktree creation has its own foot-guns (polluting gitignore, starting from an unclean baseline).

This skill is a **prompt-level protocol** that codifies the safe worktree creation workflow.

## Installation

```bash
# Claude Code (workspace-local)
git clone https://github.com/Charpup/using-git-worktrees.git \
  .claude/skills/using-git-worktrees

# Claude Code (user-global)
git clone https://github.com/Charpup/using-git-worktrees.git \
  ~/.claude/skills/using-git-worktrees
```

Claude Code auto-discovers skills via `SKILL.md` frontmatter — no registration needed.

## Quick Reference

| Step | Command |
|---|---|
| Priority | `.worktrees/` > `worktrees/` > CLAUDE.md pref > ask |
| Safety check | `git check-ignore -q .worktrees` |
| Create | `git worktree add .worktrees/<branch> -b <branch>` |
| Setup | Auto-detect (`package.json` → npm install, etc.) |
| Baseline | Run tests; report pass/fail |

Full 5-step creation flow + common mistakes + red flags: see [`SKILL.md`](SKILL.md).

## When To Use

**Use when:**
- Brownfield refactor that touches many files (risk of polluting main branch)
- AI agent execution plan where the change is high-risk (breaking API, migration)
- Experimental change you want to discard cleanly if it doesn't pan out
- Working on 2+ branches concurrently without constant `git checkout` overhead

**Skip when:**
- Single-file / small change (worktree overhead exceeds benefit)
- Doc-only edits
- The project's workflow doesn't use feature branches

## Integration with TriaDev

In the [TriaDev](https://github.com/Charpup/triadev) Golden Triangle, this skill is listed in `references/phase-transitions.md` under **"Optional Skill Integration Points"** — not forced into the main flow, but available for brownfield Extended-path tasks.

Pairs naturally with:
- [`verification-before-completion`](https://github.com/Charpup/verification-before-completion) — before merging worktree back, verify baseline still passes
- [`tdd-sdd-development`](https://github.com/Charpup/openclaw-tdd-sdd-skill) — run TDD cycle inside the isolated worktree

## Standalone Usage

Works standalone. The priority order (`.worktrees/` > `worktrees/` > CLAUDE.md > ask) and safety verification (`git check-ignore`) are framework-agnostic.

## Adaptation note

Adapted from [obra/superpowers](https://github.com/obra/superpowers) `skills/using-git-worktrees/`, simplified by removing the `~/.config/superpowers/` specific path variant. Priority order and safety verification retained verbatim.

## Files

```
using-git-worktrees/
├── SKILL.md       # Main workflow — selection + safety + creation + baseline
├── README.md      # This file (repo-level overview)
└── LICENSE        # MIT
```

## Cleanup

After work is complete and merged:

```bash
git worktree remove .worktrees/<branch-name>
git worktree list
```

## Contributing

Issues and PRs welcome. Particularly valuable: new project-setup auto-detection entries (beyond Node/Rust/Python/Go already covered).

## License

MIT
