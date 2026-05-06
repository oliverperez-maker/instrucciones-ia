# Development Phase — Integración Tablero Kanban ↔ Backend

**Fecha:** 2026-04-29  
**Referencia principal:** [`api-contract.md`](Base-Spec-Backend/api-contract.md)

---

## Estado Actual

### Frontend (listo para conectar)

| Capa | Archivo | Descripción |
|------|---------|-------------|
| HTTP client | `src/api/client.ts` | Fetch genérico con refresh token automático (EC-A), manejo 401 |
| API tickets | `src/api/tickets.ts` | Funciones tipadas: `getTickets`, `createTicket`, `updateTicket`, `archiveTicket` |
| Hooks | `src/hooks/useTickets.ts` | TanStack Query + Optimistic UI (`onMutate`/`onError`/`onSettled`) |
| Board | `src/components/board/KanbanBoard.tsx` | Drag-and-drop vía `@dnd-kit`, llama `useUpdateTicket` al soltar |
| Config | `src/lib/constants.ts` | `API_BASE_URL` = `VITE_API_BASE_URL ?? '/api'` |

### Backend (parcialmente implementado)

| Endpoint | Estado |
|----------|--------|
| `GET /api/tickets` | ✅ Funcional (controller + use case + repository) |
| `POST /api/tickets` | ✅ Funcional |
| `PATCH /api/tickets/:id` | ❌ No implementado |
| `PATCH /api/tickets/:id/status` | ❌ No implementado |
| `GET /api/tickets/:id` | ❌ No implementado |
| `DELETE /api/tickets/:id` | ❌ No implementado |
| Auth routes | ❌ Stub vacío |
| Users routes | ❌ Stub vacío |
| Comments routes | ❌ Stub vacío |
| Metrics routes | ❌ Stub vacío |
| CORS | ✅ Configurado para `http://localhost:5173` |

---

## Checklist de Implementación

### Infraestructura Base

- [x] Conexión PostgreSQL + Drizzle ORM (`infrastructure/db/connection.ts`)
- [x] Schema: `tickets`, `users`, `ticket_assignees`, `ticket_labels`, `comments`, `notifications`
- [x] Conexión Redis (`infrastructure/redis/redis.client.ts`)
- [x] Rate Limiter con sliding window (`infrastructure/redis/rate-limiter.ts`)
- [x] Token Store — refresh tokens con bcrypt + lock distribuido (`infrastructure/redis/token.store.ts`)
- [x] Email adapter con Resend SDK (`infrastructure/email/resend.adapter.ts`)
- [x] CORS configurado para `http://localhost:5173`
- [x] Shared: constantes, tipos/DTOs, utils de paginación y fechas

### Middlewares (todos completos)

- [x] `authenticate` — Verifica Bearer JWT, expone `req.user`
- [x] `authorize` — Factory por roles (`admin`/`member`)
- [x] `error-handler` — Manejo global, oculta detalles en prod
- [x] `rate-limit` — Rate limiting via Redis
- [x] `validate` — Wrapper de `express-validator`

### Domain Layer

- [x] `Ticket` entity + `isArchived()`
- [x] `ITicketRepository` interface con tipos
- [x] `TicketStatus` value object — máquina de estados (transiciones válidas)
- [x] `TicketPriority` value object — validación
- [x] `TicketAggregate` — `changeStatus`, `toggleBlocked`, `archive` con invariantes
- [x] `User` entity
- [x] `Email` value object — validación + normalización
- [x] `UserRole` value object — `isAdmin()`
- [x] `Comment` entity + `isArchived()`
- [x] `CommentBody` value object — validación + `extractMentions()`
- [x] `Notification` entity — `canRetry()`, `markSent()`, `markFailed()`, `cancel()`
- [ ] `IUserRepository` interface (stub vacío)
- [ ] `ICommentRepository` interface (stub vacío)
- [ ] `INotificationRepository` interface (stub vacío)
- [ ] Domain services: `ticket`, `user`, `comment`, `notification`, `auth`, `metrics`

### Tickets — Endpoints

