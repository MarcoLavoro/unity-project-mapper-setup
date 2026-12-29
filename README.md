<p align="center"><img src=".github/banner.svg" alt="unity-project-mapper-setup: Creates the map of a Unity project" width="100%"></p>

<p align="right"><b>English</b> · <a href="README.it.md">Italiano</a></p>

# unity-project-mapper-setup

**Someone handed you a Unity project and you don't know where to start?** This skill explores it, asks you seven questions and generates the `pmap/` map that Claude will read from then on. You use it once per project.

> [!IMPORTANT]
> It only works together with [`unity-project-mapper`](https://github.com/MarcoLavoro/unity-project-mapper), installed in the folder next to it: it uses its templates. For non-Unity projects there is [`project-mapper-setup`](https://github.com/MarcoLavoro/project-mapper-setup).

## How it works

```mermaid
flowchart LR
    A[Unity project without a map] --> B[7 questions]
    B --> C[Explores scenes, managers, assets]
    C --> D[Generates pmap/]
    D --> E[From here on: unity-project-mapper]
```

It's separate from the everyday skill because setup happens only once: normal sessions shouldn't have to load it.

## The seven questions

Each one has a recommended answer. You can accept them all at once.

| Question | Choices | Recommended |
|---|---|---|
| How deep? | Quick, Standard, Deep | Standard |
| Where does the map go? | In the root (shared with the team) or in `.claude/` (just yours) | Root |
| Map the scenes too? | Yes or no | No: it's the most expensive part. Yes if a lot is wired in the Inspector |
| Use the Unity MCP server? | Yes or no | No, unless the Editor is already open and connected |
| All at once? | Full or Progressive | Progressive: it grows while you work |
| Add the rule to `CLAUDE.md`? | Yes or no | Yes: the map gets read at startup |
| When is it updated? | At the end of a task, on every commit, by hand | By hand |

At the end it tells you what it mapped and what is left to explore. It offers the automatic checks once, and installs them only if you accept.

## Installation

You need both skills, side by side. The commands are the same on Windows (PowerShell), macOS and Linux:

```bash
git clone https://github.com/MarcoLavoro/unity-project-mapper-setup "$HOME/.claude/skills/unity-project-mapper-setup"
git clone https://github.com/MarcoLavoro/unity-project-mapper "$HOME/.claude/skills/unity-project-mapper"
```

Then open a new Claude Code session. To have it in one project only, use `.claude/skills/` inside the project instead of `$HOME/.claude/skills/`.

To update it: `git -C "$HOME/.claude/skills/unity-project-mapper-setup" pull`. The folder must keep the name `unity-project-mapper-setup`.

> [!NOTE]
> The skill's instructions are in English; Claude answers in the language you write in. The phrases below have not been tested one by one: the tests used other requests, in Italian ([see the results](#tests)).

## How to use it

Open the project and type `/unity-project-mapper-setup`, or:

- "map this Unity project"
- "I was handed a Unity project"
- "reconfigure unity-project-mapper"
- "migrate the old PROJECT_MAP.md"

If a map already exists it isn't rebuilt from scratch: reconfiguring and migrating keep its contents.

## Tests

**First request:** map a small made-up Unity project in Progressive mode (a small map that grows with the work), with all the choices already given.

| What Claude did | Without the skill | With the skill |
|---|---|---|
| Created a map in the project root, as asked | 3 out of 3 | 3 out of 3 |
| Listed, topic by topic, what is still to be explored | 0 out of 3 (two only noted that the scenes hadn't been opened) | **3 out of 3** |
| Set up the status, the archive and the change log | 0 out of 3 | **3 out of 3** |
| Left `CLAUDE.md` alone, as asked | 3 out of 3 | 3 out of 3 |

Without the skill Claude also makes a readable map, but in its own format. `unity-project-mapper`, the skill that uses the map in later sessions, needs this one. So the comparison is partly unfair: without the skill, Claude can't know the format. It also costs about twice as much, once per project.

**Second request:** "Migrate the project map to the new layout", with an old single-file map.

| What Claude did | Without the skill | With the skill |
|---|---|---|
| Moved the map to the new layout | 0 out of 3: it asked what the new layout was | **3 out of 3** |
| Kept the information from the old map | nothing to compare | 3 out of 3 |
| Left the old files in place, without deleting them | 3 out of 3 | 3 out of 3 |

The automatic judge said the information had been lost. We compared the old map line by line with the new files, and it was all there, sometimes in other words.

**Does it start by itself?** Yes, every time.

> [!NOTE]
> These tests are small on purpose, so as not to burn tokens: 3 runs with the skill and 3 without for each case, with Sonnet, on made-up projects and requests in Italian. They are a hint, not proof. The scores came from an automatic judge and were then checked against the answers and the files. Claude had no terminal in these runs and the Unity Editor was not involved. Run on 29 December 2026 with Claude Code 2.1.358 on Windows.

## What's inside

| File | What it's for |
|---|---|
| [`SKILL.md`](SKILL.md) | The path to follow |
| [`references/discovery-mode.md`](references/discovery-mode.md) | The seven choices in detail |
| [`references/reconfigure-protocol.md`](references/reconfigure-protocol.md) | Moving, reconfiguring or migrating a map |
| [`references/auto-update-setup.md`](references/auto-update-setup.md) | Updating on every commit |

## Requirements and limits

- Needs `unity-project-mapper` in the folder next to it. If it's missing, the skill stops and tells you.
- Updating on every commit needs git and a POSIX shell: on Windows, Git Bash is enough.
- Maps written in Italian by earlier versions keep working: they are not translated.
- This version hasn't been tested with a real Editor yet, nor on macOS or Linux.

## The other skills

| Skill | What it does |
|---|---|
| [`cleanup-discipline`](https://github.com/MarcoLavoro/cleanup-discipline) | End-of-task cleanup and a secret check on commits |
| [`precision`](https://github.com/MarcoLavoro/precision) | A source for every fact, no "it works" without running it |
| [`project-mapper`](https://github.com/MarcoLavoro/project-mapper) | Uses and updates the map of a project |
| [`project-mapper-setup`](https://github.com/MarcoLavoro/project-mapper-setup) | Creates the map of a project |
| [`unity-project-mapper`](https://github.com/MarcoLavoro/unity-project-mapper) | Uses and updates the map of a Unity project |
| [`doc-distiller`](https://github.com/MarcoLavoro/doc-distiller) | From PDF, Word, Excel and images to specs with their sources |
| [`workflow-audit`](https://github.com/MarcoLavoro/workflow-audit) | Measures where the tokens go in your sessions |
| [`workflow-principles`](https://github.com/MarcoLavoro/workflow-principles) | Twelve rules for setting up your work |

## License

Copyright (c) 2026 MarcoLavoro. [PolyForm Strict 1.0.0](LICENSE.md): you may use the skill for noncommercial purposes. You may not redistribute it, modify it or create derivative works.

Independent project, not affiliated with Unity Technologies. "Unity" is a trademark of its respective owners.
