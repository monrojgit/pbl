# Propuesta: semanas 1–4 reorganizadas para desarrollo guiado por especificaciones (SDD) con IA

PBL – Arquitectura e Ingeniería de Software para Sistemas Transaccionales · 2027-1
Base: hojas `DistribucionTiempos` y `Pre-Planeador` de *PBL Trx - PBL.xlsx*.

## Idea central

Las semanas 1–4 funcionan como un **Sprint 0**. Al terminar la semana 4, cada equipo tiene:

1. Un problema entendido con el cliente y los procesos de negocio mapeados.
2. Un backlog de épicas priorizado y las HU de la primera versión, con criterios de aceptación.
3. La **constitución** del proyecto (spec-kit) y los acuerdos de uso de IA.
4. **Una** funcionalidad piloto especificada y aclarada (`spec.md`), lista para planear e implementar en la semana 5.
5. El plan de gestión y el plan de pruebas v1, derivados de lo anterior.

Se especifica a fondo **una funcionalidad a la vez**, no el sistema completo al comienzo.

## Restricciones respetadas

- Las sesiones de los profesores técnicos (1.2, 1.4, 3.2, 4.3) **no cambian**.
- Las horas por unidad del profesor del curso en las semanas 1–4 se mantienen: **U1 = 18 h** y **U5 = 6 h**, con 12 sesiones en total.
- *Gestión del tiempo* y *Presentaciones efectivas* (hoy 4.2 y 4.4) pasan a los espacios 7.2 y 8.2. Hoy esos espacios están vacíos o repiten "Jira y HU", así que las horas de U1 del semestre siguen iguales.

C = profesor del curso · T = profesor técnico. El nivel de IAG sigue la escala del programa.

---

## Semana 1 — El problema y el equipo

| Sesión | Prof. | Unidad | Tema / taller | Descripción | IAG |
|---|---|---|---|---|---|
| 1.1 | C | U1 | **Presentación del curso, del proyecto y de cómo se trabaja con IA** | PBL, cliente y proyecto. Valor, OKR y triple restricción (PMBOK 8). Panorama de SDD: sprints por fuera, una especificación por funcionalidad por dentro, y qué decide siempre una persona. Niveles de IAG del curso. Se lanza la encuesta CATME. | 1 |
| 1.2 | T | U3 | Introducción a los sistemas transaccionales | *Sin cambios.* | — |
| 1.3 | C | U1 | **Conformación de equipos y roles en un equipo con IA** | Tuckman y Belbin. Equipos según CATME. Roles: dueño de producto/especificación, facilitador, arquitecto y guardián de la constitución, responsable de calidad. La integración y el despliegue (manuales) son de todo el equipo. **Taller:** carta del equipo (acuerdos, reuniones, toma de decisiones). | 2 |
| 1.4 | T | U3 | Conexión a bases de datos con JDBC | *Sin cambios.* | — |

**Seguimiento (líder técnico):** puesta en marcha técnica. Accesos a la organización de GitHub, el agente de IA instalado y licencias verificadas.
**Avance esperado:** equipos y roles, carta del equipo, interesados, OKR del proyecto y guion inicial de entrevista.

## Semana 2 — Entender al cliente

| Sesión | Prof. | Unidad | Tema / taller | Descripción | IAG |
|---|---|---|---|---|---|
| 2.1 | C | U1 | **Enfoques de proyecto y gestión con IA** | Predictivo, ágil e híbrido. Tipos de reuniones y cómo hacerles seguimiento. **Taller:** diseñar el proceso del equipo: cadencia, ceremonias y *Definition of Ready* / *Definition of Done* de una especificación. | 2 |
| 2.2 | C | U5 | **Modelo en V y verificación en SDD** | Niveles y tipos de prueba. Correspondencia con spec-kit: `spec.md` ↔ aceptación, `plan.md` ↔ integración, `tasks.md` ↔ unitarias. Cómo verificar lo que genera un agente. | 2 |
| 2.3 | C | U1 | **Preparación de la elicitación** | Técnicas de elicitación y preguntas sobre procesos y reglas de negocio. Simulacro entre equipos. La IA puede sugerir preguntas; el guion final lo escribe el equipo. | 2 |
| 2.4 | C | U1 | **Reunión con el cliente** | Elicitación en vivo con las técnicas escogidas. Notas y acta con compromisos. | 1 |

**Seguimiento (profesor del curso):** revisión de las notas de elicitación y de los vacíos detectados.
**Avance esperado:** acta de elicitación, interesados validados, primer mapa de procesos *as-is* y proceso del equipo (DoR/DoD).

## Semana 3 — De la necesidad al backlog

| Sesión | Prof. | Unidad | Tema / taller | Descripción | IAG |
|---|---|---|---|---|---|
| 3.1 | C | U1 | **Procesos de negocio, alcance y transacciones de negocio** | Mapeo de procesos (BPMN ligero). En el proceso se identifican las **transacciones de negocio**: qué debe ser atómico, qué se puede compensar y qué es concurrente. EDT de producto = épicas. | 3 |
| 3.2 | T | U3 | Implementación manual del patrón DAO | *Sin cambios.* | — |
| 3.3 | C | U1 | **Backlog: HU, priorización, roadmap y riesgos** | El equipo escribe un borrador propio de HU. Luego la IA lo refina y el equipo justifica qué acepta y qué no. MoSCoW. Roadmap de alto nivel por sprint (hitos, sin ruta crítica de tareas de código). Riesgos, incluidos los de usar IA. | 3 |
| 3.4 | C | U5 | **Criterios de aceptación como pruebas** | Diseño de pruebas de caja negra (partición de equivalencias, valores límite) aplicado a escribir criterios de aceptación verificables (*Given/When/Then*). **Ejercicio:** encontrar los casos que la IA omitió en un conjunto de CA generado. | 3 |

