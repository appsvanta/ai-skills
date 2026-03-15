---
name: backend-scaffold
description: Scaffolds a production-ready full-stack monorepo — TypeScript backend (Hono, Drizzle ORM, PostgreSQL/pgvector, Redis, BullMQ) + React frontend (Mantine 8, React Query 5, Zustand, React Router 7). Use this skill whenever the user wants to start a new full-stack project, bootstrap a new application, scaffold a TypeScript/Node.js API with a React admin frontend, set up a new monorepo with backend+frontend, or says things like "create a new project", "scaffold my app", "start a new backend", "new fullstack project", "bootstrap a project". Always trigger this skill when starting a fresh project — it provides a battle-tested foundation with passwordless auth, file uploads, push notifications, background job queues, OpenAPI docs, and an MCP server example built in.
---

# Backend Scaffold Skill

Creates a complete full-stack monorepo from scratch, modelled after a production-grade architecture.

**What gets scaffolded:**
- TypeScript backend: Hono, Drizzle ORM, PostgreSQL (pgvector), Redis, BullMQ
- React frontend: Mantine 8, React Query 5, Zustand, React Router 7
- Clean architecture: `UseCase → Result → RequestContext` pattern
- Auth: anonymous + passwordless email login with Redis sessions
- Background jobs: push notifications, email, scheduled notifications
- File uploads: base64 to object storage
- OpenAPI docs at `/doc`, Bull Board at `/bull-board`, MCP server at `/mcp/example-server`
- Docker Compose for local dev (PostgreSQL + Redis)
- `specs/` and `marketing/` folders for project planning
- `.env.example` with all required variables documented

---

## Step 1: Gather project info

Before writing any code, ask the user:
1. **Project name** (kebab-case, e.g. `my-app`) — used for package names, docker names
2. **Project description** — one sentence about what this app does (for README + package.json)
3. **Server port** — default `4111` (ask if they want different)

Wait for the response before proceeding.

---

## Step 2: Read all reference files

Read these files in order — they contain all code templates:

1. `references/root-config.md` — Root package.json, tsconfig, biome.json, .gitignore, docker-compose.yml (dev), drizzle.config.ts
2. `references/backend-core.md` — Core framework: UseCase, Result, RequestContext, RouteHandler, RouteRegisterer, AppError, ResponseCode, Tracer, TracedJob, UseCaseRaw, core.ts; plus MCPServer, ToolBase; logger.ts, app.ts, main.ts
3. `references/backend-db.md` — db.ts, columns-helpers.ts, db-utils.ts, schema.ts (7 tables + relations), data models (7 files), DAOs (7 files), dao-factory.ts
4. `references/backend-services.md` — config.ts, redis-client.ts, email-client.ts, SessionManager, TokenManager, EmailService, KeyValueService, service-factory.ts, middleware, request-context-helper.ts, TokenHelper, FileHelper; utils: jwt-utils, string-utils, zod-utils, currency-utils, date-utils (full date-fns + timezone), error-utils, diff-utils, file-utils, text-utils, record-utils, instructions-utils, swagger-utils, slugify
5. `references/backend-mq.md` — queue-names.ts, send-email-queue, send-push-notification-queue, scheduled-notifications-queue, send-push-notification-worker, scheduled-notifications-worker, worker.ts, create-board.ts
6. `references/backend-usecases.md` — router-v1.ts; auth (anonymous, login, verify, convert, me); health; users (update-profile, update-notification-settings); files (upload); notifications (list, read, read-all, unread-count, send-push-notification, process-scheduled); push-tokens (register, unregister)
7. `references/frontend-scaffold.md` — All frontend files: package.json, tsconfig, vite.config, index.html, main.tsx, App.tsx, theme.ts, axios service, routes, layout, store

---

## Step 3: Write all files

Substitute these placeholders throughout all files:
- `{{PROJECT_NAME}}` → project name in kebab-case (e.g. `my-app`)
- `{{PROJECT_DESCRIPTION}}` → the project description
- `{{PORT}}` → server port (default `4111`)
- `{{DOCKER_PORT}}` → docker external port (default port + 1, e.g. `4112` if port is `4111`, but typically `4001`)

**Code style (Biome):** tabs for indentation, single quotes, no semicolons (unless ASI-hazardous).

Write files in this exact order to avoid import issues:

### Root level
```
package.json
tsconfig.base.json
biome.json
.gitignore
docker-compose.dev.yml        ← dev only: PostgreSQL on 6137, Redis on 6445
docker-compose.yml            ← production: app + network
.env.example
specs/.gitkeep
marketing/.gitkeep
```

