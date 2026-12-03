# Reglas tecnológicas — GM-Foodz

> **Enlace directo al stack completo:** [`agente/STACK.md`](../STACK.md)

Este archivo define las reglas tecnológicas y de implementación del proyecto. **Debe leerse al inicio de cada sesión** y antes de empezar cualquier tarea de implementación.

---

## 1. Arquitectura general

- **App SPA (Single Page Application):** Sin recarga de página. Toda la navegación ocurre en el cliente mediante el enrutador elegido (React Router o TanStack Router).
- **Sin conexión (PWA):** La app debe poder instalarse como PWA en el dispositivo. Usar `vite-plugin-pwa`. La lista de la compra debe poder consultarse y marcarse sin conexión.
- **Hosting estático:** Desplegar en Vercel, Netlify o Cloudflare Pages.

---

## 2. Persistencia de estado — «nunca se pierde nada al cerrar la app»

- **Estado del servidor (almacén, listas, recetas, menú):** Gestionado con **TanStack Query** sobre Supabase. Caché local + sincronización al abrir la app. Las escrituras se hacen con actualizaciones optimistas: se muestra el cambio inmediatamente y se confirma contra Supabase en segundo plano.
- **Estado del dispositivo (perfil activo, tema, preferencias):** Guardado en **localStorage / sessionStorage** (según el caso). Al iniciar la app se restaura automáticamente.
- **Datos offline:** La PWA permite que los datos consultados recientemente (especialmente la lista de la compra) estén disponibles sin conexión. Al recuperar la conexión, se sincronizan los cambios pendientes.
- **CIERRE SEGURO:** Si el usuario cierra la app (pestaña del navegador o app instalada), los cambios realizados se conservan porque:
  - Los datos del servidor ya están persistidos en Supabase vía TanStack Query.
  - El estado local está escrito en localStorage.
  - No se requiere ninguna acción adicional por parte del usuario.

---

## 3. Stack técnico

| Capa | Tecnología | Uso |
|---|---|---|
| **Frontend** | React 19 + Vite + TypeScript | SPA pura |
| **Estilos** | **CSS local** (sin Tailwind) | Aprendizaje y control total del estilo. CSS plano, sin preprocesadores ni frameworks de CSS. |
| **Componentes** | shadcn/ui | Carousel (perfiles), Drawers, etc. |
| **Rutas** | React Router o TanStack Router | Navegación interna sin recarga |
| **Base de datos** | Supabase (Postgres) | Modelo relacional: ingredientes, recetas, almacén, listas, menú |
| **Realtime** | Supabase Realtime | Sincronización de la lista de la compra entre dispositivos del mismo perfil |
| **Archivos** | Supabase Storage | Fotos de tickets y recetas |
| **Lógica en BD** | Funciones SQL / RPC | Operaciones atómicas (ej. «completar receta → descontar unidades del almacén») |
| **Gestión de datos** | TanStack Query | Caché, recarga, actualizaciones optimistas sobre Supabase |
| **Formularios** | React Hook Form + Zod | Validación de formularios de recetas, ingredientes, unidades |
| **Tipos** | Supabase gen. types | Tipos TypeScript generados desde el esquema de BD |
| **Auth** | Sin autenticación por usuario | Login familiar único + tabla `perfiles`. El perfil activo se guarda en el dispositivo |

> **Nota:** Más adelante se migrará a Tailwind CSS + shadcn/ui para una app más óptima. Durante el desarrollo inicial trabajamos con CSS local para practicar y aprender.

---

## 4. Privacidad y perfiles (modelo Netflix)

- **Almacén, lista de la compra, menú semanal e historial de compras** → privado por perfil (filtrado por `perfil_id`).
- **Recetas GM y catálogo de ingredientes** → compartidos (sin `perfil_id`).
- **Avisos de «receta nueva»** → compartidos, pero el estado «visto» se guarda por perfil.
- **Seguridad entre perfiles:** solo separación de interfaz. PIN opcional en el futuro.
- **Suscripciones Realtime:** filtradas por `perfil_id` para que cada dispositivo reciba solo los cambios de su perfil.

---

## 5. Flujo de trabajo (SDD)

Seguir estrictamente el flujo SDD definido en [`agente/rules/flow.md`](../flow.md):

1. **Paso 0 — Preparar el espacio SDD:** Crear la carpeta SDD de la funcionalidad. Explicar al usuario qué se propone hacer y esperar su aprobación.
2. **Paso 1 — Revisar el proyecto:** Analizar estructura y archivos existentes. No implementar.
3. **Paso 2 — Especificación:** Crear `001-specs.md` con requisitos y alcance. No implementar.
4. **Paso 3 — Plan:** Crear `002-plan.md` con el plan de implementación. No implementar.
5. **Paso 4 — Tareas:** Crear `003-tasks.md` con las tareas ordenadas. No implementar.
6. **Paso 5 — Aprobación e implementación:** Esperar aprobación explícita del usuario. Ejecutar tareas en orden. Crear archivo temporal explicativo durante la implementación y eliminarlo al aprobar.

> **Rol:** El agente actúa como «ask & plan» (propone, especifica, planifica y pregunta). El usuario actúa como implementador del código (escribe el código tras la aprobación).

---

## 6. Ramas por funcionalidad

- Cada funcionalidad en su rama: `menu`, `almacén`, `lista-de-compra`, `recetas`.
- Verificar la rama activa antes de implementar. No implementar en rama incorrecta.
- Si la rama prevista no existe o no se puede cambiar, informar al usuario y detenerse.
- Detalles completos en [`agente/rules/branch.md`](../branch.md).

---

## 7. Reglas de implementación

- **HTML semántico** en toda la app.
- **CSS local como único sistema de estilos.** No se usa Tailwind ni ningún otro framework de CSS. Trabajamos con CSS plano para practicar y tener control total sobre cada regla.
- **JavaScript solo para la lógica necesaria** (lo justo para que funcione).
- **Código reutilizable:** no duplicar variables ni lógica.
- **Sin frameworks** pesados (React + Vite ya es el framework base; no añadir Next.js, Angular, etc.).
- **Accesibilidad prioritaria** sobre cualquier otro criterio.
- **Código completo, sencillo, rápido y eficiente.**
- **Actualizar `agente/progress.md`** automáticamente tras cada cambio, con resumen, archivos modificados y evolución.
- **Decisiones de diseño** registradas en [`agente/DESIGNS.md`](../DESIGNS.md) (colores, temas, layout).

---

## 8. Inicio de sesión y contexto

Al comenzar una sesión, realizar los siguientes pasos antes de proponer cualquier cambio:

1. Leer este archivo (`tecnologias.md`) para recordar el stack y las reglas.
2. Consultar también `STACK.md`, `flow.md`, `branch.md`, `AGENTS.md`, `DESIGNS.md` y `progress.md` para tener contexto completo.
3. Revisar el estado actual del proyecto (archivos, rama Git, cambios pendientes).
4. Proceder según el flujo SDD.

---

*Última actualización: 2026-12-03*