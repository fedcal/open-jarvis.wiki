# Quick start · Localhost LAN setup (EN)

> **Run Open-Jarvis on your PC with every device on the same Wi-Fi.**
> Operational summary of the [Local install (PC + Wi-Fi)](https://fedcal.github.io/open-jarvis/en/user-manual/install/local-lan/) guide.

## TL;DR (5 minutes)

```bash
git clone https://github.com/fedcal/open-jarvis.git
cd open-jarvis
cp .env.example .env

# Find your LAN IP
hostname -I | awk '{print $1}'      # Linux
ipconfig getifaddr en0              # macOS

# Adjust JARVIS_PUBLIC_URL and JARVIS_ALLOWED_ORIGINS in .env
# If ports are already busy, also set JARVIS_HOST_PORT, POSTGRES_HOST_PORT, ...

docker compose up -d

# Smoke test
curl http://localhost:8080/health
curl http://192.168.X.Y:8080/health
```

## Angular frontend

```bash
cd frontend/web
pnpm install
pnpm start                   # http://localhost:4200
```

Open the browser, *Server URL* = `http://192.168.X.Y:8090` (or your override port), register and go.

## Ionic mobile

```bash
cd agents/mobile
pnpm install && pnpm start   # PWA in browser :4300
# then:
pnpm sync && pnpm cap add ios && pnpm ios       # Xcode
pnpm sync && pnpm cap add android && pnpm android
```

On the phone, *Server URL* = `http://192.168.X.Y:8090`, **same Wi-Fi as the PC**.

## Tauri desktop

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh   # if Rust missing
cd agents/desktop
pnpm install
pnpm dev
```

## Common problems

See <https://fedcal.github.io/open-jarvis/en/troubleshooting/>:

- [Build & Docker](https://fedcal.github.io/open-jarvis/en/troubleshooting/build-docker/)
- [Server runtime boot](https://fedcal.github.io/open-jarvis/en/troubleshooting/server-runtime/)

## See also

- [Multi-device install](https://fedcal.github.io/open-jarvis/en/user-manual/multi-device/)
- [Update Open-Jarvis](https://fedcal.github.io/open-jarvis/en/user-manual/updates/)
- [Development mode](https://fedcal.github.io/open-jarvis/en/contributing/development/)
