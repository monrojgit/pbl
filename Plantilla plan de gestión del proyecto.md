# Plantilla del plan de gestión del proyecto

**Entregable:** plan de gestión del proyecto (5 % de la nota, RAA1).
**Cuándo:** al final del Sprint 0, en la semana 4 o 5, después de la elicitación con el cliente. Se actualiza en cada cierre de sprint.
**Dónde:** en el repositorio del proyecto, como `docs/plan-de-gestion.md`.
**Extensión:** de 5 a 8 páginas. Cada sección enlaza a sus artefactos (tablero, cronograma, matriz de interesados) en lugar de copiarlos.
**Uso de IA:** nivel 2, planificación con IA. Pueden usarla para generar ideas y revisar el borrador, pero el documento final lo escribe el equipo, porque las decisiones de gestión son suyas.
**Lo que no va aquí:** las herramientas (gestión del trabajo, repositorio, ambientes, agente de IA) y la trazabilidad entre la historia y el PR se documentan en el entregable de configuración del ambiente.

> **Para el profesor.** Las herramientas se evalúan en el entregable de configuración del ambiente, y el enfoque, el calendario y los roles los define el curso (decidido el 17/12/2026). Quedan dos puntos por decidir. (1) El reporte propone subir este entregable al nivel 3 de IA. (2) Un desempeño de la Unidad 1 dice "plantear un proyecto… seleccionando un modelo de ciclo de vida", pero el equipo no elige el de su proyecto. Se puede cubrir con un ejercicio en clase sobre otro caso. El RAA1 no tiene este problema, porque pide configurar la estructura de gestión "considerando" el modelo de ciclo de vida, no elegirlo.

---

## Qué demuestra este plan

El plan muestra cómo el equipo va a **organizar, planear y controlar** el proyecto. No es el plan para la dirección del proyecto del PMBOK, que es mucho más extenso, ni el acta de constitución, que solo autoriza el proyecto.

| Sección | Qué evidencia | RAA1 / indicador |
|---|---|---|
| 1. El proyecto | Problema, objetivos, interesados y alcance | Marco de gestión |
| 2. El equipo | Asignación de los roles por sprint según las fortalezas | Conformación del equipo · 5-PI1 |
| 3. Definition of Ready y Done | Criterios que el equipo agrega a los mínimos del curso | Modelo de ciclo de vida |
| 4. Planeación | Metas por sprint, hitos, ruta crítica y presupuesto | Marco de gestión · 5-PI2 |
| 5. Seguimiento y control | Métricas, riesgos y seguimiento semanal | 5-PI2 |
| 6. Reuniones | Tipos, agenda, moderación y actas | 5-PI3 |
| 7. Control de cambios | Qué cambió en cada sprint y por qué | 5-PI2 |

---

## 1. El proyecto

**Problema u oportunidad.** En dos o tres oraciones: qué necesita el cliente y por qué un sistema transaccional lo resuelve.

**Objetivos.** De dos a cuatro objetivos medibles. Pueden escribirse como OKR.

| Objetivo | Resultado clave (cómo se mide) |
|---|---|
| | |

**Interesados.** Enlace a la matriz de interesados. Aquí, solo los tres o cuatro más importantes y cómo se gestiona cada uno.

| Interesado | Interés o poder | Estrategia | Responsable en el equipo |
|---|---|---|---|
| | | | |

**Alcance.** Enlace a la EDT. Es una **EDT de producto**: épicas y entregables, sin bajar a tareas de código. Aquí van las épicas y lo que queda **fuera del alcance**.

## 2. El equipo

Los roles y la regla de rotación los define el curso: dueño del producto, facilitador, arquitecto y asegurador de calidad (dos personas; una en el equipo de 4). Los roles rotan durante los sprints. El equipo decide **quién empieza en cada rol y en qué orden rota**.

**Integrantes y fortalezas.** Una fila por integrante (equipos de 5). Usen las fortalezas para decidir la primera asignación.

| Integrante | Fortalezas (Belbin) | Aspecto por mejorar |
|---|---|---|
| | | |

**Asignación de roles por sprint.**

| Integrante | Sprint 0 | Sprint 1 | Sprint 2 | Sprint 3 |
|---|---|---|---|---|
| | | | | |

Expliquen en dos o tres oraciones por qué cada integrante empieza en el rol que le asignaron.

