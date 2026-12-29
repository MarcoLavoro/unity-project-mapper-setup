# Setup Auto-Update on Commit

Si apre solo quando l'utente sceglie **on commit** in Step 1.g. Sta fuori dal corpo di SKILL.md perché serve di rado.

Proponi i **3 approcci** e lascia scegliere all'utente. Un hook git è un file suo: si scrive solo dopo il suo sì.

## Approccio A — Git pre-commit hook con reminder (consigliato, semplice)

Non chiama Claude (costerebbe a ogni commit): **ferma il commit se la mappa è rimasta indietro** rispetto ai file in commit.

**Dove metterlo.** `.git/hooks/` non è versionata: un hook lì vale solo per questo clone.
- Solo per te → `.git/hooks/pre-commit`.
- Per il team → cartella tracciata, es. `.githooks/pre-commit`, e in ogni clone `git config core.hooksPath .githooks`. Attenzione: con `core.hooksPath` impostato git ignora gli hook in `.git/hooks/`.
- Il progetto usa già un gestore di hook (husky, lefthook, pre-commit) o ha già un `pre-commit` → aggiungi il controllo lì, non sovrascrivere.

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
        echo "Mappa ($PMAP_DIR) non aggiornata"
        echo "   Hai modificato file architetturali ma non la mappa."
        echo "   Chiedi a Claude: 'aggiorna la mappa del progetto', poi: git add $PMAP_DIR"
        echo "   Per saltare questo check: git commit --no-verify"
        echo ""
        exit 1
    fi
fi

exit 0
```

Rendilo eseguibile (`chmod +x <file>`; su Windows con Git Bash non serve) e provalo con un commit di prova.

**Vantaggi**: nessun costo in token (è solo bash), promemoria forte, si scavalca con `--no-verify` quando serve.
**Limiti**: guarda solo *se* la mappa è nel commit, non se è corretta. Con la mappa in `.gitignore` non controlla nulla: lì l'auto-update utile è «a fine task».

## Approccio B — Claude Code lanciato dal commit (più potente, costoso)

Stesso hook dell'approccio A, ma al posto del blocco che ferma il commit (da `echo ""` a `exit 1`) aggiorna la mappa e la aggiunge al commit:

```bash
        FILES=$(git diff --cached --name-only | tr '\n' ' ')
        claude -p "Usa la skill unity-project-mapper. Leggi $PMAP_DIR/INDEX.md e applica un update mirato ai soli topic toccati da questi file in commit: $FILES. Non rigenerare l'intera mappa e non fare altro." --permission-mode acceptEdits \
          && git add "$PMAP_DIR"
```

**Vantaggi**: aggiornamento davvero automatico.
**Svantaggi**: costa token a ogni commit e lo rallenta; richiede la CLI `claude` configurata. Non provato end-to-end: fai un commit di prova prima di affidartici.

## Approccio C — Manual reminder pattern (zero setup)

Nessun hook. L'utente aggiunge nel proprio `CLAUDE.md` (o lo fa Claude, se glielo chiede):

```markdown
## Workflow commit

Prima di ogni `git commit` significativo:
1. Chiedi a Claude: "controlla se la mappa (pmap/) è ancora coerente"
2. Se rileva drift, applica update mirato
3. Includi la cartella `pmap/` nel commit
```

**Vantaggi**: zero setup, zero costi automatici.
**Svantaggi**: dipende dalla disciplina umana.

## Quale scegliere?

| Caso | Consigliato |
|---|---|
| Progetto solo, vuoi promemoria | **A** in `.git/hooks/` |
| Team, vuoi che valga per tutti | **A** in `.githooks/` + `core.hooksPath` in ogni clone |
| Hai la CLI + budget token | **B** |
| Tocco il progetto raramente, o mappa in `.gitignore` | **C** |

Default consigliato: **A**.

Nota: l'opzione **a fine task** di Step 1.g non usa questo file — è gestita in-skill (`unity-project-mapper`, `references/grow.md` §Auto-update), senza hook di commit.
