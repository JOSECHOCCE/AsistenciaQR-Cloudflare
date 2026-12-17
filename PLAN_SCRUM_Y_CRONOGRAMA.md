# Plan Scrum y cronograma de desarrollo

**Proyecto:** Sistema de Control de Ingreso y Asistencia Escolar Diaria en Aula (v3)
**Institución:** I.E.P. María Parado de Bellido — Ayacucho
**Documento:** Proceso Scrum, backlog y plan de 7 sprints para ClickUp
**Versión:** 2.0 · **Fecha:** 2026-12-16
**Ciclo planificado:** 10 de septiembre de 2026 → 14 de diciembre de 2026

> Documento de planificación. No sustituye las fuentes normativas (`README.md`, `docs/`, `backlog/`, `control/estado_implementacion.md`). Las fechas son una línea base; la evidencia real vive en `control/evidencias/` y en los commits.

---

## 1. Propósito

Definir el proceso Scrum completo y el cronograma del sistema, con todos los artefactos necesarios para cargarlo en **ClickUp**:

- Épicas, historias de usuario, tareas, subtareas y bugs.
- 7 sprints con fechas, objetivos, alcance y gates.
- Tableros (boards), vistas y campos personalizados.
- Definition of Ready / Done, ceremonias, métricas y riesgos.

El paquete de importación está en `clickup/`:
`clickup_backlog.csv`, `README_CLICKUP.md` y `PROMPT_AGENTE.md`.

---

## 2. Producto, visión y objetivo

### 2.1 Visión

> Controlar el ingreso al colegio y la asistencia diaria en aula de ~800 estudiantes, con registros verificables, supervisión institucional y consulta familiar, conservando integridad, responsabilidad e historial; sin confundir puerta con aula ni deducir asistencia de un escaneo aislado.

### 2.2 Product Goal

Entregar en Fase 1 un sistema web operativo para **Puerta**, **Aula**, **supervisión**, **portal familiar** y **reportes**, con identidad y permisos revalidados en servidor, cierre de aula atómico, correcciones auditadas y evidencia real de cada incremento, listo para un piloto institucional autorizado.

### 2.3 Reglas de producto que el equipo no puede romper

- Puerta y Aula son **independientes**; ninguna exige ni fabrica el registro de la otra.
- Horarios reales **configurables**; no se fijan horas de ejemplo.
- Aula: **una vez por día y por sección anual**; el salón físico no identifica al grupo.
- Sesión no iniciada o incompleta = **pendiente**, nunca falta automática.
- Registro: **preview → confirmación → commit**; un QR detectado no acredita la operación.
- **Responsable único** por sesión; cierre versionado; correcciones auditadas.
- Tutor de sección = asignación **TEACHER**; GUARDIAN = apoderado; el tutor **no edita puerta**.
- Puntualidad `ROLL_CALL` por procedimiento, **no** por hora de escaneo.
- **Sin notificaciones de asistencia en Fase 1**.
- **Sin datos reales de menores** en pruebas, IA, logs ni capturas.

---

## 3. Marco de trabajo

| Elemento | Decisión |
|---|---|
| Marco | Scrum 2020, un solo equipo |
| Ciclo | **10 sep 2026 → 14 dic 2026** (14 semanas) |
| Sprints | **7 sprints** + release final (S1 corto de 7 días hábiles) |
| Equipo | PO + SM + 4 Developers |
| Entrega | Incremento en `main` y staging al cierre de cada sprint |
| Unidad de trabajo | Historia de usuario → tarea/subtarea con ID, evidencia y commit |
| Fuente de verdad | Git + `control/estado_implementacion.md` + `control/evidencias/` |

---

## 4. Roles y responsabilidades

### 4.1 Product Owner — Director del colegio

| Responsabilidad | Detalle |
|---|---|
| Visión y prioridad | Ordena el Product Backlog por valor, riesgo y dependencia |
| Aceptación | Valida incrementos en Review y aprueba diseño visible |
| Alcance | Autoriza cambios, piloto, datos reales y despliegues |
| Disponibilidad | ~4 h/semana: martes 11:00, miércoles 15:00 y Review |
| Límite | No decide cómo implementar; no aprueba sin evidencia |

### 4.2 Scrum Master — Compañero designado

