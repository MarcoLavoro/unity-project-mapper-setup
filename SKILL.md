---
name: unity-project-mapper-setup
description: >-
  Creates from SCRATCH the `pmap/` architecture map of a Unity project, or reconfigures or migrates an existing one. Use it only when `pmap/INDEX.md` does NOT exist yet or on explicit request: "map this Unity project", "I was handed a Unity project", "reconfigure unity-project-mapper", "move the project map", "migrate the old PROJECT_MAP.md", «mappa questo progetto Unity», «mi hanno passato un progetto Unity», «sposta la mappa», «allinea unity-project-mapper», or the "PMAP LEGACY" warning. Map already there, to read or update → `unity-project-mapper`. Non-Unity project → `project-mapper-setup`.
compatibility: Requires the unity-project-mapper skill installed in the folder next to this one (it reads its references/ and assets/). Optional guard hooks - Windows PowerShell 5.1 or bash (macOS, Linux, Git Bash). Unity MCP server optional.
---

# Unity Project Mapper — setup

First configuration, reconfiguration and migration. It is separate from the skill for daily use because the wizard is needed **once** per project: maintenance sessions, the recurring case, must not pay for it in context.

Talk to the user, and write the map entries, in the language they use. An existing Italian map keeps its Italian headings.

## Before anything else

**Is the twin skill there?** Protocol, patterns, templates and scripts live in `../unity-project-mapper/` (the folder next to this one). If `../unity-project-mapper/SKILL.md` does not exist, stop and tell the user: "the `unity-project-mapper` skill is missing: install it in the same folder as `unity-project-mapper-setup`". Do not improvise the map without the templates.

**Is it really needed?**

```
Does <UnityProjectRoot>/pmap/INDEX.md or <UnityProjectRoot>/.claude/pmap/INDEX.md exist?
├── Yes, and the user asks to reconfigure / move / align / redo the questions → §Reconfiguration
├── Yes, nothing else → stop, this skill is not needed → `unity-project-mapper`
├── No, but there is a monolithic PROJECT_MAP.md (or loose MAP+STATUS), or "PMAP LEGACY" came up → §Migration
└── No, nothing → Discovery, below
```

The Unity markers (`Assets/` + `ProjectSettings/` + `Packages/manifest.json`) are missing → stop, use `project-mapper-setup`.

## Discovery — Step 1: the 7 configuration choices

Depth · Location · Scene mapping · MCP · Full or Progressive · "Project map" rule in `CLAUDE.md` · Auto-update. Show all 7, including those with an obvious default: MCP, the `CLAUDE.md` rule and auto-update change the user's files and habits, so they are not decided silently. `AskUserQuestion` accepts **max 4 questions per call** → split them over sequential calls (4 + 3), one choice = one question. The user can accept the defaults in one go.

Table of the choices with their defaults, detail of each and what to do in a non-interactive session (`-p`, subagent, background) → `references/discovery-mode.md`.

## Discovery — Steps 2-5

2. Run the phases of `../unity-project-mapper/references/discovery-protocol.md` relevant to depth/mode (phase → topic index at the top of the file). Patterns to recognise → `../unity-project-mapper/references/unity-patterns.md`. With `MCP: on` → `../unity-project-mapper/references/mcp-extraction.md`.
3. Generate the `pmap/` folder from the templates in `../unity-project-mapper/assets/` (`INDEX.md` + one `map/N-topic.md` per explored topic + `STATUS.md` + `STATUS.archive.md` + `CHANGELOG.md`), with coverage and frontmatter in INDEX, following the Rules of `unity-project-mapper` (never a single `MAP.md`, limits in characters, `File.cs:line` style).
4. If the answer on the rule is yes → append `../unity-project-mapper/assets/claude-rule-mappa.md` to `CLAUDE.md` (only the block in the file's language). Then propose, once, the opt-in installation of the hooks (`../unity-project-mapper/assets/pmap-guard-hook.json` + `housekeeping-check.ps1`, and `preflight-play.ps1`): they are the part that makes deterministic what would otherwise stay prose. How to install them and when consent is needed → `../unity-project-mapper/references/hook-setup.md` (§Consent, §Installation). The workflow rules (`../unity-project-mapper/assets/workflow-rules.md`) are not proposed: they are installed only if the user asks for them (`references/reconfigure-protocol.md` §H).
5. Confirm with the user what was generated and what stayed ⬜.

Full detail of the steps → `references/discovery-mode.md`.

## Reconfiguration

Moving the files, changing depth/scene/MCP/mode/auto-update, redoing the questions, installing or removing the workflow rules, realigning rule and hook → `references/reconfigure-protocol.md` (after a skill update, "align unity-project-mapper" → §F only). Content already mapped is preserved.

## Migration from the old layout

A monolithic `PROJECT_MAP.md`, or loose `PROJECT_MAP.md` + `PROJECT_STATUS.md`, with no `pmap/`: it is a map from an earlier version. It is not regenerated from scratch: it is split into the new layout, preserving the content. Procedure → `references/reconfigure-protocol.md` §Migration, which closes with §F: rule in `CLAUDE.md` and `SessionStart` + `PostToolUse` hooks aligned automatically (a hook never installed is proposed, it does not install itself).

`pmap/` already there but with the previous layout (a single `MAP.md`, `STATUS-NOW/REF.md`) → not a migration: the housekeeping of `unity-project-mapper` splits it (§D).

## Auto-update on commit

If the user chooses "on commit", the setup of the git hook is in `references/auto-update-setup.md`. It needs `git` and a POSIX shell (on Windows: Git Bash, which comes with Git).

## Reference files

- `references/discovery-mode.md` — the 7 choices with their defaults, full Steps 1-5, non-interactive session. Opened only in Discovery
- `references/reconfigure-protocol.md` — reconfiguration (§A–§E, §G, §H), rule + hook alignment (§F) and migration from the old layout
- `references/auto-update-setup.md` — git hook for auto-update on commit. Only if chosen
- Protocol, patterns, templates and hooks live in the skill for daily use: `../unity-project-mapper/references/` and `../unity-project-mapper/assets/` — not duplicated here on purpose, so they do not drift.
