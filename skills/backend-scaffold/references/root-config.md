# Root Config Templates

## `package.json` (root)
```json
{
  "name": "{{PROJECT_NAME}}",
  "private": true,
  "workspaces": [
    "apps/backend",
    "apps/frontend"
  ],
  "scripts": {
    "dev:backend": "npm run dev --workspace backend",
    "dev:frontend": "npm run dev --workspace frontend",
    "dev": "npm run dev:backend & npm run dev:frontend",
    "build": "npm run build --workspaces",
    "build:backend": "npm run build --workspace backend",
    "build:frontend": "npm run build --workspace frontend",
    "start:backend": "npm run start --workspace backend",
    "start": "npm run start:backend",
    "lint": "biome lint ./apps",
    "format": "biome format ./apps --write"
  },
  "devDependencies": {
    "typescript": "^5.9.3",
    "tsx": "^4.20.6"
  }
}
```

## `tsconfig.base.json`
```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "commonjs",
    "moduleResolution": "node",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "resolveJsonModule": true,
    "declaration": true,
    "declarationMap": true,
    "sourceMap": true
  }
}
```

## `biome.json`
```json
{
  "$schema": "https://biomejs.dev/schemas/1.9.4/schema.json",
  "vcs": {
    "enabled": false,
    "clientKind": "git",
    "useIgnoreFile": false
  },
  "files": {
    "ignoreUnknown": false,
    "ignore": ["node_modules", "out", "dist", ".next"]
  },
  "formatter": {
    "enabled": true,
    "indentStyle": "tab"
  },
  "organizeImports": {
    "enabled": true
  },
  "linter": {
    "enabled": true,
    "rules": {
      "recommended": true
    }
  },
  "javascript": {
    "formatter": {
      "quoteStyle": "single",
      "semicolons": "asNeeded"
    }
  }
}
```

## `.gitignore`
```
### macOS ###
.DS_Store
.AppleDouble
.LSOverride
._*
.DocumentRevisions-V100
.fseventsd
.Spotlight-V100
.TemporaryItems
.Trashes
.VolumeIcon.icns
.com.apple.timemachine.donotpresent
*.icloud

### Node ###
logs
*.log
npm-debug.log*
yarn-debug.log*
report.[0-9]*.[0-9]*.[0-9]*.[0-9]*.json
pids
*.pid
*.seed
*.pid.lock
lib-cov
coverage
*.lcov
.nyc_output
node_modules/
jspm_packages/
web_modules/
*.tsbuildinfo
.npm
.eslintcache
.stylelintcache
*.tgz
.yarn-integrity
.env
.env.local
.env.prod
.cache
.parcel-cache
.next
out
dist
.nuxt
.serverless/
.fusebox/
.dynamodb/
.yarn/cache
.yarn/unplugged
.yarn/build-state.yml
.yarn/install-state.gz
.pnp.*
.webpack/
.svelte-kit

### VSCode ###
.vscode/*
!.vscode/settings.json
!.vscode/tasks.json
!.vscode/launch.json
!.vscode/extensions.json
.history/
*.vsix
.ionide
*.code-workspace

### Windows ###
Thumbs.db
ehthumbs.db
[Dd]esktop.ini
$RECYCLE.BIN/
*.cab
*.msi
*.msix
*.msm
*.msp
*.lnk
.turbo
output.txt
.env.cloudflare
.wrangler
```

