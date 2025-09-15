# VIVO + Solr (Local) — Quick Start

This repo runs VIVO (CRIS) with Solr using Docker Compose, adds a Solr core, and lets you import sample RDF data.

## Prerequisites
- Docker Desktop (Windows) or Docker Engine (Ubuntu)
- Git (optional)

### Windows tips
- Prefer running the project inside **WSL** path or a simple user folder to avoid slow/brittle bind mounts.
- Ensure Docker Desktop uses **WSL 2** and has at least **2 CPUs** and **4 GB RAM**.

### Ubuntu tips
- Install Docker Engine: https://docs.docker.com/engine/install/ubuntu/
- Add your user to `docker` group: `sudo usermod -aG docker $USER` (then re-login)
- Ensure `curl` is installed: `sudo apt-get install -y curl`

---

## 1) Clone / Copy this folder
```
git clone <this-repo> vivo-stack
cd vivo-stack
```

## 2) Choose a config method

### Option B (recommended) — host-mounted `vivo-home`
- Make sure `vivo-home/config/runtime.properties` exists (already in this repo).
- Start the stack:
  ```
  docker compose up -d
  ```

### Option A — named volumes (no host files)
- In `docker-compose.yml`, use the `vivohome` named volume (uncomment the lines and remove the bind mount).
- Start the stack:
  ```
  docker compose up -d
  ```
- Inject config once:
  - Windows: `.\init-config.ps1`
  - Ubuntu: `bash ./init-config.sh`

> If you change `runtime.properties` later in Option A, re-run the init script and `docker restart vivo-app`.

---

## 3) Create the Solr core (`vivocore`)
Open in a browser:
```
http://localhost:8983/solr/admin/cores?action=CREATE&name=vivocore&configSet=_default&instanceDir=vivocore
```
You should see JSON with `status: 0` or `... already exists`.  
(Alternatively use Solr UI: `http://localhost:8983/solr/` → **Core Admin** → **Add Core**.)

Restart VIVO so it picks up the core:
```
docker restart vivo-app
```

---

## 4) Log in to VIVO
Open:
```
http://localhost:8080/
```
Login using the credentials from `runtime.properties`:
- Email: `admin@example.com`
- Password: `changeme`

If you don’t see Site Admin after login, ensure the email exactly matches `rootUser.emailAddress`.

---

## 5) Import sample data and index
- In VIVO, click **Site Admin** (top-right).
- **RDF Data Import** → choose format **Turtle** → upload `seed.ttl` → Import.
- Back to **Site Admin** → **Rebuild Search Index** (optional if `index_documents_on_startup=true`).

Verify:
- **People**: Dr. Asha Menon, Dr. Ravi Kumar
- **Research**: Kerala Climate Data Hub, AI for Agriculture – Kerala Pilot

---

## 6) Troubleshooting

**Port busy (8080/8983):**
- Edit `.env` and change `VIVO_HOST_PORT` or `SOLR_HOST_PORT`.
- Re-run: `docker compose up -d`

**VIVO can’t reach Solr:**
- Ensure core exists.
- Ensure `vitro.local.solr.url` ends with `/solr/vivocore`.
- `docker compose logs -f vivo` for errors.

**Fatal missing properties:**
- Ensure `runtime.properties` has:
  - `Vitro.defaultNamespace`
  - `rootUser.emailAddress`
  - `argon2.time`, `argon2.memory`, `argon2.parallelism`
  - `vitro.local.solr.url`

**Windows bind-mount slowness/permissions:**
- Use **Option A (named volume)** or run the project under **WSL path**.

---

## 7) What to screenshot (for assignment)
- Solr **Core Admin** with `vivocore`
- VIVO **admin dashboard**
- **RDF Import** screen + success
- **Asha Menon** and **Ravi Kumar** profiles
- **Kerala Climate Data Hub** and **AI for Agriculture** project pages

---

## Windows vs Ubuntu differences (summary)

- **Windows**
  - Prefer **WSL 2** engine in Docker Desktop.
  - If using **Option B (bind mount)**, keep the project inside your user folder or WSL path (`\\wsl$`) to avoid mount glitches.
  - PowerShell uses `.\init-config.ps1` if you go with Option A.

- **Ubuntu**
  - Install Docker Engine + add user to `docker` group (log out/in).
  - Use the same `docker compose` commands (Ubuntu 24.04+ has Compose V2).
  - Run `bash ./init-config.sh` if using Option A.

---
