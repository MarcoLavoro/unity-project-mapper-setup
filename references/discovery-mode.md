# Discovery Mode — detail

Opened only when a project is mapped **from scratch** (no `pmap/INDEX.md` exists). Sessions that use the map, the recurring case, do not need it: that is why it stays out of the body of SKILL.md.

## Step 1: Confirm scope, location and options with the user

Ask the user **all 7 choices below**. The `AskUserQuestion` tool accepts **max 4 questions per call** → split them over **several sequential calls** (e.g. 4 + 3), one choice = one separate question (two distinct choices in one multiSelect get confused). Each has a default and the user can accept them in one go, but all of them must be shown, even just with "default: X" next to them: MCP, the rule in `CLAUDE.md` and auto-update change the user's files and habits, so they are not decided silently.

| # | Choice | Default |
|---|---|---|
| 1.a | Depth (Quick/Standard/Deep) | Standard |
| 1.b | Location of the `pmap/` folder (Root / `.claude`) | Root |
| 1.c | Scene mapping (yes/no) | No |
| 1.d | MCP (yes/no) | No (Yes if the editor is open) |
| 1.e | Full or Progressive map | Progressive |
| 1.f | "Project map" rule in CLAUDE.md (yes/no) | Yes |
| 1.g | Map auto-update (end of task / on commit / manual) | Manual |

Detail of each choice:

#### 1.a Depth

