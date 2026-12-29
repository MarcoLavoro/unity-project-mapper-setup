# Reconfigure Protocol

Procedura per **rifare la configurazione** di un progetto già mappato, senza rifare il discovery. Caricato solo quando serve (riconfigurazione è rara) → costo token zero nel flusso normale.

Trigger tipici dall'utente:
- "sposta la mappa in/da .claude"
- "riconfigura unity-project-mapper"
- "cambia la depth della mappa"
- "ora puoi usare l'MCP" / "non usare l'MCP"
- "passa a mappatura progressiva / completa"
- "cambia l'auto-update a fine task / on commit / manuale" (→ §G)
- "aggiungi / togli la regola Mappa progetto o le workflow rules" (→ §H)
- "migra al nuovo layout" / mappa vecchia `PROJECT_MAP.md` (monolite, con o senza `PROJECT_STATUS.md`) (→ §Migrazione)
- "ho aggiornato/sostituito unity-project-mapper", "allinea unity-project-mapper" (→ §F)

## Cosa NON tocca

La riconfigurazione cambia **dove/come** si lavora, non i contenuti architetturali già mappati. Non rigenerare la mappa: preserva i topic già compilati (✅) e i loro file in `map/`.

## A. Spostare la cartella (cambio location)

Sposta l'**intera cartella `pmap/`** da Root (`<root>/pmap/`) ↔ `.claude` (`<root>/.claude/pmap/`). I file restano sempre insieme dentro `pmap/` (`map/` inclusa).

1. **Conferma** con l'utente origine e destinazione: stai spostando file suoi.
2. **Crea** la cartella che conterrà la destinazione, se manca (es. `.claude/`).
3. **Sposta la cartella intera**, non i file uno per uno: `git mv pmap .claude/pmap` (o il contrario) se la mappa è tracciata da git, altrimenti uno spostamento di cartella (`mv`, `Move-Item`). Rileggere e riscrivere ogni file costa contesto e rischia di alterarli.
4. **Aggiorna** il campo `Location:` in `INDEX.md` col nuovo valore (`root` / `.claude`). Se la regola "Mappa progetto" è nel CLAUDE.md, aggiorna anche il path lì. Hook `PostToolUse` installato → aggiorna il path di `pmap/` nel campo `if` (§F.2).
5. **Verifica**: `INDEX.md` si legge nella nuova posizione e la vecchia cartella non esiste più. Se per qualche motivo è rimasta una copia, chiedi prima di cancellarla: due `pmap/` creano ambiguità, ma i dati sono dell'utente.
6. Se la nuova location è `.claude` (non committata), ricorda all'utente di aggiungerla a `.gitignore` se non vuole committarla.

## B. Cambiare depth

Da Quick/Standard/Deep a un altro livello.

- **Aumentare** (es. Standard → Deep): NON rifare tutto. Esegui solo le fasi aggiuntive del discovery-protocol per il nuovo livello, marca i nuovi topic in INDEX, aggiorna il frontmatter `Depth`.
- **Diminuire**: lascia i contenuti extra (non danneggiano), aggiorna solo il frontmatter `Depth`. Non rimuovere informazione utile già raccolta.

## C. Toggle Scene mapping

- **On → Off**: smetti di aggiornare il topic 2.5 Scene Composition. Lascia i file esistenti (nota "congelato" nella riga di routing).
- **Off → On**: in INDEX porta la riga 2.5 da `n/a` a ⬜ (nessun file ancora); `map/2.5-scene-composition.md` nasce al prossimo task che tocca una scena (modo Grow) o subito se l'utente chiede.

## D. Toggle MCP

- **Off → On**: da ora preferisci i tool MCP (vedi `../unity-project-mapper/references/mcp-extraction.md`) quando l'editor è aperto. Fai il pre-check `Unity_ManageEditor GetState`.
- **On → Off**: torna al parsing file `.unity`/`.prefab` per le future estrazioni.

## E. Full ↔ Progressive

- **Full → Progressive**: non c'è nulla da disfare. I topic non ancora compilati restano/diventano ⬜; si riempiranno coi task (Grow).
- **Progressive → Full**: esegui ora le fasi del discovery-protocol per tutti i topic ancora ⬜/🟡, fino a portarli a ✅ secondo la depth scelta.

## F. Allineare il progetto alla skill corrente

Quando: in coda a ogni migrazione (§Migrazione qui sotto, o housekeeping §D di `unity-project-mapper`), oppure quando l'utente ha sostituito i file della skill in un progetto già su `pmap/`.
Ciò che esiste già si aggiorna e si ripara senza chiedere, con un report in fondo. Ciò che manca e modifica file dell'utente (regola mai installata, hook mai installato) si propone una volta: la regola del consenso è in `../unity-project-mapper/references/hook-setup.md` §Consenso. Idempotente: su progetto già allineato non cambia nulla.

