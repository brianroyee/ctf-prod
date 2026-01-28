# CTF Platform Architecture Plan

## Overview
A full-stack CTF (Capture The Flag) platform similar to CTFd, built with Next.js for ease of use, maintainability, and flexibility.

## Tech Stack

| Layer | Technology |
|-------|------------|
| Frontend | Next.js 14+ (App Router), TypeScript, Tailwind CSS, shadcn/ui |
| Backend | Next.js API Routes / Route Handlers |
| Database | PostgreSQL with Prisma ORM |
| Authentication | NextAuth.js |
| Docker Management | Dockerode (for challenge containers) |
| State Management | Zustand / React Query |
| File Storage | Local filesystem or S3-compatible |

## Core Features

### User Management
- Individual user accounts
- Team support (create/join teams)
- Role-based access (admin, user)
- User profiles and statistics

### Challenge System
- Multiple challenge categories (Web, Crypto, Pwn, Reverse, Forensics, Misc, etc.)
- Static flags (string matching)
- Dynamic flags (per-team or per-user unique flags)
- Docker-based challenges with container orchestration
- Challenge files/downloads
- Hints with point penalties
- Challenge difficulty levels

### Scoring & Leaderboard
- Dynamic scoring (points decrease as more solves occur)
- Static scoring (fixed points)
- First blood bonuses
- Individual and team leaderboards
- Real-time scoreboard updates

### Admin Panel
- Challenge CRUD operations
- User/team management
- Submission monitoring
- Configuration settings
- Deployment management for Docker challenges
- Export/import challenges

### Flag Checking System
- Exact match validation
- Case-insensitive matching (configurable)
- Regex pattern matching
- Custom validation scripts
- Rate limiting on submissions
- Anti-bruteforce protection

## System Architecture

```mermaid
graph TB
    subgraph Client
        U[User Browser]
        A[Admin Browser]
    end

    subgraph Next.js Application
        subgraph Frontend
            P[Public Pages<br/>- Landing<br/>- Challenges<br/>- Scoreboard<br/>- Profile]
            D[Dashboard Pages<br/>- Admin Panel<br/>- Team Management]
        end

        subgraph API Layer
            API[API Routes<br/>/api/*]
            AUTH[Authentication<br/>NextAuth.js]
        end

        subgraph Services
            CS[Challenge Service]
            FS[Flag Service]
            SS[Score Service]
            TS[Team Service]
            DS[Docker Service]
        end
    end

    subgraph Data Layer
        DB[(PostgreSQL)]
        FS3[File Storage]
        DK[Docker Daemon]
    end

    U --> P
    A --> D
    P --> API
    D --> API
    API --> AUTH
    API --> CS
    API --> FS
    API --> SS
    API --> TS
    API --> DS
    CS --> DB
    FS --> DB
    SS --> DB
    TS --> DB
    CS --> FS3
    DS --> DK
```

## Database Schema

```mermaid
erDiagram
    USER ||--o{ TEAM_MEMBER : belongs_to
    USER ||--o{ SUBMISSION : makes
    USER ||--o{ SOLVE : achieves
    TEAM ||--o{ TEAM_MEMBER : has
    TEAM ||--o{ SUBMISSION : makes
    TEAM ||--o{ SOLVE : achieves
    CHALLENGE ||--o{ SUBMISSION : receives
    CHALLENGE ||--o{ SOLVE : completed_by
    CHALLENGE ||--o{ CHALLENGE_FILE : has
    CHALLENGE ||--o{ HINT : has
    CATEGORY ||--o{ CHALLENGE : contains

    USER {
        string id PK
        string username UK
        string email UK
        string password_hash
        boolean is_admin
        string team_id FK
        datetime created_at
        datetime updated_at
    }

    TEAM {
        string id PK
        string name UK
        string invite_code
        string captain_id FK
        int score
        datetime created_at
    }

    TEAM_MEMBER {
        string id PK
        string team_id FK
        string user_id FK
        datetime joined_at
    }

    CATEGORY {
        string id PK
        string name UK
        string description
        string icon
        int sort_order
    }

    CHALLENGE {
        string id PK
        string title
        string description
        string category_id FK
        int points
        string flag
        boolean is_dynamic_flag
        string flag_script
        string difficulty
        boolean is_visible
        boolean is_docker
        string docker_image
        int docker_port
        int max_attempts
        int solves_count
        datetime created_at
    }

    CHALLENGE_FILE {
        string id PK
        string challenge_id FK
        string filename
        string filepath
        int filesize
    }

    HINT {
        string id PK
        string challenge_id FK
        string content
        int cost
        int order
    }

    SUBMISSION {
        string id PK
        string user_id FK
        string team_id FK
        string challenge_id FK
        string submitted_flag
        boolean is_correct
        datetime submitted_at
    }

    SOLVE {
        string id PK
        string user_id FK
        string team_id FK
        string challenge_id FK
        int points_awarded
        datetime solved_at
    }

    UNLOCKED_HINT {
        string id PK
        string user_id FK
        string team_id FK
        string hint_id FK
        datetime unlocked_at
    }

    CONTAINER {
        string id PK
        string challenge_id FK
        string user_id FK
        string container_id
        string port_mapping
        datetime expires_at
        datetime created_at
    }

    CONFIGURATION {
        string key PK
        string value
        string description
    }
```

