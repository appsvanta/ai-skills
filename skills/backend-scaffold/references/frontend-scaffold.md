# Frontend Scaffold Templates

React 19 + Mantine 8 + React Query 5 + Zustand + React Router 7 + Axios

## `apps/frontend/package.json`
```json
{
  "name": "frontend",
  "private": true,
  "version": "0.0.0",
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "tsc -b && vite build",
    "preview": "vite preview"
  },
  "dependencies": {
    "@mantine/core": "^8.3.10",
    "@mantine/dates": "^8.2.1",
    "@mantine/form": "^8.2.1",
    "@mantine/hooks": "^8.3.10",
    "@mantine/modals": "^8.3.10",
    "@mantine/notifications": "^8.3.10",
    "@tabler/icons-react": "^3.36.0",
    "@tanstack/react-query": "^5.90.12",
    "axios": "^1.13.2",
    "date-fns": "^4.1.0",
    "mantine-form-zod-resolver": "^1.3.0",
    "react": "^19.2.3",
    "react-dom": "^19.2.3",
    "react-router-dom": "^7.11.0",
    "recharts": "^3.6.0",
    "zod": "^4.2.1",
    "zustand": "^5.0.9"
  },
  "devDependencies": {
    "@types/react": "^19.2.7",
    "@types/react-dom": "^19.2.3",
    "@vitejs/plugin-react": "^5.1.2",
    "postcss": "^8.5.6",
    "postcss-preset-mantine": "1.18.0",
    "postcss-simple-vars": "^7.0.1",
    "typescript": "^5.9.3",
    "vite": "^7.3.0"
  },
  "packageManager": "npm@11.6.1"
}
```

## `apps/frontend/tsconfig.json`
```json
{
  "files": [],
  "references": [
    { "path": "./tsconfig.app.json" },
    { "path": "./tsconfig.node.json" }
  ]
}
```

## `apps/frontend/tsconfig.app.json`
```json
{
  "compilerOptions": {
    "tsBuildInfoFile": "./node_modules/.tmp/tsconfig.app.tsbuildinfo",
    "target": "ES2020",
    "useDefineForClassFields": true,
    "lib": ["ES2020", "DOM", "DOM.Iterable"],
    "module": "ESNext",
    "skipLibCheck": true,
    "moduleResolution": "bundler",
    "allowImportingTsExtensions": true,
    "isolatedModules": true,
    "moduleDetection": "force",
    "noEmit": true,
    "jsx": "react-jsx",
    "strict": true,
    "noUnusedLocals": false,
    "noUnusedParameters": false,
    "noFallthroughCasesInSwitch": true,
    "noUncheckedSideEffectImports": true
  },
  "include": ["src"]
}
```

## `apps/frontend/tsconfig.node.json`
```json
{
  "compilerOptions": {
    "tsBuildInfoFile": "./node_modules/.tmp/tsconfig.node.tsbuildinfo",
    "target": "ES2022",
    "lib": ["ES2023"],
    "module": "ESNext",
    "skipLibCheck": true,
    "moduleResolution": "bundler",
    "allowImportingTsExtensions": true,
    "isolatedModules": true,
    "moduleDetection": "force",
    "noEmit": true,
    "strict": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "noFallthroughCasesInSwitch": true,
    "noUncheckedSideEffectImports": true
  },
  "include": ["vite.config.ts"]
}
```

## `apps/frontend/vite.config.ts`
```typescript
import react from '@vitejs/plugin-react'
import { defineConfig } from 'vite'

export default defineConfig({
  plugins: [react()],
  build: {
    outDir: '../backend/out/frontend',
    emptyOutDir: true,
  },
  server: {
    proxy: {
      '/api': 'http://localhost:{{PORT}}',
    },
  },
})
```

## `apps/frontend/postcss.config.cjs`
```js
module.exports = {
  plugins: {
    'postcss-preset-mantine': {},
    'postcss-simple-vars': {
      variables: {
        'mantine-breakpoint-xs': '36em',
        'mantine-breakpoint-sm': '48em',
        'mantine-breakpoint-md': '62em',
        'mantine-breakpoint-lg': '75em',
        'mantine-breakpoint-xl': '88em',
      },
    },
  },
}
```

## `apps/frontend/index.html`
```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <link rel="icon" type="image/png" href="/favicon.png" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>{{PROJECT_NAME}}</title>
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.tsx"></script>
  </body>
</html>
```

## `apps/frontend/src/main.tsx`
```tsx
import '@mantine/core/styles.css'
import '@mantine/notifications/styles.css'

import { MantineProvider } from '@mantine/core'
import { ModalsProvider } from '@mantine/modals'
import { Notifications } from '@mantine/notifications'
import { QueryClient, QueryClientProvider } from '@tanstack/react-query'
import { StrictMode } from 'react'
import { createRoot } from 'react-dom/client'
import { BrowserRouter } from 'react-router-dom'
import { AppRoutes } from './routes/AppRoutes'
import { theme } from './theme'

const queryClient = new QueryClient({
  defaultOptions: {
    queries: { retry: 1, staleTime: 1000 * 60 * 5 },
  },
})

createRoot(document.getElementById('root')!).render(
  <StrictMode>
    <MantineProvider theme={theme}>
      <ModalsProvider>
        <Notifications position="top-right" />
        <QueryClientProvider client={queryClient}>
          <BrowserRouter>
            <AppRoutes />
          </BrowserRouter>
        </QueryClientProvider>
      </ModalsProvider>
    </MantineProvider>
  </StrictMode>,
)
```