1. **Regola "Mappa progetto" nel `CLAUDE.md`**
   - Heading `## <n>. Mappa progetto` presente → sostituisci la sezione (fino al prossimo `## ` o fine file) col testo attuale di `../unity-project-mapper/assets/claude-rule-mappa.md`: stesso `<n>`, `{{PMAP}}` dal campo `Location:` di INDEX.
   - Assente → chiedi una volta (è la scelta 1.f: può essere stata un "no" voluto), poi installa come in `discovery-mode.md` Step 4 (numero dinamico + idempotenza).
   - Heading `# Workflow rules — progetto Unity` presente → stesso refresh da `../unity-project-mapper/assets/workflow-rules.md` (fino al prossimo `# ` di livello 1 o fine file).
   - `Grep` nel `CLAUDE.md` di `PROJECT_MAP.md`, `PROJECT_STATUS.md`, `MAP.md`, `STATUS-NOW`, `STATUS-REF` → ogni puntatore rimasto al path nuovo (`pmap/INDEX.md`, `pmap/map/…`, `pmap/STATUS.md`).
2. **Hook `SessionStart` + `PostToolUse` (`housekeeping-check.ps1`)**
   - Procedura, segnaposto e variante bash (macOS, Linux) → `../unity-project-mapper/references/hook-setup.md`. Qui solo cosa controllare.
   - Path atteso dello script: assoluto, alla cartella `assets/` di `unity-project-mapper` **dove è installata davvero** (cartella accanto a questa skill: può stare nel progetto, nella home dell'utente o in un plugin), con le barre `/`.
   - `Grep "housekeeping-check"` in `.claude/settings.local.json` e `.claude/settings.json`. Attesi: 1 comando sotto `SessionStart`, 2 sotto `PostToolUse` (con `-TouchedFile`). Valuta ogni evento per conto suo (progetti allineati prima hanno solo `SessionStart`):
     - trovato, path esiste → niente;
     - trovato, path rotto o segnaposto `<PATH>`/`<PMAP>` mai compilati → correggi dov'è, anche nel campo `if` di `PostToolUse` (path assoluto di `pmap/`, forma `//c/…/pmap/**`; non `**/pmap/**`, che tace se la sessione lavora in una sottocartella). Senza chiedere: il consenso c'è già stato;
     - assente → **chiedi una volta**; su sì aggiungi in `.claude/settings.local.json` il blocco di `../unity-project-mapper/assets/pmap-guard-hook.json` con `<PATH>` e `<PMAP>` sostituiti, solo per l'evento che manca. Evento già presente → **accoda** all'array, non sovrascrivere. File assente → crealo col solo blocco `hooks`. Sessione non interattiva → non installare, segnalalo nel report.
   - Verifica: JSON ancora valido (`python -m json.tool <file>`), poi lancia lo script una volta dalla root del progetto: exit 0, output vuoto o `PMAP GONFIO…`. Per `-TouchedFile` passa su stdin `{"tool_input":{"file_path":"<path assoluto di pmap/STATUS.md>"}}`: exit 0, output vuoto o `PMAP SFORATO…`.
   - **`preflight-play.ps1`** (`PreToolUse`, hook Unity separato): `Grep "preflight-play"` negli stessi settings. Trovato con path rotto → correggilo come sopra. Assente → non installarlo qui (è un opt-in a parte): segnalalo nel report.
3. **Report**, una riga per punto: regola (aggiornata / installata / assente per scelta), hook (ok / corretto / installato — `SessionStart` attivo dalla prossima sessione, `PostToolUse` di norma subito), preflight (ok / corretto / non installato), puntatori sistemati.

## G. Cambiare auto-update

Da `a fine task` / `on commit` / `manuale` a un altro valore.

- Aggiorna il campo `Auto-update:` nel frontmatter di `INDEX.md`.
- **→ on commit**: setup hook → `references/auto-update-setup.md`.
- **on commit → altro**: ricorda all'utente di rimuovere l'hook `pre-commit` (in `.githooks/` o `.git/hooks/`) e, se era stato impostato, `git config --unset core.hooksPath`.
- **→ a fine task**: nessun setup, è gestito in-skill (`unity-project-mapper`, `references/grow.md` §Auto-update, senza chiedere conferma).

## H. Toggle regole nel CLAUDE.md

- **Regola "Mappa progetto"** (aggancio always-on a `pmap/INDEX.md`):
  - **Installa**: appendi `../unity-project-mapper/assets/claude-rule-mappa.md` (numero dinamico + path). Idempotenza: cerca heading `## <n>. Mappa progetto`; se presente non ri-appendere. Conferma prima di scrivere.
  - **Rimuovi**: elimina dal `CLAUDE.md` la sezione dall'heading `## <n>. Mappa progetto` fino al prossimo heading `## ` o a fine file.
- **Workflow rules opzionali** (`../unity-project-mapper/assets/workflow-rules.md`): solo se l'utente le chiede, non si propongono.
  - **Installa**: appendi il contenuto. Idempotenza: cerca heading `# Workflow rules — progetto Unity`; se presente non ri-appendere. Se il `CLAUDE.md` ha già regole equivalenti (le porta il template `CLAUDE.md`), appendi solo le sezioni che mancano.
  - **Rimuovi**: elimina dalla riga heading `# Workflow rules — progetto Unity` fino al prossimo `# ` di livello 1 o a fine file.

(Le lettere G e H stanno in fondo per non spostare §F, a cui rimandano gli avvisi e le altre reference.)

## Migrazione — layout vecchio → `pmap/`

Mappa di una versione precedente. Due casi:
- **Monolite**: un solo `PROJECT_MAP.md` (in root o `.claude/`) che mescola architettura, stato e changelog.
- **Due file sciolti**: `PROJECT_MAP.md` + `PROJECT_STATUS.md` fuori da `pmap/`.

(`pmap/` già presente con `MAP.md` unico o `STATUS-NOW/REF.md` → non è questo caso: housekeeping §D di `unity-project-mapper`, poi §F.)

In entrambi i casi **non rigenerare** dal codice — riorganizza preservando i contenuti.

1. **Leggi** i file vecchi (una volta sola).
2. **Crea** `pmap/` nella stessa location (root → `<root>/pmap/`; `.claude` → `<root>/.claude/pmap/`).
3. **Smista** i contenuti nei nuovi file:
   - Sezioni architetturali (Metadata, Scene flow, Scene composition, Architecture, VR & interaction, SO, Asset, Conventions, Lessons, NOT-touch, Quick-lookup) → un file `map/N-topic.md` per topic 1–9 più 2.5 e 3.6 (`topic_template.md`), riscritte in stile `File.cs:riga` + una riga. I blocchi "Esempio:" del vecchio template non si portano.
   - Sezioni di stato/lavoro/backlog/roadmap (es. "STATO & PROSSIMI PASSI", "Backlog allineamento", "PIANO/milestone") → task corrente in `STATUS.md`; backlog, domande aperte, idee → `STATUS.archive.md`.
   - `## CHANGELOG` dell'header/fondo → `CHANGELOG.md` (tieni solo ~15 righe recenti; il resto → `CHANGELOG.archive.md`).
   - Frontmatter (depth/mode/scene/mcp/auto-update) + un marcatore di copertura per ogni topic secondo `../unity-project-mapper/references/grow.md` §I marcatori — di norma 🟡 con riga `Da esplorare:` (il contenuto viene da una mappa vecchia, non da una fase appena eseguita), ✅ solo se la fase risulta completa (⬜ per quelli assenti, `n/a` per 2.5/3.6 non applicabili) → `INDEX.md`. Compila il routing.
4. **Soglia**: ogni file `map/` oltre ~6000 c → sotto-topic `map/N.M-….md` (2.5 → un file per scena; 3 → un file per critical system), ognuno con la sua riga di routing. Mai un `MAP.md` unico.
5. ⚠️ **Conferma prima di rimuovere** i vecchi `PROJECT_MAP.md` / `PROJECT_STATUS.md`. Dopo ok, rimuovili per evitare ambiguità.
6. Registra in `CHANGELOG.md` una riga "migrato a layout pmap/".
7. Esegui **§F** (regola `CLAUDE.md` + hook `SessionStart` e `PostToolUse`). Non saltarlo: senza, il `CLAUDE.md` punta ancora al vecchio layout e l'hook non segnala nulla.

Risultato: la sessione dopo parte da `pmap/INDEX.md`, senza rifare il discovery.

## Ri-fare l'intera config

Se l'utente vuole ripartire dalle domande: ri-poni il blocco **Step 1** (le 7 scelte: Depth, Location, Scene mapping, MCP, Full/Progressive, Regola Mappa progetto, Auto-update) — il dettaglio è in `references/discovery-mode.md` — poi applica i delta sopra senza rigenerare i contenuti già mappati.
