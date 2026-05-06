# Frontend Specification — Mini Jira v0.1

**Fecha:** 2026-04-22  
**Basado en:** `specs.md`, `backlog.md`, `DESIGN.md`, `mermaid_design.md`, `init_db.sql`, `edge-cases-criticos.md`  
**Estado:** Pendiente de confirmación del equipo

---

## 1. Stack y Versiones

| Capa | Tecnología | Versión | Notas |
|---|---|---|---|
| Lenguaje | **TypeScript** | latest stable (≥ 5.4) | `strict: true` en `tsconfig.json` |
| Framework | **React** | 19.x (latest stable) | Concurrent features habilitados |
| Build tool | **Vite** | latest stable (≥ 5.x) | Template `react-ts` |
| Routing | **React Router** | 6.x (latest stable) | `createBrowserRouter` con `RouterProvider` |
| Estado global | **Zustand** | latest stable (≥ 4.x) | Slices por dominio; sin middleware de persistencia |
| Data fetching | **TanStack Query** | latest stable (≥ 5.x) | Con `fetch` nativo; sin axios |
| UI Components | **shadcn/ui** | CLI latest | Sobre Tailwind CSS v3 / Radix UI primitives |
| Formularios | **React Hook Form** | latest stable | Validación con **Zod** |
| Drag & drop | **@dnd-kit/core** | latest stable | + `@dnd-kit/sortable`, `@dnd-kit/utilities` |
| i18n | **react-i18next** | latest stable | Idiomas: `es` (defecto), `en` |
| Linting | **ESLint** | latest stable | Config `eslint-config-prettier` + `@typescript-eslint` |
| Formatting | **Prettier** | latest stable | Integrado con ESLint |
| Package manager | **npm** | ≥ 10.x | `package-lock.json` versionado en el repo |

**Runtime de desarrollo:** Node.js 20 LTS.

---

## 2. Dependencias

### Producción

| Paquete | Propósito |
|---|---|
| `react`, `react-dom` | Core UI |
| `react-router-dom` | Routing SPA |
| `zustand` | Estado global (auth, UI transiente) |
| `@tanstack/react-query` | Cache, refetch, invalidación de datos del servidor |
| `react-hook-form` | Gestión de formularios |
| `zod` | Esquemas de validación compartidos con RHF (`@hookform/resolvers`) |
| `@dnd-kit/core`, `@dnd-kit/sortable`, `@dnd-kit/utilities` | Drag & drop Kanban |
| `react-i18next`, `i18next`, `i18next-browser-languagedetector` | Internacionalización (ES/EN) |
| `tailwindcss`, `tailwind-merge`, `clsx`, `class-variance-authority` | Utilidades de estilos (requeridas por shadcn/ui) |
| `@radix-ui/*` | Primitives instalados bajo demanda por shadcn/ui CLI |
| `lucide-react` | Iconos (estándar de shadcn/ui) |

### Desarrollo

| Paquete | Propósito |
|---|---|
| `typescript` | Compilación TS |
| `vite`, `@vitejs/plugin-react` | Build & dev server |
| `eslint`, `@typescript-eslint/*`, `eslint-plugin-react-hooks` | Linting |
| `prettier`, `eslint-config-prettier` | Formato |
| `vitest`, `@testing-library/react`, `@testing-library/jest-dom` | Unit / integration tests |
| `playwright` | E2E tests |
| `autoprefixer`, `postcss` | Processing CSS |

---

## 3. Modelo de Datos (tipos TypeScript del frontend)

Derivados de `init_db.sql` y `specs.md`. Representan la forma de los datos **tal como llegan de la API y se consumen en el frontend**.