| Depth | Output | When |
|---|---|---|
| **Quick** | ~4 topic files, ~10k c in total | Small projects (<30 C# files), prototypes, jam games. Only scene flow + managers + packages |
| **Standard** | ~7-9 topic files, ~25k c in total | Recommended default. Adds: ScriptableObject types, cross-system dependencies, architectural pattern |
| **Deep** | all topics + sub-topics, ~50k+ c in total (every file ≤ ~6000 c) | Large, legacy, mission-critical projects. Adds: every relevant MonoBehaviour, asset paths, custom systems |

If they do not say, **propose Standard**.

#### 1.b Location of the `pmap/` folder

Where to save the generated folder (the choice is permanent for this project). All the files (`INDEX`, `map/*.md`, `STATUS`, `STATUS.archive`, `CHANGELOG`) live **inside `pmap/`**.

| Location | Path | Committable? | When |
|---|---|---|---|
| **Root (committed)** | `<UnityProjectRoot>/pmap/` | ✅ Yes | Recommended default. Shared with the team through git |
| **`.claude/` (local)** | `<UnityProjectRoot>/.claude/pmap/` | ❌ No (gitignore recommended) | Personal map, to keep the repo clean, or no write permission on the root |

If they do not say, **propose Root**.

#### 1.c Scene mapping (yes / no)

Whether to map the **scene composition** too (§2.5): GameObject hierarchy + components + `[SerializeField]` wiring of the critical scenes.

| Option | When |
|---|---|
| **Yes** | Projects with heavy Inspector wiring (VR UI, WorldSpace canvases, gaze, interactors). That is where time gets lost |
| **No** (default) | Code-centric projects where scenes matter little. Saves tokens |

It is the most expensive point in tokens → opt-in, tight scope. If they do not say, **propose No** (topic 2.5 = `n/a` in INDEX, no file).

#### 1.d MCP (yes / no)

If the Unity editor is open with the unity-mcp bridge, Claude can use it to extract scenes/wiring/metadata more cheaply and accurately (no YAML parsing, no guids). See `../unity-project-mapper/references/mcp-extraction.md`.

| Option | When |
|---|---|
| **Yes** | Editor open during the mapping. Preferred for §2.5 and metadata |
| **No** (default) | Editor closed, CI, headless. Files are parsed |

If they do not say, **propose No** (more portable); if you find that the editor is open, suggest Yes.

#### 1.e Full or progressive map

| Option | Behaviour | Tokens |
|---|---|---|
| **Progressive** (recommended default) | Minimal seed now (metadata + scene list + entry), then it grows with the tasks (Grow). Untouched topics = ⬜, no file | Cost spread out, you pay only for what you touch |
| **Full** | Maps everything at once according to depth | Large one-off cost |

If they do not say, **propose Progressive** — in line with "one task per session" and with saving tokens. Exception: if the user explicitly asks for a "complete map / I want to know everything" → Full.

#### 1.f "Project map" rule in CLAUDE.md (yes / no)

Add to the project's `CLAUDE.md` the rule that points to `pmap/INDEX.md` (template `../unity-project-mapper/assets/claude-rule-mappa.md`). It is the only *always-on* hook-up that gets the map read at start, even before the skill activates — so it is the only thing the mapping skill is entitled to write in CLAUDE.md (its interface).

| Option | Behaviour |
|---|---|
| **Yes** (default) | Append the rule as a **new numbered rule** at the end of `CLAUDE.md` (number = highest existing `## <n>.` heading + 1), with the path of the location chosen in 1.b. Idempotent (see Step 4). Ask for confirmation before writing |
| **No** | Do not touch CLAUDE.md. The map can still be consulted but nothing loads it at start: the user will have to say "read `pmap/INDEX.md`" |

If they do not say, **propose Yes**: without this rule nobody reads the map at start. `CLAUDE.md` belongs to the user: write to it only after their confirmation.

> **Optional workflow rules** (anti-correction gate + stop-to-test, `../unity-project-mapper/assets/workflow-rules.md`): they are rules about *how to work*, separate from the mapping. They are not part of the 7 questions and are not proposed: they are installed only if the user asks for them ("add the workflow rules too"). Installation and removal → `reconfigure-protocol.md` §H.

#### 1.g Map auto-update (when to update it)

When to keep the `pmap/` files in sync with the code.

| Option | Behaviour |
|---|---|
| **At end of task** | At the end of every task Claude updates map and status **by itself**, without being asked: topics touched, markers, CHANGELOG row, STATUS. In session, no hook. With a Progressive map it is the choice that makes it grow |
| **On commit** | Git hook that reminds or runs the update at `git commit` (setup → `auto-update-setup.md`) |
| **Manual** (default) | You update when you want, or when Claude notices drift |

The default stays **Manual** because it is the only option that does not change how sessions behave without the user having chosen it. With **At end of task**, once the work is complete, Claude runs Grow/Update and the scene list check (`../unity-project-mapper/references/grow.md` §Auto-update) without asking for confirmation: that is what leaves the map ready for the next session.

Values written in the `Auto-update` field of INDEX: `at end of task` / `on commit` / `manual`.

#### Non-interactive session (`-p`, subagent, background)

You cannot ask questions: use the defaults and touch nothing that needs consent. It is not the "auto" permission mode: there the user is present, and the 7 questions are asked.
- **Depth**: Standard
- **Location**: Root. `.claude/` only if Root is not writable.
- **Scene mapping**: off (it is the most expensive point in tokens).
- **MCP**: off, unless the pre-check in `../unity-project-mapper/references/mcp-extraction.md` confirms the Editor open and the server connected.
- **Mode**: **Progressive** (Seed) — do not spend the full discovery without a mandate.
- **Project map rule**: do not write it in `CLAUDE.md`: it is the user's file. The map can still be consulted from `pmap/INDEX.md`.
- **Auto-update**: Manual. No git hook.
- **Guard hook and Play preflight**: do not install them.

In the final report list what was not done for lack of consent and how to turn it on ("reconfigure unity-project-mapper").

## Step 2: Follow the discovery protocol

`../unity-project-mapper/references/discovery-protocol.md` is long. **Do not read it whole**: it has a phase → topic index at the top; read only the phases your depth/mode runs (`Grep` on the heading `## Phase N` or `### N.M`, then `Read` with offset). Which phases:

| Mode / Depth | Read from the protocol |
|---|---|
| **Progressive (Seed)** | Pre-flight + Phase 0 + Phase 1 + Phase 2.1/2.3. Topic 1 ✅, 2 🟡 with `To explore:`, the rest ⬜ with no file |
| **Quick** | Pre-flight + Phase 1 + Phase 2 (2.1-2.3) + Phase 3.1 + Phase 4.1-4.2 |
| **Standard** | Pre-flight + Phases 1-5 (incl. phase 3.6 DI if there is a DI framework; **phase 3.7 VR** if phase 1.3 finds XR → topic 3.6) |
| **Deep** | everything (incl. phase 3.7 VR if XR) |
| **Grow** (expand 1 topic) | only that topic's phase (topic → phase table in `../unity-project-mapper/references/grow.md`; e.g. topic 3.6 ⬜ + XR found → phase 3.7) |

Then:
- **Progressive mode** → run only **Phase 0 (Seed)**: minimal skeleton, the rest ⬜. It will grow with the tasks (Grow).
- **Full mode** → run phases 1→6 filtered by depth.
- **Scene mapping = on** → include topic 2.5 (at once if Full, on demand if Progressive); read Phase 2.5.
- **MCP = on** → prefer the MCP tools: read `../unity-project-mapper/references/mcp-extraction.md` and run its pre-check first (the tool names depend on the installed server).

The **coverage markers** (⬜/🟡/✅) live **only in `INDEX.md`** (routing table), not in the `map/` files. When a topic is ⬜, 🟡 or ✅ → `../unity-project-mapper/references/grow.md` §The markers.

## Step 3: Recognise Unity patterns (only when you explore the architecture)

Read `../unity-project-mapper/references/unity-patterns.md` **only when you really explore §3 Architecture** — that is in Full mode, or in Grow when a task touches §3 — and only the section you need. It is there to recognise common patterns (URP vs HDRP, Input System, Addressables, Singleton, ECS, DI frameworks).

**Do NOT read it at the Seed**: the Seed does not map the architecture, so the pattern library would be wasted. Load it when you need it, not before.

## Step 4: Generate the `pmap/` folder

Create the `pmap/` folder in the location chosen in Step 1.b and generate the files from the templates:
- Root → `<UnityProjectRoot>/pmap/`
- `.claude/` → `<UnityProjectRoot>/.claude/pmap/` (create the folders if missing)

| File | Template | Notes |
|---|---|---|
| `INDEX.md` | `../unity-project-mapper/assets/index_template.md` | Frontmatter (Location, Depth, Mode, Scene, MCP, **Auto-update**, Project, Date) + routing with **coverage** ⬜/🟡/✅ per topic + "START HERE" |
| `map/N-topic.md` | `../unity-project-mapper/assets/topic_template.md` | **One file per explored topic**; Progressive leaves unexplored topics ⬜ in INDEX (no file) |
| `STATUS.md` + `STATUS.archive.md` | `../unity-project-mapper/assets/project_status_template.md` | STATUS current task only; backlog and ⬜ topics ("Grow areas") → archive |
| `CHANGELOG.md` | `../unity-project-mapper/assets/changelog_template.md` | First row: "Map generated" |

Coverage and frontmatter live **only in INDEX** (not duplicated in the `map/` files). The `Auto-update` field records choice 1.g so that future sessions respect it without asking again. Topics 2.5 (Scene composition) and 3.6 (VR) are conditional: if they do not apply (Scene mapping off / non-XR project) mark them `n/a` in INDEX instead of ⬜.
The Rules of `../unity-project-mapper/SKILL.md` apply: one file per topic, never `MAP.md`; limits in characters (topic ~6000 c → sub-topic `map/N.M-….md` + row in INDEX; 2.5 → one file per scene, 3 → one file per critical system); `File.cs:line` entries + one line, no paragraphs.

If **Step 1.f = Yes**, append the "Project map" rule to the project's `CLAUDE.md` — with a **dynamic number** and an **idempotency check**:
1. Read `CLAUDE.md`. If it does not exist → do not create it just for this rule (on its own it is of little use without the other project rules): report it and ask the user whether to create a minimal one.
2. Look for a heading `## <n>. Project map` or `## <n>. Mappa progetto` (same rule, Italian version).
   - **Present** → already installed. Do NOT append it again; at most update the path if you changed location. Report "rule already present".
   - **Absent** → compute `N` = (highest number among the `## <n>. …` headings) + 1; from `../unity-project-mapper/assets/claude-rule-mappa.md` take **only the block in the language of the `CLAUDE.md`** (English if in doubt), replace `{{N}}` with `N` and `{{PMAP}}` with the path of the location (1.b: `pmap` or `.claude/pmap`); append it at the end.
3. Ask for confirmation before writing to the user's `CLAUDE.md`.

(The heading acts as a sentinel — zero markers added. If the CLAUDE.md does not use numbers, append it as an unnumbered heading: `## Project map` or `## Mappa progetto`. The numbering does not realign by itself if you later insert a rule *in the middle*: it is the price of the numbered style, and it does not matter because the rule is at the end.)

## Step 4-bis: guard hooks (opt-in)

Two hooks, independent of each other:

- **pmap guard** (`housekeeping-check.ps1` or `.sh`, block in `../unity-project-mapper/assets/pmap-guard-hook.json`). The `PMAP BLOATED` / `OVERSIZE` / `COVERAGE` / `UNINDEXED` / `LEGACY` warnings exist only if it is installed: without it, the limits remain a written rule.
- **Preflight Play** (`../unity-project-mapper/assets/preflight-play.ps1`, `PreToolUse` on the tool that sends the editor into Play): open project / stale assembly / expected scene before every Play. By default it warns; with `-Block` it denies the Play until the environment is in order (the user's decision). It needs a Unity MCP server: the `matcher` is the name of its tool (`../unity-project-mapper/references/mcp-extraction.md` §Which Unity MCP server). Block to paste and parameters in the script header.

Propose them **once**, one line each ("shall I install the hook that checks the size of the map files? It adds two entries to the project's local settings"). The preflight only with `MCP: on`: without an MCP server there is no Play tool to intercept.

- Yes → pmap guard: `../unity-project-mapper/references/hook-setup.md` §Installation (on macOS and Linux: §macOS and Linux). Preflight: block and parameters in the script header, to be appended to the same `.claude/settings.local.json` without overwriting what is there.
- No → do not insist; in the report write that they are turned on with "align unity-project-mapper".
- Non-interactive session → do not install.

The same consent rule applies everywhere (reconfiguration, migration): it is written in `hook-setup.md` §Consent.

## Step 5: Confirm with the user

**If the user is available** (interactive mode):
Show the generated map and ask:
- "Does it look right to you? Is there anything critical I missed?"
- "Do you want me to add specific sections?"

Let the user enrich it with tribal knowledge (lessons learned, specific gotchas, "don't touch X because Y").

**Non-interactive session** (`-p`, subagent, background):
Do not stop to ask. Infer from the evidence in the code and mark it explicitly as "speculative":
- Lessons learned (topic 7) → write "**[Inferred from the analysis]**: ..." before every entry
- Things to NOT touch (topic 8) → base it on the complexities found (FSMs, partial classes, DI ordering)
- Conventions → extract them from the naming patterns observed in the code

Add a note to the "START HERE" of `INDEX.md`: *"Topics 7 and 8 generated automatically without human input. Validate them with the team."*
