# 30. Estilo arquitectónico y estructura del repositorio

Este documento resume cómo está organizado el sistema: qué estilo arquitectónico sigue, cómo se reparten las capas dentro de cada módulo, qué contiene cada carpeta del repositorio y cómo se despliega la demo en Cloudflare. Complementa a [11. Arquitectura C4](11_arquitectura_c4.md) y al [ADR-03](adr/ADR-03.md); si hay diferencias, prevalecen esos documentos.

## 1. Estilo seleccionado

El sistema es un **monolito modular**: una sola aplicación y una sola base de datos PostgreSQL, divididas internamente en módulos por área del negocio. Cada módulo tiene sus rutas de API, sus servicios y su acceso a datos, y se comunica con los demás mediante los contratos compartidos de `src/server/contracts`.

### Justificación

| Driver | Cómo lo responde el estilo |
| --- | --- |
| Consistencia de los registros | Una sola base permite transacciones locales: el ingreso y su evento se guardan juntos o no se guardan. |
| Tamaño del problema (unos 800 estudiantes) | Una aplicación atiende la carga sin la coordinación que exigirían varios servicios. |
| Equipo académico pequeño | Un repositorio, un despliegue y un conjunto de pruebas. |
| Costo bajo | La aplicación corre en un solo Worker y una base PostgreSQL administrada. |
| Mantenibilidad | Los módulos separados permiten cambiar un área sin afectar a las demás. |

Se descartaron los microservicios: con varias bases de datos y despliegues, habrían añadido coordinación distribuida sin una necesidad demostrada (ADR-03).

## 2. Capas dentro de cada módulo

| Capa | Qué contiene | Ejemplo en el repositorio |
| --- | --- | --- |
| Presentación | Pantallas y componentes de React | `src/ui/screens/GateScreen.tsx`, `src/ui/screens/StudentsScreen.tsx` |
| Interfaz HTTP | Rutas de la API REST versionada y controladores que validan sesión, permiso y entrada | `src/app/api/v1/gate`, `src/server/gate/gate_http.ts` |
| Aplicación | Servicios con las reglas del negocio | `src/server/gate/gate_service.ts`, `src/server/students/student_service.ts` |
| Persistencia e integraciones | Acceso a PostgreSQL por unidad de trabajo, migraciones y adaptadores externos | `src/server/db/unit_of_work.ts`, `src/server/students/student_transactions.ts`, `src/server/auth/identity_mail_brevo.ts` |

### Regla de dependencia

Las dependencias van hacia abajo: cada capa usa solo a la siguiente y nunca a la inversa.

```mermaid
flowchart TB
    UI["Presentación<br/>src/ui"] --> API["Interfaz HTTP<br/>src/app/api/v1 · *_http.ts"]
    API --> SVC["Aplicación<br/>*_service.ts"]
    SVC --> DATA["Persistencia e integraciones<br/>*_transactions.ts · db/unit_of_work.ts · adaptadores"]
    DATA --> PG[("PostgreSQL")]
```

Ejemplo, un escaneo en la puerta:

1. `GateScreen` lee el código QR y llama a `/api/v1/gate`.
2. `gate_http.ts` verifica la sesión, el rol y la clave de idempotencia.
3. `gate_service.ts` aplica las reglas: turno abierto, estudiante vigente y puntualidad.
4. La unidad de trabajo guarda el ingreso y su evento en una sola transacción.

## 3. Módulos del backend

| Carpeta en `src/server` | Responsabilidad |
| --- | --- |
| `auth` | Inicio de sesión, roles, invitaciones, recuperación de cuenta y correo de identidad |
| `structure` | Turnos, grados, secciones y calendario escolar |
| `students` | Padrón, importación desde Excel, fotos y promoción de año |
| `credentials` | Carnés con código QR en PDF |
| `gate` | Ingreso por lectura del QR y apertura programada de la jornada de puerta |
| `classroom` | Lista diaria de asistencia por sección |
| `corrections` | Correcciones y justificaciones con registro de quién, cuándo y por qué |
| `supervision`, `reports` | Panel de Dirección, indicadores y reportes en cola |
| `families` | Apoderados, vínculos y portal familiar |
| `operations`, `audit` | Operación, auditoría y tareas de mantenimiento |
| `workspace` | Contexto del usuario y navegación por rol |
| `db`, `contracts`, `utils` | Conexión y unidad de trabajo, contratos compartidos y utilidades |

## 4. Estructura del repositorio

| Carpeta o archivo | Contenido |
| --- | --- |
| `src/app` | Rutas de Next.js: páginas de acceso y API REST versionada en `api/v1` |
| `src/ui` | Interfaz en React: `screens`, `components`, `shell` y `lib` |
| `src/server` | Backend modular (sección 3) |
| `src/worker.ts` | Punto de entrada del Worker: peticiones HTTP, cron y consumidores de colas |
| `cloudflare.config.ts` | Configuración del Worker: dominio, enlaces a Hyperdrive, R2, Queues y AI |
| `db/migrations` | Migraciones SQL reversibles, cada una con su archivo `.down.sql` |
| `contracts` | Contrato OpenAPI 3.1.1, esquema de eventos y plantillas de importación |
| `tests` | Pruebas `unit`, `integration`, `contract`, `e2e` (Playwright) y `load` (k6) |
| `tools` | Procesos de fondo, datos de demostración y verificación del despliegue |
| `deploy` | Archivos de despliegue del piloto anterior en OCI |
| `.github/workflows` | Integración continua |
| `docs`, `docs/adr` | Especificación técnica y registros de decisiones |
| `backlog`, `qa`, `control` | Tareas, escenarios de aceptación y estado de implementación con evidencias |
| `design`, `public` | Diseño de pantallas y recursos estáticos |

## 5. Despliegue de la demo en Cloudflare

La demo corre en un Worker de Cloudflare (`asistencia-escolar-v3`), publicado en `https://demo.controldeasistenciampb.art`. Según [26. Handoff demo Cloudflare](26_handoff_demo_cloudflare.md), la base es Neon PostgreSQL, conectada desde el Worker mediante Hyperdrive.

```mermaid
flowchart TB
    U["Usuarios<br/>navegador o celular"] -->|HTTPS| W["Cloudflare Worker<br/>asistencia-escolar-v3<br/>Next.js + API v1"]
    W -->|Hyperdrive| PG[("PostgreSQL<br/>Neon")]
    W --> R2[("R2<br/>reportes y fotos")]
    W --> Q["Queues<br/>reportes e importación de fotos"]
    Q --> W
    C["Cron<br/>cada minuto"] --> W
    W --> AI["AI Gateway<br/>asistente de asistencia"]
    W --> M["Brevo<br/>correo de identidad"]
    W --> T["Telegram<br/>bot"]
```

| Pieza | Uso |
| --- | --- |
| Worker | Atiende la aplicación y la API, y ejecuta el cron y los consumidores de colas |
| Hyperdrive | Conexión con caché de conexiones hacia PostgreSQL |
| R2 | Almacenamiento de reportes generados y fotos de estudiantes |
| Queues | Generación asíncrona de reportes e importación de fotos por lote |
| Cron | Apertura de la jornada de puerta, correo de identidad pendiente, envíos de Telegram y mantenimiento de fotos |
| AI Gateway | Asistente de consultas sobre la asistencia |

El piloto en Oracle Cloud está documentado en [25. Plan de despliegue OCI](25_plan_despliegue_oci_staging.md).
