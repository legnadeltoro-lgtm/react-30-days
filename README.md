# 🚀 30-Day React Mastery: From Core to Dual-Panel Architecture

![React](https://img.shields.io/badge/React-18+-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-5+-646CFF?style=for-the-badge&logo=vite&logoColor=yellow)
![Tailwind](https://img.shields.io/badge/Tailwind-3+-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Roadmap.sh](https://img.shields.io/badge/Aligned%20with-roadmap.sh-10856?style=for-the-badge)

## 📖 Sobre este Repositorio

Este repositorio documenta un **reto intensivo de 30 días** para dominar React, siguiendo estrictamente los estándares de la industria basados en el [React Roadmap de roadmap.sh](https://roadmap.sh/react).

### 🧠 La Filosofía: "Core First, Ecosystem Later"
*   **¿Por qué JavaScript y no TypeScript?** Para evitar la curva de aprendizaje de la sintaxis de tipos y enfocarme 100% en el **modelo mental de React** (estado, ciclo de vida, composición). El salto a TypeScript será el siguiente paso natural.
*   **¿Por qué React Puro (Vite) y no Next.js?** Porque para construir aplicaciones altamente interactivas (como el proyecto final de este repo), entender el Client-Side Rendering (CSR) y el ciclo de vida en el navegador es fundamental. Los frameworks van y vienen; el núcleo de React permanece.

---

## 🗺️ Roadmap y Syllabus (Alineado con roadmap.sh)

### 🟢 Unidad 1: Componentes y Núcleo (Días 1-6)
*Roadmap: Components, JSX, Props vs State, Events, Lists and Keys, Conditional Rendering.*
- [x] **Día 1:** Setup con Vite + React (JS). Repaso de ES6+ esencial.
- [x] **Día 2:** JSX, Functional Components y Component Basics.
- [x] **Día 3:** Props, Events y el flujo Unidirectional Data Flow.
- [x] **Día 4:** Estado Local (`useState`), inmutabilidad y Props vs State.
- [x] **Día 5:** Lists, Keys (y por qué no usar el index) y Conditional Rendering.
- [x] **Día 6:** 🏆 **Mini-Proyecto 1:** UI interactiva básica (ej. To-Do List avanzado).

### 🟡 Unidad 2: Hooks, Efectos y Estilos (Días 7-12)
*Roadmap: Basic Hooks (useEffect, useRef, useMemo, useCallback), Writing CSS (Tailwind).*
- [x] **Día 7:** `useEffect`: Sincronización, dependencias y Cleanup (Lifecycle).
- [x] **Día 8:** `useRef`: Acceso al DOM y valores mutables.
- [x] **Día 9:** Fetching de datos nativo (`fetch`) y manejo de estados (Loading/Error).
- [x] **Día 10:** **Tailwind CSS**: Utility-first, responsive design y dark mode.
- [x] **Día 11:** Rendimiento: `useMemo` y `useCallback` (Referential Equality).
- [x] **Día 12:** 🏆 **Mini-Proyecto 2:** App de datos (ej. Buscador) con Tailwind y Fetch nativo.

### 🟠 Unidad 3: Arquitectura, Estado y Formularios (Días 13-19)
*Roadmap: Context, State Management (Zustand), Routers, Forms (React Hook Form + Zod).*
- [x] **Día 13:** Context API (`useContext`) y Levantar el Estado (Lifting State Up).
- [x] **Día 14:** `useReducer` + Context para estado global complejo.
- [x] **Día 15:** **Zustand**: El estándar moderno de State Management (superando a Context).
- [x] **Día 16:** **React Router v6**: Rutas dinámicas, Layouts anidados y Loaders.
- [x] **Día 17:** **React Hook Form + Zod**: Validación de esquemas y formularios complejos.
- [x] **Día 18:** Custom Hooks, Composition y Render Props.
- [x] **Día 19:** 🏆 **Mini-Proyecto 3:** Dashboard multi-ruta con Formularios y Zustand.

### 🔴 Unidad 4: API Calls y Advanced Topics (Días 20-24)
*Roadmap: API Calls (TanStack Query), Advanced Topics (Suspense, Error Boundaries, Portals).*
- [x] **Día 20:** **TanStack Query (React Query)**: Caché, mutaciones y revalidación (Adiós al fetch nativo).
- [x] **Día 21:** **Suspense & Lazy Loading**: Code splitting y fallbacks de UI.
- [x] **Día 22:** **Error Boundaries**: Capturar errores en el árbol de componentes sin romper la app.
- [x] **Día 23:** **Portals**: Renderizar modales y tooltips fuera del DOM hierarchy.
- [x] **Día 24:** Testing básico con **Vitest + React Testing Library**.

### 🟣 Unidad 5: Proyecto Final - "Dual-Panel Architecture" (Días 25-30)
*Objetivo: Construir una aplicación web grande tipo SaaS (Master-Detail / Split-View) aplicando todo el roadmap.*
- [x] **Día 25:** Arquitectura, Layout principal (CSS Grid + Tailwind) y configuración de Rutas.
- [x] **Día 26:** Integración de **Zustand** (estado global) y **TanStack Query** (datos del servidor).
- [x] **Día 27:** Panel Izquierdo (Lista, filtros, búsqueda) y Panel Derecho (Detalle, vistas dinámicas).
- [x] **Día 28:** Implementación de **React Hook Form** en el Panel Derecho para crear/editar registros.
- [x] **Día 29:** UX Avanzada: **Portals** para modales de confirmación, **Error Boundaries** por panel, y **Suspense** para cargas asíncronas.
- [x] **Día 30:** 🏆 **Despliegue, Testing E2E básico y Documentación final.**

---

## 🛠️ Tech Stack (Basado en roadmap.sh)

*   **Core:** React 18+ (JavaScript)
*   **Build Tool:** Vite
*   **Styling:** Tailwind CSS
*   **Routing:** React Router v6
*   **State Management:** Zustand (Cliente) + TanStack Query (Servidor)
*   **Forms & Validation:** React Hook Form + Zod
*   **Testing:** Vitest + React Testing Library
*   **Deployment:** Vercel

---

## 📂 Estructura del Repositorio

```text
.
├── 01-core-components/      # Días 1-6: Fundamentos puros
├── 02-hooks-and-styling/    # Días 7-12: Efectos, Refs y Tailwind
├── 03-architecture-forms/   # Días 13-19: Zustand, Router, RHF
├── 04-advanced-apis/        # Días 20-24: TanStack Query, Suspense, Portals
└── 05-dual-panel-capstone/  # Días 25-30: Proyecto Final Master-Detail