| Responsabilidad | Detalle |
|---|---|
| Facilitación | Planning, Daily, Refinamiento, Review y Retrospectiva |
| Impedimentos | Registro, escalamiento y cierre en ≤ 24 h hábiles |
| Proceso | DoR, DoD, WIP, evidencia por tarea y tablero actualizado |
| Métricas | Velocidad, burn-down, flujo acumulado y bugs abiertos |
| Límite | No prioriza (PO) ni implementa trabajo comprometido |

### 4.3 Equipo de desarrollo — 4 personas

| Integrante | Foco principal | Aportes |
|---|---|---|
| **Dev 1** | Backend y base de datos | PostgreSQL, migraciones, RLS, idempotencia, outbox, jobs |
| **Dev 2** | Frontend y UX | Next.js/React, Tailwind, accesibilidad, prototipos |
| **Dev 3** | Integración Puerta/Aula | Cámara/QR, contratos API, preview–confirmación–commit |
| **Dev 4** | QA, automatización y operación | Vitest, PostgreSQL real, CI, rendimiento, respaldo, despliegue |

**Reglas:** un constructor y un revisor distinto por tarea; pareja en reglas críticas; nadie cierra sin evidencia; la especialización no evita revisiones cruzadas.

### 4.4 Interesados

Dirección del colegio, personal de puerta, docentes/tutores, apoderados y responsable de privacidad.

---

## 5. Artefactos y jerarquía en ClickUp

### 5.1 Jerarquía

```
Espacio: Asistencia Escolar v3
└── Carpeta: Fase 1
    └── Lista: Backlog general
        ├── Épica        (Type = Epic)
        ├── Historia     (Type = Story, campo Epic)
        ├── Tarea        (Type = Task)
        ├── Subtarea     (Type = Subtask, Parent = historia)
        └── Bug          (Type = Bug, campo Epic)
```

ClickUp permite **2 niveles**: historia → subtarea. Por eso las épicas se representan como tareas con `Type = Epic` y se vinculan con el campo personalizado **Epic**; las historias son tareas de primer nivel y las tareas reales del backlog son sus **subtareas**.

### 5.2 Campos personalizados

| Campo | Tipo | Valores |
|---|---|---|
| Type | Dropdown | Epic, Story, Task, Subtask, Bug |
| Epic | Dropdown | EP-01 … EP-17 |
| Sprint | Dropdown | S1 … S7, Release |
| Story Points | Número | 1, 2, 3, 5, 8, 13 |
| Gate | Dropdown | G0, G1, G2, G3, G4, G5 |
| Evidence | URL | Enlace a `control/evidencias/` |
| DoD | Checkbox | Verificado |
| Severity | Dropdown | Crítica, Alta, Media, Baja (solo bugs) |

### 5.3 Estados

`BACKLOG → READY → IN PROGRESS → REVIEW → DONE` y `BLOCKED` como estado lateral.

### 5.4 Trazabilidad

```
Requisito (docs/04) → Historia (US-xx) → Tarea (T-xxx) → Sprint → Commit
→ Evidencia (control/evidencias) → Estado (control/estado_implementacion)
```

---

## 6. Eventos y calendario

| Evento | Cuándo | Timebox | Salida |
|---|---|---|---|
| Sprint Planning | Día 1 del sprint, 09:00 | 2 h | Sprint Goal y Sprint Backlog |
| Daily Scrum | Lun–Vie, 09:00 | 15 min | Plan del día e impedimentos |
| Refinamiento | Miércoles, 15:00 | 1 h | Historias con DoR |
| Sync PO–SM | Martes, 11:00 | 30 min | Prioridades y decisiones |
| Sprint Review | Último día, 15:00 | 1 h | Incremento aceptado o rechazado |
| Retrospectiva | Último día, 16:00 | 45 min | 1–3 acciones con responsable |
| Pre-planning | Día anterior al sprint, 16:00 | 30 min | Backlog ordenado |

**Regla:** la Review demuestra el sistema real con datos sintéticos; no se aceptan capturas ni maquetas como prueba.

---

## 7. Flujo, DoR y DoD

### 7.1 Flujo de una tarea

```
Refinamiento → DoR → Planning → Rama corta → Prueba de comportamiento
→ Implementación → Pruebas enfocadas → Typecheck + revisión de seguridad
→ PR revisado → Merge → Staging → Aprobación PO (si es visible)
→ Evidencia → DONE
```

### 7.2 Definition of Ready

