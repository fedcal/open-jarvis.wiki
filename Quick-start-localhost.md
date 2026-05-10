# Quick start · Localhost LAN setup

> **Per eseguire Open-Jarvis sul tuo PC con tutti i dispositivi sulla stessa Wi-Fi.**
> Riassunto operativo della guida [Local install (PC + Wi-Fi)](https://fedcal.github.io/open-jarvis/user-manual/install/local-lan/).

## TL;DR (5 minuti)

```bash
git clone https://github.com/fedcal/open-jarvis.git
cd open-jarvis
cp .env.example .env

# Trova il tuo IP LAN
hostname -I | awk '{print $1}'      # Linux
ipconfig getifaddr en0              # macOS

# Aggiusta JARVIS_PUBLIC_URL e JARVIS_ALLOWED_ORIGINS nel .env
# Se hai porte già occupate, sovrascrivi anche JARVIS_HOST_PORT, POSTGRES_HOST_PORT, ...

docker compose up -d

# Smoke test
curl http://localhost:8080/health
curl http://192.168.X.Y:8080/health
```

## Frontend Angular

```bash
cd frontend/web
pnpm install
pnpm start                   # http://localhost:4200
```

Apri il browser, *Server URL* = `http://192.168.X.Y:8090` (o la porta che hai impostato), registrati e parti.

## Mobile Ionic

```bash
cd agents/mobile
pnpm install && pnpm start   # PWA in browser :4300
# poi:
pnpm sync && pnpm cap add ios && pnpm ios       # Xcode
pnpm sync && pnpm cap add android && pnpm android
```

Sul telefono *Server URL* = `http://192.168.X.Y:8090`, scegli **stessa rete Wi-Fi del PC**.

## Desktop Tauri

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh   # se manca Rust
cd agents/desktop
pnpm install
pnpm dev
```

## Problemi comuni

Vedi <https://fedcal.github.io/open-jarvis/troubleshooting/>:

- [Build & Docker](https://fedcal.github.io/open-jarvis/troubleshooting/build-docker/)
- [Avvio server runtime](https://fedcal.github.io/open-jarvis/troubleshooting/server-runtime/)

## Vedi anche

- [Multi-device install](https://fedcal.github.io/open-jarvis/user-manual/multi-device/)
- [Aggiornare Open-Jarvis](https://fedcal.github.io/open-jarvis/user-manual/updates/)
- [Modalità sviluppo](https://fedcal.github.io/open-jarvis/contributing/development/)
