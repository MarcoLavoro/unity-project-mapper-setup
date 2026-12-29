# Auto-Update on Commit setup

Opened only when the user chooses **on commit** in Step 1.g. It stays out of the body of SKILL.md because it is rarely needed.

Offer the **3 approaches** and let the user choose. A git hook is the user's file: write it only after their yes.

## Approach A — Git pre-commit hook with a reminder (recommended, simple)

It does not call Claude (that would cost at every commit): it **stops the commit if the map has fallen behind** the files being committed.

**Where to put it.** `.git/hooks/` is not versioned: a hook there applies to this clone only.
- Just for you → `.git/hooks/pre-commit`.
- For the team → a tracked folder, e.g. `.githooks/pre-commit`, and in every clone `git config core.hooksPath .githooks`. Careful: with `core.hooksPath` set, git ignores the hooks in `.git/hooks/`.
- The project already uses a hook manager (husky, lefthook, pre-commit) or already has a `pre-commit` → add the check there, do not overwrite.

```bash
#!/bin/bash
# Auto-check pmap/ map freshness on commit

# Find the pmap/ folder (root or .claude)
PMAP_DIR=""
if [ -d "pmap" ]; then PMAP_DIR="pmap"
elif [ -d ".claude/pmap" ]; then PMAP_DIR=".claude/pmap"
else exit 0  # No map → nothing to check
fi

# Map ignored by git (e.g. .claude/ in .gitignore): it can never be staged,
# so the check below would block every commit. Nothing to enforce.
git check-ignore -q "$PMAP_DIR" && exit 0

# Check if any staged changes are architectural (scripts, scenes, manifest)
ARCH_CHANGED=$(git diff --cached --name-only | grep -E '\.(cs|unity|asset|prefab)$|Packages/manifest\.json|ProjectSettings/' | head -1)

# If architectural files changed BUT no file under pmap/ staged, warn
if [ -n "$ARCH_CHANGED" ]; then
    MAP_STAGED=$(git diff --cached --name-only | grep -E "^${PMAP_DIR}/")
    if [ -z "$MAP_STAGED" ]; then
        echo ""
        echo "Map ($PMAP_DIR) not updated"
        echo "   You changed architectural files but not the map."
        echo "   Ask Claude: 'update the project map', then: git add $PMAP_DIR"
        echo "   To skip this check: git commit --no-verify"
        echo ""
        exit 1
    fi
fi

exit 0
```

Make it executable (`chmod +x <file>`; not needed on Windows with Git Bash) and try it with a test commit.

**Advantages**: no token cost (it is only bash), strong reminder, can be bypassed with `--no-verify` when needed.
**Limits**: it only looks at *whether* the map is in the commit, not whether it is correct. With the map in `.gitignore` it checks nothing: there the useful auto-update is "at end of task".

## Approach B — Claude Code launched by the commit (more powerful, expensive)

Same hook as approach A, but instead of the block that stops the commit (from `echo ""` to `exit 1`) it updates the map and adds it to the commit:

```bash
        FILES=$(git diff --cached --name-only | tr '\n' ' ')
        claude -p "Use the unity-project-mapper skill. Read $PMAP_DIR/INDEX.md and apply a targeted update only to the topics touched by these files being committed: $FILES. Do not regenerate the whole map and do nothing else." --permission-mode acceptEdits \
          && git add "$PMAP_DIR"
```

**Advantages**: a truly automatic update.
**Drawbacks**: it costs tokens at every commit and slows it down; it needs the `claude` CLI configured. Not tested end to end: make a test commit before relying on it.

## Approach C — Manual reminder pattern (zero setup)

No hook. The user adds this to their own `CLAUDE.md` (or Claude does, if asked):

```markdown
## Commit workflow

Before every significant `git commit`:
1. Ask Claude: "check whether the map (pmap/) is still consistent"
2. If it finds drift, apply a targeted update
3. Include the `pmap/` folder in the commit
```

**Advantages**: zero setup, zero automatic costs.
**Drawbacks**: it depends on human discipline.

## Which one to choose?

| Case | Recommended |
|---|---|
| Solo project, you want a reminder | **A** in `.git/hooks/` |
| Team, you want it to apply to everyone | **A** in `.githooks/` + `core.hooksPath` in every clone |
| You have the CLI + a token budget | **B** |
| You rarely touch the project, or the map is in `.gitignore` | **C** |

Recommended default: **A**.

Note: the **at end of task** option of Step 1.g does not use this file — it is handled in-skill (`unity-project-mapper`, `references/grow.md` §Auto-update), with no commit hook.
