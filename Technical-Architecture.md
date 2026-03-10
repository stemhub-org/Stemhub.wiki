# Technical Architecture

This page documents the current StemHub technical architecture across web app, DAW plugin, backend API, database, cloud storage, and local caching.

## 1. Stack Summary

| Layer | Current implementation |
|---|---|
| Web frontend | Next.js (App Router) + React + TypeScript |
| DAW plugin | C++ JUCE plugin (editor + processor + background jobs) |
| API backend | FastAPI (Python, async SQLAlchemy) |
| Database | PostgreSQL |
| Artifact storage | `StorageService` abstraction: `localfs` or Google Cloud Storage |
| Authentication | JWT + HttpOnly cookie (`access_token`) + Google OAuth callback |
| Deployment | Docker Compose locally, CI/CD with GitHub Actions |

## 2. Full Project Architecture (Mermaid)

```mermaid
flowchart TB
  %% =========================
  %% Client layer
  %% =========================
  subgraph CLIENT[Client Layer]
    subgraph WEB[Web Platform]
      BROWSER[Browser]
      NEXT[Next.js frontend\napp/* + components/*]
      AF[authFetch wrapper\ncredentials include]
      BROWSER --> NEXT --> AF
    end

    subgraph DAW[DAW Plugin Runtime]
      HOST[FL Studio or Ableton host]
      EDITOR[PluginEditor UI]
      PROC[PluginProcessor orchestration]
      JOBS[BackgroundJobCoordinator\nThreadPool jobs]
      API[ApiClient + VersionControlService]
      BUNDLER[SnapshotBundler]

      HOST --> EDITOR --> PROC
      PROC --> JOBS --> API
      PROC --> BUNDLER
    end
  end

  %% =========================
  %% Local machine state
  %% =========================
  subgraph LOCAL[Local Plugin Filesystem State]
    SESSION[(Session cache file)\nuserApplicationData/Stemhub/session.json]
    RESTORE[(Restore cache)\nuserApplicationData/Stemhub/restore-cache/*]
    TEMP[(Temp snapshot bundle)\ntemp/stemhub-snapshots/*.zip]
    PROJECT[(Local DAW project folder)\n.flp/.als + audio assets]
  end

  PROC <--> SESSION
  BUNDLER --> PROJECT
  BUNDLER --> TEMP
  API --> RESTORE

  %% =========================
  %% Backend layer
  %% =========================
  subgraph BACKEND[Backend API Layer - FastAPI]
    APP[FastAPI app\nCORS + migration check]
    AUTH[Auth router\n/auth/* + OAuth callback]
    PRJ[Projects router\n/projects/*]
    BR[Branches router\n/projects/:projectId/branches/*]
    VER[Versions router\n/branches/:branchId/versions/*]
    FILES[Files router\n/versions/:versionId/artifact]
    COLLAB[Collaborators router]
    STATS[Stats router]
    STORAGE[StorageService abstraction\nlocalfs or gcs]

    APP --> AUTH
    APP --> PRJ
    APP --> BR
    APP --> VER
    APP --> FILES
    APP --> COLLAB
    APP --> STATS
    FILES --> STORAGE
    PRJ --> STORAGE
  end

  %% =========================
  %% Data layer
  %% =========================
  subgraph DATA[Data Layer]
    DB[(PostgreSQL)]
    subgraph OBJ[Artifact Storage]
      LOCALFS[(localfs root)\nbackend/data/artifacts\nor STEMHUB_ARTIFACTS_ROOT]
      GCS[(Google Cloud Storage bucket)\ngcs://bucket/...]
    end
  end

  AUTH <--> DB
  PRJ <--> DB
  BR <--> DB
  VER <--> DB
  COLLAB <--> DB
  STATS <--> DB

  STORAGE --> LOCALFS
  STORAGE --> GCS

  %% =========================
  %% API communication
  %% =========================
  AF <--> APP
  API <--> APP
```

## 3. Runtime Responsibilities

### Frontend (Next.js)
- Renders dashboard, project, branch, and settings views.
- Calls backend via `authFetch` with `credentials: include` for cookie session auth.
- Main routes in `frontend/app/*` and shared API helper in `frontend/lib/api.ts`.

