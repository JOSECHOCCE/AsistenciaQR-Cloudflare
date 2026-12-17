# Importación a ClickUp — Asistencia Escolar v3

Este paquete permite cargar el plan Scrum completo en ClickUp.

## Archivos

| Archivo | Uso |
|---|---|
| `clickup_backlog.csv` | Backlog completo: 17 épicas, 31 historias, 128 tareas/subtareas y 12 bugs |
| `README_CLICKUP.md` | Estructura, campos, importación y tableros |
| `PROMPT_AGENTE.md` | Instrucción lista para entregar a un agente conectado a ClickUp |

## 1. Estructura recomendada

```
Espacio: Asistencia Escolar v3
└── Carpeta: Fase 1
    └── Lista: Backlog general
```

Una sola lista con todos los ítems es suficiente. Los sprints, épicas, tipos y bugs se separan con **vistas filtradas**, no con listas duplicadas.

Si prefieres listas por sprint, duplica la lista y filtra por el campo `Sprint`; no copies tareas manualmente.

## 2. Estados

Crear en este orden:

`BACKLOG` → `READY` → `IN PROGRESS` → `REVIEW` → `DONE`

Estado lateral: `BLOCKED`.

## 3. Campos personalizados

| Campo | Tipo | Valores |
|---|---|---|
| Type | Dropdown | Epic, Story, Task, Subtask, Bug |
| Epic | Dropdown | EP-01 … EP-17 |
| Sprint | Dropdown | S1 … S7, Transversal, Release |
| Story Points | Número | 0, 1, 2, 3, 5, 8, 13 |

> **Cálculo de velocidad:** sumar Story Points solo de filas `Type = Story`. Las subtareas y los bugs usan la columna como estimación de referencia y **no** se suman a la velocidad para evitar doble conteo.
| Gate | Dropdown | G0, G1, G2, G3, G4, G5 |
| Evidence | URL | Enlace a `control/evidencias/` |
| DoD | Checkbox | Verificado |
| Severity | Dropdown | Urgent, High, Normal, Low |

## 4. Orden de importación

### Opción A — Interfaz de ClickUp

1. Crear el espacio y la carpeta.
2. Crear la lista `Backlog general`.
3. Configurar estados y campos personalizados de las secciones 2 y 3.
4. Importar `clickup_backlog.csv` en la lista.
5. Mapear columnas:
   - `Name` → Task Name
   - `Description` → Description
   - `Status` → Status
   - `Priority` → Priority
   - `Assignee` → Assignee (si los correos coinciden; si no, dejar sin asignar)
   - `StartDate` / `DueDate` → Start Date / Due Date
   - `Tags` → Tags
   - `StoryPoints` → Story Points
   - `Parent` → Parent (subtareas)
   - `Type`, `Epic`, `Sprint` → campos personalizados
6. Verificar que las subtareas quedaron bajo su historia (`Parent = US-xx`).
7. Si el importador no reconoce `Parent`, importar primero las filas `Epic`, `Story`, `Task` y `Bug`, y después las filas `Subtask` con el mapeo de padre por ID.

### Opción B — API / agente

1. Crear espacio, carpeta y lista.
2. Crear estados y campos personalizados.
3. Crear primero las filas `Epic` y `Story` (sin padre).
4. Crear las filas `Task` y `Bug`.
5. Crear las filas `Subtask` usando `parent` con el ID de ClickUp de la historia o bug correspondiente.
6. Resolver el `Parent` lógico (`US-xx` / `BUG-xx`) contra el ID real devuelto por ClickUp.
7. Asignar personas por correo real; el CSV usa nombres de rol.

> ClickUp solo admite **un nivel de subtarea**. Por eso la jerarquía es: épica (tarea con Type=Epic) → historia (tarea) → tarea/subtarea. La épica se vincula con el campo `Epic`, no con `parent`.

## 5. Vistas (tableros) a crear

| Vista | Tipo | Configuración |
|---|---|---|
| Product Backlog | Board | Agrupar por Status; ordenar por prioridad |
| Sprint actual | Board | Filtro `Sprint = Sx`; columnas de estado |
| Roadmap | Timeline | Agrupar por Epic |
| Historias | Table | Filtro `Type = Story`; columnas SP, Epic, Sprint |
| Bugs | Board | Filtro `Type = Bug`; agrupar por Severity |
| Carga del equipo | Workload | Por Assignee y Story Points |
| Calendario | Calendar | Por Due Date |
| Dashboard | Dashboard | Velocity, burn-up, bugs abiertos, DoD |

## 6. Automatizaciones

1. Al pasar a `REVIEW`, verificar que `Evidence` no esté vacío.
2. Al pasar a `BLOCKED`, notificar al Scrum Master.
3. Crear tareas recurrentes de Planning, Review y Retrospectiva por sprint.
4. Al cerrar el sprint, mover historias no terminadas a `BACKLOG`.

## 7. Calendario de sprints

| Sprint | Inicio | Fin | Gate |
|---|---|---|---|
| S1 | 2026-09-10 | 2026-09-18 | G0 |
| S2 | 2026-09-21 | 2026-10-02 | G1 |
| S3 | 2026-10-05 | 2026-10-16 | G1 |
| S4 | 2026-10-19 | 2026-10-30 | G2 |
| S5 | 2026-11-02 | 2026-11-13 | G2–G3 |
| S6 | 2026-11-16 | 2026-11-27 | G3 |
| S7 | 2026-11-30 | 2026-12-11 | G4–G5 |
| Release | 2026-12-14 | 2026-12-14 | Entrega |

## 8. Ceremonias como tareas recurrentes

| Tarea | Frecuencia | Responsable |
|---|---|---|
| Sprint Planning | Primer día de cada sprint | Scrum Master |
| Daily Scrum | Lun–Vie | Developers |
| Refinamiento | Miércoles | Product Owner + SM |
| Sprint Review | Último día del sprint | Product Owner |
| Retrospectiva | Último día del sprint | Scrum Master |

## 9. Verificación después de importar

- [ ] 17 épicas creadas.
- [ ] 31 historias con su `Epic` y `Sprint`.
- [ ] 128 tareas/subtareas con padre correcto.
- [ ] 12 bugs con severidad y sprint.
- [ ] Estados y campos personalizados operativos.
- [ ] Vistas filtradas funcionando.
- [ ] Asignados los 4 developers con correos reales.
- [ ] Sin datos reales de menores en descripciones, adjuntos ni evidencias.
- [ ] Las fechas coinciden con el calendario de la sección 7.

## 10. Notas

- Los responsables del CSV son roles (`Dev 1`, `Dev 2`, `Dev 3`, `Dev 4`, `Director (PO)`, `Compañero (SM)`). Reemplázalos por correos reales antes de automatizar notificaciones.
- Los bugs están redactados como **defectos a reproducir**, no como hechos observados. No cambies su estado a `DONE` sin evidencia.
- Las fechas y puntos son una línea base; se recalibran con la velocidad real.
- No cargues datos reales de menores, tokens QR ni secretos en ClickUp.