```typescript
// ─── Enums ───────────────────────────────────────────────

type UserRole = 'admin' | 'member';

type TicketStatus = 'todo' | 'in_progress' | 'review' | 'done';

type TicketPriority = 'low' | 'medium' | 'high';

// ─── Entidades ───────────────────────────────────────────

interface User {
  id: string;          // UUID
  name: string;
  email: string;
  role: UserRole;
  createdAt: string;   // ISO 8601
  updatedAt: string;   // ISO 8601
}

/** Representación resumida para listas, asignados, avatares */
interface UserSummary {
  id: string;
  name: string;
  email: string;
  role: UserRole;
}

interface Ticket {
  id: string;          // UUID
  title: string;       // ≤ 120 chars
  description: string | null;  // Markdown
  status: TicketStatus;
  priority: TicketPriority;
  isBlocked: boolean;
  version: number;     // Optimistic locking
  createdBy: UserSummary;
  assignees: UserSummary[];
  labels: string[];
  archivedAt: string | null;
  createdAt: string;   // ISO 8601
  updatedAt: string;   // ISO 8601
}

/** Payload para crear un ticket */
interface CreateTicketDTO {
  title: string;
  description?: string;
  priority: TicketPriority;
  assigneeIds?: string[];
  labels?: string[];
}

/** Payload para editar un ticket (incluye version para OL) */
interface UpdateTicketDTO {
  title?: string;
  description?: string;
  status?: TicketStatus;
  priority?: TicketPriority;
  isBlocked?: boolean;
  assigneeIds?: string[];
  labels?: string[];
  version: number;     // Obligatorio — Optimistic Locking
}

interface Comment {
  id: string;          // UUID
  ticketId: string;
  author: UserSummary;
  body: string;        // Texto plano (sin markdown en v1)
  archivedAt: string | null;
  createdAt: string;   // ISO 8601
}

interface CreateCommentDTO {
  body: string;
}

// ─── Dashboard / Métricas ────────────────────────────────

interface MetricsByStatus {
  status: TicketStatus;
  count: number;
}

interface MetricsByMember {
  user: UserSummary;
  count: number;
}

interface MetricsClosedByMonth {
  month: string;       // "YYYY-MM"
  count: number;
}

interface DashboardMetrics {
  byStatus: MetricsByStatus[];
  byMember: MetricsByMember[];
  closedByMonth: MetricsClosedByMonth[];
}

// ─── Auth ────────────────────────────────────────────────

interface AuthState {
  accessToken: string | null;
  user: User | null;
  isAuthenticated: boolean;
}
```

---

## 4. Arquitectura de Componentes

### 4.1 Mapa de Rutas

| Ruta | Página / Layout | Acceso | Descripción |
|---|---|---|---|
| `/login` | `LoginPage` | Público | Botón "Iniciar sesión con cuenta corporativa" → redirect OAuth |
| `/board` | `BoardPage` | `admin`, `member` | Tablero Kanban de 4 columnas con filtros |
| `/board/:ticketId` | `TicketDetailPage` | `admin`, `member` | Vista completa: descripción (markdown), comentarios, metadatos, acciones |
| `/dashboard` | `DashboardPage` | `admin`, `member` | Métricas + botón "Exportar CSV" |
| `/settings` | `SettingsPage` | `admin`, `member` | Perfil del usuario actual (nombre, avatar, idioma preferido) |
| `*` | `NotFoundPage` | Público | 404 |

**Guarda de rutas:** Un componente `<ProtectedRoute>` envuelve las rutas autenticadas. Si `accessToken` es `null`, redirige a `/login`. Si el token expira, se intenta un refresh silencioso vía `POST /api/auth/refresh` (httpOnly cookie); si falla, se redirige a `/login`.

### 4.2 Layouts

| Layout | Uso | Contenido |
|---|---|---|
| `AuthLayout` | `/login` | Centrado, solo logo + CTA |
| `AppLayout` | Todas las rutas protegidas | Sidebar + TopNav + `<Outlet />` |

### 4.3 Componentes del Shell (AppLayout)

| Componente | Responsabilidad |
|---|---|
| `Sidebar` | Navegación principal: Board, Dashboard, Settings. Logo "Mini JIRA". Botón "Create Issue" (abre modal). |
| `TopNav` | Barra de búsqueda de tickets por título. Icono de perfil (avatar + nombre). Selector de idioma. |
| `CommandSearch` | Input de búsqueda en el TopNav. Debounce 300ms. Despliega un dropdown glassmorphism con resultados (máx. 10 tickets). Al hacer clic, navega a `/board/:ticketId`. |

### 4.4 Componentes del Tablero (`/board`)