**Seguimiento (profesor del curso):** revisión del backlog y elección de la **funcionalidad piloto**. Debe ser pequeña, tocar al menos dos entidades y tener una regla de atomicidad clara.
**Avance esperado:** mapa de procesos con las transacciones marcadas, épicas priorizadas, HU de la primera versión con CA y roadmap por sprint.

## Semana 4 — Constitución y primera especificación

| Sesión | Prof. | Unidad | Tema / taller | Descripción | IAG |
|---|---|---|---|---|---|
| 4.1 | C | U1 | **Constitución del proyecto y acuerdos de IA** | Instalación de spec-kit y `/speckit.constitution`. Principios técnicos: stack, pruebas primero, límites de transacción explícitos y nada de superusuario en la BD. Acuerdos de equipo: revisión obligatoria de PR, qué no se delega al agente y cómo se registra el uso de IA. | 3 |
| 4.2 | C | U1 | **Primera especificación y estimación** | `/speckit.specify` y `/speckit.clarify` sobre la funcionalidad piloto. Revisión crítica de la especificación generada. Estimación por incertidumbre y esfuerzo de revisión (tallas o puntos relativos), no por horas de programación. Configuración de Jira (Pi2tools) y de la trazabilidad HU ↔ especificación ↔ rama ↔ PR, con la clave de Jira en la rama y los commits. | 3 |
| 4.3 | T | U3 | RDBMS: usuarios, roles y permisos | *Sin cambios.* Conecta con el principio de la constitución "nada de superusuario". | — |
| 4.4 | C | U5 | **Plan de pruebas derivado de las especificaciones** | *(Se mueve desde 2.1.)* Plan de pruebas: alcance, niveles según el modelo en V, criterios de entrada y salida, y trazabilidad CA → caso de prueba. Base para la entrega "Plan y escenarios de pruebas". | 3 |

**Seguimiento (líder técnico):** revisión técnica de la constitución y de la especificación piloto.
**Avance esperado:** `constitution.md`, acuerdos de IA, `specs/001-<piloto>/spec.md` aclarado, modelo ER borrador (entidades de la especificación) y plan de pruebas v1.
**Entrega:** Plan de gestión del proyecto (ver contenido abajo).

---

## Cambios en artefactos y entregas

| Artefacto / entrega | Antes | Propuesta |
|---|---|---|
| Plan y escenarios de pruebas (5 %) | Semana 2 | **Semana 5.** Los escenarios salen de los CA de las HU. |
| Plan de gestión del proyecto (5 %) | Semana 4 | Semana 4, con este contenido: equipo y roles, carta del equipo, proceso (cadencia, DoR/DoD), interesados y comunicaciones (una página), backlog priorizado y roadmap, riesgos, **constitución y acuerdos de IA**. |
| Matriz de descomposición funcional | Semana 3 | **Se elimina.** Repite las épicas e HU. |
| CU contextual | Semana 2 | Opcional. |
| Mapeo de procesos de negocio | Semana 3 | Semanas 2–3, **con más peso**: ahí se identifican las transacciones de negocio. |
| Modelo ER | Semana 3 | Borrador en la semana 4; se formaliza con RDBMS (semanas 5–6) y la entrega de la semana 6. |
| Diagramas de secuencia | Semana 4 | **Semanas 5–6**, como parte de `plan.md` y después de patrones (5.3). |
| TSP (registro personal de tiempo y LOC) | Semana 2 | **Se quita.** Esas métricas pierden sentido con código generado. |
| EDT / cronograma con ruta crítica | Semanas 3–4 | Se reduce a EDT de producto y roadmap por sprint. |
| Taller de Planner / MS Project | 6.1 | Ya reemplazado en la columna nueva por la Review del Sprint 0; se mantiene así. |

## Movimientos fuera de las semanas 1–4

| Sesión | Antes | Propuesta | Razón |
|---|---|---|---|
| Gestión del tiempo | 4.2 | **7.2** (hoy "weekly", sin contenido) | Da tiempo de confirmar el tallerista con Bienestar Universitario. Llega cuando empieza la presión del Sprint 1. |
| Presentaciones efectivas | 4.4 | **8.2** (hoy repite "Jira y HU") | Queda justo antes de la primera Sprint Review (semana 9) y de la Justificación de diseño. |

## Consecuencia para la semana 5

La funcionalidad piloto pasa por `/speckit.plan` → `/speckit.tasks` → `/speckit.implement` como esqueleto funcional (*walking skeleton*). Ese recorrido coincide con lo que la semana 5 ya espera (proyecto base, repositorios, capas, configuración de BD) y con las sesiones 5.2 (CRUD JDBC) y 5.3 (patrones). Así, la Review del Sprint 0 (6.1) revisa algo que funciona.

## Sugerencia para los profesores técnicos (no cambia su planeación)

En JDBC, DAO y RDBMS: **primero a mano, luego se lo piden al agente y comparan.** Los estudiantes necesitan saber hacerlo para poder revisar lo que el agente genera.

## Decisiones que hay que tomar antes del semestre

1. **Agente de IA y licencias:** *decidido el 14/12/2026*: cada estudiante usa el que pueda pagar; opciones gratuitas: Gemini CLI y OpenCode. Hay que verificar en la semana 1 que todos tengan al menos una funcionando.
2. **Herramienta de seguimiento:** *decidido el 14/12/2026*: Jira (Pi2tools).
3. **Disponibilidad del cliente** para la reunión de la semana 2 (2.4).
4. **Constitución base del curso:** si el curso entrega principios mínimos comunes que cada equipo extiende. *Pendiente: se revisará en reunión.*
5. **Alcance de la funcionalidad piloto:** si la define cada equipo o el curso propone una común.
