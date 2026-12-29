<p align="center"><img src=".github/banner.svg" alt="unity-project-mapper-setup: Crea la mappa di un progetto Unity" width="100%"></p>

# unity-project-mapper-setup

**Ti hanno passato un progetto Unity e non sai da dove iniziare?** Questa skill lo esplora, ti fa sette domande e genera la mappa `pmap/` che Claude leggerà da lì in poi. Si usa una volta per progetto.

> **In English:** the one-time wizard that creates the `pmap/` architecture map of a Unity project, used by `unity-project-mapper`. It also reconfigures or migrates an existing map. The skill is written in Italian.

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