## Project Structure

```
ctf-platform/
├── app/                          # Next.js App Router
│   ├── (auth)/                   # Auth group
│   │   ├── login/
│   │   └── register/
│   ├── (dashboard)/              # Dashboard group
│   │   ├── admin/                # Admin panel
│   │   │   ├── challenges/
│   │   │   ├── users/
│   │   │   ├── teams/
│   │   │   ├── submissions/
│   │   │   └── settings/
│   │   ├── challenges/           # User challenge views
│   │   ├── scoreboard/
│   │   ├── team/
│   │   └── profile/
│   ├── api/                      # API Routes
│   │   ├── auth/
│   │   ├── challenges/
│   │   ├── submit/
│   │   ├── scoreboard/
│   │   ├── teams/
│   │   ├── admin/
│   │   └── docker/
│   ├── layout.tsx
│   └── page.tsx                  # Landing page
├── components/                   # React Components
│   ├── ui/                       # shadcn/ui components
│   ├── challenges/               # Challenge-related components
│   ├── admin/                    # Admin panel components
│   ├── scoreboard/               # Scoreboard components
│   └── forms/                    # Form components
├── lib/                          # Utilities & Services
│   ├── prisma.ts                 # Prisma client
│   ├── auth.ts                   # Auth configuration
│   ├── docker.ts                 # Docker management
│   ├── flag-checker.ts           # Flag validation logic
│   └── scoring.ts                # Scoring algorithms
├── prisma/
│   └── schema.prisma             # Database schema
├── types/                        # TypeScript types
├── hooks/                        # Custom React hooks
├── public/                       # Static assets
├── uploads/                      # Challenge files
└── docker/                       # Challenge Docker templates
```

## Flag Checking Logic

### Flag Types
1. **Static Flag**: Fixed string match
2. **Dynamic Flag**: Generated per-team/user using a script
3. **Regex Flag**: Pattern matching
4. **Custom**: External validation via webhook/script

### Validation Flow
```
User submits flag
    ↓
Rate limit check
    ↓
Fetch challenge & user context
    ↓
Check if already solved
    ↓
Determine flag type
    ↓
Validate flag
    ↓
Record submission
    ↓
If correct: Award points, update scoreboard
```

## Admin Panel Features

### Challenge Management
- Create/Edit/Delete challenges
- Rich text editor for descriptions
- File uploads for challenge attachments
- Docker image configuration
- Flag configuration (static/dynamic)
- Hint management with point costs
- Visibility toggles

### User Management
- View all users
- Promote/demote admins
- Reset passwords
- Ban/unban users
- View user statistics

### Team Management
- View all teams
- Edit team details
- Manage team members
- Delete teams

### Submission Monitoring
- Real-time submission feed
- Filter by challenge/user/team
- View submission statistics
- Detect suspicious activity

### Settings
- CTF name and branding
- Registration settings
- Scoring configuration
- Docker configuration
- Email settings
- Backup/restore

## API Endpoints

### Public Endpoints
- `GET /api/challenges` - List visible challenges
- `GET /api/challenges/[id]` - Get challenge details
- `GET /api/scoreboard` - Get scoreboard data
- `GET /api/teams` - List public teams

### Authenticated Endpoints
- `POST /api/submit` - Submit a flag
- `GET /api/user/solves` - Get user's solves
- `POST /api/teams` - Create team
- `POST /api/teams/join` - Join team
- `POST /api/hints/unlock` - Unlock hint

### Admin Endpoints
- `CRUD /api/admin/challenges`
- `CRUD /api/admin/users`
- `CRUD /api/admin/teams`
- `GET /api/admin/submissions`
- `POST /api/admin/settings`
- `POST /api/admin/docker/deploy`
- `POST /api/admin/docker/destroy`

## Docker Challenge Support

### Container Management
- Per-user container instances
- Automatic cleanup after timeout
- Port mapping and proxying
- Resource limits (CPU, memory)
- Isolated network namespaces

### Deployment Flow
```
Admin uploads Docker image/config
    ↓
User requests challenge instance
    ↓
Platform spins up container
    ↓
User accesses via proxied URL
    ↓
Auto-cleanup after expiry or solve
```

## Implementation Phases

### Phase 1: Core Foundation
- Project setup with Next.js + Prisma
- Authentication system
- Basic user/team management
- Database schema implementation

### Phase 2: Challenge System
- Challenge CRUD for admins
- Challenge listing for users
- Static flag checking
- File uploads/downloads

### Phase 3: Scoring & Submissions
- Submission system
- Scoreboard
- Solve tracking
- Basic scoring logic

### Phase 4: Advanced Features
- Dynamic flags
- Docker challenge support
- Hints system
- Advanced admin features

### Phase 5: Polish
- UI/UX improvements
- Real-time updates (WebSocket/SSE)
- Export/import functionality
- Documentation

## Security Considerations

- Input validation on all endpoints
- Rate limiting on flag submissions
- SQL injection prevention (Prisma)
- XSS protection (React + sanitization)
- CSRF protection (NextAuth.js)
- Secure flag storage (hashed)
- Docker container isolation
- File upload restrictions
