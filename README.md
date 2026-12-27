# 🎵 Sistema Nacional de Orquestas — Plataforma de Gestión Integral

[![React](https://img.shields.io/badge/React-19.1-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-7.1-646CFF?style=flat-square&logo=vite&logoColor=white)](https://vite.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4.1-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Node.js](https://img.shields.io/badge/Node.js-Express_5-339933?style=flat-square&logo=node.js&logoColor=white)](https://expressjs.com/)
[![MySQL](https://img.shields.io/badge/DB-MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)](https://www.mysql.com/)

> **Arquitectura:** Full-Stack desacoplado (SPA React 19 + API REST Express 5 + MySQL)  
> **Seguridad:** Autenticación JWT + contraseñas con bcrypt + control de acceso por roles y permisos  
> **Pruebas:** `node --test` (backend) y `Vitest` (frontend)

**Sistema Nacional de Orquestas** es una plataforma web integral para la gestión administrativa de **alumnos, programas musicales, instrumentos, eventos y usuarios**, con control granular de permisos, exportación de reportes en múltiples formatos y visualización de métricas.

---

## 🌟 Características Principales

### 🎼 Gestión Operativa
- **Alumnos, programas e instrumentos:** registro, consulta y seguimiento centralizado desde una SPA sin recargas.
- **Eventos y calendario:** planificación y administración de actividades con selección de fechas (`flatpickr`).
- **Visualización de datos:** métricas y gráficos interactivos integrados en el panel (`recharts`).

### 🔐 Seguridad y Control de Acceso
- **Autenticación con JWT:** sesiones firmadas y protección de rutas tanto en API como en cliente.
- **Permisos por rol:** catálogo centralizado (`backend/permissionsCatalog.js`) que controla acciones permitidas en backend y elementos visibles en UI.
- **Gestión multimedia segura:** carga y procesamiento de imágenes con `multer` y `sharp`.

### 📊 Exportación y Reportes
- Generación de reportes y listados en **PDF** (`pdfkit`), **Excel** (`exceljs` / `xlsx`) y **CSV** (`csv-writer`).

---

## 🏗️ Arquitectura

```mermaid
flowchart LR
    WEB["Frontend<br/>React 19 + Vite + Tailwind v4"] -->|"Axios + JWT"| API["Backend API<br/>Node.js + Express 5"]
    API --> DB[("MySQL<br/>mysql2")]
    API --> EXP["Exportación<br/>PDF / Excel / CSV"]
    API --> IMG["Multimedia<br/>Multer + Sharp"]
```

---

## 🛠️ Stack Tecnológico

### Frontend (`sistema-orquesta/`)
- **Framework:** React 19 + Vite 7.
- **Estilos e iconos:** Tailwind CSS v4 (`@tailwindcss/vite`), `clsx`, `lucide-react`.
- **Enrutamiento y estado:** React Router DOM 7 + Context API.
- **Gráficos y UI:** Recharts 3, `react-flatpickr`, `react-hot-toast`.
- **Testing:** Vitest + Testing Library (`jsdom`).

### Backend (`backend/`)
- **Runtime y Framework:** Node.js (ESM) + Express 5.
- **Base de Datos:** MySQL (`mysql2`).
- **Seguridad:** `jsonwebtoken` (JWT), `bcrypt`, `cors`.
- **Archivos y exportación:** `multer`, `sharp`, `pdfkit`, `exceljs`, `xlsx`, `csv-writer`.
- **Testing:** `node --test` nativo.

---

## 📁 Estructura del Repositorio

```text
Sistema-Orquesta/
├── backend/                    # API REST en Node.js + Express 5
│   ├── boot/                   # Rutinas de arranque y migraciones
│   ├── export/                 # Generación de reportes (PDF/Excel/CSV)
│   ├── helpers/                # Utilidades compartidas
│   ├── middleware/             # Autenticación, permisos y validaciones
│   ├── routes/                 # Endpoints REST por entidad
│   ├── tests/                  # Pruebas con node --test
│   ├── permissionsCatalog.js   # Catálogo de permisos por rol
│   ├── app.js                  # Configuración de Express
│   └── index.js                # Punto de entrada (puerto 4000)
├── sistema-orquesta/           # SPA Frontend en React 19 + Vite
│   └── src/
│       ├── api/                # Clientes Axios hacia el backend
│       ├── components/         # Componentes reutilizables
│       ├── context/            # Estado global de sesión/permisos
│       ├── pages/              # Vistas principales
│       ├── tests/              # Pruebas con Vitest
│       └── utils/              # Helpers de UI
└── docs/                       # Documentación técnica y scripts SQL
```

---

## 🚀 Guía Rápida de Inicio

### Requisitos previos
- **Node.js >= 18** y **npm**.
- **MySQL** (local o en contenedor).

### 1. Backend (`http://localhost:4000`)
```bash
cd backend
npm install
# Configura tu archivo .env (ver tabla inferior)
npm start
```

### 2. Frontend (`http://localhost:5173`)
```bash
cd sistema-orquesta
npm install
npm run dev
```

### 3. Pruebas
```bash
# Backend
cd backend && npm test

# Frontend
cd sistema-orquesta && npm test
```

---

## ⚙️ Variables de Entorno Principales (`backend/.env`)

| Variable | Descripción | Ejemplo / Default |
| :--- | :--- | :--- |
| `DB_HOST` | Host de MySQL | `localhost` |
| `DB_USER` | Usuario de base de datos | `root` |
| `DB_PASS` | Contraseña de base de datos | `tu_password` |
| `DB_NAME` | Nombre de la base de datos | `sistema_orquesta` |
| `JWT_SECRET` | Secreto para firmar tokens JWT | *(obligatorio en prod)* |
| `PORT` | Puerto del servidor API | `4000` |
| `MIGRATIONS` | Desactiva migraciones al arrancar con `off` | `on` |
| `TRUST_PROXY` | Confianza en `X-Forwarded-*` detrás de proxy | `1` |
| `ALLOW_DEV_USER` | Habilita usuario de prueba (**solo desarrollo**) | `false` |

---

## 📖 Directorio de Documentación (`docs/`)

| Documento | Contenido |
| :--- | :--- |
| [`docs/API.md`](docs/API.md) | Especificación de endpoints de la API REST. |
| [`docs/arquitectura.md`](docs/arquitectura.md) | Diseño general y flujo del sistema. |
| [`docs/auth.md`](docs/auth.md) | Flujo de autenticación JWT y manejo de sesión. |
| [`docs/permisos.md`](docs/permisos.md) | Modelo de roles y permisos granulares. |
| [`docs/seguridad.md`](docs/seguridad.md) | Buenas prácticas y controles de seguridad. |
| [`docs/modelos.md`](docs/modelos.md) | Entidades y relaciones del dominio. |
| [`docs/Base_de_datos_estructura.sql`](docs/Base_de_datos_estructura.sql) | Esquema SQL de la base de datos. |
| [`docs/datos_semilla.sql`](docs/datos_semilla.sql) | Datos iniciales de prueba. |
| [`docs/instalacion.md`](docs/instalacion.md) | Guía detallada de instalación. |
| [`docs/thunder-client-pruebas.md`](docs/thunder-client-pruebas.md) | Colección de pruebas manuales de API. |
| [`docs/changelog.md`](docs/changelog.md) | Historial de cambios. |

---

<p align="center">
  <b>Jesus Paz</b> · <a href="https://github.com/Jesus64000">GitHub</a> · <a href="https://www.linkedin.com/in/jesus-paz-32b69b204/">LinkedIn</a>
</p>
