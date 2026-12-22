# Propuesta: sesiones de la Unidad 1, una por una

PBL – Arquitectura e Ingeniería de Software para Sistemas Transaccionales · 2027-1
**Base:** los temas de las semanas 1 a 4 del planeador (versión del 21/12/2026), las decisiones de la reunión del 22/12/2026, la Unidad 1 del programa, la [Constitución del PBL](../Constituci%C3%B3n%20del%20PBL.md) y las decisiones registradas en el reporte.
**Estado:** propuesta para discutir.

**Cómo leerla:** lo que no tiene marca viene del planeador (temas de las semanas 1 a 4 que pasaste el 21/12/2026) o de una decisión ya tomada. Lo marcado con 💡 *sugerencia* lo propuse yo y **no está aprobado**.

---

## 1. Lo que hay que respetar

- **Horas.** La Unidad 1 tiene 18 sesiones de 2 h. Hay 9 en las semanas 1 a 4 y las demás en las semanas 6, 7, 8, 9, 12 y 16.
- **Decisiones tomadas:**
  - Equipos de 5, con uno de 4 como excepción, y cuatro roles (dos aseguradores de calidad; uno en el equipo de 4) que rotan durante los sprints, sin integrador. Se rota también en la semana 14 (22/12/2026; no va en el programa).
  - Primero el taller de conformación y luego los estudiantes eligen sus equipos (22/12/2026).
  - El equipo crea las épicas y las HU de forma manual y luego las refina con la IA. Quedan en Jira y en el repositorio (22/12/2026).
  - Uso responsable de la IA (22/12/2026): trabajo sin IA → revisión con IA → uso de la IA para completar → verificación o auditoría de lo generado.
  - La semana 16 conserva sus 8 horas (22/12/2026).
  - Al menos una épica por estudiante por sprint.
  - Épica para asignar, HU para seguir y especificación para construir.
  - Sprints de 3 semanas, con reviews en las semanas 6, 9, 12 y 16.
  - Pruebas y despliegue manuales.
- **No se trabajan en este PBL: riesgos, costos y presupuesto.** Serán temas del PBL Web (decidido el 21/12/2026 y precisado el 22/12/2026).
- **Saber Pro:** aquí se practican EDT, cronograma, ruta crítica y las fases del proyecto.
- **Entregas de la unidad:** plan de gestión (semana 4, 5 %) y Product Backlog con épicas, HU y especificaciones (semana 6, 10 %).

## 2. Cambios frente al planeador (todos son sugerencias)

1. **1.3** agrega el desarrollo asistido por IA como enfoque.
2. **2.3** agrega la carta del equipo con los acuerdos de IA.
3. **4.1** agrega la Definition of Ready y la Definition of Done.
4. **El valor ganado** se trabaja en las reviews de las semanas 9 y 12, **en horas y sin costos**.

---

## 3. Sesión por sesión

### Semana 1

**1.1 — Presentación del curso y del proyecto** *(clase magistral y taller corto)*
- Presentación del curso y del proyecto.
- Generalidades del proyecto según el PMBOK: definición de proyecto, triple restricción y conceptos generales.
- **Fases del proyecto** (inicio, planeación, ejecución, monitoreo y control, cierre).
- Un caso corto para ubicar en qué fase está un proyecto (pregunta tipo Saber Pro). 💡 *sugerencia*
- Panorama del trabajo con agentes de IA en el curso y niveles de uso de IA. 💡 *sugerencia*

**1.3 — Enfoques de proyecto y reuniones** *(taller de identificación de enfoques y taller de reuniones)*
- Enfoques predictivo, ágil e híbrido, y marcos metodológicos.
- **El desarrollo asistido por agentes de IA y guiado por especificaciones como enfoque híbrido:** iteraciones por fuera, especificaciones por dentro. 💡 *sugerencia* (lo pide el saber del programa; la ubicación aquí es sugerencia)
- Tipos de reuniones, preparación de la agenda, acta y seguimiento de acciones.

### Semana 2

**2.3 — Conformación de equipos y roles** *(taller de definición de roles)*
- Tuckman y Belbin. Identificación de roles y formación de equipos.
- **Después del taller, los estudiantes se eligen entre ellos** para formar los equipos (decidido el 22/12/2026).
- CATME. 💡 *sugerencia* Con la decisión anterior ya no serviría para armar los equipos; quedaría su uso para la coevaluación. Ver la nota al final.
- **Los cuatro roles del curso:** facilitador, dueño del producto, arquitecto y asegurador de calidad (dos personas). Rotan durante los sprints. No hay integrador: integrar es parte de la DoD.
- **Cada integrante tiene al menos una épica por sprint.**
- **Taller de definición de roles.**
- **Carta del equipo**: acuerdos, reuniones, toma de decisiones y **acuerdos de uso de IA** (para qué se usa, qué no se delega, cómo se registra y quién revisa). 💡 *sugerencia*

