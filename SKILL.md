---
name: unity-project-mapper-setup
description: >-
  Genera da ZERO la mappa architetturale `pmap/` di un progetto Unity, oppure riconfigura o migra una mappa esistente. Usala solo quando `pmap/INDEX.md` NON esiste ancora o su richiesta esplicita: «mappa questo progetto Unity», «non conosco questo codebase», «mi hanno passato un progetto Unity», «riconfigura unity-project-mapper», «sposta il project map», «migra il vecchio PROJECT_MAP.md», «allinea unity-project-mapper», avviso «PMAP VECCHIO». Mappa già presente da consultare o aggiornare → `unity-project-mapper`. Progetto non Unity → `project-mapper-setup`.
compatibility: Richiede la skill unity-project-mapper installata nella cartella accanto (ne legge references/ e assets/). Hook di guardia opzionali - Windows PowerShell 5.1 oppure bash (macOS, Linux, Git Bash). Server MCP di Unity opzionale.
---

# Unity Project Mapper — setup

Prima configurazione, riconfigurazione e migrazione. Sta separata dalla skill d'uso perché il wizard serve **una volta sola** per progetto: le sessioni di manutenzione, che sono il caso ricorrente, non devono pagarlo in contesto.

## Prima di tutto

**La skill gemella c'è?** Protocollo, pattern, template e script stanno in `../unity-project-mapper/` (cartella accanto a questa). Se `../unity-project-mapper/SKILL.md` non esiste, fermati e dillo all'utente: «manca la skill `unity-project-mapper`: va installata nella stessa cartella di `unity-project-mapper-setup`». Non improvvisare la mappa senza i template.

**Serve davvero?**

```
Esiste <UnityProjectRoot>/pmap/INDEX.md o <UnityProjectRoot>/.claude/pmap/INDEX.md?
├── Sì, e l'utente chiede di riconfigurare / spostare / allineare / rifare le domande → §Riconfigurazione
├── Sì, nient'altro → fermati, questa skill non serve → `unity-project-mapper`
├── No, ma esiste un PROJECT_MAP.md monolite (o MAP+STATUS sciolti), o è arrivato «PMAP VECCHIO» → §Migrazione
└── No, niente → Discovery, qui sotto
```

Mancano i marker Unity (`Assets/` + `ProjectSettings/` + `Packages/manifest.json`) → fermati, usa `project-mapper-setup`.

## Discovery — Step 1: le 7 scelte di configurazione

Depth · Location · Scene mapping · MCP · Full o Progressive · regola «Mappa progetto» nel `CLAUDE.md` · Auto-update. Mostrale tutte e 7, anche quelle col default ovvio: MCP, regola nel `CLAUDE.md` e auto-update cambiano file e abitudini dell'utente, quindi non si decidono in silenzio. `AskUserQuestion` accetta **max 4 domande per chiamata** → spezzale su chiamate sequenziali (4 + 3), una scelta = una domanda. L'utente può accettare i default in blocco.

Tabella delle scelte con i default, dettaglio di ognuna e cosa fare in una sessione non interattiva (`-p`, subagent, background) → `references/discovery-mode.md`.

## Discovery — Step 2-5

2. Esegui le fasi di `../unity-project-mapper/references/discovery-protocol.md` pertinenti a depth/mode (indice fase → topic in testa al file). Pattern da riconoscere → `../unity-project-mapper/references/unity-patterns.md`. Con `MCP: on` → `../unity-project-mapper/references/mcp-extraction.md`.
3. Genera la cartella `pmap/` dai template in `../unity-project-mapper/assets/` (`INDEX.md` + un `map/N-topic.md` per topic esplorato + `STATUS.md` + `STATUS.archive.md` + `CHANGELOG.md`), con copertura e frontmatter in INDEX, seguendo le Regole di `unity-project-mapper` (mai `MAP.md` unico, soglie in caratteri, stile `File.cs:riga`).
4. Se la scelta sulla regola è sì → appendi `../unity-project-mapper/assets/claude-rule-mappa.md` al `CLAUDE.md`. Poi proponi, una volta sola, l'installazione opt-in degli hook (`../unity-project-mapper/assets/pmap-guard-hook.json` + `housekeeping-check.ps1`, e `preflight-play.ps1`): sono la parte che rende deterministico ciò che altrimenti resta prosa. Come si installano e quando serve il consenso → `../unity-project-mapper/references/hook-setup.md` (§Consenso, §Installazione). Le workflow rules (`../unity-project-mapper/assets/workflow-rules.md`) non si propongono: si installano solo se l'utente le chiede (`references/reconfigure-protocol.md` §H).
5. Conferma con l'utente cosa è stato generato e cosa è rimasto ⬜.

Dettaglio completo degli step → `references/discovery-mode.md`.

## Riconfigurazione

Spostare i file, cambiare depth/scene/MCP/mode/auto-update, rifare le domande, installare o togliere le workflow rules, riallineare regola e hook → `references/reconfigure-protocol.md` (dopo un aggiornamento della skill, «allinea unity-project-mapper» → solo §F). I contenuti già mappati si preservano.

## Migrazione dal layout vecchio

`PROJECT_MAP.md` monolite, oppure `PROJECT_MAP.md` + `PROJECT_STATUS.md` sciolti, senza `pmap/`: è una mappa di una versione precedente. Non si rigenera da zero: si spezza nel nuovo layout preservando i contenuti. Procedura → `references/reconfigure-protocol.md` §Migrazione, che chiude con §F: regola nel `CLAUDE.md` e hook `SessionStart` + `PostToolUse` allineati in automatico (un hook mai installato si propone, non si installa da solo).

`pmap/` già presente ma col layout precedente (`MAP.md` unico, `STATUS-NOW/REF.md`) → non è migrazione: lo spezza l'housekeeping di `unity-project-mapper` (§D).

## Auto-update on commit

Se l'utente sceglie «on commit», il setup dell'hook git è in `references/auto-update-setup.md`. Richiede `git` e una shell POSIX (su Windows: Git Bash, che arriva con Git).

## File di riferimento

- `references/discovery-mode.md` — le 7 scelte con i default, Step 1-5 completi, sessione non interattiva. Si apre solo in Discovery
- `references/reconfigure-protocol.md` — riconfigurazione (§A–§E, §G, §H), allineamento regola+hook (§F) e migrazione dal layout vecchio
- `references/auto-update-setup.md` — hook git per l'auto-update on commit. Solo se scelto
- Protocollo, pattern, template e hook stanno nella skill d'uso: `../unity-project-mapper/references/` e `../unity-project-mapper/assets/` — non sono duplicati qui apposta, per non farli driftare.
