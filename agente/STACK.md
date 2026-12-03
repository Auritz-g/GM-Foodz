# Stack tecnológico — GM-Foodz

App mobile first (móvil y tablet) para la familia GM, con cuatro funcionalidades: Stock, Lista de la compra, Recetas GM y Menú. Seis perfiles al estilo Netflix: cada perfil solo ve lo suyo, y lo común se comparte.

---

## 1. Lo que encaja

| Capa | Herramienta | Por qué encaja |
|---|---|---|
| Frontend | React 19 + Vite + TypeScript | SPA pura; app privada, sin necesidad de SSR ni de un framework más pesado |
| Base de datos | Supabase (Postgres) | Datos muy relacionales: el mismo ingrediente específico se reutiliza en stock, compra, recetas y menú |
| Tiempo real | Supabase Realtime | Lista de la compra sincronizada entre los dispositivos de un mismo perfil (punto 2.1) |
| Archivos | Supabase Storage | Fotos de tickets y de recetas |
| Lógica en BD | Funciones SQL / RPC | Operaciones atómicas, como «completar receta → descontar stock» en una sola transacción |
| Estilos | Tailwind CSS | Rápido y consistente, ideal para mobile first |
| Componentes | shadcn/ui | El Carousel (basado en Embla) sirve para el selector de perfiles; los Drawers van muy bien en móvil |
| Rutas | React Router (o TanStack Router) | Inicio → menú, compra, stock, recetas. Cualquiera de los dos vale para esta app |

---

## 2. Lo que replantearía

### 2.1 Qué es privado y qué es compartido

| Dato | Alcance | Cómo se modela |
|---|---|---|
| Stock y ubicaciones (nevera, congelador, trastero...) | Privado por perfil | Cada fila lleva `perfil_id` |
| Lista de la compra | Privado por perfil | `perfil_id` |
| Menú semanal | Privado por perfil | `perfil_id` |
| Historial de compras y fotos de tickets | Privado por perfil | `perfil_id` |
| Avisos de stock bajo | Privado por perfil | Se calculan con el stock del perfil |
| Recetas GM | Compartido | Sin `perfil_id` |
| Catálogo de ingredientes | Compartido | Sin `perfil_id`; stock, lista, recetas y menú lo referencian con `ingrediente_id` |
| Avisos de «receta nueva» | Compartido | El aviso es único, pero el estado «visto» se guarda por perfil |

### 2.2 Cambios sobre el planteamiento inicial

| Tema | Planteamiento inicial | Propuesta | Motivo |
|---|---|---|---|
| Usuarios y Auth | Supabase Auth con datos «per-user» | Un único login familiar + tabla `perfiles`; el perfil activo se guarda en el dispositivo y cada consulta filtra por `perfil_id` | Los perfiles funcionan como los de Netflix, no son cuentas con contraseña |
| Seguridad entre perfiles | — | Separación de interfaz, no de seguridad estricta; PIN opcional por perfil en el futuro | Suficiente para una app familiar. Seis cuentas con RLS real quedan descartadas por ahora (complican el selector sin contraseña) |
| Estado global | Zustand o Context API | Context basta (o Zustand con `persist`) solo para el perfil activo | El estado del servidor (stock, listas, recetas) no debe vivir ahí |
| Datos del servidor | No previsto | TanStack Query | Caché, recarga y actualizaciones optimistas sobre Supabase |
| Tiempo real | — | Suscripciones filtradas por `perfil_id` | Cada dispositivo recibe solo los cambios de su perfil |

---

## 3. Lo que añadiría o echo en falta

| Elemento | Para qué | Prioridad |
|---|---|---|
| PWA (`vite-plugin-pwa`) | Instalar la app en móvil y tablet; consultar y marcar la lista de la compra sin conexión (en el supermercado suele haber mala cobertura) | Alta |
| TanStack Query | Gestión de datos del servidor (ver 2.2) | Alta |
| Tabla de avisos con «visto» por perfil | Avisos de receta nueva al abrir la app, sin necesidad de notificaciones push | Media |
| React Hook Form + Zod | Formularios de recetas, ingredientes, unidades y cantidades | Media |
| Tipos generados desde Supabase | Que TypeScript conozca el esquema de las tablas | Media |
| Hosting estático (Vercel, Netlify o Cloudflare Pages) | Desplegar la SPA | Media |
| PIN opcional por perfil | Un poco más de privacidad entre perfiles | Baja |
| Open Food Facts | Información nutricional (puntos 2.3 y 2.4, previstos a futuro) | Baja |

---

## Notas

- Hasta donde sé, los proyectos del plan gratuito de Supabase se pausan tras una semana sin actividad. Conviene comprobarlo en su documentación actual.
- Alternativa descartada: Firebase/Firestore trae el modo offline de serie, pero se pierde el modelo relacional, que para recetas, ingredientes y stock es una ventaja clara. Con una PWA bien hecha, Supabase compensa.