1. ID y objetivo verificable.
2. Requisito y reglas identificadas.
3. Dependencias resueltas o planificadas.
4. Criterios de aceptación positivos y negativos.
5. Contrato/modelo afectado identificado.
6. Diseño visual aprobado si aplica.
7. Casos de prueba definidos.
8. Estimada y dividida en ≤ 2 días.
9. Sin decisión bloqueante pendiente.

### 7.3 Definition of Done

- [ ] Código integrado en `main` con commit.
- [ ] Reglas y contratos cubiertos por pruebas.
- [ ] Casos positivos y negativos ejecutados.
- [ ] Migración reproducible cuando aplica.
- [ ] Permisos, errores y recuperación revisados.
- [ ] `typecheck` y CI en verde.
- [ ] Revisión de seguridad `PASS` cuando amerita.
- [ ] Revisión visual aprobada cuando aplica.
- [ ] Evidencia en `control/evidencias/T-XXX.md`.
- [ ] `control/estado_implementacion.md` actualizado.
- [ ] Sin datos reales de menores ni secretos.

---

## 8. Estimación y capacidad

| Concepto | Cálculo |
|---|---|
| Developers | 4 |
| Días por sprint | 10 (S1: 7) |
| Horas efectivas/día | 6 |
| Capacidad bruta | 240 h/sprint |
| Ceremonias y soporte | −15 % ≈ 36 h |
| Capacidad neta | ≈ 204 h ≈ 50 SP |
| Colchón | −10 % ≈ 5 SP |
| **Compromiso** | **45 SP/sprint** |

- Escala Fibonacci: 1, 2, 3, 5, 8, 13. Referencia: 1 SP ≈ 4 h.
- S1 (7 días): capacidad ≈ 35 SP.
- Velocidad se recalibra desde S2 con datos reales.
- Total planificado: **≈ 310 SP** de capacidad en 7 sprints.
- **Cálculo de velocidad:** suma de Story Points de las historias (`Type = Story`); las subtareas y bugs usan la columna como estimación de referencia y no se suman a la velocidad.
- Distribución de historias por sprint: S1 24 SP · S2 29 SP · S3 44 SP · S4 32 SP · S5 50 SP · S6 47 SP · S7 29 SP.

---

## 9. Épicas

| ID | Épica | Tareas del backlog |
|---|---|---|
| EP-01 | Fundación y entorno reproducible | T-FND-01 … 06 |
| EP-02 | Identidad, acceso y permisos | T-IAM-01 … 04 |
| EP-03 | Estructura escolar, horarios y calendario | T-SCH-01 … 05 |
| EP-04 | Estudiantes, fotografía y padrón | T-STU-01 … 06 |
| EP-05 | Familias y vínculos verificados | T-FAM-01, T-FAM-02 |
| EP-06 | Carnets y credenciales QR | T-QR-01 … 03 |
| EP-07 | Puerta | T-GAT-01 … 07 |
| EP-08 | Aula | T-CLA-01 … 12 |
| EP-09 | Correcciones y justificaciones | T-COR-01 … 04 |
| EP-10 | Supervisión y panel del tutor | T-SUP-01 … 05 |
| EP-11 | Portal familiar | T-POR-01 … 04 |
| EP-12 | Reportes y exportaciones | T-REP-01 … 04 |
| EP-13 | Operación, jobs y continuidad | T-OPS-01 … 11 |
| EP-14 | Calidad no funcional y seguridad | T-NF-01 … 10 |
| EP-15 | Frontend e integración visual | T-UX-00 … 34 (~70) |
| EP-16 | Auditoría, piloto y entrega | T-REL-01 … 03 |
| EP-17 | Fase 2 (opcional, no comprometida) | T-F2-01 … 05 |

---

## 10. Historias de usuario

