# SSERVITIUM CRM — Frontend

Consola web del CRM de Sservitium: bandeja multicanal, contactos, pipelines, automatizaciones y agentes de IA en una sola SPA de React + TypeScript.

![React](https://img.shields.io/badge/React-19-149ECA?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5.7-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-6.3-646CFF?logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4.1-06B6D4?logo=tailwindcss&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-2.1-6E9F18?logo=vitest&logoColor=white)
![License](https://img.shields.io/badge/License-Apache_2.0_%2B_condiciones-blue)

> Las versiones de los badges salen de `package.json`; la licencia, de `LICENSE`.

---

## Descripción general

SSERVITIUM CRM es una aplicación de una sola página (SPA) que concentra la operación comercial y de atención de una empresa: conversaciones de WhatsApp, correo y chat web en una bandeja unificada, contactos con atributos personalizados, embudo de ventas en kanban, automatizaciones por flujo, campañas, plantillas de mensaje y un módulo de agentes de IA con selección de proveedor y modelo LLM.

El repositorio es la capa de presentación: consume varias APIs HTTP (CRM, autenticación, motor de flujos, procesador de agentes) y un canal de WebSocket para eventos en tiempo real. Está construido sobre la base comunitaria **Evo CRM Frontend** (Evolution Foundation, Apache 2.0 con condiciones de marca), adaptado y rebrandeado para Sservitium.

Tamaño real del código, contado en el árbol de trabajo:

| Métrica | Valor |
|---|---|
| Archivos `.ts` / `.tsx` bajo `src/` | 1.635 (648 + 987) |
| Vistas en `src/pages/` | 178 archivos `.tsx` (10 áreas) |
| Archivos en `src/components/` | 886 (51 grupos de primer nivel) |
| Hooks en `src/hooks/` | 89 |
| Servicios de API en `src/services/` | 140 archivos (36 subdominios + `core/`) |
| Contextos React en `src/contexts/` | 26 archivos |
| Rutas declaradas en `src/routes/index.tsx` | 116 `<Route>` (9 con `React.lazy`) |
| Archivos de prueba (Vitest) | 255 (`88` `.spec.ts` + `167` `.spec.tsx`) |
| Pruebas end-to-end (Playwright) | 1 |
| Idiomas | 6 locales (`en`, `es`, `pt`, `pt-BR`, `fr`, `it`) × 60 archivos JSON |

---

## Problema de negocio

Un equipo comercial que atiende por WhatsApp, correo y chat del sitio web termina con el contexto partido en cuatro herramientas: la conversación en el celular de cada asesor, los datos del cliente en una hoja de cálculo, el seguimiento del embudo en otra pestaña y las automatizaciones en un servicio aparte. Las consecuencias típicas son:

- **Sin trazabilidad**: no se sabe quién respondió qué, ni cuándo, ni con qué plantilla.
- **Permisos de palabra**: cualquier usuario puede borrar contactos o cambiar la configuración porque la herramienta no distingue roles.
- **Automatizaciones invisibles**: las reglas viven en la cabeza de una persona o en un script que nadie audita.
- **Datos fuera de casa**: el histórico de conversaciones queda en un SaaS extranjero, con costo por asiento y sin control sobre la retención.
- **IA improvisada**: los agentes se conectan a mano, con la clave del proveedor repartida en archivos y sin catálogo de modelos.

## Solución implementada

Una consola única, autohospedable y con control de acceso por permisos, que cubre el ciclo completo de la operación:

1. **Bandeja unificada** con asignación de conversaciones, etiquetas, respuestas guardadas, macros y notas internas.
2. **Base de contactos** con atributos personalizados, segmentos (constructor visual), etiquetas y enmascaramiento de datos personales.
3. **Embudo comercial** en kanban, con etapas, tareas y productos.
4. **Constructor de automatizaciones** (journeys) sobre un lienzo de nodos, con validación previa a la activación, variables, webhooks y acciones de pipeline.
5. **Agentes de IA** con catálogo de modelos por proveedor, credenciales administradas desde la interfaz, servidores MCP y herramientas personalizadas.
6. **Administración** de usuarios, equipos y roles con permisos por recurso y acción, más tokens de acceso y aplicaciones OAuth.
7. **Despliegue propio**: imagen Docker con nginx que inyecta las URLs de API en tiempo de arranque, sin recompilar.

## Funcionalidades principales

**Atención y conversaciones**
- Bandeja de chat con lista de conversaciones, badges de no leídos, adjuntos, grabación de voz (PTT en OGG/Opus) y firma de mensaje.
- Acciones de conversación: asignar, transferir, resolver, silenciar, diferir y devolver el control al bot.
- Respuestas guardadas (canned responses), macros con acciones en lote, etiquetas y plantillas de mensaje globales.
- Indicadores de escritura, notificaciones en tiempo real y sonido de aviso.

**Contactos y CRM**
- Alta, edición, importación y filtros avanzados de contactos; historial de eventos por contacto.
- Atributos personalizados, etiquetas, segmentos con constructor visual y vista previa.
- Enmascaramiento visual de PII (teléfono, correo, identificador de WhatsApp) configurable por cuenta.
- Pipelines con etapas, tareas y vista kanban; catálogo de productos con importación CSV.

**Automatizaciones y campañas**
- Editor de flujos sobre `@xyflow/react`: disparadores (mensaje, webhook, cambio de etapa, manual), condiciones, esperas, envío de mensajes/plantillas/correo, etiquetas, webhooks y acciones de pipeline.
- Validación previa a la activación con errores y advertencias por nodo; variables de entorno y visor de sesiones.
- Campañas, formularios de captación (CRM forms) y páginas de chat públicas compartibles por *slug*.

**Agentes de IA**
- Catálogo de modelos agrupado por proveedor (OpenAI, Google, Anthropic, Ollama Cloud y proveedores compatibles), con detección por `provider` del registro de la clave y no por el nombre comercial.
- Configuración de LLM, prompt de sistema, herramientas, servidores MCP (incluidos los personalizados) y modo A2A.
- Credenciales de IA e integraciones administradas desde la interfaz, sin tocar archivos.

**Canales e integraciones**
- Canales de WhatsApp, correo, SMS y widget web, con hub de conectividad y estado en vivo por bandeja.
- Webhooks, aplicaciones OAuth, dashboard apps y tokens de acceso.
- Retornos OAuth para 16 proveedores (Google, Google Calendar, Google Sheets, Microsoft, GitHub, Notion, Linear, Monday, Atlassian, Asana, HubSpot, Instagram, Stripe, PayPal, Supabase, Canva).

**Administración y experiencia**
- RBAC de extremo a extremo: rutas protegidas por permiso, controles de escritura ocultos cuando `can()` niega.
- Asistente de instalación (setup wizard) y onboarding con tours guiados (Joyride).
- Interfaz en 6 idiomas, tema claro/oscuro, diseño responsive y accesibilidad por etiquetas de formulario.

## Stack tecnológico

| Área | Tecnología | Versión (`package.json`) |
|---|---|---|
| Framework | React | `^19.0.0` |
| Lenguaje | TypeScript | `~5.7.2` |
| Build / dev server | Vite + `@vitejs/plugin-react` | `^6.3.1` / `^4.3.4` |
| Ruteo | React Router | `^7.6.0` |
| Estado global | Zustand | `^5.0.7` |
| Estilos | Tailwind CSS (`@tailwindcss/vite`) | `^4.1.11` |
| Design system | `@evoapi/design-system` + `lucide-react` | `^0.0.6` / `^0.525.0` |
| Formularios | React Hook Form + Zod | `^7.56.3` / `^3.24.4` |
| HTTP | Axios (4 instancias: CRM, auth, EvoAI, agent processor) | `^1.11.0` |
| Tiempo real | `@rails/actioncable` (WebSocket) | `^8.0.201` |
| i18n | i18next + react-i18next | `^25.3.2` / `^15.6.0` |
| Editor de flujos | `@xyflow/react` | `^12.8.3` |
| Gráficos | Recharts | `^3.6.0` |
| Editores | ProseMirror (compositor) + `react-email-editor` | `^1.40.1` / `^1.7.11` |
| Audio | `opus-recorder`, `@breezystack/lamejs` | `^8.0.5` / `^1.2.7` |
| Virtualización | `@tanstack/react-virtual` | `^3.13.26` |
| Pruebas | Vitest + Testing Library (jsdom) / Playwright | `^2.1.8` / `^1.59.1` |
| Calidad | ESLint 9 + `eslint-suppressions.json` | `^9.24.0` |
| Empaquetado | Docker multi-stage (Node 20 → nginx alpine) | — |

## Arquitectura del sistema

Vista del frontend y de los servicios que consume. Los backends viven en repositorios aparte; aquí solo se declara el contrato (URL base por variable de entorno).

```mermaid
flowchart LR
    U[Usuario / navegador] --> SPA

    subgraph SPA["SSERVITIUM CRM (esta SPA)"]
        direction TB
        R[RouterGuard<br/>setup · sesión · permisos] --> PR[PermissionRoute<br/>can/recurso,acción]
        PR --> P[178 vistas en src/pages]
        P --> C[886 componentes]
        P --> H[89 hooks]
        C --> S[140 servicios de API]
        S --> AX{Clientes Axios<br/>Bearer + refresh}
        WS[ActionCable<br/>notificaciones] --> P
    end

    AX -->|VITE_API_URL| CRM[(CRM API<br/>/api/v1)]
    AX -->|VITE_AUTH_API_URL| AUTH[(Auth API<br/>tokens · RBAC)]
    AX -->|VITE_EVOFLOW_API_URL| FLOW[(Motor de flujos<br/>journeys)]
    AX -->|VITE_EVOAI_API_URL| AI[(EvoAI)]
    AX -->|VITE_AGENT_PROCESSOR_URL| PROC[(Agent processor)]
    WS -->|VITE_WS_URL| CRM

    subgraph DEP["Despliegue"]
        NG[nginx + docker-entrypoint.sh<br/>inyecta VITE_* en runtime] --> SPA
        DC[docker-compose<br/>14 servicios · 7 volúmenes] --> NG
    end
```

Decisiones que la forma del código hace visibles:

- **Un límite de transporte por backend.** `src/services/core/` contiene `api.ts`, `apiAuth.ts`, `apiEvoAI.ts`, `apiEvoFlow.ts`, `agentProcessorApi.ts` y `apiPublic.ts`. Los servicios de dominio nunca crean su propio cliente.
- **Envoltura de respuesta tolerante.** Varias APIs responden `{ success, data, meta }`; `extractData()` en `src/utils/apiHelpers.ts` y los interceptores desenvuelven cuando el *shape* lo confirma y dejan pasar arrays/descargas intactos.
- **Permisos como datos, no como `if` dispersos.** `PermissionsContext` expone `can`, `canAny`, `canAll`; los recursos y su agrupación en pantalla viven en `src/config/`.
- **Marca y configuración fuera del código.** Título, logo y textos de marca están en `index.html`, `AppLogo.tsx` y los 60 archivos de locale por idioma.

## Flujo de funcionamiento

1. **Arranque.** `index.html` carga `src/main.tsx`, que monta `App.tsx` con la cadena de proveedores: tema → configuración global → autenticación → notificaciones → permisos → plugin host.
2. **Compuerta de ruteo.** `src/guards/RouterGuard.tsx` resuelve primero el estado de instalación (`setupRequired`), después la sesión y, por último, la carga de permisos. Rutas públicas (`/auth`, `/login`, `/register`, `/widget`, `/setup`, `/f/:slug`, `/chat/:slug`) y exentas (`/setup/onboarding`, `/f/`, `/chat/`) se evalúan antes del bloqueo.
3. **Compuerta por permiso.** `src/routes/PermissionRoute.tsx` recibe `resource` + `action` o una lista de permisos con `requireAll`, y redirige a `/unauthorized` o dibuja un `fallback`. Mientras los permisos cargan no decide: no parpadea contenido prohibido.
4. **Carga diferida.** 9 vistas pesadas (chat, editores de flujo) entran con `React.lazy` y `Suspense`, con `LoadingScreen` como respaldo.
5. **Llamadas a API.** Cada servicio usa su cliente Axios: adjunta `Authorization` desde `authStore`, y ante `401` solo cierra la sesión si el código está en la lista de invalidación conocida (`UNAUTHORIZED`, `TOKEN_EXPIRED`, …); si no, encola la petición y la reintenta tras refrescar el token, sin tormenta de refrescos.
6. **Tiempo real.** `actionCableService` abre el WebSocket con el mismo token; `reconnectService` reacciona a `online`/`offline`, a cambios de visibilidad y a `connection_failed`, de modo que la bandeja se recupera sin recargar.
7. **Errores visibles.** Los fallos de carga de permisos se distinguen de "sin permisos" (`PermissionsLoadFailure`), los límites de error de React capturan vistas caídas y las mutaciones reportan el mensaje del backend por toast en lugar del texto del status HTTP.

## Mi contribución al proyecto

Trabajo realizado sobre la base comunitaria de Evo CRM Frontend, verificable en el árbol de este repositorio:

- **Identidad de marca Sservitium**: título de la aplicación (`index.html`), componente `AppLogo` con el nombre accesible por defecto, favicon propio y 45 apariciones de la marca repartidas en 31 archivos de i18n, que cubren los 6 locales (`layout`, `setup`, `tours`, `onboarding`, `products` en cada idioma; el español incluido).
- **Catálogo de modelos con detección por proveedor** en `src/components/ai_agents/ModelSelector.tsx`: lista fija de modelos de Ollama Cloud (la API no puede listarlos dinámicamente para claves `custom_openai_compatible`), y la decisión de ruteo se toma por el `provider` del registro de la clave, no por el nombre comercial.
- **Stack autohospedado de referencia** (`docker-compose.yml`, 14 servicios y 7 volúmenes: Postgres con pgvector, Redis, RabbitMQ, ClickHouse, gateway, auth, CRM, core, processor, bot runtime, EvoFlow y el frontend), más `nginx.conf` y `docker-entrypoint.sh`, que inyecta las `VITE_*` en los bundles al arrancar el contenedor.
- **Entrega continua**: `test.yml` (typecheck + 43 specs curados + ESLint limitado a los archivos tocados por el PR), `no-enterprise-guard.yml` (prohíbe reintroducir identificadores del producto enterprise) y `docker-publish.yml` (imagen por PR y por release).
- **Documentación operativa**: `.env.example` con las seis URLs de servicio y las variables opcionales, `SECURITY.md` para reporte privado de vulnerabilidades y este README.

El historial de este clon es superficial (`--depth 1`), por lo que la lista anterior se apoya en el contenido del árbol y en los mensajes de commit disponibles, no en un recuento de *commits* propios.

## Estructura del repositorio

```
.
├── src/
│   ├── main.tsx / App.tsx        # arranque y cadena de providers
│   ├── routes/                   # 116 rutas + PermissionRoute, PrivateRoute, PublicRoute, SmartRedirect
│   ├── guards/                   # RouterGuard (setup · sesión · permisos)
│   ├── contexts/                 # 13 entradas: auth, permisos, notificaciones, tema, config global, chat, agentes
│   ├── hooks/                    # 89 hooks (chat, canales, contactos, RBAC, integraciones, widget)
│   ├── services/                 # 36 subdominios + core/ (clientes Axios y WebSocket)
│   ├── components/               # 51 grupos: chat, journey, contacts, agents, ai_agents, layout, ui…
│   ├── pages/                    # 10 áreas: Auth, Customer, Admin, Public, Setup, Shared, Widget…
│   ├── store/                    # Zustand: sesión, datos de la app, eventos, editor de flujos
│   ├── i18n/                     # 6 locales × 60 archivos + specs de paridad de claves
│   ├── plugin-host/              # registro, slots, rutas y error boundary de extensiones
│   ├── config/ · constants/ · types/ · utils/ · lib/ · tours/ · styles/ · test/
├── e2e/                          # 1 spec de Playwright (grabación de voz en navegador real)
├── public/                       # favicon, assets estáticos, widget SDK
├── .github/workflows/            # test.yml · no-enterprise-guard.yml · docker-publish.yml
├── Dockerfile · docker-compose.yml · nginx.conf · docker-entrypoint.sh
├── vite.config.ts · vitest.config.ts · playwright.config.ts · eslint.config.js
├── .env.example                  # variables de entorno documentadas
├── CHANGELOG.md · CONTRIBUTING.md · SECURITY.md · EXTENSION_POINTS.md
└── LICENSE · NOTICE · TRADEMARKS.md
```

Alias de importación configurados en `vite.config.ts` y el `tsconfig`: `@`, `@assets`, `@components`, `@constants`, `@contexts`, `@hooks`, `@pages`, `@routes`, `@services`, `@styles`, `@types`, `@utils`.

## Instalación y configuración

**Requisitos**

- Node.js **20 o 22** (el `Dockerfile` compila con `node:20-alpine`; CI usa Node 22).
- `npm` (hay `package-lock.json`) o `pnpm` (hay `pnpm-lock.yaml`). Cualquiera de los dos, pero no ambos en el mismo árbol de trabajo.
- Acceso a las APIs del stack (CRM, auth, flujos). Sin ellas la aplicación arranca y muestra el asistente de instalación, pero no hay datos.

```bash
git clone https://github.com/alejotache25/sservitium-crm-frontend.git
cd sservitium-crm-frontend
npm ci                # o: pnpm install
cp .env.example .env.local
```

**Variables de entorno** (tomadas de `.env.example`; todas se resuelven en build para el modo Vite, o en arranque para la imagen Docker):

| Variable | Obligatoria | Para qué |
|---|---|---|
| `VITE_APP_ENV` | sí | Entorno (`development`, `staging`, `production`) |
| `VITE_API_URL` | sí | API del CRM; el cliente le añade `/api/v1` |
| `VITE_AUTH_API_URL` | sí | Servicio de autenticación (tokens y RBAC) |
| `VITE_EVOAI_API_URL` | sí | Servicio de agentes/IA |
| `VITE_EVOFLOW_API_URL` | sí | Motor de flujos (journeys, campañas) |
| `VITE_AGENT_PROCESSOR_URL` | sí | Procesador de agentes |
| `VITE_TINYMCE_API_KEY` | opcional | Editor de correo; sin clave usa `no-api-key` |
| `VITE_RECAPTCHA_SITE_KEY` | opcional | reCAPTCHA en formularios públicos |
| `VITE_CLARITY_PROJECT_ID` | opcional | Analítica Microsoft Clarity |

`docker-entrypoint.sh` también reconoce `VITE_WS_URL` para el canal de WebSocket. Ninguna de estas variables debe contener secretos de terceros: son valores públicos embebidos en el bundle del navegador.

## Ejecución y uso

```bash
npm run dev        # servidor de desarrollo en http://localhost:5173 (puerto estricto)
npm run build      # tsc -b && vite build  → dist/
npm run preview    # sirve el build de producción
npm run lint       # ESLint con la línea base de supresiones
npm run test       # Vitest (una pasada)
```

Scripts disponibles en `package.json`: `dev`, `build`, `lint`, `lint:fix`, `preview`, `test`. No hay `test:watch` ni `test:coverage` declarados.

**Con Docker**

```bash
docker build -t sservitium-crm-frontend .
docker run -p 8080:80 \
  -e VITE_API_URL=https://crm.example.com \
  -e VITE_AUTH_API_URL=https://auth.example.com \
  -e VITE_EVOAI_API_URL=https://ai.example.com \
  -e VITE_EVOFLOW_API_URL=https://flow.example.com \
  -e VITE_AGENT_PROCESSOR_URL=https://processor.example.com \
  sservitium-crm-frontend
```

La imagen compila con marcadores (`*_PLACEHOLDER`) y el entrypoint los sustituye al arrancar, así que un mismo artefacto sirve para varios entornos. Para el stack completo existe `docker-compose.yml` (14 servicios); sus valores por defecto son de referencia para un entorno de pruebas y **deben** sobrescribirse con un `.env` propio antes de cualquier despliegue accesible.

**Primer uso**: al no haber administrador, la aplicación redirige a `/setup`, donde el asistente crea la cuenta inicial. Después del alta, el acceso es por `/auth` y la bandeja por `/conversations`.

## Pruebas y resultados verificables

**Qué hay.** 255 archivos de prueba en `src/` (88 `.spec.ts` y 167 `.spec.tsx`), más 1 prueba end-to-end de Playwright en `e2e/audio-recording.spec.ts`.

**Cómo se ejecuta la suite completa** (Vitest sobre jsdom, con `src/test/setup.ts` que stubea `ResizeObserver`, `IntersectionObserver`, `PointerEvent` y `@tanstack/react-virtual`):

```bash
npm run test
# equivale a: vitest run
# configuración: vitest.config.ts → environment jsdom, globals, include src/**/*.spec.ts(x)
```

**Qué corre en CI** (`.github/workflows/test.yml`, Node 22):

1. `npm ci`
2. `npx tsc -b` — verificación de tipos de todo el proyecto
3. `npx vitest run` sobre una **lista curada de 43 archivos**, elegidos porque cada uno protege un comportamiento que no debe revertirse en silencio: `can()` guiado por datos y roles de sistema de solo lectura, iconos de roles coherentes con el detalle, fallback de cuerpo desnudo en campañas, búsqueda y orden preservados al recargar usuarios, mensaje del backend ante `422` de cuota, gating RBAC de cada control de escritura, paridad de claves i18n en `en`/`pt-BR` y en `macros.json` para los seis idiomas, entre otros.
4. Job aparte, solo en PR: `npx eslint` sobre los `.ts`/`.tsx` tocados, con `--prune-suppressions` sobre la línea base.

**Prueba end-to-end** (navegador real, micrófono simulado):

```bash
npx playwright test    # levanta `pnpm dev` en 127.0.0.1:5173 según playwright.config.ts
```

Verifica que la grabación de voz produzca un blob OGG/Opus válido (cabecera `OggS`), que es el contrato que exige WhatsApp Cloud.

**Estado de la verificación en esta revisión.** No ejecuté la suite: la revisión se hizo en modo solo lectura, sin `node_modules` ni instalación de dependencias. Los conteos de arriba provienen de `find` sobre el árbol, y la lista de CI, de leer el workflow. Para reproducir los resultados hay que correr `npm ci && npm run test` en una copia local.

## Seguridad y manejo de errores

**Sesión y tokens**
- El token de acceso se guarda en `localStorage` y se adjunta como `Authorization: Bearer` desde `authStore.getAuthHeader()`; el cliente de auth usa además `withCredentials` para la cookie de refresco.
- Un `401` **no** cierra la sesión por sí solo: `api.ts` solo invalida cuando el código está en `AUTH_INVALIDATION_ERROR_CODES` (`UNAUTHORIZED`, `INVALID_TOKEN`, `TOKEN_EXPIRED`, `MISSING_TOKEN`, `INVALID_CREDENTIALS`, `SESSION_EXPIRED`), que replica el catálogo del backend. El resto de casos pasa por una cola de refresco con un único refresco en vuelo.
- Los permisos se recargan y se limpian en el cierre de sesión; la caché no sobrevive al logout.

**Autorización**
- El control de acceso es doble: rutas (`PermissionRoute`, `RouterGuard`) y controles de interfaz (`can()`), cubierto por una spec dedicada a que todo control de escritura se oculte al negar y se dibuje al conceder.
- La UI oculta **no** autoriza: la fuente de verdad es el catálogo de recursos/acciones del servicio de autenticación. `src/config/permissionDomains.ts` solo agrupa la presentación y lo advierte de forma explícita, de modo que catálogo y pantalla no pueden divergir en silencio.
- Un fallo al cargar permisos se muestra como fallo con reintento, nunca como "lista vacía" (que se leería como "sin permisos" y escondería la causa).

**Datos sensibles en pantalla**
- Enmascaramiento visual de PII por cuenta (`mask_contact_pii`), con icono y tooltip; los administradores ven el dato completo.
- `src/lib/redactKeys.ts` define la lista de claves que nunca deben registrarse (`password`, `token`, `api_key`, `private_key`, `credit_card`, `ssn`, …) para los puntos de log y diagnóstico, con `***` como valor de reemplazo.

**Robustez**
- Envoltura de respuestas defensiva: solo se desenvuelve `{ success, data }` cuando el *shape* lo confirma; arrays y descargas pasan intactos, evitando el `undefined` silencioso.
- `ErrorBoundary` por vista y `PluginErrorBoundary` para extensiones; los plugins que fallan no derriban la consola.
- Mensajes de error tomados del backend (incluido el sobre de cuota `422`) en lugar del texto del status HTTP.
- `requestMonitor` marca fases del arranque para diagnosticar lentitud sin instrumentación externa.
- nginx sirve `/health` para el healthcheck del contenedor y enruta `/api/v1/journeys` al motor de flujos.

**Reporte de vulnerabilidades**
No abras un issue público: usa el reporte privado de GitHub o el canal indicado en [`SECURITY.md`](./SECURITY.md).

## Estado actual y próximos pasos

**Estado**
- Aplicación funcional y desplegada por contenedor: `docker-compose.yml` define el servicio `evocrm_frontend` apuntando al stack completo, y el `Dockerfile` de este repositorio es el que se construye.
- El CI ejecuta `npx tsc -b` como paso previo a los tests; en esta revisión **no** se ejecutó ni el typecheck ni la suite (sin `node_modules`, por la restricción de solo lectura).
- Historial de este clon: un solo commit visible (`--depth 1`). Es un espejo de trabajo, no un historial completo.
- Deuda heredada y conocida:
  - La suite completa no corre en CI: el propio workflow documenta que 160 archivos jsdom en workers forkeados tardan ~30 min y fallan por OOM, y por eso se ejecuta una lista curada de 43.
  - `eslint-suppressions.json` (~41 KB) es una línea base grande: el lint pasa por supresión, no por código limpio.
  - Conviven `package-lock.json` y `pnpm-lock.yaml`.
  - `docs/` solo contiene una imagen; `CHANGELOG.md` y buena parte de los comentarios siguen en portugués e inglés y con identificadores internos del proyecto original (`EVO-xxxx`).
  - Los assets del logo todavía se llaman `EVO_CRM.svg` / `EVO_CRM_light.svg`.

**Próximos pasos**
1. Reducir la deuda de mocking y arranque de jsdom para poder mover la suite completa a CI (la lista curada es un parche, no el destino).
2. Sacar de `docker-compose.yml` los valores por defecto (credenciales de servicios e IPs) y exigir un `.env` para levantar el stack.
3. Unificar el gestor de paquetes y retirar el lockfile sobrante.
4. Hacer configurable el catálogo de modelos de `ModelSelector` (hoy es una lista fija fechada) para que no requiera un despliegue al cambiar la oferta del proveedor.
5. Renombrar los assets de marca y completar la traducción de la documentación heredada.

## Autor

**Alejandro Tache** — [@alejotache25](https://github.com/alejotache25)

Desarrollo y adaptación del frontend del CRM de Sservitium sobre la base comunitaria de Evo CRM Frontend.

## Licencia

Este repositorio **no es de licencia propietaria**: incluye `LICENSE`, y es **Apache License 2.0 con condiciones adicionales de marca**:

1. No se puede eliminar ni modificar el LOGO ni la información de copyright de la consola o de las aplicaciones que usan los componentes de frontend.
2. Si el software se usa como parte de cualquier proyecto, incluidos sistemas cerrados, debe mostrarse una notificación clara de que se utiliza Evo CRM Frontend, visible para administradores y accesible desde la documentación o la configuración del sistema.

Los derechos y restricciones restantes siguen la Apache License 2.0. Los nombres y activos de marca están además regulados por [`TRADEMARKS.md`](./TRADEMARKS.md) y las atribuciones de terceros constan en [`NOTICE`](./NOTICE). Para uso comercial o relicenciamiento hay que contactar al titular original indicado en `LICENSE`.

Si el objetivo es distribuir este frontend como producto propietario, la licencia del repositorio hoy no lo permite: habría que sustituir `LICENSE`, `NOTICE` y `TRADEMARKS.md` por los del titular correspondiente y resolver los avisos de marca heredados.
