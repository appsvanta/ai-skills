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

## `docker-compose.dev.yml` (local dev only — PostgreSQL + Redis)
```yaml
services:
  db:
    image: pgvector/pgvector:pg17
    container_name: {{PROJECT_NAME}}-db
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: password
      POSTGRES_DB: {{PROJECT_NAME}}
    ports:
      - "6137:5432"
    volumes:
      - {{PROJECT_NAME}}_pg_data:/var/lib/postgresql/data
    restart: unless-stopped

  redis:
    image: redis:7-alpine
    container_name: {{PROJECT_NAME}}-redis
    command: redis-server --requirepass devpassword
    ports:
      - "6445:6379"
    volumes:
      - {{PROJECT_NAME}}_redis_data:/data
    restart: unless-stopped

volumes:
  {{PROJECT_NAME}}_pg_data:
  {{PROJECT_NAME}}_redis_data:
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
      - app_network

networks:
  app_network:
    external: true
    name: app_network
```

## `.env.example`
```bash
# Server
PORT={{PORT}}
BASE_URL=http://localhost:{{PORT}}
NODE_ENV=development

# Database (PostgreSQL)
PG_DATABASE_URL=postgres://postgres:password@localhost:6137/{{PROJECT_NAME}}

# Redis
REDIS_HOST=localhost
REDIS_PORT=6445
REDIS_PASSWORD=devpassword

# JWT
JWT_BUSINESS_TOKEN_SECRET=change-this-to-a-random-secret-at-least-32-chars

# Email (Resend — https://resend.com)
RESEND_EMAIL_API_KEY=re_your_api_key_here
SEND_MAILS=false
EMAIL_SENDER=no-reply@yourdomain.com

# Object Storage (S3-compatible, e.g. Tigris, AWS S3, Cloudflare R2)
STORAGE_ENDPOINT=
STORAGE_ACCESS_KEY_ID=
STORAGE_SECRET_ACCESS_KEY=
STORAGE_BUCKET_NAME={{PROJECT_NAME}}
STORAGE_REGION=auto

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
    "outDir": "./out",
    "rootDir": "./src",
    "baseUrl": ".",
    "paths": {}
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "out"]
}
```

## `apps/backend/drizzle.config.ts`
```typescript
import 'dotenv/config'
import { defineConfig } from 'drizzle-kit'

export default defineConfig({
	out: './src/db/drizzle',
	schema: './src/db/schema.ts',
	dialect: 'postgresql',
	dbCredentials: {
		url: process.env.PG_DATABASE_URL as string,
	},
})
```
