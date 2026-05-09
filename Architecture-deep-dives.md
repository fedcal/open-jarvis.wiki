# Architecture deep-dives

Spazio dove la community può approfondire scelte architetturali specifiche di **Open-Jarvis** che non rientrano (ancora) nella documentazione ufficiale.

> Per la **canonical architecture** vedi <https://fedcal.github.io/open-jarvis/architecture/>.

## 📌 Argomenti suggeriti

Crea una nuova pagina (link sotto) per ognuno di questi temi:

- **MCP server design** — pattern per esporre tool sicuri a Claude/Cline/Continue
- **A2A delegation** — come l'orchestrator decide a chi inoltrare un task
- **Memory layering** — short / long / semantic / health vault: invariant da rispettare
- **Device routing decision tree** — quale device riceve la risposta in ogni contesto
- **Privacy boundaries** — cosa esce verso cloud LLM, cosa resta on-prem
- **OAuth flow per wearable medicali** — come gestire token expiration e re-consent
- **Voice pipeline latency budget** — wake → STT → LLM → TTS sotto 1.5s

## ✍️ Come contribuire

1. Crea una pagina con titolo `Deep-dive · <argomento>` (es. `Deep-dive · MCP server design`).
2. Linkala qui sopra.
3. Inizia con: contesto → problema → opzioni considerate → decisione → tradeoff.
4. Cita i commit / PR / issue rilevanti.

Quando un deep-dive è abbastanza maturo, proponi una **PR** per portarlo nella documentazione ufficiale.

## 🔗 Riferimenti

- [Official architecture](https://fedcal.github.io/open-jarvis/architecture/)
- [Communication layer](https://fedcal.github.io/open-jarvis/communication/cross-device/)
- [Protocols (MCP / A2A / AG-UI)](https://fedcal.github.io/open-jarvis/communication/protocols/)