| ID | Historia | Como… | Quiero… | Para… | SP | Sprint | Épica |
|---|---|---|---|---|---|---|---|
| US-01 | Entorno reproducible y CI | equipo | un entorno reproducible con PostgreSQL, migraciones y pruebas | construir sin sorpresas | 8 | S1 | EP-01 |
| US-02 | Sistema visual y navegación | personal y familias | una identidad visual consistente y navegable | operar sin confusión | 8 | S1 | EP-15 |
| US-03 | Inicio de sesión verificado | usuario | autenticarme con identidad y sesión individual | acceder solo a mi ámbito | 8 | S1 | EP-02 |
| US-04 | Invitación, recuperación y MFA | usuario | activar mi cuenta y recuperarla con MFA | mantener acceso seguro | 8 | S2 | EP-02 |
| US-05 | Roles, grants y revocación | administrador | asignar y revocar permisos por ámbito | controlar privilegios | 5 | S2 | EP-02 |
| US-06 | Estructura escolar anual | administrador | crear año, niveles, grados, secciones y aulas | organizar la operación | 8 | S2 | EP-03 |
| US-07 | Horarios y calendario | administrador | versionar horarios y suspensiones | operar con horarios reales | 8 | S2 | EP-03 |
| US-08 | Docentes, tutores y reemplazos | administrador | asignar docentes, tutores y reemplazos | cubrir secciones | 5 | S3 | EP-03 |
| US-09 | Estudiantes y foto privada | administrador | registrar estudiantes y proteger su foto | identificarlos con privacidad | 8 | S3 | EP-04 |
| US-10 | Padrón e importación segura | administrador | importar padrón con preview y commit atómico | evitar duplicados | 13 | S3 | EP-04 |
| US-11 | Vínculos familiares | administrador | vincular apoderados con verificación | habilitar el portal | 5 | S3 | EP-05 |
| US-12 | Carnets QR | administrador | emitir, lotear y revocar carnets | controlar accesos | 8 | S3 | EP-06 |
| US-13 | Personal y asignaciones | administrador | gestionar cuentas, turnos y secciones | operar puerta y aula | 5 | S3 | EP-15 |
| US-14 | Contexto y cámara de puerta | control | seleccionar punto/turno y escanear | registrar ingresos | 8 | S4 | EP-07 |
| US-15 | Preview y confirmación de ingreso | control | ver identidad y confirmar antes de guardar | evitar errores | 8 | S4 | EP-07 |
| US-16 | Ingreso manual y excepciones | control | registrar sin carnet y cerrar la jornada | cubrir contingencias | 8 | S4 | EP-07 |
| US-17 | Apertura de sesión de aula | docente | abrir la sesión del día por sección | registrar asistencia | 8 | S4 | EP-08 |
| US-18 | Presencia por QR y manual | docente | registrar presencia por QR o manual | completar la lista | 13 | S5 | EP-08 |
| US-19 | Puntualidad y rectificación | docente | registrar puntualidad por procedimiento y rectificar | reflejar la realidad | 8 | S5 | EP-08 |
| US-20 | Cierre atómico y reapertura | docente/dirección | cerrar el aula con resumen y reabrir auditado | conservar integridad | 8 | S5 | EP-08 |
| US-21 | Solicitudes y decisiones | apoderado/tutor | pedir y decidir correcciones | resolver discrepancias | 8 | S5 | EP-09 |
| US-22 | Justificaciones y enmienda | apoderado/dirección | justificar ausencias y enmendar padrón | mantener historial | 5 | S5 | EP-09 |
| US-23 | Panel diario y del tutor | dirección/tutor | ver el estado del día y mis secciones | supervisar | 8 | S5 | EP-10 |
| US-24 | Discrepancias e historial | dirección | detectar y gestionar discrepancias | cerrar brechas | 5 | S6 | EP-10 |
| US-25 | Portal familiar | apoderado | ver hoy, resumen, calendario e historial | seguir a mis hijos | 13 | S6 | EP-11 |
| US-26 | Indicadores y exportación | dirección | calcular indicadores y exportar CSV/PDF | reportar | 13 | S6 | EP-12 |
| US-27 | Idempotencia, outbox y jobs | equipo | operaciones seguras y jobs con lease | evitar duplicados | 8 | S6 | EP-13 |
| US-28 | Privacidad, respaldo y restauración | equipo | retener datos y restaurar el sistema | continuidad | 8 | S7 | EP-13 |
| US-29 | Integridad, RLS y concurrencia | equipo | garantizar aislamiento y cierres correctos | proteger datos | 8 | S6 | EP-14 |
| US-30 | Accesibilidad y rendimiento | equipo | cumplir WCAG 2.2 AA y metas de carga | servir a todos | 8 | S7 | EP-14 |
| US-31 | Auditoría, piloto y entrega | dirección/equipo | auditar, pilotear y transferir | cerrar Fase 1 | 13 | S7 | EP-16 |

### 10.1 Criterios de aceptación por historia (resumen)

