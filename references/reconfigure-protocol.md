# Reconfigure Protocol

Procedure to **redo the configuration** of a project already mapped, without redoing the discovery. Loaded only when needed (reconfiguring is rare) → zero token cost in the normal flow.

Typical user triggers:
- "move the map into/out of .claude" («sposta la mappa»)
- "reconfigure unity-project-mapper" («riconfigura unity-project-mapper»)
- "change the depth of the map"
- "you can use the MCP now" / "don't use the MCP"
- "switch to progressive / full mapping"
- "change the auto-update to end of task / on commit / manual" (→ §G)
- "add / remove the Project map rule or the workflow rules" (→ §H)
- "migrate to the new layout" / old `PROJECT_MAP.md` map (monolithic, with or without `PROJECT_STATUS.md`) (→ §Migration)
- "I updated/replaced unity-project-mapper", "align unity-project-mapper" («allinea unity-project-mapper») (→ §F)

## What it does NOT touch

Reconfiguring changes **where/how** you work, not the architectural content already mapped. Do not regenerate the map: preserve the topics already filled in (✅) and their files in `map/`. An Italian map stays Italian: headings and entries are not translated, unless the user asks.

## A. Moving the folder (changing location)

Move the **whole `pmap/` folder** from Root (`<root>/pmap/`) ↔ `.claude` (`<root>/.claude/pmap/`). The files always stay together inside `pmap/` (`map/` included).

1. **Confirm** origin and destination with the user: you are moving their files.
2. **Create** the folder that will hold the destination, if missing (e.g. `.claude/`).
3. **Move the whole folder**, not the files one by one: `git mv pmap .claude/pmap` (or the other way round) if the map is tracked by git, otherwise a folder move (`mv`, `Move-Item`). Reading and rewriting every file costs context and risks altering them.
4. **Update** the `Location:` field in `INDEX.md` with the new value (`root` / `.claude`). If the "Project map" rule is in CLAUDE.md, update the path there too. `PostToolUse` hook installed → update the `pmap/` path in the `if` field (§F.2).
5. **Check**: `INDEX.md` can be read in the new position and the old folder no longer exists. If for some reason a copy is left, ask before deleting it: two `pmap/` create ambiguity, but the data belongs to the user.
6. If the new location is `.claude` (not committed), remind the user to add it to `.gitignore` if they do not want to commit it.

## B. Changing depth

From Quick/Standard/Deep to another level.

- **Increase** (e.g. Standard → Deep): do NOT redo everything. Run only the additional phases of the discovery-protocol for the new level, mark the new topics in INDEX, update the `Depth` frontmatter.
- **Decrease**: leave the extra content (it does no harm), update only the `Depth` frontmatter. Do not remove useful information already collected.

## C. Toggling Scene mapping

- **On → Off**: stop updating topic 2.5 Scene Composition. Leave the existing files ("frozen" note in the routing row).
- **Off → On**: in INDEX bring row 2.5 from `n/a` to ⬜ (no file yet); `map/2.5-scene-composition.md` is born at the next task that touches a scene (Grow mode), or at once if the user asks.

## D. Toggling MCP

- **Off → On**: from now on prefer the MCP tools (see `../unity-project-mapper/references/mcp-extraction.md`) when the editor is open. Run the `Unity_ManageEditor GetState` pre-check.
- **On → Off**: back to parsing the `.unity`/`.prefab` files for future extractions.

## E. Full ↔ Progressive

- **Full → Progressive**: nothing to undo. Topics not filled in yet stay/become ⬜; the tasks will fill them (Grow).
- **Progressive → Full**: run now the phases of the discovery-protocol for all the topics still ⬜/🟡, until they are ✅ according to the chosen depth.

## F. Aligning the project with the current skill

When: at the end of every migration (§Migration below, or housekeeping §D of `unity-project-mapper`), or when the user has replaced the skill files in a project already on `pmap/`.
What already exists is updated and repaired without asking, with a report at the end. What is missing and changes the user's files (rule never installed, hook never installed) is proposed once: the consent rule is in `../unity-project-mapper/references/hook-setup.md` §Consent. Idempotent: on a project already aligned it changes nothing.

