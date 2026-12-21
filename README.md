<div align="center">

<img src="web/public/logo.svg" width="84" alt="ARTEX logo" />

# ArtexClone

**Clone/local setup of [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) (ARTEX - Autonomous Penetration Testing).**

</div>

---

This repository is a clone of the upstream ARTEX project:

- Upstream: https://github.com/BaaRai/ARTEX
- This clone: https://github.com/leinadroy/ArtexClone

For full documentation, features, architecture, and security notes, see the upstream README/docs:
- [Upstream README](https://github.com/BaaRai/ARTEX#readme)
- [INSTALL.md](./INSTALL.md)
- [SECURITY.md](./SECURITY.md)

## What is ARTEX?

ARTEX is a self-hosted, LLM-driven penetration testing platform. A planner decomposes goals, workers execute real tools, and findings stay tied to captured evidence (assets + HTTP traffic). It uses a dual-graph model (asset graph + exploration graph) and includes safety controls like scope/deny rules, approvals, and budgets.

## Local Run (Docker Compose)

### Prerequisites
- Docker Desktop / Docker Engine with Compose v2
- Ports `8787` (UI) and `8788` (recording proxy) available

### 1. Clone

```bash
git clone https://github.com/leinadroy/ArtexClone.git
cd ArtexClone
```

### 2. Prepare `.env`

```bash
cp .env.example .env
```

Set at least:
- `POSTGRES_PASSWORD=...`
- `ARTEX_RUNNER_TOKEN=...` (random secret; required)

Generate a token (Linux/macOS/WSL):

```bash
openssl rand -hex 32
```

PowerShell (Windows):

```powershell
$b = New-Object byte[] 32
[System.Security.Cryptography.RandomNumberGenerator]::Create().GetBytes($b)
-join ($b | ForEach-Object { $_.ToString('x2') })
```

### 3. Build images

```bash
docker compose build artex artex-runner
docker compose --profile build-only build artex-worker artex-egress-proxy
```

### 4. Start

Linux / Docker Engine:

```bash
docker compose up -d
```

Windows / Docker Desktop (recommended overlay):

```powershell
docker compose -f docker-compose.yml -f docker-compose.desktop.yml up -d
```

### 5. Open UI and complete setup

- UI: http://localhost:8787
- Health check: http://127.0.0.1:8787/api/health

On first run, get the one-time setup token from logs:

```bash
docker compose logs artex | grep "Setup token"
```

PowerShell:

```powershell
docker compose -f docker-compose.yml -f docker-compose.desktop.yml logs artex --tail=120 | Select-String "Setup token"
```

Then open `/setup`, paste the token, and set the admin password.

## Configure LLM (after login)

In the UI, go to **System -> LLM** and configure your provider/model/API key (Anthropic/OpenAI-compatible/local endpoint depending on your setup).

## Useful Commands

```powershell
# status
docker compose -f docker-compose.yml -f docker-compose.desktop.yml ps

# logs
docker compose -f docker-compose.yml -f docker-compose.desktop.yml logs -f artex

# stop
docker compose -f docker-compose.yml -f docker-compose.desktop.yml down
```

## Notes

- `.env` contains secrets and is intentionally ignored by git.
- `artex-worker` and `artex-egress-proxy` are build-only images used by the runner per task; build them before first run.
- This clone may lag behind upstream. Check upstream for fixes/releases.

## License

See [LICENSE](./LICENSE). Original project and credit: [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX).