- [x] `GET /api/tickets` — Listar con filtros y paginación (route + controller + use-case + repo + validator)
- [x] `POST /api/tickets` — Crear ticket (route + controller + use-case + repo + validator)
- [ ] `GET /api/tickets/:id` — Obtener detalle
- [ ] `GET /api/tickets/search?q=...` — Búsqueda (§4.2, §9.4)
- [ ] `PATCH /api/tickets/:id` — Editar con optimistic locking + soportar `status` (§9.6)
- [ ] `PATCH /api/tickets/:id/status` — Cambiar estado con transiciones válidas
- [ ] `PATCH /api/tickets/:id/blocked` — Toggle bloqueado
- [ ] `POST /api/tickets/:id/assignees` — Asignar usuarios
- [ ] `DELETE /api/tickets/:id/assignees/:userId` — Desasignar usuario
- [ ] `PUT /api/tickets/:id/labels` — Reemplazar etiquetas
- [ ] `DELETE /api/tickets/:id` — Archivar (soft delete con version)

### Autenticación — Endpoints

- [ ] `GET /auth/oauth-url` — Devolver URL de Google OAuth (§9.1)
- [ ] `POST /auth/callback` — Intercambiar code por JWT + set-cookie (§9.1)
- [ ] `POST /auth/refresh` — Renovar access token con lock Redis (EC-A)
- [ ] `POST /auth/logout` — Invalidar refresh token + limpiar cookie

### Usuarios — Endpoints

- [ ] `GET /api/users` — Listar usuarios
- [ ] `GET /api/users/me` — Usuario actual desde JWT (§9.2)
- [ ] `GET /api/users/:id` — Detalle de usuario
- [ ] `POST /api/users` — Crear usuario (solo admin)
- [ ] `PATCH /api/users/:id` — Editar usuario
- [ ] `PATCH /api/users/me` — Editar perfil propio
- [ ] `DELETE /api/users/:id` — Desactivar (soft delete)

### Comentarios — Endpoints

- [ ] `GET /api/tickets/:id/comments` — Listar con paginación cursor
- [ ] `POST /api/tickets/:id/comments` — Crear + notificaciones menciones
- [ ] `DELETE /api/comments/:commentId` — Archivar (soft delete)

### Métricas — Endpoints

- [ ] `GET /api/metrics` — Endpoint unificado (§9.7)
- [ ] `GET /api/metrics/by-status` — Tickets por estado
- [ ] `GET /api/metrics/by-member` — Tickets por miembro
- [ ] `GET /api/metrics/closed-by-month` — Cerrados por mes
- [ ] `GET /api/metrics/export` — Exportar CSV streaming

### Notificaciones — Use Cases

- [ ] `enqueue-notification` — Encolar notificación
- [ ] `process-notification` — Procesar y enviar email
- [ ] `cancel-notification` — Cancelar notificación pendiente

### Repositories (Infrastructure)

- [x] `DrizzleTicketRepository` — `findAll`, `create`, `findAssigneesByTicketIds`, `findLabelsByTicketIds`
- [ ] `DrizzleUserRepository` — (stub vacío)
- [ ] `DrizzleCommentRepository` — (stub vacío)
- [ ] `DrizzleNotificationRepository` — (stub vacío)

### Alineación Frontend ↔ Backend (§9)

- [ ] §9.3 — `createdBy` devolver `UserSummary` embebido (no UUID)
- [ ] §9.5 — Agregar query param `archived` con default `false`
- [ ] §9.6 — PATCH general acepta `status`, `isBlocked`, `assigneeIds`, `labels`
- [ ] §9.7 — Implementar `GET /api/metrics` como agregador
- [ ] §9.8 — Incluir `archivedAt` en respuesta de comentarios
- [ ] Frontend: unwrap `{ data }` en `src/api/tickets.ts` y demás módulos API

---

## Fase 1 — Endpoints críticos para el tablero (P0)

> Ref: [`api-contract.md` §4](Base-Spec-Backend/api-contract.md)