| ID | Criterios clave |
|---|---|
| US-01 | Clon limpio arranca; migraciones reproducibles; CI valida tipos y pruebas |
| US-02 | Navegación coherente; foco visible; diseño aprobado por el PO |
| US-03 | Credenciales incorrectas fallan; sesión expira; permisos se revalidan en API |
| US-04 | Invitación de un uso; recuperación con MFA; sin filtrar existencia de cuentas |
| US-05 | Grants por ámbito; revocación efectiva; ocultar no es autorizar |
| US-06 | Año, grados y secciones válidos; sin duplicados; histórico protegido |
| US-07 | Horario versionado; suspensión aplicada; zona America/Lima |
| US-08 | Tutor es TEACHER; reemplazo con vigencia; tutor no edita puerta |
| US-09 | Foto privada; sin URL pública; desactivación conserva historial |
| US-10 | Preview con MATCH/DIFF; commit atómico e idempotente; sin duplicados |
| US-11 | Vínculo verificado; revocación inmediata; sin acceso cruzado |
| US-12 | QR en POST; emisión, lote y revocación auditadas; sin QR en logs |
| US-13 | Cuentas y turnos asignados; permisos por sección respetados |
| US-14 | Contexto obligatorio; cámara con error recuperable; sin registro sin confirmar |
| US-15 | Preview con identidad; confirmación explícita; commit real antes del éxito |
| US-16 | Manual controlado; motivo registrado; cierre de jornada con conteos |
| US-17 | Sesión única por día/sección; sin sesión no hay faltas |
| US-18 | QR y manual equivalentes en reglas; duplicado no duplica |
| US-19 | Puntualidad por procedimiento; rectificación antes de cierre |
| US-20 | Cierre atómico; resumen versionado; reapertura auditada |
| US-21 | Solicitud con motivo; decisión autorizada; historial conservado |
| US-22 | Justificación válida; enmienda versionada; sin borrar pasado |
| US-23 | Panel separa Puerta y Aula; tutor solo sus secciones |
| US-24 | Discrepancia detectada y resuelta con evidencia |
| US-25 | Solo estudiantes vinculados; Hoy separa puerta/aula; historial fiel |
| US-26 | Indicadores correctos; exportación autorizada y privada |
| US-27 | Reintento no duplica; outbox en el mismo commit; job sin doble ejecución |
| US-28 | Retención aplicada; respaldo y restauración ensayados |
| US-29 | RLS activo; concurrencia sin cierres parciales |
| US-30 | Teclado y foco; metas p95 medidas; sin depender del color |
| US-31 | Cobertura auditada; piloto conciliado; transferencia documentada |

---

## 11. Cronograma de sprints

### 11.1 Fechas

| Sprint | Inicio | Fin | Días hábiles | Capacidad | Gate |
|---|---|---|---|---|---|
| **S1** | jue 10 sep 2026 | vie 18 sep 2026 | 7 | 35 SP | G0 |
| **S2** | lun 21 sep 2026 | vie 2 oct 2026 | 10 | 50 SP | G1 |
| **S3** | lun 5 oct 2026 | vie 16 oct 2026 | 10 | 50 SP | G1 |
| **S4** | lun 19 oct 2026 | vie 30 oct 2026 | 10 | 50 SP | G2 |
| **S5** | lun 2 nov 2026 | vie 13 nov 2026 | 10 | 50 SP | G2–G3 |
| **S6** | lun 16 nov 2026 | vie 27 nov 2026 | 10 | 50 SP | G3 |
| **S7** | lun 30 nov 2026 | vie 11 dic 2026 | 10 | 50 SP | G4–G5 |
| **Release** | lun 14 dic 2026 | lun 14 dic 2026 | 1 | — | Entrega |

### 11.2 Sprint Goals y alcance

| Sprint | Sprint Goal | Alcance principal | Incremento demostrable |
|---|---|---|---|
| **S1** | Base reproducible, identidad y navegación | EP-01; US-01, US-02, US-03 | Entorno, login y marco visual |
| **S2** | Acceso completo y estructura escolar | EP-02; EP-03 (US-06, US-07); US-04, US-05 | Acceso, roles, año y horarios |
| **S3** | Datos maestros listos para operar | EP-03 (US-08), EP-04, EP-05, EP-06, US-13 | Padrón importado, familias y carnets |
| **S4** | Puerta operativa y aula iniciada | EP-07; EP-08 (US-17); US-14 a US-17 | Ingreso completo y sesión de aula |
| **S5** | Aula completa, correcciones y supervisión | EP-08 (US-18–20), EP-09, EP-10 (US-23) | Aula cerrada, correcciones y panel |
| **S6** | Portal, reportes y operación | EP-10 (US-24), EP-11, EP-12, EP-13, EP-14 (US-29) | Portal familiar, reportes y jobs |
| **S7** | Calidad, auditoría, piloto y entrega | EP-13 (US-28), EP-14 (US-30), EP-16 | Auditoría, piloto y transferencia |