| Componente | Props / Responsabilidad |
|---|---|
| `BoardPage` | Orquesta filtros + columnas. Obtiene tickets vía TanStack Query (`GET /api/tickets?archived=false`). |
| `BoardFilters` | Filtros combinables: Estado, Prioridad, Asignado, Etiqueta, Rango de fecha de creación. Se aplican en cliente sobre los datos cacheados. |
| `KanbanBoard` | Contenedor `@dnd-kit` con 4 `KanbanColumn`. En desktop: `grid-cols-4`. En mobile (<768px): columnas apiladas verticalmente (`grid-cols-1`). |
| `KanbanColumn` | Recibe `status` y lista de tickets filtrados. Header con nombre de columna + contador. Drop zone con sortable context. |
| `TicketCard` | Tarjeta draggable. Muestra: prioridad (chip), título, labels, asignados (avatares), badge "BLOCKED" (si `isBlocked`). Click → navega a `/board/:ticketId`. |
| `CreateTicketModal` | Modal (Dialog de shadcn/ui) centrado. Formulario: título (obligatorio, ≤120 chars), descripción (textarea, markdown), prioridad (select obligatorio), asignados (multi-select), labels (input de tags libre). Validación con Zod. POST → muta la query de tickets. |

**Drag & Drop — Flujo:**
1. Usuario arrastra `TicketCard` a otra `KanbanColumn`.
2. `onDragEnd` extrae el nuevo `status` de la columna destino.
3. Se ejecuta `PATCH /api/tickets/:id` con `{ status, version }`.
4. Optimistic update: se mueve la tarjeta inmediatamente en la UI.
5. Si el servidor devuelve `200`: se actualiza `version` en cache.
6. Si devuelve `409`: se revierte el optimistic update y se muestra toast "Alguien modificó este ticket. Recarga para ver los cambios."
7. Si devuelve `403`: se revierte y se muestra toast "No tienes permiso para modificar este ticket."

### 4.5 Componentes del Detalle del Ticket (`/board/:ticketId`)

| Componente | Responsabilidad |
|---|---|
| `TicketDetailPage` | Obtiene ticket por ID (`GET /api/tickets/:id`). Layout: sección principal (descripción, comentarios) + sidebar derecho (metadatos, acciones). |
| `TicketHeader` | Título editable inline (si es el creador o admin). Chip de estado. Chip de prioridad. Badge "BLOCKED" toggleable. |
| `TicketDescription` | Renderiza markdown (lectura). Botón "Editar" abre textarea markdown (si tiene permiso). |
| `TicketMetaSidebar` | Asignados (editable: multi-select), Labels (editable: tag input), Creador (solo lectura), Fecha de creación/actualización. Botón "Eliminar" (archiva el ticket: `DELETE /api/tickets/:id`). |
| `CommentList` | Lista de comentarios ordenados por `createdAt` ASC. Paginación o scroll infinito no requerido en v1 (equipo de 10). |
| `CommentItem` | Muestra autor, fecha, body. Si el autor es el usuario actual o es admin: botón "Eliminar" (archiva el comentario: `DELETE /api/comments/:id`). |
| `CommentForm` | Textarea texto plano + botón "Comentar". Soporte `@handle` con auto-complete del nombre de usuario. POST → invalida query de comentarios. |

**Conflicto de concurrencia en edición:**
- Al guardar cualquier campo, se envía `version` actual.
- Si `409`: se muestra un banner en la parte superior de la página con el mensaje "Este ticket fue modificado por otro usuario. Tus cambios no se han perdido. Puedes recargar para ver la versión actual."
- Los cambios locales permanecen en el formulario (no se borran).

### 4.6 Componentes del Dashboard (`/dashboard`)

| Componente | Responsabilidad |
|---|---|
| `DashboardPage` | Obtiene métricas (`GET /api/metrics`). Contiene filtros y gráficos. |
| `DashboardFilters` | Rango de fechas (selector mes/año o rango libre), Estado (multi-select), Asignado (select). Los mismos filtros alimentan el endpoint de export CSV. |
| `MetricsByStatusChart` | Gráfico de barras o donut: tickets por estado (snapshot actual). |
| `MetricsByMemberChart` | Gráfico de barras horizontal: carga de trabajo activa por miembro. |
| `ClosedByMonthChart` | Gráfico de líneas o barras: tickets cerrados por mes (histórico). Excluye archivados sin pasar por "Listo". |
| `ExportCSVButton` | Botón "Exportar CSV" en la esquina superior derecha. Dispara `GET /api/metrics/export?from=...&to=...&status=...&assignee_id=...`. Descarga directa, sin modal. Deshabilitado con tooltip "No hay datos para el rango seleccionado" si los datos filtrados están vacíos. Nombre de archivo: `minijira-metrics-YYYY-MM.csv`. |