## `docker-compose.infra.yaml` (local infra — PostgreSQL + Redis)
```yaml
services:
  {{PROJECT_NAME}}-redis:
    image: 'redis:8.2.2-alpine'
    container_name: {{PROJECT_NAME}}-redis
    environment:
      REDIS_PASSWORD: ${REDIS_PASSWORD}
    command:
      - redis-server
      - '--appendonly'
      - 'yes'
      - '--requirepass'
      - ${REDIS_PASSWORD}
      - '--protected-mode'
      - 'yes'
    ports:
      - '{{REDIS_PORT}}:6379'
    volumes:
      - '{{PROJECT_NAME}}-redis-vol:/data'
    healthcheck:
      test:
        - CMD-SHELL
        - 'redis-cli -a ${REDIS_PASSWORD} ping | grep PONG'
      interval: 10s
      timeout: 3s
      retries: 5
    restart: unless-stopped
    networks:
      - {{PROJECT_NAME}}_network

  {{PROJECT_NAME}}-db:
    image: 'pgvector/pgvector:pg18'
    container_name: {{PROJECT_NAME}}-db
    environment:
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: {{PROJECT_NAME}}
      PGDATA: /var/lib/postgresql/18/data
    ports:
      - '{{DB_PORT}}:5432'
    volumes:
      - '{{PROJECT_NAME}}-db-vol:/var/lib/postgresql'
    healthcheck:
      test:
        - CMD-SHELL
        - 'pg_isready -U $$POSTGRES_USER -d {{PROJECT_NAME}}'
      interval: 10s
      timeout: 5s
      retries: 5
    restart: unless-stopped
    networks:
      - {{PROJECT_NAME}}_network

volumes:
  {{PROJECT_NAME}}-redis-vol:
  {{PROJECT_NAME}}-db-vol:

networks:
  {{PROJECT_NAME}}_network:
    external: true
    name: {{PROJECT_NAME}}_network
```

## `docker-compose.yml` (production — app container)
```yaml
services:
  app:
    build: .
    container_name: {{PROJECT_NAME}}
    ports:
      - "{{DOCKER_PORT}}:{{PORT}}"
    environment:
      - REDIS_HOST={{PROJECT_NAME}}-redis
      - REDIS_PORT=6379
      - REDIS_PASSWORD=${REDIS_PASSWORD}
      - PG_DATABASE_URL=postgres://${POSTGRES_USER}:${POSTGRES_PASSWORD}@{{PROJECT_NAME}}-db:5432/{{PROJECT_NAME}}
    restart: unless-stopped
    command: ["npm", "run", "start"]
    networks:
      - {{PROJECT_NAME}}_network

networks:
  {{PROJECT_NAME}}_network:
    external: true
    name: {{PROJECT_NAME}}_network
```

## `Dockerfile`
```dockerfile
FROM node:24.11-alpine

WORKDIR /app

# Copy package files
COPY package*.json ./
COPY apps/backend/package*.json ./apps/backend/
COPY apps/frontend/package*.json ./apps/frontend/

# Install dependencies
RUN npm ci

# Copy config files
COPY tsconfig.base.json ./

# Copy source code
COPY apps/backend ./apps/backend
COPY apps/frontend ./apps/frontend

# Build backend first, then frontend (frontend needs backend types)
RUN npm run build:backend
RUN npm run build:frontend

# Set production mode
ENV NODE_ENV=production

EXPOSE {{PORT}}

CMD ["npm", "run", "start"]
```

## `apps/backend/env/.env.dev`
```bash
# Server
PORT={{PORT}}
BASE_URL=http://localhost:{{PORT}}
NODE_ENV=development

# Database (PostgreSQL)
PG_DATABASE_URL=postgres://postgres:password@localhost:{{DB_PORT}}/{{PROJECT_NAME}}

# Redis
REDIS_HOST=localhost
REDIS_PORT={{REDIS_PORT}}
REDIS_PASSWORD=devpassword

# JWT
JWT_BUSINESS_TOKEN_SECRET=change-this-to-a-random-secret-at-least-32-chars

# Email (Resend — https://resend.com)
RESEND_EMAIL_API_KEY=re_your_api_key_here
SEND_MAILS=false
EMAIL_SENDER=no-reply@yourdomain.com


# Push Notifications (Firebase Cloud Messaging)
FIREBASE_PROJECT_ID=
FIREBASE_CLIENT_EMAIL=
FIREBASE_PRIVATE_KEY=
FIREBASE_STORAGE_BUCKET=
```