## `apps/frontend/src/theme.ts`
```typescript
import { createTheme, MantineColorsTuple } from '@mantine/core'

const brand: MantineColorsTuple = [
  '#f0f4ff',
  '#dde6ff',
  '#bacbff',
  '#94adff',
  '#7393ff',
  '#5c7eff',
  '#4d72ff',
  '#3c61f0',
  '#3055d8',
  '#2148c1',
]

export const theme = createTheme({
  colors: { brand },
  primaryColor: 'brand',
  fontFamily: 'Inter, system-ui, sans-serif',
  defaultRadius: 'md',
  components: {
    Button: { defaultProps: { radius: 'md' } },
    TextInput: { defaultProps: { radius: 'md' } },
    Select: { defaultProps: { radius: 'md' } },
    Card: { defaultProps: { radius: 'md', withBorder: true } },
  },
})
```

## `apps/frontend/src/App.tsx`
```tsx
import { Button, Container, Group, Stack, Text, Title } from '@mantine/core'
import { Link } from 'react-router-dom'

export default function App() {
  return (
    <Container size="sm" py="xl">
      <Stack align="center" gap="xl" py="xl">
        <Title order={1}>{{PROJECT_NAME}}</Title>
        <Text c="dimmed" ta="center" size="lg">
          {{PROJECT_DESCRIPTION}}
        </Text>
        <Group>
          <Button component={Link} to="/dashboard">
            Go to Dashboard
          </Button>
          <Button variant="outline" component="a" href="/doc" target="_blank">
            API Docs
          </Button>
        </Group>
      </Stack>
    </Container>
  )
}
```

## `apps/frontend/src/routes/AppRoutes.tsx`
```tsx
import { Route, Routes } from 'react-router-dom'
import App from '../App'
import { DashboardLayout } from '../layout/DashboardLayout'

export function AppRoutes() {
  return (
    <Routes>
      <Route path="/" element={<App />} />
      <Route path="/dashboard" element={<DashboardLayout />}>
        {/* Add your dashboard routes here */}
        {/* <Route index element={<DashboardPage />} /> */}
      </Route>
    </Routes>
  )
}
```

## `apps/frontend/src/layout/DashboardLayout.tsx`
```tsx
import { AppShell, Burger, Group, NavLink, Text } from '@mantine/core'
import { useDisclosure } from '@mantine/hooks'
import { Outlet, Link } from 'react-router-dom'

export function DashboardLayout() {
  const [opened, { toggle }] = useDisclosure()

  return (
    <AppShell
      header={{ height: 60 }}
      navbar={{ width: 240, breakpoint: 'sm', collapsed: { mobile: !opened } }}
      padding="md"
    >
      <AppShell.Header>
        <Group h="100%" px="md">
          <Burger opened={opened} onClick={toggle} hiddenFrom="sm" size="sm" />
          <Text fw={700} size="lg">{{PROJECT_NAME}}</Text>
        </Group>
      </AppShell.Header>

      <AppShell.Navbar p="md">
        <NavLink component={Link} to="/dashboard" label="Dashboard" />
        {/* Add more nav links here */}
      </AppShell.Navbar>

      <AppShell.Main>
        <Outlet />
      </AppShell.Main>
    </AppShell>
  )
}
```

## `apps/frontend/src/services/axios.ts`
```typescript
import axios from 'axios'

export const api = axios.create({
  baseURL: '/api/v1',
  headers: { 'Content-Type': 'application/json' },
})

// Attach session token to every request
api.interceptors.request.use((config) => {
  const token = localStorage.getItem('sessionId')
  if (token) config.headers.Authorization = `Bearer ${token}`
  return config
})

// Handle 401 globally
api.interceptors.response.use(
  (response) => response,
  (error) => {
    if (error.response?.status === 401) {
      localStorage.removeItem('sessionId')
      window.location.href = '/login'
    }
    return Promise.reject(error)
  },
)

export default api
```

## `apps/frontend/src/store/userStore.ts`
```typescript
import { create } from 'zustand'
import { persist } from 'zustand/middleware'

interface User {
  id: string
  name: string
  email?: string
  photoUrl?: string
}

interface UserStore {
  user: User | null
  sessionId: string | null
  setUser: (user: User) => void
  setSession: (sessionId: string) => void
  logout: () => void
}

export const useUserStore = create<UserStore>()(
  persist(
    (set) => ({
      user: null,
      sessionId: null,
      setUser: (user) => set({ user }),
      setSession: (sessionId) => {
        localStorage.setItem('sessionId', sessionId)
        set({ sessionId })
      },
      logout: () => {
        localStorage.removeItem('sessionId')
        set({ user: null, sessionId: null })
      },
    }),
    { name: '{{PROJECT_NAME}}-user' },
  ),
)
```

---

## Frontend architecture conventions

- **Feature-based structure**: `src/features/<feature>/api.ts` + `hooks.ts` + `types.ts`
- **Pages**: `src/pages/<Page>/index.tsx` — route-level components
- **Components**: `src/components/<ComponentName>.tsx` — reusable UI
- **State**: Zustand stores in `src/store/` — only for global state (auth, theme, etc.)
- **API calls**: Axios via `src/services/axios.ts` + React Query hooks in `src/features/`
- **Forms**: Mantine form + `mantine-form-zod-resolver` for validation

### Adding a new feature

1. `src/features/<feature>/api.ts` — axios calls
2. `src/features/<feature>/hooks.ts` — React Query hooks
3. `src/features/<feature>/types.ts` — TypeScript types
4. `src/pages/<Feature>Page.tsx` — page component
5. Add route in `src/routes/AppRoutes.tsx`
6. Add nav link in `src/layout/DashboardLayout.tsx`