| # | Endpoint | Sección contrato | Acción requerida |
|---|----------|------------------|------------------|
| 1 | `PATCH /api/tickets/:id` | §4.5 | Crear controller, use case, validator. **Debe aceptar `status` en body** (ver §9.6) |
| 2 | `PATCH /api/tickets/:id/status` | §4.6 | Crear con validación de transiciones. **Crítico para drag-and-drop** |
| 3 | `GET /api/tickets/:id` | §4.3 | Crear (necesario para `TicketDetailPage`) |
| 4 | `DELETE /api/tickets/:id` | §4.11 | Crear — soft delete con `{ version }` en body |

### Detalle técnico: Drag-and-drop

`KanbanBoard.tsx` ejecuta al soltar:
```ts
updateTicket.mutate({
  id: sourceId,
  data: { status: newStatus, version: ticket.version },
});
```

Esto llama a `PATCH /api/tickets/:id` con `{ status, version }`. El backend debe:
1. Aceptar `status` en el PATCH general (decisión §9.6), **o**
2. El frontend debe apuntar a `/api/tickets/:id/status`

**Decisión adoptada:** Soportar `status` en el PATCH general para compatibilidad con el frontend actual.

### Optimistic Locking (§4.5, §8.2)

- Todo PATCH/DELETE que modifica un ticket requiere `version` en el body.
- Si `version` no coincide → `409 CONFLICT` con `{ error: { code: "CONFLICT", details: { currentVersion } } }`.
- El frontend ya maneja rollback en `onError` de las mutations.

---

## Fase 2 — Alineación del formato de respuesta

> Ref: [`api-contract.md` §1.1](Base-Spec-Backend/api-contract.md)

El contrato define respuestas wrapeadas: `{ data: [...], meta: {...} }`.  
El frontend actual espera arrays planos (`Promise<Ticket[]>`).

### Cambio requerido en frontend (`src/api/tickets.ts`):

```ts
// Antes
export function getTickets(): Promise<Ticket[]> {
  return apiClient<Ticket[]>('/tickets?archived=false');
}

// Después
export async function getTickets(): Promise<Ticket[]> {
  const res = await apiClient<{ data: Ticket[]; meta: unknown }>('/tickets?archived=false');
  return res.data;
}
```

Aplicar el mismo patrón a: `getTicket`, `createTicket`, `updateTicket`, `searchTickets`.

---

## Fase 3 — Autenticación (P0 para flujo real)

> Ref: [`api-contract.md` §2 y §9.1](Base-Spec-Backend/api-contract.md)

| # | Endpoint | Notas |
|---|----------|-------|
| 1 | `GET /auth/oauth-url` | Adoptar variante frontend: devuelve `{ url }` (§9.1) |
| 2 | `POST /auth/callback` | Body: `{ code }` → Responde `{ accessToken, user }` + set-cookie httpOnly (§9.1) |
| 3 | `POST /auth/refresh` | Cookie → `{ accessToken }`. Implementar lock Redis (EC-A) |
| 4 | `POST /auth/logout` | Invalida refresh token en Redis, limpia cookie → `204` |
| 5 | `GET /api/users/me` | Resuelve usuario desde JWT `sub` (§9.2) |

### Flujo completo del frontend:
1. `useAuth().login()` → `GET /auth/oauth-url` → redirect a Google
2. Callback → `POST /auth/callback` → recibe token + guarda en Zustand
3. `getCurrentUser()` → `GET /api/users/me` → carga perfil
4. `apiClient` adjunta `Authorization: Bearer <token>` en cada request
5. En 401 → `POST /auth/refresh` → renueva token transparentemente

---

## Fase 4 — Integraciones secundarias (P1)

