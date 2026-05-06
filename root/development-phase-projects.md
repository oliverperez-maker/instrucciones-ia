# Development Phase — CRUD de Proyectos

**Fecha:** 2026-05-04  
**Objetivo:** Implementar la entidad `Project` como contenedor de tickets, con CRUD completo en backend y frontend.

---

## Estado de Implementación

### Backend ✅ Completo

| Capa | Archivos | Estado |
|------|----------|--------|
| DB Schema | `infrastructure/db/schema/projects.schema.ts` | ✅ |
| Migración SQL | `infrastructure/db/migrations/001_add_projects.sql` | ✅ |
| Tickets FK | `tickets.schema.ts` → `project_id` (nullable) | ✅ |
| Entidad dominio | `domain/projects/entities/project.entity.ts` | ✅ |
| Interfaz repo | `domain/projects/repositories/project.repository.ts` | ✅ |
| Implementación Drizzle | `infrastructure/repositories/drizzle-project.repository.ts` | ✅ |
| Use Case: List | `application/use-cases/projects/list-projects.use-case.ts` | ✅ |
| Use Case: Get | `application/use-cases/projects/get-project.use-case.ts` | ✅ |
| Use Case: Create | `application/use-cases/projects/create-project.use-case.ts` | ✅ |
| Use Case: Update | `application/use-cases/projects/update-project.use-case.ts` | ✅ |
| Use Case: Archive | `application/use-cases/projects/archive-project.use-case.ts` | ✅ |
| Controller | `interfaces/http/controllers/projects.controller.ts` | ✅ |
| Routes | `interfaces/http/routes/projects.routes.ts` | ✅ |
| Validators | `interfaces/http/validators/projects.validator.ts` | ✅ |
| App registro | `app.ts` → `/api/projects` | ✅ |
| Shared Types | `shared/types/index.ts` → `ProjectDTO` | ✅ |

### Frontend ✅ Completo

| Capa | Archivos | Estado |
|------|----------|--------|
| Tipos | `types/index.ts` → `Project`, `CreateProjectDTO`, `UpdateProjectDTO` | ✅ |
| API Client | `api/projects.ts` | ✅ |
| Hook | `hooks/useProjects.ts` | ✅ |
| Schema Zod | `schemas/project.schema.ts` | ✅ |
| Page | `pages/ProjectsPage.tsx` | ✅ |
| CreateModal | `components/projects/CreateProjectModal.tsx` | ✅ |
| EditModal | `components/projects/EditProjectModal.tsx` | ✅ |
| ProjectCard | `components/projects/ProjectCard.tsx` | ✅ |
| Ruta Router | `App.tsx` → `/projects` | ✅ |
| Sidebar Nav | `components/layout/Sidebar.tsx` → icono FolderKanban | ✅ |
| Constante | `lib/constants.ts` → `ROUTES.PROJECTS` | ✅ |
| i18n ES | `i18n/es.json` → sección `projects` | ✅ |
| i18n EN | `i18n/en.json` → sección `projects` | ✅ |

---

## Endpoints API

```
GET    /api/projects          — Listar proyectos (?archived=false)
GET    /api/projects/:id      — Detalle de proyecto
POST   /api/projects          — Crear proyecto { name, description }
PATCH  /api/projects/:id      — Editar { name?, description? }
DELETE /api/projects/:id      — Archivar (soft delete → 204)
```

---

## Para arrancar

1. **Ejecutar migración:**
   ```bash
   cd Base-Spec-Backend
   psql $DATABASE_URL < src/infrastructure/db/migrations/001_add_projects.sql
   # o bien: npm run db:migrate (si Drizzle Kit está configurado)
   ```

2. **Levantar backend:**
   ```bash
   cd Base-Spec-Backend && npm run dev
   ```

3. **Levantar frontend:**
   ```bash
   cd mini-jira-frontend && npm run dev
   ```

4. **Navegar a:** `http://localhost:5173/projects`

---

## Siguiente Fase (pendiente)

- [ ] Selector de proyecto en `CreateTicketModal` (dropdown para asociar ticket)
- [ ] Filtro por proyecto en Board
- [ ] Vista detalle de proyecto → board de sus tickets
- [ ] Permisos: solo owner o admin pueden editar/archivar proyecto
