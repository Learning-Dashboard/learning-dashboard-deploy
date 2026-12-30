# Learning Dashboard - Data Infrastructure Integration
## Integration of a New Data Infrastructure into the Learning Dashboard

This repository contains the complete infrastructure of the Learning Dashboard ecosystem, including all dockerized services, databases, webhooks, and administration tools.

## 📋 Table of Contents

- [System Architecture](#system-architecture)
- [Prerequisites](#prerequisites)
- [Quick Start](#quick-start)
- [Configuration](#configuration)
- [Included Services](#included-services)
- [Usage](#usage)
- [Development](#development)
- [Troubleshooting](#troubleshooting)

## 🏗️ System Architecture

The ecosystem consists of **7 interconnected services** that work together to provide a complete analysis and management system for the Learning Dashboard:

```
┌──────────────────────────────────────────────────────────────────┐
│                     LEARNING DASHBOARD ECOSYSTEM                 │
│                                                                  │
│  ┌─────────────────┐                        ┌─────────────────┐  │
│  │  Admin Tool     │──────────┐             │  LD Frontend    │  │
│  │  Frontend       │          │             │  (Tomcat UI)    │  │
│  │  (React+Vite)   │          │             └───────┬─────────┘  │
│  └────────┬────────┘          │                     │            │
│           │                   │                     │            │
│           ├──────────────┐    │                     │            │
│           │              │    │                     │            │
│           ▼              ▼    ▼                     ▼            │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐   │
│  │  Admin Tool     │  │   LD Eval       │  │   Tomcat        │   │
│  │  Backend        │  │   (Metrics &    │  │   (LD Core)     │   │
│  │  (Spring Boot)  │  │   Evaluation)   │  └────────┬────────┘   │
│  └────────┬────────┘  └────────┬────────┘           │            │
│           │                    │                    │            │
│           │                    │                    │            │
│           │                    │                    │            │
│           ▼                    │                    ▼            │
│  ┌─────────────────┐           │           ┌─────────────────┐   │
│  │   Tomcat        │           │           │  PostgreSQL     │   │
│  │   (LD Backend)  │◄──────────┘           │  (SQL Data)     │   │
│  └────────┬────────┘                       └─────────────────┘   │
│           │                                                      │
│           ▼                                ┌─────────────────┐   │
│  ┌─────────────────┐                       │   MongoDB       │   │
│  │  PostgreSQL     │             ┌────────►│  (Metrics &     │   │
│  │  (Projects,     │             │         │   Events)       │   │
│  │   Students)     │             │         └─────────▲───────┘   │
│  └─────────────────┘             │                   │           │
│                                  │                   │           │
│                         ┌────────┴────────┐          │           │
│                         │   LD Eval       │──────────┘           │
│                         │   (Process &    │                      │
│                         │    Store)       │                      │
│                         └────────▲────────┘                      │
│                                  │                               │
│                         ┌────────┴────────┐                      │
│                         │   LD Connect    │                      │
│                         │   (Webhooks)    │                      │
│                         └────────▲────────┘                      │
│                                  │                               │
│  ┌───────────────────────────────┴───────────────────────────┐   │
│  │                    EXTERNAL SOURCES                       │   │
│  │                                                           │   │
│  │  ┌──────────────┐              ┌──────────────┐           │   │
│  │  │   GitHub     │              │    Taiga     │           │   │
│  │  │  (Webhooks)  │              │  (Webhooks)  │           │   │
│  │  └──────────────┘              └──────────────┘           │   │
│  └───────────────────────────────────────────────────────────┘   │
└──────────────────────────────────────────────────────────────────┘
```

### Data Flow

**1. Event Capture (LD Connect):**
   - Receives webhooks from **GitHub** (push, pull requests)
   - Receives webhooks from **Taiga** (tasks, milestones)
   - Notifies **LD Eval** for processing

**2. Metrics Processing (LD Eval):**
   - Evaluates received changes
   - Calculates metrics and quality factors
   - Stores results in **MongoDB**

**3. Main Visualization (LD Frontend):**
   - Displays metrics and factors from **MongoDB**
   - Displays project data from **PostgreSQL**
   - Interface accessible via **Tomcat**

**4. Administration (Admin Tool):**
   - **Frontend**: React interface for managing teams
   - **Backend**: Spring Boot API for administrative operations
   - Connects to **Tomcat (LD Backend)** to access data
   - Connects directly to **LD Eval** for certain queries
   - All backed by **PostgreSQL**

## 📦 Prerequisites

- **Docker Desktop** (Windows/Mac) or Docker Engine (Linux)
- **Docker Compose** v2.0 or higher
- **Git** to clone the repository and its submodules
- **Available ports**: 5000, 5001, 5432, 5433, 8080, 8888, 27017, 3000

## 🚀 Quick Start

### 1. Clone the repository with its submodules

```bash
git clone --recurse-submodules https://github.com/Learning-Dashboard/learning-dashboard-deploy.git
cd learning-dashboard-deploy
```

This command downloads the main repository and also automatically initializes the required submodules.

### 2. Initialize submodules if you already cloned without `--recurse-submodules`

If you already ran `git clone` without including the submodules, you can download them afterwards with:

```bash
git submodule update --init --recursive
```

### 3. Configure environment variables

Copy the example file and edit it with your values:

```bash
cp .env.template .env
```

Edit the `.env` file with your settings (see [Configuration](#configuration)).

Then create the per-subject credentials file and fill in one entry per subject (see [Per-subject credentials](#per-subject-credentials-taiga-and-github)):

```bash
cp LD_Connect_Event/config_files/credentials_config.example.json LD_Connect_Event/config_files/credentials_config.json
```

### 4. Start all services

```bash
docker compose up -d
```

Use `docker compose` **without a hyphen**. That is the current Docker Compose v2 syntax.

This starts the core stack (`db`, `mongodb`, `tomcat`, `ld_connect`, `ld_eval`, `autoheal`). The Admin Tool is optional and is started by hand:

```bash
docker compose --profile admin up -d      # backend + frontend
docker compose --profile admin stop       # leave them down; the watchdog will not bring them back
```

### 5. Verify everything is working

```bash
docker compose ps
```

You should see all services with a "Up" status.

## ⚙️ Configuration

### Main `.env` file

The `.env` file at the root contains **all centralized configuration**:

```env
# URLs de túneles ngrok (cambiar según sea necesario)
NGROK_LD_URL=https://xxxx.ngrok-free.app
NGROK_LDCONNECT_URL=https://yyyy.ngrok-free.app

# Fallback Taiga, for subjects without a Taiga server of their own
TAIGA_FALLBACK_API_URL=https://api.taiga.io/api/v1
TAIGA_FALLBACK_AUTH_URL=https://api.taiga.io/api/v1/auth
TAIGA_FALLBACK_USERNAME=tu_usuario
TAIGA_FALLBACK_PASSWORD=tu_password

# Learning Dashboard API key
LD_API_KEY=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
SECURITY_JWT_SECRET=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx

# Frontend origins allowed to call Learning Dashboard directly
LD_CORS_ALLOWED_ORIGINS=http://localhost:3000,http://127.0.0.1:3000

# MongoDB Configuration
MONGO_USER=admin
MONGO_PASSWORD=xxxxxxxxxxxxxxxxx

# PostgreSQL Configuration
DB_USER=postgres
DB_PASSWORD=xxxxxxxxxxxxxxxxx

# Student data encryption key
DATABASE_ENCRYPTION_KEY=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

**Important**:
- The Taiga server and the GitHub token are **not** global: each subject has its own in `credentials_config.json` (see [Per-subject credentials](#per-subject-credentials-taiga-and-github)).
- `TAIGA_FALLBACK_API_URL` and `TAIGA_FALLBACK_AUTH_URL` are the Taiga used by subjects that define no Taiga server (normally public Taiga, `tree.taiga.io`). `TAIGA_FALLBACK_AUTH_URL` is the full login endpoint and ends in `/auth`.
- `TAIGA_FALLBACK_USERNAME` and `TAIGA_FALLBACK_PASSWORD` are only used on the fallback Taiga, for subjects that define no Taiga credentials either.
- `LD_API_KEY` protects service-to-service calls to the Learning Dashboard REST API, LD Eval and the `/admin/*` endpoints of LD Connect. Generate one with:

  ```bash
  python3 -c 'import secrets; print(secrets.token_urlsafe(48))'
  ```

  Store it in the root `.env`. When running `LD_Connect_Event`, `LD_Eval_Event` or `ld_admintool` outside Docker, copy the same value into that module's local `.env` from its example/template file. For `taiga-back`, follow Taiga's existing `settings/config.py` pattern and set `LD_API_KEY` there or in the process environment.
- `LD_CORS_ALLOWED_ORIGINS` is a comma-separated allowlist of browser origins that may call the Learning Dashboard directly, for example `http://localhost:3000,https://frontend.example.com`.
- **Never** commit the `.env` file to Git (it is listed in `.gitignore`)

### Per-subject credentials (Taiga and GitHub)

Each subject (course) can use a different Taiga server and a different GitHub token. They live in `LD_Connect_Event/config_files/credentials_config.json`, one entry per subject. The file is git-ignored; start from `credentials_config.example.json` in the same folder.

```json
{
  "AMEP": {
    "github_token": "ghp_xxxxxxxxxxxxx",
    "taiga_api_url": "https://taiga.university.example/api/v1",
    "taiga_auth_url": "https://taiga.university.example/api/v1/auth",
    "taiga_token": "application_token_of_the_university_taiga",
    "teams": ["TeamAlpha", "TeamBeta"]
  },
  "ASW": {
    "github_token": "ghp_yyyyyyyyyyyyy",
    "taiga_api_url": "",
    "taiga_auth_url": "",
    "taiga_token": "",
    "teams": ["TeamGamma"]
  }
}
```

| Field | Required | Description |
| --- | --- | --- |
| *(entry name)* | yes | Name of the subject. It must be the subject of the teams in the import Excel (case is ignored) |
| `github_token` | yes | GitHub token for every team of the subject (`admin:repo_hook` and `repo` permissions). There is no global token |
| `taiga_api_url` | no | API URL of the subject's Taiga server (`.../api/v1`). Empty: fallback Taiga |
| `taiga_auth_url` | no | Login endpoint of the subject's Taiga server (`.../api/v1/auth`). Empty: fallback Taiga |
| `taiga_token` | no | Static Taiga token. Application tokens of the university Taiga forks go here |
| `taiga_user`, `taiga_password` | no | Taiga user and password, used to log in when there is no `taiga_token` |
| `teams` | yes | External ids of the teams of the subject: the `prj` value of their webhooks |

How the Taiga of a team is chosen:

1. `taiga_api_url` and `taiga_auth_url` both set: the subject's own server. Both empty: the fallback server from `.env`. Only one set: configuration error.
2. Credentials, first match: `taiga_token`; else `taiga_user` and `taiga_password`; else, only on the fallback server, `TAIGA_FALLBACK_USERNAME` and `TAIGA_FALLBACK_PASSWORD`. A subject with its own server never uses the fallback user.

Who reads the file:

- **LD Connect** finds the subject of a team through `teams`, for webhook events, the recovery tool and the webhook deletion script.
- **Admin Tool backend** finds the subject by its name, to validate projects on import and when adding a student. The folder is mounted read-only in both containers, so there is one file to maintain.

The file is re-read when it changes on disk: adding a team or rotating a token does not need a restart. The full reference, including what happens when a team cannot be resolved, is in the [LD Connect README](LD_Connect_Event/README.md#per-subject-credentials).

### Migrating from the global Taiga and GitHub variables

Earlier versions used one Taiga server and one GitHub token for every subject. To update an existing deployment:

1. In `.env`, rename the Taiga variables. Set them to the public Taiga, not to a university server:

   | Old variable | New variable |
   | --- | --- |
   | `TAIGA_API_URL` | `TAIGA_FALLBACK_API_URL` |
   | `TAIGA_AUTH_URL` | `TAIGA_FALLBACK_AUTH_URL` (must end in `/auth`) |
   | `TAIGA_USERNAME` | `TAIGA_FALLBACK_USERNAME` |
   | `TAIGA_PASSWORD` | `TAIGA_FALLBACK_PASSWORD` |

2. Remove `TAIGA_TOKEN`, `GITHUB_TOKEN` and `GITHUB_ADMIN_TOKEN` from `.env`. They are no longer read.
3. In `credentials_config.json`, for every subject:
   - set `github_token` (the old `GITHUB_TOKEN`);
   - if the subject uses a university Taiga, set `taiga_api_url`, `taiga_auth_url` and `taiga_token` (the old `TAIGA_API_URL`, `TAIGA_AUTH_URL` and `TAIGA_TOKEN`); otherwise leave the three empty;
   - list every team of the subject in `teams`.
4. Rebuild and restart: `docker compose build ld_connect && docker compose up -d ld_connect`, and the same with `--profile admin` for `admintool_backend` and `admintool_frontend`.

The Admin Tool no longer asks for tokens: the token fields of the import preview and of the team edit form are gone, and the recovery buttons take no credentials.

## 🔧 Included Services

| Service | Port | Description | Technology |
|---------|------|-------------|------------|
| **Admin Tool Frontend** | 3000 | Administration interface | React + Vite + Nginx |
| **Admin Tool Backend** | 8080 | Administration API | Spring Boot 3.5.6 (Java 17) |
| **LD Connect** | 5000 | GitHub/Taiga webhook management | Python 3.9 + Flask |
| **LD Eval** | 5001 | Evaluation and metrics | Python 3.9 + Flask |
| **Tomcat (LD Core)** | 8888 | Main Learning Dashboard | Java + Tomcat 9 |
| **PostgreSQL** | 5433 | Main database | PostgreSQL 9.6 |
| **MongoDB** | 27017 | Events database | MongoDB 6.0 |

## 📖 Usage

### Accessing the interfaces

- **Admin Tool**: http://localhost:3000
- **Learning Dashboard**: http://localhost:8888
- **MongoDB Compass**: localhost:27017 (user: `admin`, password: the `MONGO_PASS` value in `.env`)

### Importing teams from Excel

Before importing, each subject in the Excel needs its entry in `credentials_config.json`, with every team to import listed in `teams` (see [Per-subject credentials](#per-subject-credentials-taiga-and-github)). A team whose subject has no entry, or that is not in the `teams` list of its subject, fails validation and is not imported.

1. Go to the Admin Tool at http://localhost:3000
2. Navigate to the "Import Teams" section
3. Upload an Excel file with the specified format
4. The system will validate the projects in GitHub and in the Taiga server of their subject
5. Teams will be created automatically in the LD

### Webhooks

GitHub and Taiga webhooks automatically send events to LD Connect when changes occur:

- **GitHub webhook URL**: `{NGROK_LDCONNECT_URL}/webhook/github?prj=project-name`
- **Taiga webhook URL**: `{NGROK_LDCONNECT_URL}/webhook/taiga?prj=project-name`

## 🛠️ Development

### Rebuild a specific service

```bash
# Admin Tool (profile "admin"; not started by a plain `up -d`)
docker compose --profile admin build admintool_backend admintool_frontend
docker compose --profile admin up -d admintool_backend admintool_frontend

# LD Connect
docker compose build ld_connect
docker compose up -d ld_connect

# Tomcat (LD Core): --pull fetches the latest tomcat:9.0-jre21-temurin base image
# (security fixes for Tomcat/OpenJDK) instead of reusing a cached one
docker compose build --pull tomcat
docker compose up -d tomcat
docker exec qrapids_tomcat java -version   # check the JDK version in use
```

> [!IMPORTANT]
> `node-tomcat/dockerfile` uses the floating tag `tomcat:9.0-jre21-temurin` on purpose, so that every rebuild picks up the latest Tomcat 9.0.x and Temurin 21 security patches. Do not pin it back to an exact version (e.g. `9.0.118-jre21-temurin`, which ships the OpenJDK 21.0.11 vulnerable to *java4shell*). Always rebuild it with `--pull`.

### View logs for a service

```bash
docker logs -f LDConnect
docker logs -f ld_admintool_backend
docker logs -f admintool_frontend
```

### Restart the entire system

```bash
docker compose down
docker compose up -d
```

### Access a container's terminal

```bash
docker exec -it LDConnect bash
docker exec -it ld_admintool_backend sh
```

## 🐛 Troubleshooting

### Containers won't start

1. Verify that Docker Desktop is running
2. Check that the required ports are not already in use:
   ```bash
   netstat -ano | findstr :8080
   netstat -ano | findstr :3000
   ```
3. Review the logs:
   ```bash
   docker compose logs
   ```

### MongoDB authentication error

If you see `Unauthorized` errors in the logs:

1. Verify that the `.env` file has the correct credentials
2. Restart the services:
   ```bash
   docker compose restart ld_connect ld_eval
   ```

### 401 error on Taiga API

If you see `401 Unauthorized` when querying milestones or validating a project:

- **Cause**: The Taiga credentials of the team's subject are missing, wrong or expired, or they belong to another Taiga server
- **Solution**: Check the subject's entry in `credentials_config.json`. `taiga_api_url` and `taiga_auth_url` must point to the same server, and `taiga_token` (or `taiga_user` and `taiga_password`) must be valid on that server. For a subject on the fallback Taiga, check the `TAIGA_FALLBACK_*` variables in `.env`

### "Not listed in 'teams'" or "not defined in the credentials config" on import

- **Cause**: The subject of the team has no entry in `credentials_config.json`, or the team's external id is missing from the `teams` list of that subject
- **Solution**: Add the entry or the team and import again. No restart is needed

### Webhooks not working

1. Verify that ngrok is running and the URL is accessible
2. Check that the webhook in GitHub/Taiga has the correct URL
3. Review the LD Connect logs:
   ```bash
   docker logs LDConnect --tail 50
   ```

### Admin Tool cannot connect to the backend

1. Verify that the backend is running:
   ```bash
   docker ps | grep admintool
   ```
2. Check the Nginx configuration in the frontend
3. Review the backend logs:
   ```bash
   docker logs ld_admintool_backend
   ```

## 🔐 Security

### Service-to-service API Key (`X-LD-API-Key`)

The Learning Dashboard REST API (`/api/**`) requires a shared secret on all service-to-service calls, controlled by the `security.api.enable` flag.

**Header:** `X-LD-API-Key: <secret>`

Set `LD_API_KEY` in the root `.env` — Docker Compose propagates it automatically to all affected services. **Public routes** (`/api/serverUrl`, `/api/assessSIUrl`) and browser sessions (JWT cookie) are exempt.

| Service | How it sends the key |
|---|---|
| [LD_Eval_Event](https://github.com/Learning-Dashboard/LD_Eval_Event) | `LD_API_KEY` env var → `X-LD-API-Key` header on every outbound LD call and on the daily refresh |
| [LD_admintool](https://github.com/Learning-Dashboard/LD_admintool) | `LD_API_KEY` env var → `X-LD-API-Key` header via `LdApiKeyInterceptor`, also on calls to LD Eval and LD Connect |
| [LD_Connect_Event](https://github.com/Learning-Dashboard/LD_Connect_Event) | `LD_API_KEY` env var → `X-LD-API-Key` header on every notification to LD Eval |

The same key is required on every endpoint of `LD_Eval_Event` and on `/admin/*` of `LD_Connect_Event`. The GitHub and Taiga webhooks keep using their own signatures. Do not publish `/admin/*` of LD Connect or LD Eval through the reverse proxy.

### Student data encryption

Student names and usernames are stored in PostgreSQL encrypted with AES-256-GCM and a random IV per value. The key is `DATABASE_ENCRYPTION_KEY` in the root `.env` (`openssl rand -base64 32`). If the key is lost, the data cannot be recovered.

To upgrade a database encrypted with the previous format (AES-CBC with a static IV):

1. If `scripts/ld-watchdog.sh` is in the crontab, comment its lines with `crontab -e`: otherwise it starts Tomcat again within five minutes. Back up PostgreSQL with `scripts/ld-backup.sh`, then run `docker compose stop tomcat`. Never start the previous WAR with the new key: it would read the names as empty and could save them that way.
2. In `.env`, rename `DATABASE_ENCRYPTION_KEY` to `DATABASE_ENCRYPTION_LEGACY_KEY` and `DATABASE_ENCRYPTION_INITVECTOR` to `DATABASE_ENCRYPTION_LEGACY_INITVECTOR`, keeping their values. Delete `DATABASE_ENCRYPTION_ALGORITHM`. Add a new `DATABASE_ENCRYPTION_KEY`.
3. Replace the WAR with the new one and run `docker compose up -d tomcat`. All the values are re-encrypted at startup in one transaction. If one cannot be decrypted, nothing changes and the application does not start.
4. When the log shows `Re-encrypted N student values`, delete the two `DATABASE_ENCRYPTION_LEGACY_*` variables, run `docker compose up -d tomcat` again and restore the crontab.

Backups made before the upgrade are still encrypted with the old key.

### General

- **Never** commit the `.env` file to Git
- Use `.env.template` as a reference to create your local `.env`
- Tokens and passwords should be regenerated in production
- MongoDB and PostgreSQL are only accessible from `127.0.0.1` (localhost)
- Learning Dashboard CORS is restricted to `LD_CORS_ALLOWED_ORIGINS`; do not use `*` with credentials enabled.

## 📝 Notes for the Next Person

1. **Ngrok URLs**: Ngrok tunnels change every time ngrok is restarted. Update `NGROK_LD_URL` and `NGROK_LDCONNECT_URL` in the `.env` when necessary.

2. **University Taiga servers**: If the URL of a subject's Taiga changes, update `taiga_api_url` and `taiga_auth_url` of that subject in `LD_Connect_Event/config_files/credentials_config.json`.

3. **Git Submodules**: The repositories inside learning-dashboard-infrastructure (LD-learning-dashboard, ld_admintool, etc.) are independent repositories. You can commit and push in each one separately.

4. **Rebuilding containers**: If you change Python or Java code, you need to rebuild the corresponding container with `docker compose build <service>`.

5. **Database**: PostgreSQL and MongoDB data is stored in Docker volumes. It persists even if you restart the containers.

6. **Gitflow**: Follow the Gitflow branching model for new features and bug fixes. Create feature branches from `develop` and merge back when done. Then create a release branch from `develop` and merge into `main` for production releases.

## Authors
Please check the [AUTHORS.md](AUTHORS.md) file for a complete list of contributors to the Learning Dashboard project.