**2.4 — Reunión con el cliente** *(elicitación en vivo)*
- Aplicación de las técnicas de elicitación escogidas.
- El facilitador modera; se levanta el acta con los compromisos. 💡 *sugerencia*
- **Antes de la sesión (trabajo autónomo con una guía)** 💡 *sugerencia*: técnicas de elicitación y guion de preguntas sobre procesos y reglas de negocio. La IA puede sugerir preguntas; el guion lo escribe el equipo.

### Semana 3

**3.3 — Alcance, EDT, cronograma, ruta crítica y matriz de interesados** *(taller sobre los temas, no aplicado al proyecto)*
- **Alcance:** qué está dentro y qué queda fuera.
- **EDT:** descomposición hasta paquetes de trabajo, regla del 100 %, EDT orientada a entregables.
- **Cronograma:** actividades, hitos y dependencias; diagrama de red y Gantt.
- **Ruta crítica:** pase hacia adelante y hacia atrás, holgura total y libre, qué pasa cuando se atrasa una actividad.
- **Matriz de interesados**: poder–interés, nivel de involucramiento actual y deseado, y cómo se comunica con cada uno.
- *Ojo:* son cinco temas en 2 h, y el plan de gestión de la semana 4 pide aplicarlos al proyecto. Conviene preparar ejercicios cortos de ruta crítica tipo Saber Pro como trabajo autónomo. 💡 *sugerencia*

**3.4 — Backlog** *(taller de épicas y HU del proyecto)*
- Crear **épicas, HU y criterios de aceptación** del proyecto, en este orden (decidido el 22/12/2026):
  1. Leer e identificar el problema.
  2. Crear las épicas y las HU de forma manual, sin IA.
  3. Refinarlas con la IA, con sus criterios de aceptación.
  4. Montarlas en Jira y dejarlas también en el repositorio, para que el agente las use.
- Verificar lo que generó la IA: el equipo justifica qué acepta y qué no. 💡 *sugerencia* (aplica aquí el último paso de la secuencia de uso responsable)
- Partir de la EDT de producto. 💡 *sugerencia*
- Roadmap de épicas por sprint y asignación tentativa de épicas. 💡 *sugerencia*
- *Por aclarar:* qué son los "indicadores" del título.

### Semana 4

**4.1 — Gestión del proyecto en Jira** *(taller de estimación, priorización y uso de Jira)*
- Priorización con **MoSCoW**.
- Estimación con **planning poker** (puntos de historia).
- Estimar por incertidumbre y esfuerzo de revisión, no por horas de programación. 💡 *sugerencia*
- **Definition of Ready** como condición para estimar una HU, y **Definition of Done** en su parte de gestión (aceptada por el cliente, revisada por alguien distinto del autor). La parte técnica la definen los líderes técnicos. 💡 *sugerencia*
- Taller inicial de Jira: épicas e HU, tablero y reportes (**burndown** y **velocidad**).

**4.2 — Gestión del tiempo** *(taller de gestión efectiva del tiempo)*
- Actividad dinámica que permita planear, ejecutar y medir la administración del tiempo. Una idea: empezar de forma individual y luego acoplar de forma grupal.

**4.4 — Presentaciones efectivas** *(taller de presentaciones efectivas)*
- Por definir (así está en el planeador).

**Fuera de las sesiones de gestión:** los principios técnicos del proyecto y la primera especificación los trabajan los **líderes técnicos**. Las pruebas van en la **Unidad 5**, que aún no se ha revisado.

**Entrega:** plan de gestión del proyecto (semana 4). Pasarla al final de la semana 5, para que el equipo alcance a aplicar al proyecto lo de 3.3 y 4.1. 💡 *sugerencia*

### Semanas 6 a 16

Los títulos vienen del planeador. Los contenidos son sugerencia, salvo las reviews y planeaciones de sprint.

**6.1 — Review y retrospectiva del Sprint 0 · Planeación del Sprint 1**
- Review: plan de gestión y backlog.
- Retrospectiva leída con Tuckman. 💡 *sugerencia*
- Planeación: asignación de épicas, estimación de las HU del sprint y rotación de roles según lo defina el curso.

**7.2 — Weekly** *(seguimiento)*
- Reunión de seguimiento con cada equipo, como está en el planeador.

**8.2 —** En el planeador no tiene tema nuevo asignado.

**9.4 — Review y retrospectiva del Sprint 1 · Valor ganado · Planeación del Sprint 2**
- **Valor ganado en horas** 💡 *sugerencia*: valor planeado (VP) y valor ganado (VG), con la variación (SV) y el índice (SPI) del cronograma. Costo real, CV y CPI quedan para el PBL Web. Una HU suma valor solo cuando está aceptada.
- Velocidad real frente a la estimada; con ella se planea el Sprint 2.

