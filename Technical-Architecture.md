## Technology Stack

### Overview

| Layer | Technology | Rationale |
|-------|------------|-----------|
| **DAW Plugin** | C++ / JUCE | Cross-platform audio plugin framework, industry standard |
| **Backend** | Python / FastAPI | High performance, async capabilities, excellent for data processing |
| **Frontend** | Next.js / TypeScript | Modern React framework with SSR, type safety |
| **Database** | PostgreSQL / Prisma | Robust relational database with excellent JSON support |
| **Object Storage** | Cloudflare R2 | S3-compatible, cost-effective, 100% renewable energy |
| **Audio Player** | WebAudio API | Native browser audio processing |
| **Auth** | JWT + OAuth 2.0 | Secure authentication with third-party provider support |

---

## System Architecture
```mermaid
flowchart TB
  subgraph Client[Client Layer]
    DAW[DAW + StemHub Plugin
    C++ / JUCE]
    WEB[StemHub Web App
    Next.js / TypeScript]
  end

  subgraph Ext[External Services]
    AUTH[Auth Provider
    OAuth2 / Auth0]
    CDN[Plugin Update CDN Server]
  end

  subgraph App[Application Layer]
    LB[Load Balancer]
    API[FastAPI Backend
    Python]
    AS[Auth Service]
    PS[Projects Service]
    CS[Collaboration Service]
    DS[Diff Engine]
    ES[Export Service]
    SM[Storage Manager
    Signed URLs]
    REDIS[Redis
    Cache / Queue / Session]
  end

  subgraph Data[Data Layer]
    DB[(PostgreSQL
    Prisma ORM)]
    R2[(Cloudflare R2
    S3 Object Storage)]
  end

  subgraph DevOps[Delivery and Runtime]
    GHA[GitHub Actions CI CD]
    STG[Development]
    PROD[Production]
  end

  DAW <-->|Plugin updates| CDN
  WEB -->|OAuth2 login| AUTH
  DAW -->|OAuth2 JWT flow| AUTH

  WEB -->|HTTPS WebSocket| LB
  DAW -->|HTTPS API commit pull push| LB
  LB --> API

  API --> AS
  API --> PS
  API --> CS
  API --> DS
  API --> ES
  API --> SM

  AS --> DB
  PS --> DB
  CS --> DB
  DS --> DB

  SM -->|issue signed URLs| WEB
  SM -->|issue signed URLs| DAW
  WEB -->|direct upload download| R2
  DAW -->|snapshot upload download| R2

  DS -->|read snapshots for diff| R2
  ES -->|write exports stems master| R2
  CS <--> REDIS

  GHA --> STG
  STG --> PROD
  PROD --> LB
  PROD --> DB
  PROD --> R2
```
---

## Data Models

### Core Entities
```mermaid
erDiagram
	direction LR
	USER {
		uuid id PK ""  
		string email UK ""  
		string username UK ""  
		string password_hash  ""  
		string avatar_url  ""  
		datetime created_at  ""  
	}

	PROJECT {
		uuid id PK ""  
		uuid owner_id FK ""  
		string name  ""  
		string description  ""  
		string category  "e.g. Techno, Jazz"  
		boolean is_public  ""  
		datetime created_at  ""  
	}

	COLLABORATOR {
		uuid project_id FK ""  
		uuid user_id FK ""  
		string role  "Admin, Editor, Viewer"  
	}

	BRANCH {
		uuid id PK ""  
		uuid project_id FK ""  
		string name  "e.g. main, feature-fast-tempo"  
		datetime created_at  ""  
	}

	VERSION {
		uuid id PK ""  
		uuid branch_id FK ""  
		uuid parent_version_id FK "For Git-like history"  
		string commit_message  ""  
		string storage_path  ".als, .flp pointer"  
		datetime created_at  ""  
	}

	TRACK {
		uuid id PK ""  
		uuid version_id FK ""  
		string name  "e.g. Kick, Lead Synth"  
		string file_type  ".json"  
		string storage_path  ""  
	}

	USER||--o{PROJECT:"owns"
	USER||--o{COLLABORATOR:"is assigned to"
	PROJECT||--o{BRANCH:"has"
	PROJECT||--o{COLLABORATOR:"has"
	BRANCH||--o{VERSION:"contains"
	VERSION||--o{TRACK:"consists of"
```
---