**Librería de gráficos:** A definir (opciones recomendadas: `recharts` o `@nivo/core` — ambas compatibles con Tailwind). Se deja a decisión de implementación; el contrato es que respeten los colores del Design System.

### 4.7 Componentes de Settings (`/settings`)

| Componente | Responsabilidad |
|---|---|
| `SettingsPage` | Perfil del usuario actual. |
| `ProfileForm` | Campos: nombre (editable), email (solo lectura, viene de OAuth), avatar (solo lectura, viene de OAuth), idioma preferido (selector ES/EN, persiste en `localStorage` y cambia el idioma de `i18next`). |

### 4.8 Componentes de Login (`/login`)

| Componente | Responsabilidad |
|---|---|
| `LoginPage` | Logo centrado. Botón "Iniciar sesión con cuenta corporativa". Al hacer clic, redirige al proveedor OAuth. |
| `OAuthCallbackHandler` | Ruta interna (`/login/callback`). Recibe el `code` de OAuth, lo envía a `POST /api/auth/callback`. El servidor responde con access token (en body JSON) y setea refresh token como httpOnly cookie. El access token se almacena en Zustand. Redirige a `/board`. |

Si la cuenta no está aprovisionada, el servidor devuelve `403` y el frontend muestra el mensaje: "Tu cuenta no tiene acceso a Mini Jira. Contacta a un administrador."

---

## 5. Estructura de Carpetas

```
src/
├── main.tsx                          # Entry point: ReactDOM.createRoot
├── App.tsx                           # RouterProvider + QueryClientProvider + i18n init
├── vite-env.d.ts
│
├── api/                              # Capa de comunicación con la API REST
│   ├── client.ts                     # Wrapper de fetch con interceptor de auth (inyecta Bearer token, maneja 401 → refresh silencioso)
│   ├── tickets.ts                    # getTickets, getTicket, createTicket, updateTicket, archiveTicket
│   ├── comments.ts                   # getComments, createComment, archiveComment
│   ├── metrics.ts                    # getMetrics, exportCSV
│   ├── auth.ts                       # oauthRedirect, oauthCallback, refreshToken, logout
│   └── users.ts                      # getUsers (para selects de asignados), getCurrentUser
│
├── components/
│   ├── ui/                           # Componentes generados por shadcn/ui CLI (Button, Dialog, Input, Select, Badge, Tooltip, etc.)
│   ├── layout/
│   │   ├── AppLayout.tsx
│   │   ├── AuthLayout.tsx
│   │   ├── Sidebar.tsx
│   │   ├── TopNav.tsx
│   │   └── ProtectedRoute.tsx
│   ├── board/
│   │   ├── KanbanBoard.tsx
│   │   ├── KanbanColumn.tsx
│   │   ├── TicketCard.tsx
│   │   ├── BoardFilters.tsx
│   │   └── CreateTicketModal.tsx
│   ├── ticket-detail/
│   │   ├── TicketHeader.tsx
│   │   ├── TicketDescription.tsx
│   │   ├── TicketMetaSidebar.tsx
│   │   ├── CommentList.tsx
│   │   ├── CommentItem.tsx
│   │   └── CommentForm.tsx
│   ├── dashboard/
│   │   ├── DashboardFilters.tsx
│   │   ├── MetricsByStatusChart.tsx
│   │   ├── MetricsByMemberChart.tsx
│   │   ├── ClosedByMonthChart.tsx
│   │   └── ExportCSVButton.tsx
│   ├── settings/
│   │   └── ProfileForm.tsx
│   └── shared/
│       ├── CommandSearch.tsx          # Búsqueda de tickets desde el TopNav
│       ├── PriorityChip.tsx
│       ├── StatusChip.tsx
│       ├── BlockedBadge.tsx
│       ├── UserAvatar.tsx
│       ├── LabelTag.tsx
│       └── ConflictBanner.tsx         # Banner de error 409 (optimistic locking)
│
├── hooks/
│   ├── useTickets.ts                 # TanStack Query wrapper: query + mutations para tickets
│   ├── useTicket.ts                  # Query para un ticket individual por ID
│   ├── useComments.ts                # Query + mutations para comentarios de un ticket
│   ├── useMetrics.ts                 # Query para métricas del dashboard
│   ├── useAuth.ts                    # Hook que expone login, logout, refreshToken, user, isAuthenticated
│   ├── useUsers.ts                   # Query para lista de usuarios (selects de asignados)
│   ├── useSearch.ts                  # Query con debounce para búsqueda de tickets por título
│   └── usePermissions.ts             # Helpers: canEdit(ticket), canArchive(ticket), isAdmin
│
├── stores/
│   ├── authStore.ts                  # Zustand slice: accessToken, user, isAuthenticated, setAuth, clearAuth
│   └── uiStore.ts                    # Zustand slice: sidebarOpen, createModalOpen, activeFilters, locale
│
├── schemas/
│   ├── ticket.schema.ts             # Zod schemas: CreateTicketSchema, UpdateTicketSchema
│   ├── comment.schema.ts            # Zod schema: CreateCommentSchema
│   └── profile.schema.ts            # Zod schema: UpdateProfileSchema
│
├── types/
│   └── index.ts                      # Todas las interfaces/tipos TypeScript del §3
│
├── i18n/
│   ├── index.ts                      # Inicialización de i18next + detector de idioma
│   ├── es.json                       # Traducciones en español
│   └── en.json                       # Traducciones en inglés
│
├── lib/
│   ├── utils.ts                      # cn() (tailwind-merge + clsx), formatDate, etc.
│   └── constants.ts                  # STATUS_LABELS, PRIORITY_LABELS, ROUTES, API_BASE_URL
│
├── pages/
│   ├── LoginPage.tsx
│   ├── OAuthCallbackHandler.tsx
│   ├── BoardPage.tsx
│   ├── TicketDetailPage.tsx
│   ├── DashboardPage.tsx
│   ├── SettingsPage.tsx
│   └── NotFoundPage.tsx
│
└── test/
    ├── setup.ts                      # Vitest setup con @testing-library/jest-dom
    └── mocks/
        ├── handlers.ts               # MSW handlers para mock de API en tests
        └── server.ts                 # MSW server setup
```

