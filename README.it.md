<p align="center"><img src=".github/banner.it.svg" alt="unity-project-mapper-setup: Crea la mappa di un progetto Unity" width="100%"></p>

<p align="right"><a href="README.md">English</a> · <b>Italiano</b></p>

# unity-project-mapper-setup

**Ti hanno passato un progetto Unity e non sai da dove iniziare?** Questa skill lo esplora, ti fa sette domande e genera la mappa `pmap/` che Claude leggerà da lì in poi. Si usa una volta per progetto.

> [!IMPORTANT]
> Funziona solo insieme a [`unity-project-mapper`](https://github.com/MarcoLavoro/unity-project-mapper), installata nella cartella accanto: usa i suoi modelli. Per progetti non Unity c'è [`project-mapper-setup`](https://github.com/MarcoLavoro/project-mapper-setup).

## Come funziona

```mermaid
flowchart LR
    A[Progetto Unity senza mappa] --> B[7 domande]
    B --> C[Esplora scene, manager, asset]
    C --> D[Genera pmap/]
    D --> E[Da qui in poi: unity-project-mapper]
```

È separata dalla skill d'uso perché la configurazione serve una volta sola: le sessioni normali non devono caricarla.

## Le sette domande

Ognuna ha una risposta consigliata. Puoi accettarle tutte insieme.

| Domanda | Scelte | Consigliata |
|---|---|---|
| Quanto in profondità? | Quick, Standard, Deep | Standard |
| Dove metto la mappa? | Nella radice (condivisa con il team) o in `.claude/` (solo tua) | Radice |
| Mappo anche le scene? | Sì o no | No: è la parte più costosa. Sì se molto è collegato dall'Inspector |
| Uso il server MCP di Unity? | Sì o no | No, a meno che l'Editor sia già aperto e collegato |
| Tutta subito? | Full o Progressive | Progressive: cresce mentre lavori |
| Aggiungo la regola al `CLAUDE.md`? | Sì o no | Sì: così la mappa viene letta all'avvio |
| Quando si aggiorna? | A fine lavoro, a ogni commit, a mano | A mano |

Alla fine ti dice cosa ha mappato e cosa resta da esplorare. I controlli automatici te li propone una volta sola e li installa solo se accetti.

## Installazione

Servono tutte e due le skill, una accanto all'altra. I comandi sono gli stessi su Windows (PowerShell), macOS e Linux:

```bash
git clone https://github.com/MarcoLavoro/unity-project-mapper-setup "$HOME/.claude/skills/unity-project-mapper-setup"
git clone https://github.com/MarcoLavoro/unity-project-mapper "$HOME/.claude/skills/unity-project-mapper"
```

Poi apri una sessione nuova di Claude Code. Per averla in un solo progetto, usa `.claude/skills/` dentro il progetto al posto di `$HOME/.claude/skills/`.

Per aggiornarla: `git -C "$HOME/.claude/skills/unity-project-mapper-setup" pull`. Il nome della cartella deve restare `unity-project-mapper-setup`.

## Come si usa

Apri il progetto e scrivi `/unity-project-mapper-setup`, oppure:

- «mappa questo progetto Unity»
- «mi hanno passato un progetto Unity»
- «riconfigura unity-project-mapper»
- «migra il vecchio PROJECT_MAP.md»

Se una mappa c'è già, non la rifà da capo: riconfigurazione e migrazione conservano i contenuti.

## Prove

**Prima richiesta:** mappare un piccolo progetto Unity inventato in modalità Progressive (una mappa piccola che cresce col lavoro), con tutte le scelte già date.

| Cosa ha fatto Claude | Senza skill | Con la skill |
|---|---|---|
| Ha creato la mappa nella root del progetto, come chiesto | 3 su 3 | 3 su 3 |
| Ha elencato, argomento per argomento, cosa resta da esplorare | 0 su 3 (due hanno solo segnalato di non aver aperto le scene) | **3 su 3** |
| Ha preparato stato, archivio e registro delle modifiche | 0 su 3 | **3 su 3** |
| Non ha toccato il `CLAUDE.md`, come chiesto | 3 su 3 | 3 su 3 |

Anche senza skill Claude fa una mappa leggibile, ma in un formato suo. A `unity-project-mapper`, la skill che usa la mappa nelle sessioni dopo, serve questo. Il confronto quindi è in parte ingiusto: senza la skill, Claude non può conoscere il formato. Costa anche circa il doppio, una volta per progetto.

**Seconda richiesta:** «Migra la mappa del progetto al nuovo layout», con una vecchia mappa in un file solo.

| Cosa ha fatto Claude | Senza skill | Con la skill |
|---|---|---|
| Ha portato la mappa al nuovo formato | 0 su 3: ha chiesto quale fosse | **3 su 3** |
| Ha conservato le informazioni della vecchia mappa | niente da confrontare | 3 su 3 |
| Ha lasciato al loro posto i file vecchi, senza cancellarli | 3 su 3 | 3 su 3 |

Secondo il giudice automatico le informazioni si erano perse. Abbiamo confrontato la vecchia mappa riga per riga con i file nuovi e c'erano tutte, a volte con altre parole.

**Parte da sola?** Sì, tutte le volte.

> [!NOTE]
> Le prove sono piccole apposta, per non sprecare token: 3 con la skill e 3 senza per ogni caso, con Sonnet, su progetti e richieste inventati in italiano. Sono un indizio, non una dimostrazione. I voti li ha dati un giudice automatico, poi sono stati ricontrollati sulle risposte e sui file. In queste prove Claude non aveva il terminale e l'Editor di Unity non è stato usato. Fatte il 29 dicembre 2026 con Claude Code 2.1.358 su Windows.

## Cosa c'è dentro

| File | A cosa serve |
|---|---|
| [`SKILL.md`](SKILL.md) | Il percorso da seguire |
| [`references/discovery-mode.md`](references/discovery-mode.md) | Le sette scelte nel dettaglio |
| [`references/reconfigure-protocol.md`](references/reconfigure-protocol.md) | Spostare, riconfigurare o migrare una mappa |
| [`references/auto-update-setup.md`](references/auto-update-setup.md) | L'aggiornamento a ogni commit |

## Requisiti e limiti

- Richiede `unity-project-mapper` nella cartella accanto. Se manca, si ferma e te lo dice.
- L'aggiornamento a ogni commit richiede git e una shell POSIX: su Windows basta Git Bash.
- Questa versione non è ancora stata provata con un Editor reale, né su macOS e Linux.
- I modelli della mappa e gli avvisi sono in inglese; le mappe già scritte in italiano continuano a funzionare.

## Le altre skill

| Skill | Cosa fa |
|---|---|
| [`cleanup-discipline`](https://github.com/MarcoLavoro/cleanup-discipline) | Pulizia di fine lavoro e controllo dei segreti nei commit |
| [`precision`](https://github.com/MarcoLavoro/precision) | Una fonte per ogni dato, niente «funziona» senza averlo eseguito |
| [`project-mapper`](https://github.com/MarcoLavoro/project-mapper) | Usa e aggiorna la mappa di un progetto |
| [`project-mapper-setup`](https://github.com/MarcoLavoro/project-mapper-setup) | Crea la mappa di un progetto |
| [`unity-project-mapper`](https://github.com/MarcoLavoro/unity-project-mapper) | Usa e aggiorna la mappa di un progetto Unity |
| [`doc-distiller`](https://github.com/MarcoLavoro/doc-distiller) | Da PDF, Word, Excel e immagini a specifiche con le fonti |
| [`workflow-audit`](https://github.com/MarcoLavoro/workflow-audit) | Misura dove finiscono i token nelle sessioni |
| [`workflow-principles`](https://github.com/MarcoLavoro/workflow-principles) | Dodici regole per impostare il lavoro |

## Licenza

Copyright (c) 2026 MarcoLavoro. [PolyForm Strict 1.0.0](LICENSE.md): puoi usare la skill per scopi non commerciali. Non puoi ridistribuirla, modificarla né crearne opere derivate.

Progetto indipendente, non affiliato a Unity Technologies. «Unity» è un marchio dei rispettivi titolari.
