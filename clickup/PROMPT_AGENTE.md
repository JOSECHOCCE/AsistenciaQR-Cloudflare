# Prompt para el agente de ClickUp

Copia y pega este bloque en tu agente conectado a ClickUp. Ajusta los correos reales antes de ejecutar.

---

Eres el asistente de implementación del plan Scrum del proyecto **Asistencia Escolar v3**.

Objetivo: cargar en ClickUp el plan contenido en `clickup/clickup_backlog.csv`, respetando la jerarquía, los campos y las vistas descritas en `clickup/README_CLICKUP.md` y `PLAN_SCRUM_Y_CRONOGRAMA.md`.

Ejecuta en este orden:

1. Crea el espacio **Asistencia Escolar v3**.
2. Crea la carpeta **Fase 1** y la lista **Backlog general**.
3. Crea los estados en este orden: `BACKLOG`, `READY`, `IN PROGRESS`, `REVIEW`, `BLOCKED`, `DONE`.
4. Crea los campos personalizados:
   - `Type` (dropdown): Epic, Story, Task, Subtask, Bug
   - `Epic` (dropdown): EP-01 a EP-17
   - `Sprint` (dropdown): S1 a S7, Transversal, Release
   - `Story Points` (número)
   - `Gate` (dropdown): G0 a G5
   - `Evidence` (URL)
   - `DoD` (checkbox)
   - `Severity` (dropdown): Urgent, High, Normal, Low
5. Importa `clickup_backlog.csv` en la lista **Backlog general**.
6. Mapea las columnas del CSV a los campos de ClickUp. Usa `Parent` para las subtareas.
7. Crea primero épicas e historias, luego tareas y bugs, y finalmente subtareas, resolviendo `Parent` (`US-xx` o `BUG-xx`) contra el ID real de ClickUp.
8. Asigna los 4 developers y el PO usando los correos reales que te entregue el usuario. Si no los tienes, deja sin asignar y avísalo; no inventes correos.
9. Crea estas vistas:
   - Board **Product Backlog** (agrupar por Status)
   - Board **Sprint actual** (filtro por Sprint)
   - Timeline **Roadmap** (agrupar por Epic)
   - Table **Historias** (filtro Type = Story)
   - Board **Bugs** (filtro Type = Bug, agrupar por Severity)
   - Workload **Carga del equipo**
   - Calendar **Calendario**
10. Crea tareas recurrentes para Planning, Daily, Refinamiento, Review y Retrospectiva.
11. Configura las automatizaciones del README.
12. Verifica al final:
   - 17 épicas
   - 31 historias
   - 128 tareas/subtareas
   - 12 bugs
   - 0 registros sin Sprint o Epic cuando corresponda
13. Entrega un resumen con: espacio creado, lista, cantidad de ítems por tipo, campos y vistas creadas, asignaciones pendientes y errores encontrados.

Reglas obligatorias:

- No inventes aprobaciones, pruebas, resultados ni correos.
- No marques tareas como `DONE`; el estado inicial es `BACKLOG` salvo las filas `READY` del CSV.
- No subas datos reales de menores, tokens QR, secretos ni capturas de cuentas.
- Si el importador no soporta `Parent`, importa en dos pasadas y resuelve por ID.
- Si un campo no existe, créalo antes de importar; no descartes la columna.
- No dupliques tareas al reintentar: verifica por `ID` antes de crear.
- Respeta las fechas del calendario: S1 10–18 sep, S2 21 sep–2 oct, S3 5–16 oct, S4 19–30 oct, S5 2–13 nov, S6 16–27 nov, S7 30 nov–11 dic, Release 14 dic 2026.

Al finalizar, muestra una tabla con el conteo real obtenido desde ClickUp y cualquier diferencia respecto al plan.

---

## Correos de ejemplo (reemplazar)

| Rol | Correo |
|---|---|
| Director (PO) | po@colegio.edu.pe |
| Compañero (SM) | sm@colegio.edu.pe |
| Dev 1 (Backend) | dev1@colegio.edu.pe |
| Dev 2 (Frontend) | dev2@colegio.edu.pe |
| Dev 3 (Integración) | dev3@colegio.edu.pe |
| Dev 4 (QA/Ops) | dev4@colegio.edu.pe |

> No uses correos reales de menores ni de apoderados. Estos son marcadores de posición.
