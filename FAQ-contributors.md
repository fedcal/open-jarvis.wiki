# FAQ for contributors

> Domande operative su come contribuire a Open-Jarvis. Per le FAQ d'uso vedi la [FAQ ufficiale](https://fedcal.github.io/open-jarvis/user-manual/faq/).

## Setup

### Posso contribuire senza essere un esperto Python?

Sì. Ogni area del progetto ha contributi possibili senza coding:

- **Documentazione**: traduzioni, miglioramenti, esempi
- **Test su hardware reale**: vedi [Hardware tested](Hardware-tested)
- **Issue triage**: aiuta a riprodurre bug, etichettare issue
- **Idee architetturali**: apri una [discussion](https://github.com/fedcal/open-jarvis/discussions)

### Come configuro l'ambiente di sviluppo?

```bash
git clone https://github.com/fedcal/open-jarvis.git
cd open-jarvis/server
python -m venv .venv && source .venv/bin/activate
pip install -e ".[dev]"
pre-commit install
pytest
```

Dettaglio in [Installation](https://fedcal.github.io/open-jarvis/user-manual/installation/).

## Workflow

### Posso pushare direttamente su `main`?

❌ No. Il branch `main` è protetto: nessun direct push, niente force push, niente delete. Devi:

1. Forkare il repo (o creare branch se sei collaboratore)
2. Aprire una PR verso `main`
3. Aspettare ≥ 1 review approvante (Code Owner: `@fedcal`)
4. Aspettare che la CI passi (`CI success` required)

### Quale formato per i commit message?

[Conventional Commits](https://www.conventionalcommits.org/) **in inglese**:

- `feat(scope): ...` — nuova feature
- `fix(scope): ...` — bug fix
- `docs(scope): ...` — solo docs
- `refactor(scope): ...`
- `test(scope): ...`
- `chore(deps): ...` — riservato a Dependabot
- `ci(scope): ...`

Anche i body devono essere in inglese.

### Devo aggiornare la documentazione bilingue (IT + EN)?

Sì se la modifica è user-facing (UI, API, comandi CLI, comportamento configurabile). Per cambi interni (refactor, perf, fix interni) basta una sola lingua.

Se modifichi una sola lingua, apri una issue di follow-up con label `i18n`.

### Quanto deve essere coperto dai test?

Coverage minima: **80%**. Le PR che la abbassano falliscono in CI. Guida:

- **Unit test** sulle funzioni pure
- **Integration test** che colpiscono il DB vero (Postgres in container)
- **Contract test** per ogni client API esterno (Oura, Whoop, Plaid…)
- **E2E test** per ogni user flow critico

## Sicurezza

### Ho trovato una vulnerabilità, dove la segnalo?

**Non aprire issue pubbliche.** Vedi [SECURITY.md](https://github.com/fedcal/open-jarvis/blob/main/SECURITY.md). Risposta entro 72h.

### Posso aggiungere file `.env` di esempio?

Sì, ma **solo come template** con placeholder (`API_KEY=your-key-here`). Mai con valori reali. Naming consentito: `.env.example`, `.env.sample`, `.env.template`. Tutti gli altri `.env*` sono gitignored di default.

## Licenza

### Posso usare Open-Jarvis nel mio prodotto commerciale?

Sì. La licenza MIT lo permette. Apprezziamo (ma non richiediamo) un mention del progetto.

### Posso copiare codice da altri progetti open source?

Solo se la licenza è compatibile con MIT (BSD, ISC, Apache 2.0, MIT). Per **AGPL** o **GPL** ne devi parlare prima nelle [discussions](https://github.com/fedcal/open-jarvis/discussions).