### Backend: `apps/backend/`
```
package.json
tsconfig.json
drizzle.config.ts

src/core/ResponseCode.ts
src/core/AppError.ts
src/core/Result.ts
src/core/UseCase.ts
src/core/UseCaseRaw.ts
src/core/RequestContext.ts
src/core/RouteHandler.ts
src/core/RouteRegisterer.ts
src/core/Tracer.ts
src/core/TracedJob.ts
src/core/core.ts
src/core/mcp/MCPServer.ts
src/core/mcp/ToolBase.ts

src/logger.ts

src/config/config.ts

src/clients/redis-client.ts
src/clients/email-client.ts

src/db/db-utils.ts
src/db/columns-helpers.ts
src/db/db.ts
src/db/data-models/common.ts
src/db/data-models/users.ts
src/db/data-models/user-auth.ts
src/db/data-models/token.ts
src/db/data-models/files.ts
src/db/data-models/push-tokens.ts
src/db/data-models/notifications.ts
src/db/data-models/key-value-store.ts
src/db/schema.ts
src/db/dao/UserDao.ts
src/db/dao/UserAuthDao.ts
src/db/dao/TokenDao.ts
src/db/dao/FileDao.ts
src/db/dao/PushTokensDao.ts
src/db/dao/NotificationsDao.ts
src/db/dao/KeyValueDao.ts
src/db/dao-factory.ts

src/services/SessionManager.ts
src/services/TokenManager.ts
src/services/EmailService.ts
src/services/KeyValueService.ts
src/services/service-factory.ts

src/middlewares/create-request-context.ts

src/helpers/request-context-helper.ts
src/helpers/TokenHelper.ts
src/helpers/FileHelper.ts

src/utils/jwt-utils.ts
src/utils/string-utils.ts
src/utils/zod-utils.ts
src/utils/currency-utils.ts
src/utils/date-utils.ts
src/utils/error-utils.ts
src/utils/diff-utils.ts
src/utils/file-utils.ts
src/utils/text-utils.ts
src/utils/record-utils.ts
src/utils/instructions-utils.ts
src/utils/swagger-utils.ts
src/utils/slugify.ts

src/mq/queues/queue-names.ts
src/mq/queues/send-email/send-email-msg.ts
src/mq/queues/send-email/send-email-queue.ts
src/mq/queues/send-push-notification/send-push-notification-msg.ts
src/mq/queues/send-push-notification/send-push-notification-queue.ts
src/mq/queues/scheduled-notifications/scheduled-notifications-msg.ts
src/mq/queues/scheduled-notifications/scheduled-notifications-queue.ts
src/mq/workers/send-push-notification-worker.ts
src/mq/workers/scheduled-notifications-worker.ts
src/mq/workers/worker.ts
src/mq/create-board.ts

src/mcp/math-example/tools/AddNumbersTool.ts
src/mcp/math-example/tools/GreetingTool.ts
src/mcp/math-example/mcp-server-example.ts

src/use-cases/health/healthz/use-case.ts
src/use-cases/health/routes.ts
src/use-cases/auth/anonymous/schema.ts
src/use-cases/auth/anonymous/use-case.ts
src/use-cases/auth/login/schema.ts
src/use-cases/auth/login/use-case.ts
src/use-cases/auth/verify/schema.ts
src/use-cases/auth/verify/use-case.ts
src/use-cases/auth/convert/schema.ts
src/use-cases/auth/convert/use-case.ts
src/use-cases/auth/me/schema.ts
src/use-cases/auth/me/use-case.ts
src/use-cases/auth/routes.ts
src/use-cases/users/update-profile/schema.ts
src/use-cases/users/update-profile/use-case.ts
src/use-cases/users/update-notification-settings/schema.ts
src/use-cases/users/update-notification-settings/use-case.ts
src/use-cases/users/routes.ts
src/use-cases/files/upload/use-case.ts
src/use-cases/files/routes.ts
src/use-cases/notifications/list/schema.ts
src/use-cases/notifications/list/use-case.ts
src/use-cases/notifications/read/schema.ts
src/use-cases/notifications/read/use-case.ts
src/use-cases/notifications/read-all/schema.ts
src/use-cases/notifications/read-all/use-case.ts
src/use-cases/notifications/unread-count/schema.ts
src/use-cases/notifications/unread-count/use-case.ts
src/use-cases/notifications/send-push-notification/schema.ts
src/use-cases/notifications/send-push-notification/use-case.ts
src/use-cases/notifications/process-scheduled/schema.ts
src/use-cases/notifications/process-scheduled/use-case.ts
src/use-cases/notifications/routes.ts
src/use-cases/push-tokens/register/schema.ts
src/use-cases/push-tokens/register/use-case.ts
src/use-cases/push-tokens/unregister/schema.ts
src/use-cases/push-tokens/unregister/use-case.ts
src/use-cases/push-tokens/routes.ts
src/use-cases/router-v1.ts

src/app.ts
src/main.ts
```

### Frontend: `apps/frontend/`
```
package.json
tsconfig.json
tsconfig.app.json
tsconfig.node.json
vite.config.ts
postcss.config.cjs
index.html
src/main.tsx
src/App.tsx
src/theme.ts
src/services/axios.ts
src/routes/AppRoutes.tsx
src/layout/DashboardLayout.tsx
src/store/userStore.ts
src/components/.gitkeep
src/features/.gitkeep
src/pages/.gitkeep
```

---

## Step 4: Tell the user what to do next

After writing all files:

```
✅ Project scaffolded! Here's how to get started:

1. Copy environment file:
   cp .env.example apps/backend/env/.env.dev
   Then fill in:
   - PG_DATABASE_URL=postgres://postgres:password@localhost:6137/{{PROJECT_NAME}}
   - REDIS_HOST=localhost
   - REDIS_PORT=6445
   - REDIS_PASSWORD=your-password
   - RESEND_EMAIL_API_KEY=re_... (get from resend.com)
   - JWT_BUSINESS_TOKEN_SECRET=any-random-secret-32-chars+

2. Start local infrastructure:
   docker compose -f docker-compose.dev.yml up -d

3. Install dependencies:
   npm install

4. Run database migrations:
   cd apps/backend && npm run db:migrate && cd ../..

5. Start development:
   npm run dev

Available at:
  Backend:   http://localhost:{{PORT}}
  API Docs:  http://localhost:{{PORT}}/doc
  Bull Board: http://localhost:{{PORT}}/bull-board
  MCP Server: http://localhost:{{PORT}}/mcp/example-server
  Frontend:  http://localhost:5173

Adding new features → see CLAUDE.md for the pattern.
```
