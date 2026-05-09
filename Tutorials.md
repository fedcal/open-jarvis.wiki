# Hands-on tutorials

Tutorial pratici della community. Quando un tutorial diventa abbastanza maturo, viene proposto come PR per la [documentazione ufficiale](https://fedcal.github.io/open-jarvis/).

## 🚀 Setup

- _aggiungi qui_

## 🔌 Integrazioni

- _aggiungi qui_ (es. "Connettere Oura Ring", "Bridging Home Assistant", "Configurare Brilliant Frame")

## 🛠️ Sviluppo plugin

- _aggiungi qui_

## 🧪 Test & debugging

- _aggiungi qui_

## 🩹 Workaround noti

- _aggiungi qui_ (es. "Whoop API rate limiting", "Pyodbc su macOS Silicon")

## ✍️ Convenzioni

Ogni tutorial deve includere:

1. **Goal**: cosa otterrai alla fine
2. **Prerequisites**: hardware, software, account, costo
3. **Steps**: numerati, con comandi copiabili
4. **Verification**: come capire che ha funzionato
5. **Troubleshooting**: errori comuni
6. **References**: link a docs ufficiali e codice
7. **Date + author**: in fondo

Esempio scheletro:

````markdown
# Tutorial · Connettere Oura Ring

**Goal:** sincronizzare i dati di sleep e HRV di Oura nel tuo Jarvis.

**Prerequisites:**
- Account Oura attivo
- Jarvis ≥ Phase 4.x (medical agent)
- 5 minuti

## Steps

1. Vai su <https://cloud.ouraring.com/oauth/applications> e crea una nuova app.
2. Imposta `Redirect URI` a `https://jarvis.miodominio.com/oauth/callback`.
3. Copia `Client ID` e `Client Secret`.
4. Aggiungi in `.env`:
   ```env
   OURA_CLIENT_ID=...
   OURA_CLIENT_SECRET=...
   ```
5. Riavvia il server: `docker compose restart server`.
6. Apri l'UI → **Settings → Health → Connect Oura** → autorizza.

## Verification

```bash
docker compose exec server jarvis health status --provider=oura
```

Deve mostrare l'ultima sincronizzazione e il numero di record importati.

## Troubleshooting

- **`401 Unauthorized`**: token scaduto, rifai il flusso OAuth.
- **Nessun dato**: Oura impiega ~10 minuti per esporre i dati di una notte appena terminata.

## References

- [Health docs](https://fedcal.github.io/open-jarvis/features/health/)
- [Oura API v2](https://cloud.ouraring.com/v2/docs)

_Last update: 2026-05-15 by @example-user_
````
