# Phase 1 · Core MVP — recap (M1.1 → M1.9 done)

> **Stato al 2026-05-10**: Phase 1 sostanzialmente completa.
> 187 test passing, coverage 91% server-side. Tutti i branch `feat/*` rebased su `develop`.

## Cosa c'è oggi

### Server (Python 3.12 + FastAPI + SQLAlchemy 2 async + Alembic)

| Layer | Modulo | Status |
|-------|--------|--------|
| Identity (M1.1) | `jarvis_server.identity` | 🟢 — Argon2id, ES256 JWT, refresh family rotation, MFA TOTP/Email OTP/backup, RBAC, ABAC |
| Memory (M1.2) | `jarvis_server.memory` | 🟢 — embedder protocol, in-memory vector store, Qdrant-ready |
| LLM router (M1.3) | `jarvis_server.llm` | 🟢 — Echo / Ollama / OpenAI / Anthropic adapters + LOCAL_FIRST policy |
| Orchestrator (M1.4) | `jarvis_server.orchestration` | 🟢 — state graph in-house (LangGraph-replaceable) |
| Chat HTTP (M1.5) | `/api/v1/chat` (SSE + WS) | 🟢 — auth + memory + streaming |
| Pairing (M1.6) | `/api/v1/pairing` | 🟢 — QR + 6-digit code, single-use, TTL 5 min |
| LLM introspection | `/api/v1/llm/{backends,ollama/models}` | 🟢 — alimenta UI selector |

### Client

| Client | Stack | Path | Status |
|--------|-------|------|--------|
| Web PWA | **Angular 18** + Tailwind 3 + service worker | `frontend/web/` | 🟢 build 125 KB initial |
| Desktop | **Tauri 2** + Rust + system tray + deep linking | `agents/desktop/` | 🟡 scaffold completo |
| Mobile | **Ionic 8 + Angular 18 + Capacitor 6** | `agents/mobile/` | 🟡 scaffold completo |

### Pagine implementate sui client

- `/login` — login + register + server URL
- `/` (chat) — streaming SSE token-by-token
- `/memory` — record/search/forget semantica
- `/devices` — QR pairing con countdown
- `/settings` — server URL, **selettore LLM backend** + lista modelli Ollama installati

## Cosa manca per il tag v0.1

Vedi issue [#22](https://github.com/fedcal/open-jarvis/issues/22):

- [ ] Cross-device E2E test (Playwright + Detox)
- [ ] Bundle signing (Apple Developer ID + Microsoft Authenticode)
- [ ] Pubblicazione immagine GHCR firmata cosign
- [ ] CI matrix Linux/macOS/Windows
- [ ] OAuth 2.1 / OIDC integration (Authentik) — slittato a v0.2

## Documentazione

- 🇮🇹 [docs/it/architecture/core-runtime.md](https://fedcal.github.io/open-jarvis/architecture/core-runtime/) · 🇬🇧 [en](https://fedcal.github.io/open-jarvis/en/architecture/core-runtime/)
- 🇮🇹 [docs/it/security/identity-layer.md](https://fedcal.github.io/open-jarvis/security/identity-layer/) · 🇬🇧 [en](https://fedcal.github.io/open-jarvis/en/security/identity-layer/)
- 🇮🇹 [docs/it/user-manual/multi-device.md](https://fedcal.github.io/open-jarvis/user-manual/multi-device/) · 🇬🇧 [en](https://fedcal.github.io/open-jarvis/en/user-manual/multi-device/)
- 🇮🇹 [docs/it/user-manual/install/local-lan.md](https://fedcal.github.io/open-jarvis/user-manual/install/local-lan/) · 🇬🇧 [en](https://fedcal.github.io/open-jarvis/en/user-manual/install/local-lan/)
- 🇮🇹 [docs/it/user-manual/updates.md](https://fedcal.github.io/open-jarvis/user-manual/updates/) · 🇬🇧 [en](https://fedcal.github.io/open-jarvis/en/user-manual/updates/)
- 🇮🇹 [docs/it/contributing/development.md](https://fedcal.github.io/open-jarvis/contributing/development/) · 🇬🇧 [en](https://fedcal.github.io/open-jarvis/en/contributing/development/)
- 🇮🇹 [docs/it/troubleshooting/](https://fedcal.github.io/open-jarvis/troubleshooting/) · 🇬🇧 [en](https://fedcal.github.io/open-jarvis/en/troubleshooting/)

## Prossimo

- **Phase 2 — Voice & Watch** ([#11](https://github.com/fedcal/open-jarvis/issues/11), dettaglio [#20](https://github.com/fedcal/open-jarvis/issues/20))
- **Phase 3 — Web & Knowledge / RAG** ([#12](https://github.com/fedcal/open-jarvis/issues/12), dettaglio [#21](https://github.com/fedcal/open-jarvis/issues/21))