1. **"Project map" rule in `CLAUDE.md`**
   - Heading `## <n>. Project map` present → replace the section (up to the next `## ` or end of file) with the current text of `../unity-project-mapper/assets/claude-rule-mappa.md`: same language as the heading found, same `<n>`, `{{PMAP}}` from the `Location:` field of INDEX.
   - Absent → ask once (it is choice 1.f: it may have been a deliberate "no"), then install as in `discovery-mode.md` Step 4 (dynamic number + idempotency).
   - Heading `# Workflow rules — Unity project` (or `— progetto Unity`) present → same refresh from `../unity-project-mapper/assets/workflow-rules.md` (up to the next level-1 `# ` or end of file), in the language the section already has.
   - `Grep` in `CLAUDE.md` for `PROJECT_MAP.md`, `PROJECT_STATUS.md`, `MAP.md`, `STATUS-NOW`, `STATUS-REF` → every leftover pointer to the new path (`pmap/INDEX.md`, `pmap/map/…`, `pmap/STATUS.md`).
2. **`SessionStart` + `PostToolUse` hooks (`housekeeping-check.ps1`)**
   - Procedure, placeholders and bash variant (macOS, Linux) → `../unity-project-mapper/references/hook-setup.md`. Here only what to check.
   - Expected path of the script: absolute, to the `assets/` folder of `unity-project-mapper` **where it is really installed** (folder next to this skill: it can be in the project, in the user's home or in a plugin), with `/` slashes.
   - `Grep "housekeeping-check"` in `.claude/settings.local.json` and `.claude/settings.json`. Expected: 1 command under `SessionStart`, 2 under `PostToolUse` (with `-TouchedFile`). Judge each event on its own (projects aligned earlier have only `SessionStart`):
     - found, path exists → nothing;
     - found, path broken or `<PATH>`/`<PMAP>` placeholders never filled in → fix it where it is, in the `if` field of `PostToolUse` too (absolute path of `pmap/`, form `//c/…/pmap/**`; not `**/pmap/**`, which stays silent if the session works in a subfolder). Without asking: consent was already given;
     - absent → **ask once**; on yes add to `.claude/settings.local.json` the block of `../unity-project-mapper/assets/pmap-guard-hook.json` with `<PATH>` and `<PMAP>` replaced, only for the missing event. Event already present → **append** to the array, do not overwrite. File absent → create it with just the `hooks` block. Non-interactive session → do not install, report it.
   - Check: JSON still valid (`python -m json.tool <file>`), then run the script once from the project root: exit 0, empty output or `PMAP BLOATED…`. For `-TouchedFile` pass on stdin `{"tool_input":{"file_path":"<absolute path of pmap/STATUS.md>"}}`: exit 0, empty output or `PMAP OVERSIZE…`.
   - **`preflight-play.ps1`** (`PreToolUse`, separate Unity hook): `Grep "preflight-play"` in the same settings. Found with a broken path → fix it as above. Absent → do not install it here (it is a separate opt-in): report it.
3. **Report**, one line per point: rule (updated / installed / absent by choice), hook (ok / fixed / installed — `SessionStart` active from the next session, `PostToolUse` normally at once), preflight (ok / fixed / not installed), pointers fixed.

## G. Changing auto-update

From `at end of task` / `on commit` / `manual` to another value (in Italian maps: `a fine task` / `on commit` / `manuale`).

- Update the `Auto-update:` field in the frontmatter of `INDEX.md`.
- **→ on commit**: hook setup → `references/auto-update-setup.md`.
- **on commit → other**: remind the user to remove the `pre-commit` hook (in `.githooks/` or `.git/hooks/`) and, if it had been set, `git config --unset core.hooksPath`.
- **→ at end of task**: no setup, it is handled in-skill (`unity-project-mapper`, `references/grow.md` §Auto-update, without asking for confirmation).

## H. Toggling rules in CLAUDE.md

In this section and in §F, the heading `## <n>. Project map` also stands for its Italian version `## <n>. Mappa progetto`, and `# Workflow rules — Unity project` for `# Workflow rules — progetto Unity`.

- **"Project map" rule** (always-on hook-up to `pmap/INDEX.md`):
  - **Install**: append `../unity-project-mapper/assets/claude-rule-mappa.md`, only the block in the language of the `CLAUDE.md` (dynamic number + path). Idempotency: look for the heading in either language; if present do not append again. Confirm before writing.
  - **Remove**: delete from `CLAUDE.md` the section from that heading up to the next `## ` heading or the end of the file.
- **Optional workflow rules** (`../unity-project-mapper/assets/workflow-rules.md`): only if the user asks for them, they are not proposed.
  - **Install**: append the content. Idempotency: look for the heading `# Workflow rules — Unity project`; if present do not append again. If the `CLAUDE.md` already has equivalent rules (the `CLAUDE.md` template brings them), append only the missing sections.
  - **Remove**: delete from the heading line `# Workflow rules — Unity project` up to the next level-1 `# ` or the end of the file.

(Letters G and H are at the end so as not to move §F, which the warnings and the other references point to.)

## Migration — old layout → `pmap/`

Map from an earlier version. Two cases:
- **Monolithic**: a single `PROJECT_MAP.md` (in the root or `.claude/`) mixing architecture, status and changelog.
- **Two loose files**: `PROJECT_MAP.md` + `PROJECT_STATUS.md` outside `pmap/`.

In both cases **do not regenerate** from the code — reorganise, preserving the content (in the language it is written in).

(`pmap/` already present with a single `MAP.md` or `STATUS-NOW/REF.md` → not this case: housekeeping §D of `unity-project-mapper`, then §F.)

1. **Read** the old files (once only).
2. **Create** `pmap/` in the same location (root → `<root>/pmap/`; `.claude` → `<root>/.claude/pmap/`).
3. **Sort** the content into the new files:
   - Architectural sections (Metadata, Scene flow, Scene composition, Architecture, VR & interaction, SO, Asset, Conventions, Lessons, NOT-touch, Quick-lookup) → one `map/N-topic.md` file per topic 1–9 plus 2.5 and 3.6 (`topic_template.md`), rewritten in `File.cs:line` + one line style. The "Esempio:" (example) blocks of the old template are not carried over.
   - Status/work/backlog/roadmap sections (e.g. "STATO & PROSSIMI PASSI", "Backlog", "PLAN/milestones") → current task in `STATUS.md`; backlog, open questions, ideas → `STATUS.archive.md`.
   - The `## CHANGELOG` at the top/bottom of the monolith → `CHANGELOG.md` (keep only ~15 recent rows; the rest → `CHANGELOG.archive.md`).
   - Frontmatter (depth/mode/scene/mcp/auto-update) + a coverage marker for every topic according to `../unity-project-mapper/references/grow.md` §The markers — normally 🟡 with a `To explore:` line (the content comes from an old map, not from a phase just run), ✅ only if the phase turns out complete (⬜ for the absent ones, `n/a` for 2.5/3.6 when they do not apply) → `INDEX.md`. Fill in the routing.
4. **Limit**: every `map/` file over ~6000 c → sub-topic `map/N.M-….md` (2.5 → one file per scene; 3 → one file per critical system), each with its own routing row. Never a single `MAP.md`.
5. ⚠️ **Confirm before removing** the old `PROJECT_MAP.md` / `PROJECT_STATUS.md`. After the ok, remove them to avoid ambiguity.
6. Record a row "migrated to the pmap/ layout" in `CHANGELOG.md`.
7. Run **§F** (`CLAUDE.md` rule + `SessionStart` and `PostToolUse` hooks). Do not skip it: without it, `CLAUDE.md` still points to the old layout and the hook reports nothing.

Result: the next session starts from `pmap/INDEX.md`, without redoing the discovery.

## Redoing the whole configuration

If the user wants to start again from the questions: ask the **Step 1** block again (the 7 choices: Depth, Location, Scene mapping, MCP, Full/Progressive, Project map rule, Auto-update) — the detail is in `references/discovery-mode.md` — then apply the deltas above without regenerating the content already mapped.