### 11.3 Diagrama

```mermaid
gantt
    title Plan Scrum — 10 sep a 14 dic 2026
    dateFormat YYYY-MM-DD
    axisFormat %d/%m

    section Sprints
    S1 Base e identidad        :s1, 2026-09-10, 2026-09-18
    S2 Acceso y estructura     :s2, 2026-09-21, 2026-10-02
    S3 Datos maestros          :s3, 2026-10-05, 2026-10-16
    S4 Puerta y aula inicial   :s4, 2026-10-19, 2026-10-30
    S5 Aula y correcciones     :s5, 2026-11-02, 2026-11-13
    S6 Portal y reportes       :s6, 2026-11-16, 2026-11-27
    S7 Calidad y piloto        :s7, 2026-11-30, 2026-12-11
    Release Fase 1             :rel, 2026-12-14, 2026-12-14

    section Gates
    G0 Fundación               :milestone, g0, 2026-09-18, 0d
    G1 Identidad y datos       :milestone, g1, 2026-10-16, 0d
    G2 Puerta y aula           :milestone, g2, 2026-10-30, 0d
    G3 Correcciones y familia  :milestone, g3, 2026-11-27, 0d
    G4 Calidad                 :milestone, g4, 2026-12-11, 0d
    G5 Entrega                 :milestone, g5, 2026-12-14, 0d
```

---

## 12. Tableros de ClickUp

| Vista | Tipo | Configuración | Uso |
|---|---|---|---|
| **Product Backlog** | Board | Agrupar por Status; ordenar por prioridad | Refinamiento y planning |
| **Sprint actual** | Board | Filtro `Sprint = Sx`; columnas de estado | Trabajo diario |
| **Roadmap** | Timeline | Agrupar por Epic; fechas de historia | Vista de dirección |
| **Historias** | Table | Filtro `Type = Story`; mostrar SP y Epic | Seguimiento de avance |
| **Bugs** | Board | Filtro `Type = Bug`; agrupar por Severity | Corrección de errores |
| **Carga del equipo** | Workload | Por Assignee y SP | Balancear capacidad |
| **Calendario** | Calendar | Por Due Date | Ceremonias y entregas |
| **Dashboard** | Dashboard | Velocity, burn-up, bugs abiertos, DoD | Métricas del SM |

**Automatizaciones recomendadas:**

1. Al pasar a `REVIEW`, exigir campo `Evidence`.
2. Al pasar a `BLOCKED`, notificar al SM.
3. Al iniciar un sprint, crear tarea recurrente de Planning, Review y Retro.
4. Al cerrar el sprint, mover historias no terminadas a `BACKLOG`.

---

## 13. Bugs a corregir

> Defectos de referencia a **reproducir con datos sintéticos** antes de corregir. No se afirma que estén observados en producción; su descripción deriva de los riesgos documentados en `docs/19`.

| ID | Bug | Severidad | Sprint | Corrección esperada |
|---|---|---|---|---|
| BUG-01 | Reintento de confirmación de ingreso duplica el registro | Crítica | S4 | Idempotencia por clave y hash de cuerpo |
| BUG-02 | Sesión de aula incompleta se muestra como falta | Crítica | S5 | Estado pendiente, nunca falta automática |
| BUG-03 | Cierre de aula con resumen obsoleto permite confirmar | Crítica | S5 | Bloqueo y versión esperada |
| BUG-04 | Tutor puede editar registros de puerta | Crítica | S5 | Permisos por ámbito; tutor solo supervisa |
| BUG-05 | Puntualidad se deduce de la hora del escaneo | Alta | S5 | `ROLL_CALL` por procedimiento |
| BUG-06 | QR aparece en URL o log | Crítica | S4 | QR solo en POST; sin logs |
| BUG-07 | Zona horaria distinta de America/Lima | Alta | S2 | Reloj y horarios en zona correcta |
| BUG-08 | Importación permite duplicados de estudiante | Alta | S3 | Unique constraints y commit atómico |
| BUG-09 | Vínculo revocado sigue visible en portal | Crítica | S6 | Revalidación y revocación inmediata |
| BUG-10 | Exportación incluye estudiantes fuera del ámbito | Alta | S6 | Filtro por ámbito y permiso |
| BUG-11 | Cámara sin estado de error recuperable | Media | S4 | Error comprensible y reintento |
| BUG-12 | API no revalida permisos tras revocación | Crítica | S2 | Revalidación en servidor |