| Domaine | Méthode | Route | Auth | Path params | Query params | Body (JSON) | Réponse principale | Codes HTTP (attendus) |
|---|---|---|---|---|---|---|---|---|
| Auth | `POST` | `/auth/register` | Non | - | - | `email`, `username`, `password` | Compte créé (id user + infos de base) | `201`, `400`, `409`, `422`, `500` |
| Auth | `POST` | `/auth/login` | Non | - | - | `email`, `password` | `access_token`, `refresh_token`, `token_type` | `200`, `401`, `422`, `500` |
| Projets | `GET` | `/projects` | Oui (JWT) | - | `page?`, `limit?`, `search?` (optionnel) | - | Liste paginée des projets utilisateur | `200`, `401`, `500` |
| Projets | `POST` | `/projects` | Oui (JWT) | - | - | `name`, `description?`, `category?`, `is_public?` | Projet créé | `201`, `400`, `401`, `422`, `500` |
| Projets | `GET` | `/projects/{id}` | Oui (JWT) | `id` | - | - | Détail projet (`id`, `name`, `owner`, `is_public`, `created_at`) | `200`, `401`, `403`, `404`, `500` |
| Branches | `GET` | `/projects/{id}/branches` | Oui (JWT) | `id` | - | - | Liste des branches (`main`, `feature-*`, etc.) | `200`, `401`, `403`, `404`, `500` |
| Versions | `GET` | `/branches/{id}/versions` | Oui (JWT) | `id` | `page?`, `limit?` (optionnel) | - | Historique des versions/commits de la branche | `200`, `401`, `403`, `404`, `500` |
| Versions | `POST` | `/branches/{id}/versions` | Oui (JWT) | `id` | - | `file_id`, `commit_message`, `parent_version_id?`, `metadata?` | Version/commit créé et lié à la branche | `201`, `400`, `401`, `403`, `404`, `409`, `422`, `500` |
| Fichiers | `POST` | `/files/upload-url` | Oui (JWT) | - | - | `project_id`, `filename`, `content_type` | URL signée upload + `file_id` | `200`, `400`, `401`, `403`, `404`, `422`, `500` |
| Fichiers | `GET` | `/files/download-url` | Oui (JWT) | - | `file_path` | - | URL signée download/restauration | `200`, `400`, `401`, `403`, `404`, `500` |
---

## Diff Detection Strategies

Different content types require specialized diffing approaches:

| Content Type | Strategy | Implementation |
|--------------|----------|----------------|
| **DAW Project Files** | Structural diff | Parse XML/JSON/Binary (depends on the DAW format), compare tracks, clips, routing, automation |
| **MIDI Data** | Note-by-note comparison | Parse MIDI events, compare timing and velocity |
| **Plugin States** | Parameter-level diff | Extract parameter values, compute changes |


---

## Sync Protocol

### Plugin ↔ Cloud Communication

```
┌─────────────┐                           ┌──────────────┐
│ JUCE Plugin │                           │   Backend    │
└─────────────┘                           └──────────────┘
       │                                          │
       │  1. Check for updates                    │
       │─────────────────────────────────────────>│
       │                                          │
       │  2. Return latest commit hash + metadata │
       │<─────────────────────────────────────────│
       │                                          │
       │  3. Request snapshot (if different)      │
       │─────────────────────────────────────────>│
       │                                          │
       │  4. Stream snapshot from R2              │
       │<─────────────────────────────────────────│
       │                                          │
       │  5. Apply changes locally                │
       │  [User works offline]                    │
       │                                          │
       │  6. Commit changes                       │
       │─────────────────────────────────────────>│
       │                                          │
       │  7. Upload snapshot to R2                │
       │─────────────────────────────────────────>│
       │                                          │
       │  8. Confirm commit created               │
       │<─────────────────────────────────────────│
```

---

## Storage Strategy

### Cloudflare R2 Structure

```
stemhub-storage/
├── projects/
│   ├── {project_id}/
│   │   ├── commits/
│   │   │   ├── {commit_id}.zip
│   │   │   └── {commit_id}.metadata.json
│   │   ├── exports/
│   │   │   ├── stems-{commit_id}.zip
│   │   │   └── master-{commit_id}.wav
│   │   └── cache/
│   │       └── waveforms/
│   │           └── {track_id}.png
```

### Storage Optimization

- **Deduplication**: Identical audio files stored once, referenced multiple times
- **Compression**: DAW projects compressed with gzip
- **Incremental snapshots**: Store deltas between commits when possible
- **Intelligent caching**: LRU cache on plugin side, CDN cache on web side

---

## Deployment Architecture

See [Deployment & Resilience](Deployment-&-Resilience) for detailed information on:
- CI/CD pipelines
- Database migration strategies
- Backup and recovery procedures
- SPOF mitigation
- Degraded mode operation

---

[← Back: Features & Capabilities](Features-Capabilities) | [Next: Competitive Analysis →](Competitive-Analysis)
