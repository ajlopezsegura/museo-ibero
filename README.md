# Las Conchas — Luxury Real Estate App

Aplicación web de presentación y ventas para **Las Conchas**, un desarrollo residencial de lujo de 24 viviendas frente al mar en Marbella, España. Construida para **The Visuals Boutique Studio** como herramienta de venta y experiencia inmersiva para clientes potenciales.

---

## Stack

- **Frontend:** React 18 + Vite
- **Estilos:** Tailwind CSS + estilos inline (híbrido)
- **Animaciones:** Framer Motion
- **3D:** Three.js + React Three Fiber + Drei
- **Routing:** React Router (HashRouter, compatible con GitHub Pages)
- **Backend:** Supabase (PostgreSQL + JSONB)
- **Iconos:** Lucide React
- **Gráficos:** Recharts

---

## Scripts

```bash
npm install          # Instalar dependencias
npm run dev          # Servidor de desarrollo (Vite)
npm run build        # Build de producción
npm run preview      # Previsualizar build
npm run deploy       # Build + deploy a GitHub Pages
```

---

## Variables de Entorno

Crear un archivo `.env` en la raíz con:

```env
VITE_SUPABASE_URL=tu_supabase_url
VITE_SUPABASE_ANON_KEY=tu_supabase_anon_key
VITE_ADMIN_PASSWORD=tu_password_admin
```

---

## Estructura de Rutas

| Ruta | Página |
|------|--------|
| `/` | CoverPage — portada |
| `/proyecto` | ContextPage — info del proyecto, amenities, obra |
| `/availability` | AvailabilityPage — listado de viviendas + filtros |
| `/availability/:slug` | UnitDetailPage — ficha de vivienda |
| `/inmersion/:unitId` | ImmersionPage — configurador 3D |
| `/decision` | DecisionPage |
| `/compare` | ComparePage — comparador de viviendas |
| `/contact` | ContactPage — formulario de leads |
| `/summary/:slug` | SummaryPage — dossier PDF |
| `/map` | MapPage |
| `/privacy` | PrivacyPage |
| `/admin` | AdminPage — panel de gestión (protegido por contraseña) |

---

## Arquitectura

### Estructura de carpetas

```
src/
├── App.jsx                  # Router raíz, lazy loading de páginas
├── components/
│   ├── layout/              # AppFooter, etc.
│   └── cursor/              # LuxuryCursor (cursor personalizado)
├── context/
│   ├── ProjectContext.jsx   # Datos de Supabase (proyecto/units/amenities)
│   ├── SessionContext.jsx   # Tracking anónimo de sesiones
│   ├── CompareContext.jsx   # Estado del comparador
│   └── LangContext.jsx      # Toggle ES/EN
├── data/project.json        # Fallback local
├── hooks/                   # Custom hooks (useIsMobile, etc.)
├── i18n/                    # Traducciones
├── lib/                     # Cliente Supabase
├── pages/                   # 15 páginas
└── styles/index.css         # Variables CSS + clases globales

supabase/
├── schema.sql               # Esquema completo + datos seed
├── migrations/              # Migraciones (ej. visitor tracking)
└── seed_demo_leads.sql
```

### Sistema de Diseño

- **Fondo:** Azul marino oscuro (`--color-bg`)
- **Texto:** Off-white `rgba(244,241,234,x)` con varias opacidades
- **Acento:** Dorado `#B89848`
- **Tipografía:** Tamaños deliberadamente pequeños (0.6–0.72rem) para sensación de lujo
- **Letter-spacing:** Amplio en labels (0.1–0.2em)
- **Clases custom:** `label-luxury`, `display-heading`

### Code Splitting

Todas las páginas se cargan con `React.lazy()` + `Suspense` para optimizar el bundle inicial.

---

## Tracking de Sesiones

`SessionContext` registra de forma anónima:

- **device_info** — dispositivo, pantalla, idioma, referrer
- **page_view** — ruta + tiempo en página
- **section_view** — secciones de ContextPage
- **amenity_open**, **nearby_view**, **compare_add**

### Persistencia

- `tvbs_sid` (sessionStorage) — ID de sesión
- `tvbs_vid` (localStorage) — ID de visitante (persistente)
- `tvbs_visits_[vid]` — contador de visitas

Cuando un visitante envía el formulario de contacto, su trail se copia a `leads.session_trail` y la sesión se marca como `converted: true`.

---

## Panel Admin (`/admin`)

Protegido por contraseña vía `VITE_ADMIN_PASSWORD`.

- **DISPONIBILIDAD** — gestión de estado de viviendas (available/reserved/sold)
- **LEADS** — formularios recibidos con clasificación (hot/cold) y trail expandible
- **ACTIVIDAD** — sesiones anónimas con badges de visitante recurrente, fuente de tráfico y profundidad

---

## Responsive

Las 15 páginas están auditadas y adaptadas a móvil (breakpoint 640px), usando un hook custom `useIsMobile` (los estilos inline no responden a media queries CSS).

---

## Deploy

El proyecto está configurado para desplegar en:

- **GitHub Pages** — vía `npm run deploy` (gh-pages)
- **Netlify** — `netlify.toml`
- **Vercel** — `vercel.json`

---

## Plantilla Reutilizable

Este código está diseñado para ser duplicado en otros productos de alta consideración (carpintería, urbanismo, armarios a medida, etc.). El núcleo genérico (SessionContext, CompareContext, LangContext, AppFooter, AdminPage, LuxuryCursor) es agnóstico al producto. Ver `CLAUDE.md` para la guía completa de adaptación.

---

## Licencia

Proyecto privado — The Visuals Boutique Studio.
