<html><head></head><body><h1>Portal Institucional — IFTS N°29</h1>
<p>Sistema web institucional de alto rendimiento para el IFTS N°29, desarrollado con arquitectura Headless CMS. Centraliza la oferta académica, noticias y comunicación institucional en una plataforma moderna y autogestionable.</p>
<blockquote>
<p><strong>Estado actual:</strong> En desarrollo — Cuatrimestre 1, 2026
<strong>Equipo:</strong> Grupo 11 — Práctica Profesionalizante IV</p>
</blockquote>

<h2>Navegación de la wiki</h2>

Página | Descripción
-- | --
[Flujo de trabajo](https://github.com/SchallmoserJuan/ifts29-portal/wiki/Flujo-de-trabajo)| Cómo trabajar con ramas, commits, PRs e issues
Arquitectura del sistema | Stack tecnológico y decisiones de diseño
Schemas de Payload | Modelos de datos del CMS
Módulos del sistema | Descripción funcional de cada sección
Equipo y roles | Integrantes y responsabilidades
Configuración local | Cómo correr el proyecto en tu máquina

## Arquitectura del sistema

El proyecto usa una arquitectura **Headless CMS desacoplada**: el frontend consume datos del backend mediante API, sin estar acoplado a ningún servidor de contenidos tradicional.

```
┌─────────────────┐         API (GROQ)         ┌─────────────────┐
│                 │ ◄────────────────────────► │                 │
│   Next.js 16    │                            │  Payload CMS    │
│   (Frontend)    │                            │  (CMS / Admin)  │
│                 │                            │                 │
└────────┬────────┘                            └─────────────────┘
         │
         │  Deploy automático (CI/CD)
         ▼
┌─────────────────┐
│     Vercel      │
│   (Hosting)     │
└─────────────────┘
         ▲
         │  Control de versiones
┌─────────────────┐
│     GitHub      │
│  (Repositorio)  │
└─────────────────┘
```

### Stack tecnológico

| Capa | Tecnología | Propósito |
|---|---|---|
| Framework | Next.js 14 (App Router) | Renderizado SSG/ISR, rutas dinámicas |
| Estilos | Tailwind CSS | Diseño responsivo mobile-first |
| CMS | PayloadCMS | Gestión de contenidos, panel admin |
| Hosting | Vercel | Deploy continuo desde `develop` |
| Repositorio | GitHub | Control de versiones y PR reviews |
| Diseño | Figma | Wireframes y sistema de diseño |

### Decisiones de arquitectura

**¿Por qué Headless CMS?** <br/>
Separa el contenido del código. El personal del IFTS puede actualizar noticias y carreras desde Sanity Studio sin tocar una línea de código ni depender del equipo de desarrollo.

**¿Por qué Next.js con SSG/ISR?** <br/>
Las páginas se pre-renderizan en build time (SSG) o se revalidan automáticamente (ISR). Resultado: tiempos de carga bajo 2 segundos y mejor indexación en buscadores.

**¿Por qué Vercel?** <br/>
Integración nativa con Next.js y GitHub. Cada push a `develop` genera un preview deploy automático. Costo: $0 en el plan Free Tier.

## Schemas de contenido (Sanity)

Los tipos de contenido definidos en Sanity Studio son los siguientes.

### `noticia`
| Campo | Tipo | Descripción |
|---|---|---|
| `titulo` | string | Título del artículo |
| `slug` | slug | URL amigable generada desde el título |
| `fecha` | datetime | Fecha de publicación |
| `imagen` | image | Imagen de portada con alt text |
| `categoria` | string | Ej: institucional, académico, evento |
| `cuerpo` | block content | Texto enriquecido del artículo |
| `destacada` | boolean | Aparece en el home si es `true` |

### `carrera`
| Campo | Tipo | Descripción |
|---|---|---|
| `nombre` | string | Nombre completo de la tecnicatura |
| `slug` | slug | URL: `/carreras/[slug]` |
| `duracion` | string | Ej: "2 años y medio" |
| `descripcion` | text | Resumen para la card de listado |
| `planDeEstudios` | array | Materias agrupadas por cuatrimestre |
| `perfilEgresado` | block content | Competencias del egresado |

### `autoridad`
| Campo | Tipo | Descripción |
|---|---|---|
| `nombre` | string | Nombre completo |
| `cargo` | string | Ej: "Rector", "Coordinador académico" |
| `foto` | image | Fotografía institucional |
| `orden` | number | Define el orden de aparición |

## Módulos del sistema

### MVP (entrega principal)

| Módulo | Ruta | Estado | Issue |
|---|---|---|---|
| Home | `/` | 🟡 Pendiente | #5 |
| Oferta académica | `/carreras` | 🟡 Pendiente | #6 |
| Detalle de carrera | `/carreras/[slug]` | 🟡 Pendiente | #6 |
| Noticias | `/noticias` | 🟢 Realizado | #7 |
| Artículo | `/noticias/[slug]` | 🟢 Realizado | #7 |
| Sección institucional | `/institucional` | 🔲 Pendiente | #9 |
| Contacto | `/contacto` | 🔲 Pendiente | #10 |
| Panel CMS (admin) | `/studio` | 🔲 Pendiente | #8 |

### Módulos futuros (post-MVP)

Estos módulos están en el Backlog con el label `mvp: no`. No se arrancan hasta que el MVP esté con QA aprobado.

- Bolsa de trabajo y prácticas
- Biblioteca virtual
- Foros de networking
- Casos de éxito / testimonios de egresados

## Equipo y roles

| Integrante | Rol | Responsabilidad principal |
|---|---|---|
| Juan José Barrios Schallmoser | Arquitecto de Software / Tech Lead | Arquitectura Next.js, schemas Sanity, CI/CD, merge final de PRs |
| Nahir Icare | Frontend Developer | Maquetación con Tailwind, diseño responsivo, sistema visual |
| Rodrigo Chico | Frontend Developer | Componentes dinámicos, lógica de navegación, integración con CMS |
| Alvaro Coronel | QA / Backend | Pruebas funcionales, auditoría de seguridad, validación de datos |
| Fabio Mora | Frontend / Documentación | Secciones institucionales, manual de usuario, informe técnico APA |

## Configuración del entorno local

### Requisitos previos
- Node.js 18 o superior
- npm 9 o superior
- Cuenta en Sanity.io (pedirle acceso al proyecto a Juan José)
- Cuenta en Vercel (para ver los preview deploys)

### Pasos

**1. Clonar el repositorio**
```bash
git clone https://github.com/[org]/portal-ifts29.git
cd portal-ifts29
```

**2. Instalar dependencias**
```bash
npm install
```

**3. Configurar variables de entorno**
```bash
cp .env.example .env.local
```
Completar `.env.local` con los valores que comparte Juan José por el grupo. No commitear este archivo (ya está en `.gitignore`).

**4. Correr el proyecto**
```bash
npm run dev
```
El sitio corre en `http://localhost:3000`.

**5. Correr Sanity Studio localmente (opcional)**
```bash
cd studio
npm install
npm run dev
```
El Studio corre en `http://localhost:3333`.

### Variables de entorno necesarias

```env
NEXT_PUBLIC_SANITY_PROJECT_ID=
NEXT_PUBLIC_SANITY_DATASET=
SANITY_API_TOKEN=
```

## Convenciones del proyecto

### Commits
Seguimos el formato `tipo: descripción en minúsculas`:
```
feat: agregar listado de noticias con paginación
fix: corregir desbordamiento del nav en mobile
chore: actualizar dependencias de Next.js
docs: agregar esquema de carrera al diccionario de datos
```

### Ramas
- `main` — producción, solo recibe merges desde `develop`
- `develop` — integración, Vercel hace deploy automático desde acá
- `feat/nombre` — una por issue de feature, sale y vuelve a `develop`
- `fix/nombre` — igual que feat pero para bugs

Ver la página [[Flujo de trabajo](https://claude.ai/chat/Flujo-de-trabajo)](./Flujo-de-trabajo) para el proceso completo paso a paso.

### Pull Requests
- Todo cambio entra por PR, nunca directo a `develop` ni a `main`
- El PR debe referenciar el issue con `closes #N` en la descripción
- Requiere al menos una aprobación antes de mergear
- Juan José o Alvaro hacen el merge final

## Links útiles del proyecto

| Recurso | Link |
|---|---|
| Tablero Kanban | [[GitHub Projects — Portal IFTS29](https://github.com/%5Borg%5D/portal-ifts29/projects)](https://github.com/[org]/portal-ifts29/projects) |
| Wireframes | [[Figma — Sistema de diseño](https://figma.com/%5Blink%5D)](https://figma.com/[link]) |
| Preview deploy | [[Vercel — develop](https://portal-ifts29.vercel.app/)](https://portal-ifts29.vercel.app) |
| Sanity Studio | [[studio.sanity.io/[proyecto]](https://studio.sanity.io/)](https://studio.sanity.io) |
| Documento de etapa 2 | [[PDF en repositorio](https://claude.ai/chat/docs/Etapa2_Grupo11.pdf)](./docs/Etapa2_Grupo11.pdf) |

---

*Wiki mantenida por el Grupo 11 — Práctica Profesionalizante IV — IFTS N°29 — 2026*