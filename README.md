# Prostuti Backend Service

Standalone TypeScript + Express.js + Prisma REST API for the **[Prostuti](https://github.com/Al-mizan/Prostuti)** BCS Exam Preparation Platform.

---

## 1. Tech Stack

- **Runtime**: Node.js 22+ (ESM)
- **Language**: TypeScript ^5.9
- **Framework**: Express.js ^5.2
- **ORM**: Prisma ^7.10 with `@prisma/adapter-pg`
- **Database**: PostgreSQL (Neon Serverless)
- **Cache & Rate Limiting**: `@upstash/redis` (`^1.39.0`) REST primary → TCP/TLS `redis` (`^4.7.0`) secondary (initialized when Upstash REST is not configured) → in-memory `Map` fallback (`src/app/lib/redis.ts`)
- **Auth**: Passport.js + `passport-jwt` + `passport-google-oauth20` + bcrypt (cost: 10)
- **Validation**: Zod ^4.6
- **Multipart/CSV**: In-memory streaming via `busboy` + `csv-parse` (zero Multer/Cloudinary dependencies)
- **Testing**: Vitest ^3.0 + Supertest ^7.0

---

## 2. Architecture & Modules

Domain modules live under `src/app/module/` and generally follow a 6-file convention (`<module>.constant.ts` is optional—7 of the 8 modules include all 6 files, while `modelTest/` has 5 files and omits `modelTest.constant.ts`):
- `<module>.constant.ts` *(optional)*
- `<module>.controller.ts`
- `<module>.interface.ts`
- `<module>.route.ts`
- `<module>.service.ts`
- `<module>.validation.ts`

### Implemented Modules (`8`):
1. **`auth`**: Student registration, password login, Google Sign-In verification, `X-Bootstrap-Token` admin seeding, `GET /me`.
2. **`user`**: Authenticated student profile retrieval & updates (mounted at both `/api/v1/profile` and `/api/v1/users`).
3. **`questionBank`**: Grouped BCS Preliminary exam sessions (50th down to 10th with dynamic question counts), paginated question browsing.
4. **`practice`**: 9-subject practice session generation, real-time answer feedback with explanations, session completion & scoring.
5. **`exam`**: Timed solo BCS mock exam attempts (including `modelTestId` attempt tracking/resume), atomic submission with BCS negative marking (`+1.0` correct, `-0.5` incorrect), and ranked leaderboards (`score DESC, timeTakenSeconds ASC`).
6. **`history`**: Chronological attempt summaries across practice and exam modes, derived wrong-answers review.
7. **`modelTest`**: Scheduled and live BCS model test catalog (public live/list/detail queries with computed `UPCOMING` / `LIVE` / `EXPIRED` status) plus admin CRUD at `/api/v1/model-tests` and `/api/v1/admin/model-tests`.
8. **`admin`**: In-memory streaming CSV question imports (`question-bank` and `practice-questions`), row-by-row Zod validation with rejection reporting, question CRUD with referential protection, and user role management with last-admin demotion safeguards.

### Route Overview:
| Path | Auth | Description |
| :--- | :--- | :--- |
| `GET /`, `GET /health` | Public | Health check (`uptime`, `timestamp`) |
| `/api/v1/auth` | Public / `X-Bootstrap-Token` / JWT | Register, login, Google Sign-In, bootstrap admin, `GET /me` |
| `GET /api/v1/me` | JWT | Current authenticated user |
| `/api/v1/profile`, `/api/v1/users` | JWT | Profile get/update (`GET /`, `PUT /`, `GET /profile`, `PUT /profile`) |
| `/api/v1/question-bank` | JWT | BCS sessions and paginated questions |
| `/api/v1/practice` | JWT | Start practice session, submit answers, finish session |
| `/api/v1/exam` | JWT | Start/submit exam sessions, `GET /leaderboard/:examSession` |
| `GET /api/v1/leaderboard/:examSession` | JWT | Direct alias for exam leaderboard |
| `/api/v1/history` | JWT | Attempt summaries and wrong-answers review |
| `/api/v1/model-tests` | Public (`GET`) / Admin (`POST`, `PATCH`, `DELETE`) | Live/upcoming model test (`GET /live`), list/detail, and admin mutations |
| `/api/v1/admin/model-tests` | Admin JWT | Dedicated admin CRUD for model tests |
| `/api/v1/admin` | Admin JWT | CSV bulk imports, question CRUD, user listing & role updates |

---

## 3. Getting Started

### Prerequisites:
- Node.js 22+
- `pnpm` 9+ *(CI uses pnpm 9)*
- PostgreSQL database (e.g., Neon connection string)
- Optional: Upstash Redis REST credentials or a TCP/TLS Redis server (falls back to in-memory `Map` if unavailable)

### Environment Configuration:
Create `.env` in the repository root (or copy from `.env.example`):
```env
PORT=5000
NODE_ENV=development
DATABASE_URL="postgresql://user:password@localhost:5432/prostuti?sslmode=require"
JWT_SECRET="your-jwt-secret-key-at-least-32-chars-long"
BOOTSTRAP_TOKEN="dev-bootstrap-secret-token"

# Redis Configuration (Primary: Upstash REST -> Secondary: TCP/TLS -> Fallback: in-memory Map)
# UPSTASH_REDIS_REST_URL="https://your-upstash-endpoint.upstash.io"
# UPSTASH_REDIS_REST_TOKEN="your-upstash-rest-token"
REDIS_URL="redis://localhost:6379" # Optional secondary client when Upstash REST is not set

# Google OAuth (Optional)
# GOOGLE_CLIENT_ID="your-google-client-id"
# GOOGLE_CLIENT_SECRET="your-google-client-secret"
```

### Commands:
```bash
# Install dependencies (postinstall runs prisma generate)
pnpm install

# Generate Prisma Client
pnpm run generate

# Run in development mode with auto-reload
pnpm run dev

# Typecheck
pnpm run typecheck

# Run test suite (113 tests across 11 test files)
pnpm test

# Build for production (runs prisma generate && tsup)
pnpm run build

# Start production server
pnpm start

# Seed a 15-day live model test into the database
pnpm run seed:live

# Sanitize trailing options/explanations from question texts and verify 0 violations
pnpm run sanitize:questions
```

---

## 4. API Response Envelope

All API endpoints strictly return standardized JSON responses:

### Success Response:
```json
{
  "success": true,
  "message": "Human-readable status message",
  "data": { ... },
  "meta": {
    "page": 0,
    "limit": 20,
    "total": 100,
    "totalPages": 5
  }
}
```

### Error Response:
```json
{
  "success": false,
  "message": "Error description",
  "errorSources": [
    {
      "path": "email",
      "message": "Invalid email address"
    }
  ]
}
```

---

## 5. Deployment (Render)

Deployment is configured via [`render.yaml`](./render.yaml):
- **Service**: `prostuti-backend` (`type: web`, `runtime: node`, `plan: free`, `region: singapore`, `autoDeploy: true`)
- **Build Command**: `pnpm install && pnpm run generate && pnpm run build`
- **Start Command**: `pnpm run start`
- **Health Check**: `/health`
- **Pre-set Env Vars**: `NODE_ENV=production`, `PORT=10000`, `JWT_SECRET` (`generateValue: true`)
- **Dashboard-Configured Secrets (`sync: false`)**: `DATABASE_URL`, `BOOTSTRAP_TOKEN`, `UPSTASH_REDIS_REST_URL`, `UPSTASH_REDIS_REST_TOKEN`, `REDIS_URL`

---

## 6. Contributing & License

- See [CONTRIBUTING.md](./CONTRIBUTING.md) for local workflow, module conventions, and CI checks.
- Companion Android client: [Al-mizan/Prostuti](https://github.com/Al-mizan/Prostuti).
- Licensed under the [MIT License](./LICENSE).
