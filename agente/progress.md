# Registro de trabajo

Este archivo reúne los cambios implementados y mantenidos en GM-Foodz. Se actualizará automáticamente al realizar cambios en el proyecto e incluirá el resumen de la implementación, los archivos modificados y la evolución de la aplicación.

## Documentación inicial de requisitos

- **Resumen de la implementación:** Se definieron las reglas de implementación del proyecto, incluyendo HTML semántico, JavaScript limitado a la lógica necesaria, CSS local, reutilización, ausencia de frameworks y prioridad de accesibilidad.
- **Archivos modificados:** `agente/AGENTS.md` (creado).
- **Evolución de la aplicación:** El proyecto pasa de documentar su visión funcional a establecer criterios comunes para orientar futuras implementaciones.

## Perfiles familiares y selección inicial

- **Resumen de la implementación:** Se documentaron seis perfiles familiares (JA, AA, DnA, DJ, GA y AnT), una pantalla inicial para dispositivos sin perfil seleccionado, un carrusel horizontal con el perfil central destacado y la persistencia del perfil elegido en el dispositivo hasta seleccionar otro.
- **Archivos modificados:** `README.md` (actualizado).
- **Evolución de la aplicación:** La visión funcional ahora contempla la selección y permanencia de perfiles por dispositivo.

## Stack tecnológico definido

- **Resumen de la implementación:** Se definió el stack tecnológico completo del proyecto: React 19 + Vite + TypeScript para el frontend, Supabase (Postgres) como base de datos, Supabase Realtime para sincronización, TanStack Query para gestión de datos, y CSS local para estilos. Se detallaron los modelos de privacidad (perfiles estilo Netflix), persistencia de estado, PWA y hosting estático.
- **Archivos modificados:** `agente/STACK.md` (creado).
- **Evolución de la aplicación:** El proyecto cuenta con una guía tecnológica clara que servirá de referencia para todas las decisiones de implementación futuras.

## Flujo de trabajo SDD

- **Resumen de la implementación:** Se estableció el flujo de trabajo SDD (Spec-Driven Development) de 6 pasos: preparar espacio, revisar proyecto, especificación, plan, tareas, y aprobación + implementación. Cada fase requiere aprobación explícita antes de avanzar.
- **Archivos modificados:** `agente/rules/flow.md` (creado).
- **Evolución de la aplicación:** Se incorpora una metodología de trabajo disciplinada que separa la planificación de la implementación.

## Regla de ramas por funcionalidad

- **Resumen de la implementación:** Se estableció que cada funcionalidad debe trabajarse en su rama correspondiente: `menu`, `stock`, `lista-de-compra` o `recetas`. Se verificó que la rama activa es `Agente` y que las ramas funcionales aún no existen.
- **Archivos modificados:** `agente/rules/branch.md` (creado); `agente/AGENTS.md` (actualizado); `agente/progress.md` (actualizado).
- **Evolución de la aplicación:** Se añadió una regla de control de ramas por funcionalidad. La implementación deberá detenerse si no está disponible la rama correspondiente.

## Decisiones de diseño visual

- **Resumen de la implementación:** Se registraron las decisiones de diseño visual: modo oscuro como predeterminado, colores acordados (`#7D9CAA` fondo de página, `#243847` tarjetas), carrusel horizontal para selección de perfiles, enfoque mobile-first y tipografía sans serif.
- **Archivos modificados:** `agente/DESIGNS.md` (creado).
- **Evolución de la aplicación:** Las decisiones visuales quedan documentadas y servirán de referencia para todas las funcionalidades.

## Reglas tecnológicas unificadas

- **Resumen de la implementación:** Se creó `agente/rules/tecnologias.md` unificando todo el stack técnico, las reglas de implementación, el flujo SDD, la política de ramas y las normas de persistencia de estado. Se estableció que el agente actúa como «ask & plan» y el usuario como implementador. Se definió CSS local como sistema de estilos principal durante el desarrollo (con migración futura a Tailwind CSS + shadcn/ui prevista). Se añadió el protocolo de inicio de sesión para que el agente lea siempre este archivo antes de proponer cambios.
- **Archivos modificados:** `agente/rules/tecnologias.md` (creado); `agente/progress.md` (actualizado).
- **Evolución de la aplicación:** El proyecto consolida todas sus reglas tecnológicas y de proceso en un único archivo de referencia. Queda establecido el flujo de trabajo definitivo entre agente (planificación) y usuario (implementación).
