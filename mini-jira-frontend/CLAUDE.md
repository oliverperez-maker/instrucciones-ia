# CLAUDE.md — Reglas Globales del Proyecto Mini Jira Frontend

> Archivo de referencia obligatoria para cualquier agente o desarrollador.
> Última actualización: 2026-04-22

---

## 1. Stack & Tooling

- **Framework:** React 19 + TypeScript strict (`verbatimModuleSyntax: true`)
- **Build:** Vite ≥ 8 con `@tailwindcss/vite`
- **State:** Zustand (auth, UI) · TanStack Query ≥ 5 (server state)
- **Routing:** React Router 6 (`createBrowserRouter`)
- **Forms:** React Hook Form + Zod
- **Drag & Drop:** @dnd-kit/react v0.4+ (nuevo — NO usar @dnd-kit/core legacy)
- **i18n:** react-i18next (ES default, EN)
- **CSS:** Tailwind CSS v4 — NO CSS-in-JS, NO styled-components
- **Package manager:** npm (NO yarn, NO pnpm)

---

## 2. Paleta de Colores — REGLA ESTRICTA

**PROHIBIDO inventar colores.** Solo se permiten los tokens definidos en `DESIGN.md`.
Cualquier color fuera de esta lista se considera un bug y debe corregirse de inmediato.

### Tokens permitidos

| Token | Hex | Uso |
|---|---|---|
| `surface` | `#f9f9fb` | Canvas / fondo base de la app |
| `surface_container_low` | `#f2f4f6` | Sidebar, paneles secundarios |
| `surface_container_lowest` | `#ffffff` | Tarjetas, contenido principal activo |
| `surface_container_high` | `#e4e9ee` | Items de lista, fondos neutros elevados |
| `surface_container_highest` | `#dde3e9` | Inner glow en Command Palette |
| `primary` | `#005bbf` | CTAs, enlaces, acentos principales |
| `primary_dim` | `#0050a8` | Extremo inferior del gradiente en botones primarios |
| `on_primary` | `#ffffff` | Texto sobre fondos `primary` |
| `primary_container` | `#d7e2ff` | Chip "En progreso" fondo |
| `on_primary_fixed` | `#003d84` | Chip "En progreso" texto |
| `tertiary_container` | `#69f6b8` | Chip "Done" fondo |
| `on_tertiary_fixed` | `#00452d` | Chip "Done" texto |
| `error_container` | `#fe8983` | Chip "Blocked" fondo |
| `on_error_container` | `#752121` | Chip "Blocked" texto |
| `outline_variant` | `#acb3b8` | Ghost borders (solo al 15-20% de opacidad) |
| `inverse_surface` | `#0c0e10` | Negro de la app (NUNCA usar `#000000`) |

### Configuración Tailwind

Todos estos tokens deben estar mapeados en la configuración de Tailwind como colores custom.
Ejemplo de uso en clases: `bg-surface`, `text-on-primary-fixed`, `bg-primary`, etc.

```
NO:  bg-blue-500, text-gray-700, bg-green-200, border-red-300
SÍ:  bg-primary, text-on-primary-fixed, bg-tertiary-container, bg-error-container
```

**NUNCA** usar clases de color genéricas de Tailwind (`blue-*`, `gray-*`, `red-*`, `green-*`, `slate-*`, etc.).
La única excepción es `white` y `transparent` cuando el contexto lo requiera explícitamente.

---

## 3. Reglas de Diseño Visual (DESIGN.md)

### 3.1 Regla "No-Line"
- **PROHIBIDO** usar `border`, `border-b`, `divide-y` o cualquier borde de 1px para separar secciones.
- Las separaciones se logran con cambios de color de fondo (surface tiering) o con `gap` / espaciado.
- Si se necesita un borde por accesibilidad, usar `outline_variant` al **15% de opacidad** ("Ghost Border").

### 3.2 Superficie y Profundidad
- Usar **Surface Tiering**: `surface` → `surface_container_low` → `surface_container_lowest`.
- Tarjetas (`surface_container_lowest`) sobre fondos (`surface_container_low`) = elevación natural.
- **Sombras ambientales** para modales/tooltips: `shadow-[0px_12px_32px_rgba(12,14,16,0.04)]`.
- **PROHIBIDO** usar `shadow-md`, `shadow-lg` estándar de Tailwind. Solo sombras ambient custom.

### 3.3 Glassmorphism
- Solo para Command Palette y dropdowns flotantes.
- `surface_container_lowest` al 80% de opacidad + `backdrop-blur-[24px]`.

### 3.4 Botones
- **Primario:** Gradiente de `primary` a `primary_dim` a 145°. Texto `on_primary`. Border-radius `rounded-md` (0.375rem).
- **Secundario:** Sin fondo, ghost border con `outline_variant` al 20%, texto `primary`.
- **Terciario/Ghost:** Sin fondo ni borde. Texto `inverse_surface`.

