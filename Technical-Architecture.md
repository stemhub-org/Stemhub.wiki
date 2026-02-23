# Technical Architecture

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

```
┌─────────────────────────────────────────────────────────────────┐
│                         CLIENT LAYER                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌──────────────────┐              ┌──────────────────┐         │
│  │  JUCE Plugin     │              │  Next.js Web App │         │
│  │  (DAW)           │              │  (Browser)       │         │
│  │                  │              │                  │         │
│  │  • Commit UI     │              │  • Dashboard     │         │
│  │  • Sync Engine   │              │  • Audio Player  │         │
│  │  • Local Cache   │              │  • Collaboration │         │
│  └──────────────────┘              └──────────────────┘         │
│           │                                  │                  │
└───────────┼──────────────────────────────────┼──────────────────┘
            │                                  │
            │         ┌────────────────────────┘
            │         │
            ▼         ▼
┌─────────────────────────────────────────────────────────────────┐
│                      APPLICATION LAYER                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │              FastAPI Backend (Python)                     │   │
│  │                                                            │   │
│  │  ┌────────────┐  ┌────────────┐  ┌──────────────────┐   │   │
│  │  │   Auth     │  │  Projects  │  │   Collaboration  │   │   │
│  │  │  Service   │  │  Service   │  │     Service      │   │   │
│  │  └────────────┘  └────────────┘  └──────────────────┘   │   │
│  │                                                            │   │
│  │  ┌────────────┐  ┌────────────┐  ┌──────────────────┐   │   │
│  │  │   Diff     │  │   Export   │  │    Storage       │   │   │
│  │  │  Engine    │  │  Service   │  │    Manager       │   │   │
│  │  └────────────┘  └────────────┘  └──────────────────┘   │   │
│  └──────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
            │                                  │
            ▼                                  ▼
┌──────────────────────┐          ┌────────────────────────┐
│   PostgreSQL         │          │  Cloudflare R2         │
│   (Prisma ORM)       │          │  (Object Storage)      │
│                      │          │                        │
│  • Projects          │          │  • Audio Files         │
│  • Commits           │          │  • DAW Projects        │
│  • Users             │          │  • Exports             │
│  • Collaborations    │          │  • Snapshots           │
└──────────────────────┘          └────────────────────────┘
```

---

## Data Models

### Core Entities

```typescript
// User
{
  id: string
  email: string
  username: string
  profile: {
    displayName: string
    bio: string
    skills: string[]
    genres: string[]
  }
  projects: Project[]
}

// Project
{
  id: string
  name: string
  ownerId: string
  branches: Branch[]
  collaborators: Collaborator[]
  isPublic: boolean
  license: string
}

// Branch
{
  id: string
  name: string
  projectId: string
  commits: Commit[]
  headCommitId: string
}

// Commit
{
  id: string
  message: string
  branchId: string
  authorId: string
  timestamp: DateTime
  parentCommitId: string
  snapshotUrl: string // Cloudflare R2 URL
  metadata: {
    daw: string
    tracks: number
    duration: number
  }
}
```

---

## Diff Detection Strategies

Different content types require specialized diffing approaches:

| Content Type | Strategy | Implementation |
|--------------|----------|----------------|
| **DAW Project Files** | Structural diff | Parse XML/JSON, compare tracks, clips, routing, automation |
| **Audio Files** | Binary delta + fingerprint | Waveform analysis, perceptual hashing |
| **MIDI Data** | Note-by-note comparison | Parse MIDI events, compare timing and velocity |
| **Plugin States** | Parameter-level diff | Extract parameter values, compute changes |

### Example: Ableton Live `.als` Diff

```python
# Simplified example
def diff_ableton_project(commit_a, commit_b):
    """
    Compare two Ableton Live .als files
    """
    # Parse gzipped XML
    project_a = parse_als(commit_a.snapshot)
    project_b = parse_als(commit_b.snapshot)
    
    changes = {
        'tracks_added': [],
        'tracks_removed': [],
        'tracks_modified': [],
        'clips_changed': [],
        'plugins_changed': [],
        'automation_changed': []
    }
    
    # Track-level comparison
    tracks_a = {t.id: t for t in project_a.tracks}
    tracks_b = {t.id: t for t in project_b.tracks}
    
    # Detect additions/removals
    changes['tracks_added'] = [t for tid, t in tracks_b.items() 
                                if tid not in tracks_a]
    changes['tracks_removed'] = [t for tid, t in tracks_a.items() 
                                  if tid not in tracks_b]
    
    # Detect modifications
    for tid in tracks_a.keys() & tracks_b.keys():
        if tracks_a[tid] != tracks_b[tid]:
            changes['tracks_modified'].append({
                'track_id': tid,
                'changes': deep_diff(tracks_a[tid], tracks_b[tid])
            })
    
    return changes
```

---

## Sync Protocol

### Plugin ↔ Cloud Communication

```
┌─────────────┐                           ┌──────────────┐
│ JUCE Plugin │                           │   Backend    │
└─────────────┘                           └──────────────┘
       │                                          │
       │  1. Check for updates                   │
       │─────────────────────────────────────────>│
       │                                          │
       │  2. Return latest commit hash + metadata│
       │<─────────────────────────────────────────│
       │                                          │
       │  3. Request snapshot (if different)     │
       │─────────────────────────────────────────>│
       │                                          │
       │  4. Stream snapshot from R2             │
       │<─────────────────────────────────────────│
       │                                          │
       │  5. Apply changes locally               │
       │  [User works offline]                   │
       │                                          │
       │  6. Commit changes                      │
       │─────────────────────────────────────────>│
       │                                          │
       │  7. Upload snapshot to R2               │
       │─────────────────────────────────────────>│
       │                                          │
       │  8. Confirm commit created              │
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