**Archivos raíz del proyecto frontend:**

```
mini-jira-frontend/
├── index.html
├── package.json
├── tsconfig.json                     # strict: true
├── tsconfig.node.json
├── vite.config.ts
├── tailwind.config.ts                # Tokens del Design System (DESIGN.md)
├── postcss.config.js
├── .eslintrc.cjs
├── .prettierrc
├── .env                              # VITE_API_BASE_URL, VITE_OAUTH_CLIENT_ID
├── .env.example
├── playwright.config.ts
└── components.json                   # Config de shadcn/ui
```

---

## 6. Reglas de Negocio (implementadas en el frontend)

### 6.1 Autenticación y Sesión

| Regla | Implementación |
|---|---|
| No hay registro público | La `LoginPage` solo muestra el botón OAuth. No hay formulario de registro. |
| Access token en memoria | Se almacena en `authStore` (Zustand). Se pierde al cerrar la tab. |
| Refresh token en httpOnly cookie | Lo setea el servidor en `POST /api/auth/callback`. El frontend no lo lee directamente. |
| Refresh silencioso | El `api/client.ts` intercepta cualquier `401`. Antes de fallar, intenta `POST /api/auth/refresh` (la cookie se envía automáticamente). Si tiene éxito, reintenta la request original con el nuevo access token. Si falla, ejecuta `clearAuth()` y redirige a `/login`. |
| Multi-tab: refresh deduplicado | Si hay un refresh en vuelo, las requests subsiguientes esperan su resultado en lugar de disparar refreshes paralelos (singleton promise pattern). Esto mitiga el race condition EC-A. |
| Sesión expirada | Si el refresh falla (cookie expirada o invalidada), se redirige a `/login`. El estado local no se persiste (es consciente por diseño — los datos viven en el servidor). |

### 6.2 Permisos por Rol

| Acción | `member` (ticket propio) | `member` (ticket ajeno) | `admin` |
|---|---|---|---|
| Crear ticket | ✅ | — | ✅ |
| Ver ticket | ✅ | ✅ | ✅ |
| Editar ticket | ✅ | ❌ | ✅ |
| Cambiar estado (drag & drop) | ✅ | ❌ | ✅ |
| Archivar ("Eliminar") ticket | ✅ | ❌ | ✅ |
| Archivar comentario propio | ✅ | — | ✅ |
| Archivar comentario ajeno | ❌ | ❌ | ✅ |