### 3.5 Tipografía
- Fuente: **Inter**.
- Títulos: `letter-spacing: -0.02em` (tight).
- Labels/metadata: `text-[0.6875rem] uppercase tracking-[0.05em]`.
- Body: `text-sm` (0.875rem), `leading-relaxed` (1.6).

### 3.6 Negro
- **NUNCA** usar `#000000` ni `text-black`. Usar `inverse_surface` (`#0c0e10`).

---

## 4. Arquitectura de Código

### 4.1 Estructura de carpetas
```
src/
  api/          # Fetch wrappers por dominio
  components/
    board/      # Kanban: columnas, tarjetas, filtros
    dashboard/  # Charts, export CSV
    layout/     # AppLayout, Sidebar, TopNav, ProtectedRoute
    shared/     # Chips, badges, avatars, ConflictBanner
    settings/   # ProfileForm
    ticket-detail/  # Header, Description, Comments, Sidebar
  hooks/        # Custom hooks (useTickets, useAuth, etc.)
  i18n/         # es.json, en.json, init
  lib/          # constants, utils
  pages/        # Una página por ruta
  schemas/      # Zod schemas
  stores/       # Zustand stores
  types/        # TypeScript interfaces
```

### 4.2 Convenciones
- Un componente por archivo. Nombre del archivo = nombre del export.
- Named exports para componentes (`export function`), default export solo en `App.tsx`.
- Imports con alias `@/` que mapea a `src/`.
- Type imports con `import type { ... }` o `type` keyword inline cuando `verbatimModuleSyntax` lo exija.

### 4.3 State Management
- **Zustand** para estado local/global del cliente (auth, UI/filtros).
- **TanStack Query** para todo estado del servidor. No duplicar server state en stores.
- Optimistic updates con rollback en `onError` para operaciones de escritura críticas (mover ticket).

### 4.4 API Client
- Usar `fetch` nativo. No axios.
- Bearer token inyectado automáticamente desde `authStore`.
- 401 → refresh silencioso con singleton promise (evitar múltiples refreshes).
- 409 → mostrar `ConflictBanner` (optimistic locking).

---

## 5. Reglas de Negocio Críticas

### 5.1 Permisos
- **admin**: puede editar/archivar cualquier ticket y comentario.
- **member**: solo puede editar/archivar tickets y comentarios propios.
- El drag & drop en el Kanban debe respetar permisos: deshabilitar drag para tickets ajenos si el usuario es `member`.

### 5.2 Flujo de Estados
`todo` → `in_progress` → `done`
- Se permite retroceder (done → in_progress, in_progress → todo).
- "Blocked" es un flag, NO un estado. No cambia la columna.

### 5.3 Concurrencia (Optimistic Locking)
- Cada ticket tiene un campo `version`.
- Al guardar, enviar `version` actual. Si el backend devuelve 409, mostrar banner de conflicto.
- Los cambios locales del usuario deben permanecer visibles tras un 409.

### 5.4 Archivado
- Archivar ≠ eliminar. Los tickets archivados se excluyen del tablero pero cuentan en métricas.
- Botón de archivar requiere confirmación.

### 5.5 Exportación CSV
- Botón deshabilitado con tooltip cuando no hay datos.
- Rango de fechas inválido → error 400 → mensaje al usuario.
- Descarga con `fetch` + blob (no `<a href>`) para inyectar Bearer token.

---

## 6. Internacionalización

- Idioma por defecto: `es` (español).
- Segundo idioma: `en`.
- **NUNCA** hardcodear texto visible en componentes. Siempre usar `t('key')`.
- Las keys i18n siguen el patrón: `sección.subsección.acción` (ej: `board.filters.priority`).

---

## 7. Testing (Futuro)

- Unit: Vitest + Testing Library.
- E2E: Playwright.
- Mocks: MSW para interceptar API calls en tests.

---

## 8. Checklist de Revisión (antes de cada PR)

- [ ] ¿Todos los colores usados están en la tabla de tokens de §2?
- [ ] ¿No hay bordes de 1px para separar secciones?
- [ ] ¿No se usa `#000000` ni `text-black`?
- [ ] ¿No se usan clases de color genéricas de Tailwind (`blue-*`, `gray-*`, etc.)?
- [ ] ¿Las sombras son ambient custom, no `shadow-md/lg` de Tailwind?
- [ ] ¿Todo texto visible pasa por `t()`?
- [ ] ¿Los type imports usan `import type` o `type` inline?
- [ ] ¿El estado del servidor se maneja con TanStack Query, no con Zustand?
- [ ] ¿Los permisos se validan antes de mostrar acciones (editar, archivar, drag)?
- [ ] ¿El build compila sin errores (`npm run build`)?
