# 🚀 30-Day Pure React Mastery (JavaScript Edition)

![React](https://img.shields.io/badge/React-18+-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-5+-646CFF?style=for-the-badge&logo=vite&logoColor=yellow)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

## 📖 Sobre este Repositorio

Este repositorio documenta un **reto intensivo de 30 días (180 horas)** para dominar los fundamentos de React. 

### 🧠 La Filosofía: "Pure React"
En un ecosistema saturado de frameworks y "magia" (Next.js, SSR, bases de datos integradas), es fácil perder de vista lo que realmente importa: **el modelo mental de React**. 

Este repositorio está deliberadamente construido **100% en JavaScript (sin TypeScript)** y **sin frameworks pesados**. 
* **¿Por qué JS y no TS?** Para evitar la curva de aprendizaje de la sintaxis de tipos y enfocarme exclusivamente en entender cómo React maneja el estado, el renderizado y el ciclo de vida. (El salto a TypeScript será el siguiente paso natural una vez cimentada esta base).
* **¿Por qué React puro?** Porque si entiendes cómo funciona React bajo el capó (Vite + React), aprender cualquier framework en el futuro te tomará días, no semanas. La UI es una función del estado: `UI = f(state)`.


---

## 🗺️ Roadmap y Syllabus

### 🟢 Unidad 1: El Núcleo de React (Días 1-7)
*Objetivo: Pensar en React. Entender el flujo de datos unidireccional.*
- [x] **Día 1:** Setup con Vite + React (JS). Repaso de ES6+ esencial.
- [x] **Día 2:** JSX, Componentes funcionales y la regla de pureza.
- [x] **Día 3:** Props, Desestructuración y Unidirectional Data Flow.
- [x] **Día 4:** Estado Local (`useState`), inmutabilidad y actualizaciones asíncronas.
- [x] **Día 5:** Renderizado condicional, listas y la importancia crítica de la `key`.
- [x] **Día 6:** Manejo de eventos y Formularios Controlados.
- [x] **Día 7:** 🏆 **Mini-Proyecto 1:** Gestor de Gastos / Kanban Board (Solo React + CSS).

### 🟡 Unidad 2: Efectos, Referencias y Ciclo de Vida (Días 8-14)
*Objetivo: Sincronizar React con el mundo exterior y entender el renderizado.*
- [x] **Día 8:** Fases de Renderizado (Render vs Commit) y qué dispara un re-render.
- [x] **Día 9:** `useEffect`: Sincronización y el array de dependencias.
- [x] **Día 10:** Funciones de limpieza (Cleanup) y prevención de memory leaks.
- [x] **Día 11:** `useRef`: Acceso al DOM y valores mutables sin re-renderizar.
- [x] **Día 12:** Fetching de datos nativo (Loading, Data, Error states).
- [x] **Día 13:** Levantar el Estado (Lifting State Up).
- [x] **Día 14:** 🏆 **Mini-Proyecto 2:** Buscador de Películas / App del Clima (Consumo de API REST).

### 🟠 Unidad 3: Arquitectura y Patrones (Días 15-21)
*Objetivo: Escalar la aplicación, evitar el Prop Drilling y estructurar el código.*
- [x] **Día 15:** Context API (`useContext`): Cuándo usarlo y cuándo NO usarlo.
- [x] **Día 16:** Custom Hooks: Abstrayendo lógica de negocio.
- [x] **Día 17:** Patrones de Composición (Compound Components).
- [x] **Día 18:** `useReducer`: Manejo de estado complejo (Arquitectura Flux).
- [x] **Día 19:** Combinando Context + Reducer para Estado Global nativo.
- [x] **Día 20:** Enrutamiento con React Router v6 (Rutas dinámicas y Layouts).
- [x] **Día 21:** 🏆 **Mini-Proyecto 3:** Dashboard de Usuario con Auth simulada y múltiples rutas.

### 🔴 Unidad 4: Rendimiento y Producción (Días 22-26)
*Objetivo: Optimizar la app y asegurar la calidad del código.*
- [x] **Día 22:** `React.memo` y `useMemo` (Caché de componentes y cálculos).
- [x] **Día 23:** `useCallback` y Referential Equality en JavaScript.
- [x] **Día 24:** Code Splitting con `React.lazy()` y `<Suspense>`.
- [x] **Día 25:** Testing básico con Vitest + React Testing Library.
- [x] **Día 26:** Estructura de carpetas por "Features" y buenas prácticas.

### 🟣 Unidad 5: El Proyecto Final (Días 27-30)
*Objetivo: Demostrar dominio completo en un proyecto desplegado.*
- [x] **Día 27:** Arquitectura, Setup y diseño de la base de datos local.
- [x] **Día 28:** Implementación de Estado Global (Context/Reducer) y Router.
- [x] **Día 29:** Desarrollo de componentes, optimización de renders y UI.
- [x] **Día 30:** 🏆 **Proyecto Final:** Despliegue en Vercel, CI/CD básico y documentación final.

---

## 🛠️ Tech Stack Utilizado

* **Core:** React 18+ (JavaScript)
* **Build Tool:** Vite
* **Routing:** React Router v6
* **State Management:** Context API + useReducer (Nativo)
* **Styling:** CSS Modules / CSS Nativo (Enfocado en la lógica, no en librerías UI)
* **Testing:** Vitest + React Testing Library
* **Deployment:** Vercel / Netlify

---

## 📂 Estructura del Repositorio

Cada unidad es un proyecto independiente para mantener el código limpio y enfocado:

```text
.
├── 01-core-fundamentals/    # Días 1-7: Vite + React puro
├── 02-effects-and-lifecycle/# Días 8-14: useEffect, useRef, Fetching
├── 03-architecture/         # Días 15-21: Context, Reducers, Router
├── 04-performance/          # Días 22-26: Memoization, Lazy, Testing
└── 05-capstone-project/     # Días 27-30: Proyecto final full-frontend