## `apps/backend/env/.env.docker`
```bash
NODE_ENV=production
PORT={{PORT}}

# Database (PostgreSQL)
PG_DATABASE_URL=postgres://${POSTGRES_USER}:${POSTGRES_PASSWORD}@{{PROJECT_NAME}}-db:5432/{{PROJECT_NAME}}

# Redis
REDIS_HOST={{PROJECT_NAME}}-redis
REDIS_PORT=6379
REDIS_PASSWORD=${REDIS_PASSWORD}

# JWT
JWT_BUSINESS_TOKEN_SECRET=

# Email (Resend — https://resend.com)
RESEND_EMAIL_API_KEY=
SEND_MAILS=true
EMAIL_SENDER=no-reply@yourdomain.com


# Push Notifications (Firebase Cloud Messaging)
FIREBASE_PROJECT_ID=
FIREBASE_CLIENT_EMAIL=
FIREBASE_PRIVATE_KEY=
FIREBASE_STORAGE_BUCKET=
```

## `apps/backend/package.json`
```json
{
  "name": "backend",
  "version": "0.1.0",
  "private": true,
  "scripts": {
    "db:generate": "drizzle-kit generate",
    "db:migrate": "drizzle-kit migrate",
    "db:studio": "drizzle-kit studio",
    "db:seed": "tsx src/db/seed.ts",
    "start": "node out/main.js",
    "dev": "tsx src/main.ts",
    "dev:watch": "tsx watch src/main.ts",
    "build": "tsc -p tsconfig.json && echo 'Build completed successfully'",
    "mcp:inspector": "npx @modelcontextprotocol/inspector@0.16.5",
    "lint": "biome lint ./src",
    "format": "biome format ./src --write"
  },
  "engines": {
    "node": ">=24.0.0",
    "npm": ">=10.0.0"
  },
  "devDependencies": {
    "@biomejs/biome": "2.3.10",
    "@types/node": "^25.0.3",
    "drizzle-kit": "^0.31.8",
    "tsx": "^4.21.0",
    "typescript": "^5.9.3"
  },
  "dependencies": {
    "@bull-board/hono": "^6.15.0",
    "@hono/mcp": "^0.2.2",
    "@hono/node-server": "^1.19.7",
    "@hono/swagger-ui": "^0.5.2",
    "@hono/zod-validator": "^0.7.6",
    "@modelcontextprotocol/sdk": "^1.23.0",
    "bullmq": "^5.66.2",
    "date-fns": "^4.1.0",
    "date-fns-tz": "^3.2.0",
    "decimal.js": "^10.6.0",
    "dotenv": "^17.2.3",
    "drizzle-orm": "^0.45.1",
    "es-toolkit": "^1.43.0",
    "firebase-admin": "^13.7.0",
    "hono": "^4.11.1",
    "hono-openapi": "^1.1.2",
    "ioredis": "^5.8.2",
    "mime-types": "^3.0.2",
    "postgres": "^3.4.7",
    "resend": "^6.6.0",
    "sharp": "^0.34.5",
    "ulid": "^3.0.2",
    "winston": "^3.19.0",
    "zod": "^4.2.1"
  }
}
```

## `apps/backend/tsconfig.json`
```json
{
	"extends": "../../tsconfig.base.json",
	"compilerOptions": {
		"module": "commonjs",
		"moduleResolution": "node",
		"outDir": "./out",
		"rootDir": "src",
		"noEmitOnError": true
	},
	"include": ["src/**/*"],
	"exclude": ["node_modules", "out", "dist"]
}
```

## `apps/backend/drizzle.config.ts`
```typescript
import { defineConfig } from 'drizzle-kit'
import { config } from './src/config/config'

export default defineConfig({
	dialect: 'postgresql',
	schema: './src/db/schema.ts',
	out: './src/db/drizzle',
	dbCredentials: {
		url: config.db.connectionString,
	},
	migrations: {
		schema: 'public',
	},
})
```