| Módulo | Endpoints | Ref contrato |
|--------|-----------|--------------|
| Comentarios | `GET/POST /api/tickets/:id/comments`, `DELETE /api/comments/:id` | §5 |
| Métricas | `GET /api/metrics` (unificado) | §6, §9.7 |
| Usuarios | `GET /api/users`, `PATCH /api/users/:id`, `DELETE /api/users/:id` | §3 |
| Asignación | `POST /api/tickets/:id/assignees`, `DELETE .../assignees/:userId` | §4.8–4.9 |
| Etiquetas | `PUT /api/tickets/:id/labels` | §4.10 |
| Bloqueo | `PATCH /api/tickets/:id/blocked` | §4.7 |
| CSV export | `GET /api/metrics/export` | §6.5 |
| Búsqueda | `GET /api/tickets/search?q=...` | §4.2, §9.4 |

---

## Fase 5 — Resolución de discrepancias (§9)

| ID | Discrepancia | Impacto | Resolución |
|----|-------------|---------|------------|
| §9.3 | `createdBy` UUID vs objeto | Frontend espera `UserSummary` embebido | Backend hace JOIN y devuelve objeto |
| §9.5 | Filtro `archived` no definido | Frontend envía `?archived=false` | Agregar query param con default `false` |
| §9.6 | PATCH unificado vs granular | Frontend envía `status` en PATCH general | Soportar ambos: PATCH general acepta status/blocked/assigneeIds/labels |
| §9.7 | Métricas 3 endpoints vs 1 | Frontend consume `GET /api/metrics` | Implementar endpoint agregador |
| §9.8 | `archivedAt` en comentarios | Frontend tiene el campo en el tipo | Incluir en respuesta del backend |

---

## Orden de Ejecución

```
┌─────────────────────────────────────────────────────────────┐
│ FASE 1 — Tablero funcional                                  │
├─────────────────────────────────────────────────────────────┤
│ 1. PATCH /api/tickets/:id (con status)  ← drag-and-drop    │
│ 2. GET /api/tickets/:id                 ← detalle ticket    │
│ 3. DELETE /api/tickets/:id              ← archivar          │
│ 4. Ajustar api/tickets.ts (unwrap data) ← alinear formato  │
├─────────────────────────────────────────────────────────────┤
│ FASE 3 — Auth (login real)                                  │
├─────────────────────────────────────────────────────────────┤
│ 5. GET /auth/oauth-url                                      │
│ 6. POST /auth/callback                                      │
│ 7. POST /auth/refresh                                       │
│ 8. GET /api/users/me                                        │
├─────────────────────────────────────────────────────────────┤
│ FASE 4 — Features secundarios                               │
├─────────────────────────────────────────────────────────────┤
│ 9.  Comentarios (CRUD)                                      │
│ 10. Métricas (endpoint unificado)                           │
│ 11. Usuarios (CRUD + /me)                                   │
│ 12. Asignación / etiquetas / bloqueo                        │
│ 13. CSV export                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## Variables de Entorno

### Backend (`.env`)

```env
PORT=3000
CORS_ORIGIN=http://localhost:5173
DATABASE_URL=postgres://user:pass@localhost:5432/minijira
REDIS_URL=redis://localhost:6379
JWT_SECRET=<secret>
JWT_EXPIRES_IN=15m
REFRESH_TOKEN_EXPIRES_IN=7d
GOOGLE_CLIENT_ID=<client_id>
GOOGLE_CLIENT_SECRET=<client_secret>
GOOGLE_REDIRECT_URI=http://localhost:3000/auth/google/callback
```

### Frontend (`.env`)

```env
VITE_API_BASE_URL=http://localhost:3000/api
```

---

## Criterios de Done por Fase

### Fase 1
- [ ] Drag-and-drop de tickets entre columnas persiste en DB
- [ ] Crear ticket desde modal se guarda en DB y aparece en columna "Todo"
- [ ] Archivar ticket lo remueve del tablero
- [ ] Conflictos de versión muestran error y hacen rollback visual

### Fase 3
- [ ] Login con Google OAuth funciona end-to-end
- [ ] Refresh token renueva sesión sin logout
- [ ] Logout limpia token y redirige a /login

### Fase 4
- [ ] Comentarios se cargan y crean en ticket detail
- [ ] Dashboard muestra métricas reales
- [ ] Export CSV descarga archivo correcto
- [ ] Asignación/desasignación funciona desde UI