**Implementación en UI:**
- Los botones de edición/eliminación se renderizan condicionalmente usando `usePermissions()`.
- Los `TicketCard` ajenos son draggables solo si el usuario es admin. Para un member, los tickets ajenos muestran `cursor: default` y `onDragStart` se cancela.
- La validación de permisos se aplica **también en el servidor** (el frontend solo oculta controles, no es barrera de seguridad).

### 6.3 Tickets — Validaciones en Frontend

| Campo | Regla | Feedback |
|---|---|---|
| `title` | Obligatorio, 1–120 caracteres, no solo espacios | Error inline bajo el input |
| `priority` | Obligatorio, uno de `low` / `medium` / `high` | Error inline en el select |
| `description` | Opcional, sin límite de longitud en v1 | — |
| `assignees` | Opcional, 0–N usuarios del equipo | Multi-select con búsqueda |
| `labels` | Opcional, 0–N strings libres, ≤100 chars cada uno, no vacíos | Tag input con validación por tag |

### 6.4 Estados y Flujo Kanban

```
Por hacer → En progreso → Review → Listo
                ↕
            Bloqueado (flag lateral, no columna)
```

- Las 4 columnas del tablero son: **To-Do**, **In Progress**, **Review**, **Done**.
- El drag & drop permite mover un ticket a **cualquier columna** (no hay restricción de flujo secuencial en v1).
- `Bloqueado` es un toggle (`isBlocked: boolean`). Se muestra como badge rojo sobre el `TicketCard` sin sacarlo de su columna.
- Los estados son una lista cerrada — no configurables por el usuario.

### 6.5 "Eliminar" = Archivar (Soft Delete)

- El botón en la UI dice **"Eliminar"**.
- La acción subyacente llama a `DELETE /api/tickets/:id`, que setea `archived_at` en el servidor.
- El ticket desaparece del tablero inmediatamente (optimistic update).
- Los tickets archivados **no** aparecen en el tablero ni en búsquedas.
- Los tickets archivados **sí** cuentan en el cómputo histórico de métricas del dashboard.
- Solo el creador del ticket o un admin pueden archivar.

### 6.6 Optimistic Locking (Concurrencia)

- Todo `PATCH` y `DELETE` sobre un ticket debe incluir el campo `version` que el frontend tiene en cache.
- Si el servidor devuelve `409 Conflict`:
  1. Se revierte cualquier optimistic update en la UI.
  2. Se muestra un `ConflictBanner` con el mensaje: *"Alguien modificó este ticket mientras lo editabas. Recarga para ver los cambios."*
  3. Los cambios locales del usuario **permanecen visibles** en el formulario para que decida qué hacer.
  4. Un botón "Recargar" en el banner ejecuta `queryClient.invalidateQueries(['ticket', id])` para traer la versión actualizada.

### 6.7 Comentarios

- Texto plano (sin markdown) en v1.
- Un comentario no se edita — solo se archiva (soft delete).
- Soporte de `@handle` en el body: el frontend ofrece auto-complete basado en la lista de usuarios del equipo. El match es por nombre de usuario.
- Las notificaciones por email son responsabilidad del servidor; el frontend no participa en su envío.

### 6.8 Dashboard y Exportación CSV

| Regla | Implementación |
|---|---|
| Filtros del dashboard | Rango de fechas (`created_at`), estado (multi-select), asignado (select). Todos opcionales. |
| Filtros aplican al export | Los mismos query params que alimentan las métricas se envían al endpoint `GET /api/metrics/export`. |
| Botón deshabilitado si no hay datos | Antes de habilitar el botón, se verifica que `dashboardMetrics` tenga al menos un dato. Si todo es 0, botón con `disabled` + tooltip *"No hay datos para el rango seleccionado"*. No se realiza request al servidor. |
| Descarga directa | `window.location.href = url` o `<a download>` con el endpoint completo. Sin modal de confirmación. |
| Nombre de archivo | `minijira-metrics-YYYY-MM.csv` (mes inicial del rango). Lo controla el header `Content-Disposition` del servidor. |
| Rango inválido (from > to) | Validación en frontend: no permite seleccionar `from > to` en el date picker. Si llega un `400` del servidor, se muestra toast de error. |
| Sesión expirada durante export | Si `401`, se redirige a login (misma lógica que cualquier otra request). |

### 6.9 Búsqueda de Tickets