### DAW Plugin (JUCE)
- `PluginEditor` handles user interactions.
- `PluginProcessor` owns session/project state and dispatches async operations.
- `BackgroundJobCoordinator` executes network jobs off the audio/UI thread.
- `ApiClient` and `VersionControlService` call REST endpoints for auth/project/version actions.
- `SnapshotBundler` packages DAW project + selected assets into a zip manifest before push.

### Backend (FastAPI)
- Routing split by domain: auth, projects, branches, versions, files, collaborators, stats.
- Startup enforces migration state (`check_migrations_async`) to avoid schema drift.
- `StorageService` abstracts artifact persistence behind `localfs` or `gcs` provider.

### Database and Storage
- PostgreSQL stores users, projects, collaborators, branches, versions, and metadata.
- Version artifacts are stored in object storage path format:
  - `projects/{project_id}/branches/{branch_id}/versions/{version_id}/snapshot/{filename}`
- Project audio preview files are stored under `projects/{project_id}/preview/*`.

## 4. Local Cache and Filesystem Layout

Plugin cache and temp data used by runtime flows:

```text
userApplicationData/Stemhub/session.json
  - access_token
  - last_project_id

userApplicationData/Stemhub/restore-cache/{projectId}/{branchId}/
  - version-<shortVersion>.zip
  - extracted snapshot folder (manifest.json + restored project files)

temp/stemhub-snapshots/
  - manifest_<uuid>.json
  - snapshot_<uuid>.zip
```

Backend local artifact storage (when provider is `localfs`):

```text
backend/data/artifacts/
# or STEMHUB_ARTIFACTS_ROOT override
```

## 5. Push/Pull Data Path (Mermaid Sequence)

```mermaid
sequenceDiagram
  autonumber
  participant U as Producer
  participant E as PluginEditor
  participant P as PluginProcessor
  participant SB as SnapshotBundler
  participant API as FastAPI
  participant DB as PostgreSQL
  participant ST as StorageService (localfs/gcs)
  participant OS as Object storage

  U->>E: Click Push version
  E->>P: requestPushVersion(commitMessage, sourceDaw)
  P->>SB: bundleProject(projectRoot, sourceProjectFile)
  SB-->>P: snapshot_<uuid>.zip + manifest

  P->>API: POST /branches/{branchId}/versions
  API->>DB: Insert version metadata
  DB-->>API: version_id
  API-->>P: version_id

  P->>API: POST /versions/{version_id}/artifact (binary)
  API->>ST: store_version_artifact(...)
  ST->>OS: Write artifact path
  OS-->>ST: stored path + size + checksum
  ST-->>API: stored artifact metadata
  API->>DB: Update version artifact fields
  API-->>P: upload success

  P->>API: GET /branches/{branchId}/versions
  API->>DB: Read branch history
  API-->>P: version summaries

  Note over P,E: UI refreshes and project/version context is updated

  U->>E: Pull latest (refresh or restore)
  E->>P: requestRestoreVersion(versionId)
  P->>API: GET /versions/{version_id}/artifact
  API->>ST: resolve_artifact_path(...)
  ST->>OS: Read artifact
  API-->>P: zipped snapshot stream
  P->>P: Extract into restore-cache and select restored project file
```

## 6. Key Operational Notes

- API auth accepts token in this order: query param, HttpOnly cookie, then `Authorization` header.
- CORS allows frontend origin from `FRONTEND_URL` (default `http://localhost:3000`).
- Storage provider selected by `STEMHUB_STORAGE_PROVIDER` (`localfs` default, `gcs` optional).
- Plugin startup can reuse `session.json` token and last project id for faster resume.
- Push flow includes snapshot manifest metadata to improve restore fidelity.

## 7. Evolution Targets

- Add Redis for cache/queue if high concurrency or long-running tasks grow.
- Add background workers for heavy artifact processing and preview generation.
- Split monolithic plugin processor orchestration further into dedicated domain services.
- Introduce observability stack (structured logs, tracing, metrics dashboards) across plugin and backend.
