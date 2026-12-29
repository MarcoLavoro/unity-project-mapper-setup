# Discovery Mode — dettaglio

Caricato solo quando si mappa un progetto **da zero** (nessun `pmap/INDEX.md` esiste). Nell'uso normale (mappa già presente → skill `unity-project-mapper`) questo file NON serve: sta fuori dal corpo di SKILL.md per non pesare a ogni sessione.

## Step 1: Conferma scope, location e opzioni con l'utente

Chiedi all'utente **tutte e 7 le scelte sotto**. Il tool `AskUserQuestion` accetta **max 4 domande per chiamata** → usa **più chiamate sequenziali** (es. prima 4 scelte, poi le restanti 3), **una scelta = una domanda separata**. NON comprimere due scelte distinte in una singola domanda multiSelect: ogni scelta resta una domanda propria con i suoi default. Ognuna ha un default: l'utente può accettarli in blocco. Presentale tutte, anche solo elencando «default: X» accanto: MCP, regola nel `CLAUDE.md` e auto-update cambiano file e abitudini dell'utente, quindi non si decidono in silenzio.

| # | Scelta | Default |
|---|---|---|
| 1.a | Depth (Quick/Standard/Deep) | Standard |
| 1.b | Location del file (Root / `.claude`) | Root |
| 1.c | Scene mapping (sì/no) | No |
| 1.d | MCP (sì/no) | No (Sì se editor aperto) |
| 1.e | Mappa Full o Progressive | Progressive |
| 1.f | Regola "Mappa progetto" nel CLAUDE.md (sì/no) | Sì |
| 1.g | Auto-update mappa (fine task / on commit / manuale) | Manuale |

Dettaglio di ogni scelta:

#### 1.a Depth
Quanto deep andare. Determina profondità e token spesi:

| Depth | Output size | Quando usarla |
|---|---|---|
| **Quick** | ~4 file topic, ~10k c totali | Progetti piccoli (<30 file C#), prototype, jam games. Solo scene flow + manager + package |
| **Standard** | ~7-9 file topic, ~25k c totali | Default consigliato. Aggiunge: ScriptableObject types, dipendenze cross-system, pattern architetturale |
| **Deep** | tutti i topic + sotto-topic, ~50k+ c totali (ogni file ≤ ~6000 c) | Progetti grossi, legacy, mission-critical. Aggiunge: ogni MonoBehaviour rilevante, asset paths, custom systems |

Se l'utente non specifica, **proponi Standard** e procedi.

#### 1.b Location della cartella `pmap/`

Dove salvare la cartella generata (la scelta è permanente per questo progetto). Tutti i file (`INDEX`, `map/*.md`, `STATUS`, `STATUS.archive`, `CHANGELOG`) stanno **dentro `pmap/`**.

| Location | Path | Committabile? | Quando usarla |
|---|---|---|---|
| **Root (committata)** | `<UnityProjectRoot>/pmap/` | ✅ Sì | Default consigliato. Condivisa col team via git. Il team intero parte dalla stessa mappa |
| **`.claude/` (locale)** | `<UnityProjectRoot>/.claude/pmap/` | ❌ No (gitignore consigliato) | Mappa personale, non vuoi "inquinare" il repo, lavori da solo, o non hai permessi di scrittura |

Se l'utente non specifica, **proponi Root** (committata) come default — è il caso d'uso più frequente.

#### 1.c Scene mapping (sì / no)

Se mappare anche la **scene composition** (§2.5): gerarchia GameObject + componenti + cablaggi `[SerializeField]` delle scene critiche.

| Opzione | Quando |
|---|---|
| **Sì** | Progetti con wiring Inspector pesante (UI VR, canvas WorldSpace, gaze, interactor). Lì si perde tempo |
| **No** (default) | Progetti code-centrici dove le scene contano poco. Risparmia token |

È il punto più costoso in token → opt-in, scope stretto. Se non specifica, **proponi No** (topic 2.5 = `n/a` in INDEX, nessun file).

#### 1.d MCP (sì / no)

Se l'editor Unity è aperto col bridge unity-mcp, Claude può usarlo per estrarre scene/wiring/metadata in modo più economico e accurato (no parsing YAML, no guid). Vedi `../unity-project-mapper/references/mcp-extraction.md`.

| Opzione | Quando |
|---|---|
| **Sì** | Editor aperto durante il mapping. Preferito per §2.5 e metadata |
| **No** (default) | Editor chiuso, CI, headless. Si usa parsing file |

Se non specifica, **proponi No** (più portabile); se rilevi che l'editor è aperto, suggerisci Sì.

#### 1.e Mappa intera o progressiva

Come costruire la mappa:

| Opzione | Comportamento | Token |
|---|---|---|
| **Progressive** (default consigliato) | Seed minimo ora (metadata + scene list + entry), poi cresce coi task (Grow). Sezioni non toccate = ⬜, senza file | Spesa diluita, paghi solo ciò che tocchi |
| **Full** | Mappa tutto subito secondo depth | Spesa grossa una-tantum |

Se non specifica, **proponi Progressive** — allineato a "un task a sessione" e al risparmio token. Eccezione: se l'utente chiede esplicitamente "mappa completa / voglio sapere tutto" → Full.

#### 1.f Regola "Mappa progetto" nel CLAUDE.md (sì / no)

Aggiungi al `CLAUDE.md` del progetto la regola che punta a `pmap/INDEX.md` (template `../unity-project-mapper/assets/claude-rule-mappa.md`). È l'unico aggancio *always-on* che fa leggere la mappa all'avvio, prima ancora che la skill si attivi — quindi è l'unica cosa che la skill di mapping ha titolo di scrivere nel CLAUDE.md (la sua interfaccia). Le regole di *come lavorare* (gate, stop-to-test) NON sono compito di questa skill: stanno native nel CLAUDE.md Unity.

| Opzione | Comportamento |
|---|---|
| **Sì** (default) | Appendi la regola come **nuova regola numerata** in fondo al `CLAUDE.md` (numero = max heading `## <n>.` esistente + 1), col path secondo la location scelta in 1.b. Idempotente (vedi Step 4). Chiedi conferma prima di scrivere |
| **No** | Non toccare il CLAUDE.md. La mappa resta consultabile ma nessun aggancio all'avvio: dovrai dire tu "leggi `pmap/INDEX.md`" |

Se non specifica, **proponi Sì**: senza questa regola nessuno legge `pmap/INDEX.md` all'avvio finché non lo chiedi tu. Ma non scrivere mai sul CLAUDE.md senza conferma.

#### 1.g Auto-update della mappa (quando aggiornarla)

Quando mantenere i file di `pmap/` sincronizzati. Più opzioni combinabili:

| Opzione | Comportamento |
|---|---|
| **A fine task** (consigliato) | A fine di ogni task (skill `unity-project-mapper`) Claude aggiorna mappa + status **da solo**, senza che tu lo chieda: sezioni toccate, marcatori, riga CHANGELOG, STATUS. In-sessione, zero hook |
| **On commit** | Hook git che ricorda/forza l'update al `git commit` (setup → leggi `references/auto-update-setup.md`) |
| **Manuale** (default se non scegli) | Aggiorni quando vuoi, o quando Claude rileva drift |

Se scegli **A fine task**: completato il lavoro, Claude esegue sempre Grow/Update e il re-check scene list (`../unity-project-mapper/references/grow.md`) senza chiedere conferma. È ciò che rende la mappa sempre pronta per la sessione dopo.

#### Sessione non interattiva (`-p`, subagent, background)

Non puoi fare domande: usa i default qui sotto e non toccare nulla che richieda consenso. Non è la modalità di permessi «auto»: lì l'utente c'è, e le 7 domande si fanno.
- **Depth**: Standard
- **Location**: Root. `.claude/` solo se Root non è scrivibile.
- **Scene mapping**: off (è il punto più costoso in token).
- **MCP**: off, a meno che il pre-check di `../unity-project-mapper/references/mcp-extraction.md` confermi Editor aperto e server collegato.
- **Mode**: **Progressive** (Seed) — non spendere il discovery completo senza mandato.
- **Regola Mappa progetto**: non scriverla nel `CLAUDE.md`: è un file dell'utente. La mappa resta consultabile da `pmap/INDEX.md`.
- **Auto-update**: Manuale. Nessun hook git.
- **Hook di guardia e preflight Play**: non installarli.

Nel report finale elenca cosa non è stato fatto per mancanza di consenso e come attivarlo («riconfigura unity-project-mapper»).

## Step 2: Segui il discovery protocol

`../unity-project-mapper/references/discovery-protocol.md` è lungo. **Non leggerlo intero**: in testa ha un indice fase → topic; leggi solo le fasi che la tua depth/mode esegue (`Grep` sul titolo `## Phase N` o `### N.M`, poi `Read` con offset). Quali fasi:

| Mode / Depth | Leggi dal protocollo |
|---|---|
| **Progressive (Seed)** | Pre-flight + Phase 0 + Phase 1 + Phase 2.1/2.3. Topic 1 ✅, 2 🟡 con `Da esplorare:`, resto ⬜ senza file |
| **Quick** | Pre-flight + Phase 1 + Phase 2 (2.1-2.3) + Phase 3.1 + Phase 4.1-4.2 |
| **Standard** | Pre-flight + Phase 1-5 (incl. fase 3.6 DI se c'è un framework DI; **fase 3.7 VR** se la fase 1.3 rileva XR → topic 3.6) |
| **Deep** | tutto (incl. fase 3.7 VR se XR) |
| **Grow** (espandi 1 topic) | solo la fase di quel topic (tabella topic → fase in `../unity-project-mapper/references/grow.md`; es. topic 3.6 ⬜ + XR rilevato → fase 3.7) |

Poi:
- **Mode Progressive** → esegui solo **Phase 0 (Seed)**: scheletro minimo, resto ⬜. Crescerà coi task (Grow).
- **Mode Full** → esegui le fasi 1→6 filtrate per depth.
- **Scene mapping = on** → includi il topic 2.5 (subito se Full, on-demand se Progressive); leggi Phase 2.5.

I **marcatori di copertura** (⬜/🟡/✅) vivono **solo in `INDEX.md`** (routing table), non nei file `map/`.
- **MCP = on** → preferisci i tool MCP: leggi `../unity-project-mapper/references/mcp-extraction.md` e fai prima il suo pre-check (i nomi dei tool dipendono dal server installato).

## Step 3: Riconosci pattern Unity (solo quando esplori l'architettura)

Leggi `../unity-project-mapper/references/unity-patterns.md` **solo quando esplori davvero §3 Architecture** — cioè in Mode Full, o in Grow quando un task tocca §3 — e solo la sezione che serve. Serve a riconoscere pattern comuni (URP vs HDRP, Input System, Addressables, Singleton, ECS, DI framework).

**NON leggerlo al Seed**: il Seed non mappa l'architettura, quindi la libreria pattern sarebbe spesa inutile. Caricala quando ti serve, non prima.

## Step 4: Genera la cartella `pmap/`

Crea la cartella `pmap/` nella location scelta in Step 1.b e genera i file dai template:
- Root → `<UnityProjectRoot>/pmap/`
- `.claude/` → `<UnityProjectRoot>/.claude/pmap/` (crea le cartelle se mancano)

| File | Template | Note |
|---|---|---|
| `INDEX.md` | `../unity-project-mapper/assets/index_template.md` | Frontmatter (Location, Depth, Mode, Scene, MCP, **Auto-update**, Project, Date) + routing con **copertura** ⬜/🟡/✅ per topic + "DA QUI" |
| `map/N-topic.md` | `../unity-project-mapper/assets/topic_template.md` | **Un file per topic esplorato**; Progressive lascia ⬜ in INDEX (nessun file) i topic non esplorati |
| `STATUS.md` + `STATUS.archive.md` | `../unity-project-mapper/assets/project_status_template.md` | STATUS solo task corrente; backlog e topic ⬜ ("Aree Grow") → archivio |
| `CHANGELOG.md` | `../unity-project-mapper/assets/changelog_template.md` | Prima riga: "Mappa generata" |

La copertura e il frontmatter stanno **solo in INDEX** (non duplicati nei file `map/`). Il campo `Auto-update` registra la scelta 1.g così le sessioni future la rispettano senza richiederla. Topic 2.5 (Scene composition) e 3.6 (VR) sono condizionali: se non applicabili (Scene mapping off / progetto non-XR) marcali `n/a` in INDEX invece di ⬜.
**Regole sempre valide** (SKILL.md di `unity-project-mapper`): un file per topic, mai `MAP.md`; soglie in caratteri (topic ~6000 c → sotto-topic `map/N.M-….md` + riga in INDEX; 2.5 → un file per scena, 3 → un file per critical system); stile voce `File.cs:riga` + una riga, niente paragrafi.

Se **Step 1.f = Sì**, appendi la regola "Mappa progetto" al `CLAUDE.md` del progetto — con **numero dinamico** e **check di idempotenza**:
1. Leggi il `CLAUDE.md`. Se non esiste → non crearlo solo per questa regola (da sola serve a poco senza le altre regole di progetto): segnalalo e chiedi all'utente se crearne uno minimale.
2. Cerca un heading `## <n>. Mappa progetto`.
   - **Presente** → già installata. NON ri-appendere; al più aggiorna il path se hai cambiato location. Segnala "regola già presente".
   - **Assente** → calcola `N` = (massimo numero tra gli heading `## <n>. …`) + 1; prendi `../unity-project-mapper/assets/claude-rule-mappa.md`, sostituisci `{{N}}` con `N` e `{{PMAP}}` col path della location (1.b: `pmap` oppure `.claude/pmap`); appendi in fondo.
3. Chiedi conferma prima di scrivere sul `CLAUDE.md` dell'utente.

(L'heading `## <n>. Mappa progetto` fa da sentinella — zero marker aggiunti. Se il CLAUDE.md non usa numeri, appendi come heading non numerato `## Mappa progetto`. La numerazione non si riallinea da sola se in futuro inserisci una regola *in mezzo*: è il prezzo dello stile numerato, ininfluente perché la regola sta in fondo.)

## Step 4-bis: hook di guardia (opt-in)

Due hook, indipendenti:

- **Guardia pmap** (`housekeeping-check.ps1` o `.sh`, blocco in `../unity-project-mapper/assets/pmap-guard-hook.json`). Gli avvisi `PMAP GONFIO` / `SFORATO` / `COPERTURA` / `INDICE` / `VECCHIO` esistono solo se è installato: senza, le soglie restano una regola scritta.
- **Preflight Play** (`../unity-project-mapper/assets/preflight-play.ps1`, `PreToolUse` sul tool che manda l'editor in Play): progetto aperto / assembly stale / scena attesa prima di ogni Play. Di default avvisa; con `-Block` nega il Play finché l'ambiente non è a posto (decisione dell'utente). Serve un server MCP Unity: il `matcher` è il nome del suo tool (`../unity-project-mapper/references/mcp-extraction.md` §Quale server MCP). Blocco da incollare e parametri nell'header dello script.

Proponili **una volta**, in una riga ciascuno («installo l'hook che controlla la dimensione dei file della mappa? Aggiunge due voci alle impostazioni locali del progetto»). Il preflight solo con `MCP: on`: senza un server MCP non c'è un tool di Play da intercettare.

- Sì → guardia pmap: `../unity-project-mapper/references/hook-setup.md` §Installazione (su macOS e Linux: §macOS e Linux). Preflight: blocco e parametri nell'intestazione dello script, da accodare allo stesso `.claude/settings.local.json` senza sovrascrivere ciò che c'è.
- No → non insistere; nel report scrivi che si attivano con «allinea unity-project-mapper».
- Sessione non interattiva → non installare.

La stessa regola del consenso vale ovunque (riconfigurazione, migrazione): è scritta in `hook-setup.md` §Consenso.

## Step 5: Conferma con l'utente

**Se l'utente è disponibile** (modalità interattiva):
Mostra la mappa generata e chiedi:
- "Ti sembra corretta? C'è qualcosa di critico che ho perso?"
- "Vuoi che aggiunga sezioni specifiche?"

Lascia che l'utente arricchisca con conoscenza tribale (lessons learned, gotcha specifici, "non toccare X perché Y").

**Sessione non interattiva** (`-p`, subagent, background):
Non fermarti a chiedere. Inferisci dalle evidenze del codice e marca esplicitamente come "speculative":
- Lessons learned → scrivi "**[Inferito dall'analisi]**: ..." prima di ogni entry
- Things to NOT touch → basa sulle complessità rilevate (FSM, partial classes, DI ordering)
- Convenzioni → estraile dai pattern di naming osservati nel codice

Aggiungi nel "DA QUI" di `INDEX.md` una nota: *"Topic 7 e 8 generati automaticamente senza input umano. Validare con il team."*