- Input en el `TopNav` con debounce de 300ms.
- Busca por título del ticket (`GET /api/tickets/search?q=...`).
- Dropdown con glassmorphism (Design System: 80% opacity + `backdrop-blur-[24px]`).
- Máximo 10 resultados visibles.
- Al hacer clic en un resultado, navega a `/board/:ticketId`.
- Solo busca tickets no archivados.

### 6.10 Responsive Breakpoints

| Breakpoint | Comportamiento |
|---|---|
| `≥1024px` (desktop) | Layout completo: sidebar visible + tablero en 4 columnas |
| `768px–1023px` (tablet) | Sidebar colapsable (hamburger). Tablero en 2 columnas. |
| `<768px` (mobile) | Sidebar oculta (drawer). Tablero en 1 columna (columnas apiladas verticalmente, scroll vertical). |

### 6.11 Internacionalización (i18n)

- Idiomas soportados: **español** (defecto) e **inglés**.
- Detección automática del idioma del navegador al primer acceso.
- El usuario puede cambiar el idioma desde `/settings` (selector persistido en `localStorage`).
- Los textos de la UI, labels de estados, prioridades, mensajes de error y tooltips están externalizados en `es.json` / `en.json`.
- Los valores de los enums (`todo`, `in_progress`, etc.) viajan en inglés desde la API; el frontend los traduce a la clave i18n correspondiente para mostrar en pantalla.

### 6.12 Design System — Reglas Clave (de DESIGN.md)

| Regla | Descripción |
|---|---|
| No borders (1px solid) | Las secciones se separan por cambio de color de superficie, no por bordes. |
| Surface tiering | Canvas (`#f9f9fb`) → Layout Layer (`#f2f4f6`) → Interaction Layer (`#ffffff`). |
| Ambient shadows | `0px 12px 32px rgba(12, 14, 16, 0.04)` — opacidad 4%. |
| Glassmorphism | Para dropdowns flotantes: 80% opacity + `backdrop-blur-[24px]`. |
| Botón primario | Gradiente de `#005bbf` a `#0050a8` a 145°. Corner radius `0.375rem`. |
| No usar `#000000` | Usar `#0c0e10` (inverse-surface) para negros. |
| Tipografía Inter | Display: `2.75rem`, `-0.02em` letter-spacing. Labels: `0.6875rem`, uppercase, `+0.05em` tracking. Body: `0.875rem`, line-height `1.6`. |
| Sin dividers en listas | Usar `1.5rem` de espacio vertical o transición de color en hover. |
| Status chips | Done: `#69f6b8` bg / `#00452d` text. Blocked: `#fe8983` bg / `#752121` text. In Progress: `#d7e2ff` bg / `#003d84` text. |

---

## 7. Endpoints API Consumidos por el Frontend

Referencia rápida de los endpoints que el frontend necesita. El contrato completo lo define el backend.

| Método | Endpoint | Descripción |
|---|---|---|
| `GET` | `/api/auth/oauth-url` | Obtiene URL de redirect a OAuth provider |
| `POST` | `/api/auth/callback` | Intercambia code por tokens |
| `POST` | `/api/auth/refresh` | Renueva access token (refresh vía httpOnly cookie) |
| `POST` | `/api/auth/logout` | Invalida refresh token en Redis |
| `GET` | `/api/users` | Lista de usuarios del equipo |
| `GET` | `/api/users/me` | Usuario autenticado actual |
| `PATCH` | `/api/users/me` | Actualiza perfil (nombre, idioma) |
| `GET` | `/api/tickets` | Lista tickets no archivados (soporta query params de filtro) |
| `GET` | `/api/tickets/search?q=` | Búsqueda por título |
| `GET` | `/api/tickets/:id` | Detalle de un ticket |
| `POST` | `/api/tickets` | Crear ticket |
| `PATCH` | `/api/tickets/:id` | Editar ticket (requiere `version`) |
| `DELETE` | `/api/tickets/:id` | Archivar ticket (requiere `version`) |
| `GET` | `/api/tickets/:id/comments` | Comentarios de un ticket |
| `POST` | `/api/tickets/:id/comments` | Crear comentario |
| `DELETE` | `/api/comments/:id` | Archivar comentario |
| `GET` | `/api/metrics` | Métricas del dashboard |
| `GET` | `/api/metrics/export` | Exportar CSV (streaming) |