**Acuerdos del equipo.** Enlace a la carta del equipo: horarios, canales, cómo se toman las decisiones y qué pasa si alguien no cumple. Incluye los acuerdos de uso de IA: para qué la usa el equipo y para qué no, y cómo se revisa lo que genera.

## 3. Definition of Ready y Definition of Done

El enfoque de trabajo, el calendario de sprints y los pasos de cada especificación los define el curso. El equipo parte de la Definition of Ready y la Definition of Done mínimas del curso y **agrega los criterios propios** que necesite su proyecto. Los criterios se aplican a cada historia de usuario (HU).

| Criterio | Ready o Done | Origen (curso o equipo) |
|---|---|---|
| Fusionada en la rama principal sin romper lo anterior y probada de forma manual en el ambiente | Done | Curso |
| | | |

## 4. Planeación

**Metas y épicas por sprint.** El calendario lo define el curso; el equipo define qué entrega en cada sprint. Cada integrante tiene al menos una épica por sprint. La épica es la unidad que se asigna; sus HU se planean y se siguen en la herramienta de seguimiento.

| Sprint | Meta | Épicas y responsable de cada una |
|---|---|---|
| Sprint 0 | | |
| Sprint 1 | | |
| Sprint 2 | | |
| Sprint 3 | | |

**Cronograma de hitos.** Enlace al cronograma. Se planea a nivel de **hitos y releases**, con las dependencias entre épicas, no a nivel de tareas de código.

**Ruta crítica.** Cuáles hitos o épicas están en la ruta crítica y qué holgura tienen los demás. Expliquen qué pasa si se atrasa uno de la ruta.

**Presupuesto base.** Por release:

| Release | Horas del equipo | Costo de las horas | Herramientas (licencias y consumo de IA) | Total |
|---|---|---|---|---|
| | | | | |

Indiquen los supuestos, por ejemplo el valor de la hora o el plan de la herramienta de IA.

## 5. Seguimiento y control

**Métricas.** Qué miden, cada cuánto y quién las actualiza.

| Métrica | Para qué sirve | Frecuencia | Responsable |
|---|---|---|---|
| Burndown | | | |
| Valor ganado | | | |
| | | | |

Una HU **cuenta como avance cuando está aceptada** y cumple la Definition of Done, no cuando el agente generó el código.

**Riesgos.** Los cinco más importantes, al menos uno sobre el uso de la IA.

| Riesgo | Probabilidad | Impacto | Respuesta | Responsable |
|---|---|---|---|---|
| | | | | |

**Seguimiento semanal.** Cómo se preparan para el weekly: quién publica el informe semanal y dónde, y cómo se registran los compromisos. En la herramienta de seguimiento se ven las épicas y las HU. En el weekly se revisa el avance de cada épica y, si alguien terminó, el equipo con el profesor aprueba una HU nueva: de su épica o, si no quedan, del backlog general.

## 6. Reuniones

| Reunión | Frecuencia | Participantes | Quién modera | Dónde queda el acta |
|---|---|---|---|---|
| Check-in del equipo | | | | |
| Weekly | Semanal | Equipo y profesor o líder técnico | | |
| Planeación de sprint | | | | |
| Review con el cliente | | | | |
| Retrospectiva | | | | |

**Agenda tipo.** La estructura que usan para sus reuniones internas y cómo hacen seguimiento a los compromisos.

## 7. Control de cambios

Se actualiza en cada cierre de sprint. Incluye las HU nuevas aprobadas en el weekly y las que vuelven al backlog.

| Fecha | Sprint | Qué cambió | Por qué |
|---|---|---|---|
| | Sprint 0 | Versión inicial | |

---

## Lista de chequeo antes de entregar

- [ ] Los objetivos se pueden medir.
- [ ] La EDT es de producto y llega solo hasta entregables.
- [ ] La asignación de roles cubre los cuatro sprints y sigue la rotación del curso.
- [ ] Cada integrante tiene al menos una épica en cada sprint.
- [ ] La Definition of Ready y la Definition of Done incluyen los mínimos del curso.
- [ ] El cronograma muestra la ruta crítica.
- [ ] El presupuesto incluye el costo de las herramientas de IA.
- [ ] Hay al menos un riesgo sobre el uso de la IA.
- [ ] Cada reunión tiene un responsable de moderar y un lugar para el acta.
- [ ] Los enlaces a los artefactos funcionan.
- [ ] Todo el equipo leyó el plan y puede explicar cualquier sección.