**12.1 — Review y retrospectiva del Sprint 2 · Control · Planeación del Sprint 3**
- Segunda medición de valor ganado y burndown frente a la realidad.
- Control de cambios: qué cambió del plan y por qué, incluidas las HU nuevas aprobadas en las weeklies.
- Casos tipo Saber Pro para ubicar la fase del proyecto. 💡 *sugerencia*

**16.1 — Review final con el cliente**
- Producto desplegado y aceptación por épica.

**16.2 — Cierre del proyecto** 💡 *sugerencia*
- Fase de cierre: lecciones aprendidas, plan frente a lo ejecutado (alcance y cronograma), retrospectiva final y coevaluación.

**16.3 y 16.4** — Se conservan (22/12/2026): la semana 16 queda con 8 horas, también para poder hacer una súper entrega. Falta validar si se necesita tiempo para las actividades de evaluación de los SO.

---

## 4. Cobertura del programa

| Saber del programa | Sesiones |
|---|---|
| Teorías de la formación de equipos | 2.3, 6.1, 16.2 |
| Roles y responsabilidades en un equipo con IA | 2.3 |
| Técnicas de moderación y liderazgo en reuniones | 1.3, 2.4 |
| Enfoques prescriptivo, ágil e híbrido, incluido el desarrollo con agentes | 1.3 |
| Principios y reglas técnicas del proyecto | Líderes técnicos (fuera de estas sesiones) |
| Acuerdos de uso responsable de la IA | 2.3 💡 *sugerencia* y 3.4 (secuencia del 22/12/2026) |
| Matrices de interesados, EDT, cronograma, ruta crítica, ~~presupuesto base~~ | 3.3 (el presupuesto no se trabaja) |
| Valor ganado | 9.4, 12.1 (en horas) |
| Historias épicas, HU, criterios de aceptación y tareas | 3.4 |
| Especificaciones verificables a partir de épicas e HU | Líderes técnicos (fuera de estas sesiones) |
| Definition of Ready y Definition of Done | 4.1 💡 *sugerencia* |
| Puntos de historia y velocidad | 4.1, 6.1, 9.4 |
| Burndown | 4.1, 12.1 |

| Desempeño del programa | Sesiones |
|---|---|
| Explicar Tuckman y Belbin | 2.3 |
| Preparación y seguimiento de acciones de reuniones | 1.3, 2.4 |
| Plantear un proyecto ~~seleccionando~~ usando un modelo de ciclo de vida | 1.3 y el proyecto |
| Procesos de la gerencia; interesados, alcance, cronograma y costos | 1.1, 3.3 (sin costos) |
| Monitorear con una técnica cuantitativa | 9.4, 12.1 |
| Prácticas ágiles: estimación, planeación, especificación, seguimiento | 3.4, 4.1, 6.1 (la especificación, con los líderes técnicos) |

## 5. Puntos abiertos

- **Definition of Ready y Definition of Done:** la sugerencia es ponerlas en 4.1, junto con la estimación. Falta decidir.
- **Sesión 8.2:** falta asignarle tema.
- **Uso responsable de la IA:** ya está la secuencia. Falta definir en qué talleres se aplica y si hay un taller propio.
- **Semana 16:** falta validar qué necesitan las actividades de evaluación de los SO.

## 6. Lo que hay que ajustar en el programa

Riesgos, costos y presupuesto pasan al PBL Web. El texto del programa se ajusta a mano:
- **Saber:** "…método de ruta crítica **y elaboración de presupuestos base**". Hay que quitar la última parte.
- **Saber:** "Método de valor ganado para monitoreo y **control de costos**". Redacción propuesta: "Método de valor ganado para el monitoreo y control del avance del proyecto frente al cronograma." 💡 *sugerencia*
- **Desempeño:** "…usar herramientas para la gestión de interesados, alcance, cronograma **y costos**". Hay que quitar "y costos".

Por la decisión del 22/12/2026 sobre el ciclo de vida:
- **Desempeño:** "plantear un proyecto… **seleccionando** un modelo de ciclo de vida" pasa a "**usando** un modelo de ciclo de vida".

---

## Nota: ¿qué es CATME?

CATME (*Comprehensive Assessment of Team Member Effectiveness*) es una herramienta web de Purdue University para el trabajo en equipo en cursos. Tiene dos usos:
- **Formar equipos** (*Team-Maker*): los estudiantes responden una encuesta (horarios, habilidades, experiencia) y la herramienta arma equipos según los criterios que fija el profesor.
- **Coevaluación** (*Peer Evaluation*): cada estudiante califica su aporte y el de sus compañeros en cinco dimensiones (contribuir al trabajo, interactuar con el equipo, mantener el rumbo, esperar calidad y tener los conocimientos necesarios).

**No está aprobada.** El programa pide coevaluación, pero no nombra una herramienta. Los equipos los eligen los estudiantes (decidido el 22/12/2026), así que solo queda decidir si para la coevaluación se usa CATME, otra herramienta o un formulario propio. Puede requerir una suscripción institucional; habría que verificar si Icesi la tiene.