Cada bug se carga con subtareas: **Reproducir**, **Corregir** y **Regresión**. Los criterios de aceptación están en `clickup/clickup_backlog.csv`.

---

## 14. Inventario de tareas por historia

| Historia | Tareas/subtareas |
|---|---|
| US-01 | T-FND-01, T-FND-02, T-FND-03, T-FND-04, T-FND-05 |
| US-02 | T-UX-00-D, T-UX-00-I |
| US-03 | T-IAM-01, T-UX-01-D, T-UX-01-I |
| US-04 | T-IAM-02, T-UX-02-D, T-UX-02-I |
| US-05 | T-IAM-03, T-IAM-04 |
| US-06 | T-SCH-01, T-UX-03-D, T-UX-03-I |
| US-07 | T-SCH-02, T-SCH-03, T-SCH-04, T-UX-04-D |
| US-08 | T-SCH-05, T-UX-09-D, T-UX-09-I |
| US-09 | T-STU-01, T-STU-02, T-STU-03, T-UX-05-I |
| US-10 | T-STU-04, T-STU-05, T-STU-06, T-UX-07-D, T-UX-07-I |
| US-11 | T-FAM-01, T-FAM-02, T-UX-10-I |
| US-12 | T-QR-01, T-QR-02, T-QR-03, T-UX-11-I |
| US-13 | T-UX-08-D, T-UX-08-I |
| US-14 | T-GAT-01, T-GAT-02, T-UX-12-I |
| US-15 | T-GAT-03, T-GAT-04, T-UX-13-I |
| US-16 | T-GAT-05, T-GAT-06, T-GAT-07, T-UX-14-I |
| US-17 | T-CLA-01, T-CLA-02, T-UX-15-I |
| US-18 | T-CLA-03, T-CLA-04, T-CLA-06, T-UX-16-I, T-UX-17-I |
| US-19 | T-CLA-05, T-CLA-07 |
| US-20 | T-CLA-08, T-CLA-09, T-CLA-11, T-CLA-12, T-UX-18-I |
| US-21 | T-COR-01, T-COR-02, T-UX-21-I |
| US-22 | T-COR-03, T-COR-04, T-UX-22-I |
| US-23 | T-SUP-01, T-SUP-02, T-UX-24-I |
| US-24 | T-SUP-03, T-SUP-04, T-SUP-05 |
| US-25 | T-POR-01, T-POR-02, T-POR-03, T-POR-04, T-UX-26-I, T-UX-27-I, T-UX-28-I |
| US-26 | T-REP-01, T-REP-02, T-REP-03, T-REP-04, T-UX-23-I, T-UX-25-I |
| US-27 | T-OPS-02, T-OPS-03, T-OPS-04, T-OPS-05 |
| US-28 | T-OPS-06, T-OPS-07, T-OPS-08, T-OPS-09, T-OPS-10, T-OPS-11 |
| US-29 | T-NF-01, T-NF-02, T-NF-06 |
| US-30 | T-NF-03, T-NF-04, T-NF-05, T-NF-07, T-NF-08, T-NF-09, T-NF-10 |
| US-31 | T-REL-01, T-REL-02, T-REL-03 |

> El detalle completo (tipo, padre, épica, sprint, estado, prioridad, SP, responsable, fechas y criterios) está en `clickup/clickup_backlog.csv`.

---

## 15. Métricas

| Métrica | Frecuencia | Meta |
|---|---|---|
| Velocidad | Por sprint | 45–50 SP estables |
| Cumplimiento del Sprint Goal | Por sprint | ≥ 80 % |
| Burn-down | Diario | Sin estancamiento > 2 días |
| Tareas DONE con DoD | Por sprint | 100 % |
| Bugs críticos abiertos | Diario | 0 al cierre del sprint |
| Defectos escapados | Por sprint | Tendencia decreciente |
| Cobertura de reglas críticas | Por gate | 100 % |
| Aprobaciones visuales pendientes | Semanal | Visibles, nunca inventadas |
| Datos reales de menores | Continuo | Cero |

---

## 16. Riesgos

| Riesgo | Prob. | Impacto | Mitigación | Responsable |
|---|---|---|---|---|
| Calendario comprimido (14 semanas) | Alta | Alto | Prioridad por gates, paralelismo controlado, alcance negociado | PO + SM |
| Disponibilidad del PO | Alta | Alto | Horario fijo y decisiones asíncronas | SM |
| Datos reales de menores | Media | Crítico | Datos sintéticos y revisión de privacidad | PO + Dev 4 |
| Cambio de alcance | Media | Alto | Único punto de entrada; entra y sale algo de igual tamaño | PO |
| Dependencias entre épicas | Media | Medio | Refinamiento anticipado y parejas | SM |
| Cámara/red en puerta | Media | Alto | Modo manual y pruebas en dispositivo | Dev 3 |
| Deuda técnica | Media | Medio | DoD no negociable; 10 % de reserva | SM |
| Dependencia de una persona | Media | Alto | Revisiones cruzadas y documentación | Dev team |
| Piloto sin autorización | Baja | Alto | Gate G5 y conciliación diaria | PO |

---

## 17. Cambios y decisiones

1. Cambio de alcance: lo decide el PO y se refleja en el sprint siguiente.
2. Decisión técnica reversible: la toma el equipo y se documenta en el PR/ADR.
3. Decisión de producto: solo el PO, en `control/decisiones_y_configuracion.md`.
4. Contradicción material: se detiene el comportamiento afectado y se resuelve antes de continuar.
5. Cambio visual: prototipo en `public/design/` y aprobación explícita; el silencio no aprueba.

---

## 18. Checklist de cierre de sprint

- [ ] Tareas `DONE` con DoD y evidencia.
- [ ] No terminadas devueltas al backlog con estado real.
- [ ] Incremento desplegado en staging y demostrado.
- [ ] `control/estado_implementacion.md` actualizado.
- [ ] Aprobaciones pendientes visibles, sin inventar.
- [ ] Métricas publicadas.
- [ ] Acciones de retrospectiva con responsable y fecha.
- [ ] Sin datos reales de menores ni secretos.
- [ ] Siguiente sprint refinado.

---

## 19. Supuestos y límites

- Equipo full-time durante 14 semanas; PO ~4 h/semana.
- Staging con datos sintéticos autorizado.
- El piloto y los datos reales requieren autorización del PO.
- Fase 2 no se ejecuta sin autorización de canales y costos.
- Las fechas son línea base; los gates se cierran con evidencia, no con el calendario.
- Este documento no acredita cumplimiento histórico ni aprobaciones.

---

## Anexo A. Épica → sprint → gate

| Épica | Sprints | Gate |
|---|---|---|
| EP-01 Fundación | S1 | G0 |
| EP-02 Identidad | S1–S2 | G1 |
| EP-03 Estructura | S2–S3 | G1 |
| EP-04 Estudiantes | S3 | G1 |
| EP-05 Familias | S3 | G1 |
| EP-06 QR | S3 | — |
| EP-07 Puerta | S4 | G2 |
| EP-08 Aula | S4–S5 | G2 |
| EP-09 Correcciones | S5 | G3 |
| EP-10 Supervisión | S5–S6 | G3 |
| EP-11 Portal | S6 | G3 |
| EP-12 Reportes | S6 | — |
| EP-13 Operación | S6–S7 | G4 |
| EP-14 Calidad | S6–S7 | G4 |
| EP-15 Frontend | S1–S7 | Por pantalla |
| EP-16 Entrega | S7 + Release | G4–G5 |
| EP-17 Fase 2 | Posterior | Autorización |

## Anexo B. Glosario

| Término | Significado |
|---|---|
| Incremento | Versión usable que cumple la DoD |
| Sprint Goal | Objetivo verificable del sprint |
| DoR / DoD | Criterios de entrada / terminado |
| WIP | Trabajo en curso |
| Gate | Punto de control G0–G5 |
| Preview–confirmación–commit | Secuencia obligatoria de registro |
| ROLL_CALL | Asistencia de aula por procedimiento |
| Outbox | Evento publicado en el mismo commit |
| Lease/fencing | Coordinación de jobs sin doble ejecución |

---

*Fuentes normativas: `README.md`, `docs/`, `backlog/`, `control/estado_implementacion.md`. No inventar aprobaciones, pruebas ni resultados.*
