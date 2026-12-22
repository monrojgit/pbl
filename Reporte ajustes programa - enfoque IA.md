# Ajustes al programa del curso para el enfoque de desarrollo con IA

**Curso:** Arquitectura e Ingeniería de Software para Sistemas Transaccionales (PBL) · 2027-1
**Documento revisado:** `arquitectura_e_ingenieria_de_software_para_sistemas_transaccionales_pbl.docx`
**Contrastado con:** `PBL Trx - PBL.xlsx` (DistribucionTiempos, Pre-Planeador, Evaluaciones)
**Propósito:** base de discusión para la próxima reunión del equipo docente.

---

## 1. Contexto

El curso se desarrollará con **desarrollo guiado por especificaciones (SDD)** usando **spec-kit** y agentes de IA. Cada especificación recorre el ciclo *constitución → especificación → aclaración → plan → tareas → implementación*. spec-kit es la herramienta actual; el programa no la nombra (principio 1 de la Constitución del PBL). El equipo escribe y revisa especificaciones y el agente genera la mayor parte del código.

Este enfoque cambia dónde está el esfuerzo y qué hay que evaluar:

- **Producir** artefactos (HU, diagramas, código, pruebas) cuesta poco.
- Lo que gana valor es **entender el problema, decidir, priorizar y verificar** lo que genera el agente.
- El riesgo principal es que el estudiante entregue un producto que funciona pero que **no entiende ni puede defender**.

El programa actual ya menciona la IA en RAA2 y RAA4 y define niveles de uso. Sin embargo, **no describe el enfoque SDD en ninguna parte**, y varias decisiones de evaluación no son coherentes con que el código lo escriba un agente.

### Perfil de entrada de los estudiantes

Los estudiantes están en sexto semestre. Lo que ya saben define qué se puede delegar a la IA y qué conviene que intenten primero.

| Curso previo o paralelo | Lo que aporta | Implicación para este curso |
|---|---|---|
| Dos cursos de ingeniería de software | Requisitos, HU, casos de uso, diagramas de clases y de secuencia | La notación y el modelado básico no se reenseñan; se pueden delegar a la IA y revisar. |
| Sistemas intensivos en datos | Modelo de datos relacional | El modelo de datos lo construyen ellos **completo**, no como boceto, y lo comparan con el de la IA. La Unidad 3 debe evitar repetir modelado y gestión de RDBMS ya vistos. |
| Seminario de ingeniería de software | Búsqueda y análisis de información con IA, fundamentos de computación en la nube, desarrollo asistido por IA con asistentes de consola, y frontend con SDD | El uso del agente y SDD no son nuevos: se reduce el tiempo de introducción. Lo nuevo es el ciclo completo de spec-kit aplicado a lógica de negocio y transacciones, sobre un backend propio. Revisar el solapamiento con la Unidad 4 (frontend) y aprovechar la base de nube para el despliegue. |
| Ingesoft 3 (en paralelo) | Arquitectura de software | Al inicio todavía no la han visto: el curso entrega una arquitectura de referencia y luego se coordinan ADR con Ingesoft 3 (ver 3.7, Unidad 2). |

**Invariantes de negocio (aporte propio de este curso).** Se propone que las especificaciones declaren los **invariantes de negocio** que las transacciones deben preservar. Ejemplos: "el saldo nunca es negativo" o "el inventario reservado no supera el disponible". Esto conecta directamente con la C de ACID: una transacción consistente lleva el sistema de un estado que cumple los invariantes a otro que también los cumple. Además, esos invariantes se convierten en pruebas verificables del código que genera el agente. Es un tema que hay que enseñar explícitamente (Unidad 1 o 3).

---

## 2. Resumen: los ajustes más importantes

| # | Ajuste | Sección | Prioridad |
|---|---|---|---|
| 1 | Describir el enfoque de desarrollo asistido por agentes de IA y guiado por especificaciones en la introducción y la metodología, sin nombrar la herramienta. Hoy no aparece. | Introducción, Metodología | Alta |
| 2 | Revisar los niveles de IAG de las evaluaciones. Algunos son incompatibles con el enfoque (p. ej., "Configuración del ambiente" en nivel 2). | Evaluación | Alta |
| 3 | Definir cómo se calcula el **factor individual** de los sprints (45 % de la nota) cuando los commits los genera un agente. | Evaluación | Alta |
| 4 | Darle a los **talleres disciplinares** nivel de IAG y peso en la nota. Hoy el programa dice que los expertos evalúan con talleres, pero no tienen porcentaje. | Evaluación | Alta |
| 5a | Definir la **organización de los equipos**: reparto por épica (dueño de épica y revisor distinto del autor) y mínimos del curso para evitar que una persona haga todo con el agente. **Decidido** el 17 y 18/12/2026 (D10, D11, D17). | Metodología | Alta |
| 5b | Ampliar los acuerdos de IAG con reglas propias del curso: herramienta, registro, qué no se delega, privacidad de los datos del cliente y equidad de acceso. | Acuerdos IAG | Alta |
| 6 | Cubrir dos vacíos de saberes: **arquitectura** (el curso se llama "Arquitectura…" pero ninguna unidad la desarrolla) y **despliegue manual** (RAA6 no tiene saberes asociados). | Unidades | Alta |
| 6b | Definir la estrategia de diseño: los estudiantes **intentan primero** las decisiones transaccionales, las comparan con la propuesta de la IA y delegan lo que ya dominan (UML, CRUD). Coordinar la arquitectura con Ingesoft 3. | Unidad 2, Evaluación | Alta |
| 6c | Definir la estrategia de diseño de la BD en tres niveles: modelo conceptual completo en equipo (Sprint 0), esquema del núcleo transaccional antes de la primera especificación y extensión por sprint con migraciones revisadas por el arquitecto. | Unidad 2, Unidad 3 | Alta |
| 7 | Incorporar en cada unidad la **verificación de lo generado por IA** como saber explícito. | Unidades 1–5 | Media |
| 8 | Actualizar la bibliografía (2004–2018) y agregar PMBOK 8, Scrum Guide 2020, SWEBOK v4 y una referencia sobre SDD. La documentación de las herramientas va en el material de apoyo. | Medios educativos | Media |
| 9 | Corregir inconsistencias entre el programa y el Excel de planeación (ver sección 4). | Varias | Media |

---

## 3. Análisis por sección

### 3.1 Introducción y objetivo general

**Situación actual.** Describe el ciclo de vida completo (análisis, diseño, implementación, pruebas, despliegue y operación) y el énfasis transaccional. No menciona la IA, el enfoque SDD ni spec-kit, aunque son el rasgo distintivo del curso.

**Ajuste propuesto.**
- Agregar un párrafo que explique que el proyecto se desarrolla con SDD apoyado en agentes de IA, y que el foco formativo es la capacidad de especificar, decidir, verificar y justificar.
- En el objetivo general, agregar algo como: "…apoyándose de manera responsable y verificable en herramientas de IA generativa a lo largo del ciclo de vida".

*Propuesta de redacción: Anexo A.*

### 3.2 Resultados de aprendizaje (RAA)

| RAA | Situación actual | Ajuste propuesto | Prioridad |
|---|---|---|---|
| **RAA1** Configurar la estructura de gestión | Equipo, ciclo de vida, marco de gestión y herramientas. | Mencionar el ciclo de vida guiado por especificaciones y las **herramientas de IA** como parte de lo que se configura (principios y reglas técnicas del proyecto, agentes, repositorio). Ej.: "…y las herramientas de desarrollo, incluidas las de IA generativa, necesarias…". | Media |
| **RAA2** Definir especificaciones | Ya incluye "uso responsable de IAG". | Precisar que las especificaciones deben ser **verificables** (criterios de aceptación que se convierten en pruebas) y que declaren los **invariantes de negocio** que las transacciones deben preservar (ver 1, Perfil de entrada). | Media |
| **RAA3** Diseñar el sistema | Tiene **dos redacciones distintas**: en la tabla de RAA termina en "…contexto del problema"; en la de evaluación agrega "…comunicando de manera efectiva las decisiones de diseño a los actores del proyecto". | Unificar. Con IA conviene la versión larga, porque el diseño lo propone el agente y el estudiante lo justifica. Considerar mencionar la **evaluación crítica de alternativas de diseño propuestas por IA**. | Alta (inconsistencia) |
| **RAA4** Construir en equipo | Ya incluye "uso responsable, documentado y validado de IAG". | Sin cambio de fondo. Es el RAA mejor alineado con el enfoque. | — |
| **RAA5** Evaluar la calidad | Planeación y ejecución de mecanismos de calidad. Sus PI (6-PI1 a 6-PI3) no indican nivel (Teach/Apply). | Agregar "…incluyendo los artefactos y el código generados con IA". Completar los niveles de los PI. | Media |
| **RAA6** Desplegar | Desplegar desde el repositorio y probar en un ambiente de calidad o producción. | Sin cambio en el texto, pero **no tiene saberes que lo desarrollen** (ver 3.7). | Alta (vacío) |
| **RAA7** Comunicar la solución | Comunicación oral y escrita justificando decisiones. | Sin cambio en el texto. **Gana peso con IA**: es la evidencia de que el estudiante entiende lo que entregó. | — |

**Oportunidad (SIS-06 Experimentación).** Hoy solo se trabaja desde RAA5. El enfoque permite experimentos naturales: provocar problemas de concurrencia (aislamiento, deadlocks) sobre el código generado por el agente, o comparar una implementación manual con la del agente.

### 3.3 Evaluación de aprendizajes

#### a) Niveles de IAG por mecanismo

Los niveles definen el **máximo** uso permitido. Según su descripción en el programa, en el **nivel 2** "el producto final debe ser de su propia autoría y no puede contener contenido creado con IAG". Ese nivel es incompatible con artefactos que en SDD genera o coescribe el agente.

| Mecanismo | % | Nivel actual | Propuesta | Razón |
|---|---|---|---|---|
| Plan de gestión del proyecto | 5 | 2 | **3** | Por revisar: la plantilla del plan ya no incluye los principios técnicos del proyecto (van en la configuración) y los acuerdos de IA los escribe el equipo. Si el plan solo tiene decisiones de gestión, el nivel 2 puede bastar. |
| Product Backlog (Epic, HU, Specs) | 10 | 3 | 3 | Adecuado. Exigir que el borrador salga de la elicitación con el cliente y que el registro muestre qué se aceptó y qué se rechazó de la IA. |
| Modelo de datos | 5 | 3 | 3 | Adecuado. |
| Plan y escenarios de pruebas | 5 | 3 | 3 | Adecuado. Los escenarios deben trazarse a los criterios de aceptación. |
| Diseño (clases y secuencia) | 5 | 3 | 3 | Adecuado. En SDD es parte de `plan.md`. Evaluar también el **boceto propio y la comparación con la propuesta de la IA** (`research.md`), no solo los diagramas (ver 3.7, Unidad 2). |
| Justificación de diseño (individual, en clase) | 10 | 1 | **1 (mantener)** | Es la principal garantía de autoría y comprensión individual. No cambiar. |
| Configuración y pruebas del ambiente | 5 | 2 | **3 o 4** | Los archivos de configuración y la estructura base los genera el agente. Con nivel 2 la entrega queda fuera de las reglas por definición. |
| Sprints 1, 2 y 3 | 45 | 3 | **3 (decidido el 14/12/2026)** | Nivel 3 con registro en el repositorio (D2). El nivel 3 exige registrar los prompts, lo cual es viable porque el registro es el propio repositorio. |
| Presentación final | 10 | 2 | 2 | Adecuado: se puede usar IA para preparar, pero la presentación y la defensa son propias. |
| **Talleres disciplinares** | — | **no definido** | Definir por taller | Ver b). |

#### b) Talleres disciplinares sin nivel ni peso

La metodología dice que los profesores expertos "evalúan el logro en su área mediante talleres, ejercicios o revisiones técnicas". Sin embargo, la tabla de evaluación no tiene ningún componente de talleres, y el Pre-Planeador marca muchos como "Individual". Hay que decidir:

- **Si los talleres tienen nota** y dentro de qué componente.
- **Qué nivel de IAG tienen.** Propuesta: los talleres de fundamentos (JDBC, DAO, transacciones manuales, aislamiento, SQL) en **nivel 1–2**, con el patrón "primero a mano, luego con el agente y se compara". Sin esos fundamentos, el estudiante no puede revisar lo que genera el agente.

**Decidido el 14/12/2026 (D5):** por ahora los talleres no tienen nota, y el nivel de IA lo define cada taller. La propuesta de nivel 1–2 para los talleres de fundamentos queda como recomendación.

#### c) Factor individual de los sprints (45 %)

El Excel lista como fuentes del factor: coevaluación, aporte en GitHub y Jira, presentación y dailies. Con agentes, **contar commits o líneas de código pierde validez**. Propuesta de fuentes:

1. **Avance de su épica:** qué HU de su épica especificó, construyó y defendió cada estudiante (especificaciones y planes en el repositorio; épicas e HU en la herramienta de seguimiento).
2. **Revisión de PR:** calidad de las revisiones hechas a otros, no solo los PR propios.
3. **Defensa oral por sprint:** preguntas a un integrante elegido al azar sobre cualquier parte del producto, no solo la suya.
4. **Coevaluación** (CATME u otra), como ya está.
5. **Registro de uso de IA:** coherencia entre lo declarado y lo entregado.

**Pendiente (D4 y D15).** El 14/12/2026 se había acordado un **multiplicador individual** con la sustentación, la coevaluación y la rúbrica del weekly. El 18/12/2026 se aclaró que aún no está definido cómo se evalúan la weekly ni el sprint, así que las dos decisiones vuelven a estar abiertas.

#### d) Cortes

El calendario cumple los cortes institucionales (30 % a la semana 8 y 60 % a la semana 12): hoy suman 35 % y 75 %. Si "Plan y escenarios de pruebas" pasa de la semana 2 a la 5, como en la propuesta de las semanas 1–4, el corte 1 sigue cumpliéndose.

### 3.4 Acuerdos sobre el uso de IAG

**Situación actual.** Es el texto institucional general con la escala de 5 niveles. No dice nada específico del curso.

**Ajuste propuesto.** Agregar una sección "Uso de IAG en este curso" con:

| Tema | Qué definir |
|---|---|
| Herramientas | **Decidido el 14/12/2026 (D1):** cada estudiante usa el agente que pueda pagar; el curso no garantiza acceso equitativo. Opciones gratuitas: Gemini CLI y OpenCode. Conviene que todo lo que se pida se pueda hacer con una opción gratuita. |
| Secuencia de trabajo | **Decidido el 22/12/2026 (D22):** trabajo sin IA → revisión con IA → uso de la IA para completar → verificación o auditoría de lo generado. Falta definir en qué talleres se aplica. |
| Registro | El registro de uso es el **repositorio**: especificaciones, planes, constitución, descripciones de PR y un archivo de prompts por especificación. Así se evita un documento paralelo. |
| Qué no se delega | Decisiones de alcance y prioridad, aceptación de criterios, aprobación de PR, justificación de diseño y comunicación con el cliente. |
| Verificación | Todo código generado debe pasar pruebas y revisión humana antes de integrarse. Quien aprueba un PR responde por él. |
| Comprensión | Cualquier integrante debe poder explicar cualquier parte del código de su equipo. Se verifica en las defensas orales. |
| Privacidad | **Decidido el 14/12/2026 (D8):** no se envían datos reales del cliente a servicios de IA; los datos del proyecto son inventados. Los procesos del negocio sí se pueden describir y usar. |
| Citación | Cómo se indica en el código y los documentos qué fue generado (p. ej., en la descripción del PR o con la etiqueta de coautoría del commit). |

*Propuesta de redacción: Anexo B.*

### 3.5 Metodología

**Situación actual.** Describe bien el PBL, los roles docentes, la coevaluación y el seguimiento semanal. No describe el ciclo de trabajo con IA.

**Ajustes propuestos.**
- **Describir el ciclo de trabajo con IA en nivel general**: iteraciones, backlog de épicas e historias de usuario, y especificaciones que el agente implementa. También que **la trazabilidad entre requerimientos, decisiones y entregables**, que la metodología ya pide, la dan la herramienta de seguimiento y el repositorio (épica ↔ HU ↔ especificación ↔ PR; D17).
- **Rol del líder técnico:** agregar la revisión de los principios técnicos del proyecto, de los planes técnicos y de una muestra de PR.
- **Sesiones semanales de seguimiento:** agregar, en nivel general, que cada integrante explica y sustenta su trabajo. La agenda, las defensas cortas y los tiempos van en las guías (principio 2; ver Anexo C).
- **Tamaño de los equipos:** **decidido el 17/12/2026 (D10):** equipos de 5 integrantes. Con 29 estudiantes quedan 6 equipos: 5 de 5 y 1 de 4. El programa debe cambiar "5 a 6" por "5" (ver 3.6).
- **Sprints:** **decidido el 17/12/2026:** sprints de 3 semanas con planeación y review, según el planeador (reviews en las semanas 6, 9, 12 y 16). Las fechas no van en el programa.
- **Herramienta de gestión:** **decidido el 14/12/2026 (D3):** Jira (Pi2tools). No se nombra en el programa: allí se dice "herramienta de seguimiento". Las épicas y las HU están en Jira y también en el repositorio, y los cambios que surgen en el desarrollo se llevan a Jira por MCP (**decidido el 22/12/2026, D19**). La clave de la historia de Jira va en el nombre de la rama, los commits y el PR.

### 3.6 Organización de los equipos y reparto del trabajo

**Pregunta de partida.** ¿Siguen siendo necesarios los equipos si un agente puede construir casi todo? Sí, y deben autogestionarse. Pero la autogestión necesita reglas mínimas del curso, porque la IA cambia cómo puede fallar el reparto del trabajo.

**Por qué siguen los equipos**
- **Es un resultado de aprendizaje.** SIS-05 (Trabajo en equipo) y RAA1 están en el programa. Sin equipo no hay cómo evidenciarlos.
- **La revisión necesita a otra persona.** En SDD el control de calidad está en que alguien distinto al autor revise la especificación y el PR.
- **Hay partes compartidas que coordinar:** la constitución, el modelo de datos y las reglas transaccionales. Varias funcionalidades tocan las mismas tablas y el equipo tiene que integrarlas.

**Riesgo nuevo: el "héroe" con IA.** Con un agente, una sola persona puede construir casi todo el producto. Si el equipo se autogestiona sin reglas, uno hace todo y los demás miran. El producto queda bien, pero el aprendizaje no se distribuye y la nota individual pierde sentido.

**Reparto por épica, no por capa**
- **Épica, HU y especificación (acordado el 18/12/2026, D17; ver el principio 3 de la Constitución del PBL).** La **épica** es la unidad de asignación: cada estudiante tiene al menos una por sprint. La **HU** es la unidad de planeación y seguimiento: se ve en la herramienta y se revisa en la weekly. La **especificación** es la unidad de construcción con el agente: cubre una HU o un grupo pequeño de HU, y una transacción de negocio no se parte entre dos especificaciones. "Funcionalidad" no es un nivel aparte: es lo que describe una especificación.
- **Épicas verticales.** Las HU de una épica van de punta a punta (BD → lógica transaccional → interfaz). El dueño de la épica especifica sus HU, revisa el plan del agente, dirige la implementación y la defiende.
- **Evitar el reparto por capas** ("tú la BD, tú el frontend"). Así, algunos integrantes nunca tocan el núcleo transaccional, que es lo central del curso.
- **Cada especificación tiene un revisor distinto al dueño de la épica**, que aprueba el PR y responde por él.
- **Lo compartido tiene un guardián con rotación:** constitución, esquema de BD y configuración. Los cambios entran por PR revisado por el equipo.

**Qué decide el equipo y qué fija el curso**

| Lo decide el equipo | Lo fija el curso (mínimos) |
|---|---|
| Cómo divide su épica en HU y especificaciones | Cada integrante tiene al menos una épica por sprint, según su tamaño. Si termina, en la weekly el equipo con el profesor aprueba una HU nueva: de su épica o, si no quedan, del backlog general |
| Orden y prioridad (con el cliente) | Al menos una de ellas, en el semestre, con lógica transaccional real |
| Quién revisa qué | Cada integrante revisa PR de otros, con un mínimo por sprint |
| Primera asignación de roles (según Belbin) | Los cuatro roles (facilitador, dueño del producto, arquitecto, asegurador de calidad) rotan durante los sprints |
| Cómo se coordinan | El reparto es visible en la herramienta de seguimiento (épicas e HU) y se revisa en la weekly |

**Cómo se crean las épicas y las HU (decidido el 22/12/2026, D19).**
1. Los estudiantes leen, identifican el problema y crean las épicas y las HU de forma manual.
2. Las refinan con la IA, junto con los criterios de aceptación.
3. Las montan en Jira, para el seguimiento. También quedan en el repositorio, porque el agente las necesita.
4. Empieza el desarrollo con la especificación (hoy, en spec-kit). Los cambios que surjan se llevan a Jira por MCP.

**Roles del equipo (para equipos de 5 personas).** Se proponen dos capas.

*Capa 1: roles por épica (todos los integrantes).*

| Rol | Qué hace |
|---|---|
| **Dueño de épica** | Tiene al menos una épica por sprint, especifica sus HU, revisa el plan del agente, dirige la implementación y la defiende (acordado el 17/12/2026). |
| **Revisor** | Revisa la especificación y el PR de otro integrante, lo aprueba y responde por él. |

Esta capa evita que una persona construya todo con la IA y es la base del factor individual. Tener un rol transversal **no exime** de tener una épica.

*Capa 2: roles transversales (acordados el 17/12/2026: cuatro roles; calidad la llevan dos personas, una en el equipo de 4).*

| Rol | Responsabilidades | Evidencia | Momento de más carga |
|---|---|---|---|
| **Dueño de producto / enlace con el cliente** | Relación con el cliente, backlog, priorización (MoSCoW), aceptación de lo entregado | Backlog priorizado, actas con el cliente, aceptación en las reviews | Semanas 1–5 y cada review |
| **Facilitador** (tipo Scrum Master) | Agenda y actas de reuniones, impedimentos, tablero, métricas (burndown, valor ganado), preparación del seguimiento semanal | Actas, tablero al día, métricas por sprint | Todo el semestre |
| **Arquitecto / guardián de la constitución** | Constitución y arquitectura de referencia, esquema de BD compartido, reglas transaccionales, ADR, coherencia entre los `plan.md`; también la configuración del agente (archivo de contexto, *skills*) | `constitution.md`, ADR, revisión de los planes técnicos | Semanas 3–8 |
| **Asegurador de calidad** (2 personas) | Plan de pruebas, trazabilidad de criterios de aceptación a pruebas, análisis estático, indicadores de calidad | Plan de pruebas, reporte de calidad por sprint | Semanas 4–5 y del sprint 1 en adelante |

- **Sin rol de integrador (acordado el 16/12/2026).** En este PBL no hay pruebas automatizadas ni despliegue continuo: las pruebas y el despliegue se hacen de forma manual, y la integración es responsabilidad de todo el equipo. Para que "lo hace todo el equipo" no termine en "no lo hace nadie", se proponen dos reglas:
  - **La integración entra en la Definition of Done.** Una HU está terminada cuando está fusionada en `main`, sin romper lo anterior, y probada de forma manual en el ambiente. Las reglas de ramas quedan en la constitución y las vigila el arquitecto, que ya cuida el esquema compartido.
  - **El despliegue de cada cierre de sprint lo hace un integrante distinto**, con una lista de chequeo en el repositorio. Es una tarea por sprint, no un rol, y asegura que todos practiquen el despliegue (RAA6).
- **Sin "responsable de IA" aparte.** Todos usan el agente. Si se le asigna a una sola persona, se recrea el problema del héroe. La configuración del agente queda con el arquitecto, porque la constitución es, en la práctica, el contexto del agente.

*Conformación de los equipos (decidido el 22/12/2026, D18).* Primero se da el taller de conformación de equipos y luego los estudiantes se eligen entre ellos.

*Asignación y rotación.*
- **Primera asignación según Belbin.** Cada persona arranca en un rol que aprovecha sus fortalezas, como pide 5-PI1 ("considerando las debilidades y fortalezas de los integrantes").
- **Los roles rotan durante los sprints (acordado el 17/12/2026).** Es lo único que queda en el programa. El momento de cada rotación lo definen los profesores en la planeación; el 22/12/2026 se aprobó rotar en la semana 14. Quien entrega un rol deja una nota corta de traspaso.

*Roles fuera del equipo (referencia).*

| Rol | Función |
|---|---|
| Cliente | Define necesidades, prioriza con el dueño de producto y acepta en las reviews. |
| Profesor del curso | Coach de gestión y equipo; conduce el seguimiento semanal. |
| Líder técnico | Consultor técnico; revisa la constitución, los planes y una muestra de PR. |
| Profesores expertos | Talleres y consultoría en su área. |

**Conexión con la evaluación.** Estos mínimos alimentan el factor individual de los sprints (3.3 c): avance de la épica, revisiones de PR y defensa oral. Así, reparto y evaluación quedan conectados.

**Tamaño de los equipos.** **Decidido el 17/12/2026 (D10):** equipos de 5 integrantes. Con 29 estudiantes quedan 6 equipos: 5 de 5 y 1 de 4. Hay cuatro roles y el de calidad lo llevan dos personas (con pruebas manuales tiene trabajo de sobra); en el equipo de 4 hay un solo asegurador de calidad.

**Ajuste al programa.** En la metodología, en nivel general (principio 2 de la constitución): roles que rotan durante los sprints y responsabilidad de cada integrante sobre una o más épicas por iteración. Las dos capas de roles y los mínimos del curso van en las guías.

### 3.7 Unidades de aprendizaje

#### Unidad 1 — Conformación de equipo y gestión de proyectos

| Saber actual | Con IA | Ajuste |
|---|---|---|
| Tuckman, Belbin, reuniones | No cambia | Mantener. Agregar los **roles de un equipo con IA** (dueño de épica, revisor, dueño del producto, facilitador, arquitecto, asegurador de calidad). |
| Enfoques prescriptivo, ágil e híbrido | Se amplía | Agregar **SDD como enfoque híbrido actual**: sprints por fuera, especificación → plan → tareas por dentro. |
| Modelo de ciclo de vida (desempeño) | No cambia | **Decidido el 22/12/2026 (D21):** cambiar "seleccionando" por "usando un modelo de ciclo de vida". No se agrega como tema. |
| Interesados, EDT, cronograma, **ruta crítica**, **presupuesto base** | Cambia su aplicación | **Mantener interesados, EDT, cronograma y ruta crítica**, aplicados a hitos y releases y no a tareas de código. **Riesgos, costos y presupuesto no se trabajan en este PBL: serán temas del PBL Web** (decidido el 21/12/2026 y precisado el 22/12/2026). |
| Valor ganado | Se distorsiona | Mantener el método, sin la parte de costos (va en el PBL Web). Discutir cómo cambia el valor planeado cuando las estimaciones de construcción son poco confiables. |
| Épicas, HU, criterios de aceptación | Gana peso | Mantener, sin reenseñar lo visto en los cursos previos de ingeniería de software. La épica pasa a ser la unidad de asignación (D17). Agregar **especificación verificable**: CA que se convierten en casos de prueba manuales, con **invariantes de negocio** declarados. Introducir SDD como continuación de lo visto en el Seminario de ingeniería de software, no desde cero. |
| **Puntos de historia y velocidad**, burndown | Se distorsionan | **Mantener (están en el programa)** y discutir explícitamente por qué se inflan con IA. Complementar con estimación por incertidumbre y esfuerzo de revisión, y con métricas de flujo (tiempo de especificación a merge, retrabajo). |
| *(nuevo)* | — | Principios y reglas técnicas del proyecto, acuerdos de uso de IA, Definition of Ready / Done (aplicada a cada HU). |

**Moderación y liderazgo de reuniones.** El programa incluye este saber y el PI 5-PI3 (reuniones efectivas). Se propone enseñarlo con una introducción corta y practicarlo todo el semestre: el **facilitador**, que rota durante los sprints, prepara la agenda, modera las reuniones del equipo, levanta el acta y hace seguimiento a los compromisos. El weekly y los cierres de sprint sirven para observarlo y retroalimentarlo.

**Carga de la unidad.** Los ajustes agregan temas (SDD, constitución, acuerdos de IA, invariantes de negocio, roles) sin quitar ninguno, así que hay que definir de dónde sale el tiempo. Propuesta: mantener **ruta crítica y valor ganado**, pero con **una sola aplicación corta e integrada sobre el proyecto**, a nivel de hitos y releases, en lugar de ejercicios separados por tema. El tiempo también se recupera al no reenseñar HU ni casos de uso, que ya vieron en cursos previos (decisión D9).

**Seguimiento del proyecto (weekly).** La gestión que se enseña en esta unidad se practica en el seguimiento semanal. Con IA cambia qué se revisa: no basta con preguntar "qué hicieron", hay que comprobar con evidencia que entienden lo que entregan. La propuesta tiene tres ritmos (check-in asíncrono del equipo, weekly presencial de unos 20 minutos y cierre de sprint con el cliente), **dos defensas cortas** al azar en cada weekly, cuyo contenido depende de quién conduce, y una rúbrica (`Unidad 1 - Conformación de equipo y gestión de proyectos/Rúbrica weekly.md`) cuyo uso en la nota está pendiente (D4 y D15). El detalle está en el **Anexo C**.

#### Unidad 2 — Diseño detallado

- **Vacío de arquitectura.** La unidad dice "partiendo de la arquitectura establecida", pero **ninguna unidad enseña a establecerla**, y RAA3 incluye el PI 2-PI1 "Diseño de alto nivel". Con IA el vacío pesa más, porque el agente propone la arquitectura en `plan.md` y el estudiante tiene que poder evaluarla. Propuesta: agregar saberes de **decisiones arquitectónicas** (estilos, capas, registros de decisión ADR) y de **evaluación de alternativas propuestas por IA**.
- **Nombre de la unidad:** el programa dice "Aspectos de Diseño Detallado…" y el Excel "Aspectos de Diseño Arquitectónico y Detallado…". Unificar; si se cubre el vacío, el nombre del Excel es el adecuado.
- El documento tiene un comentario pendiente: "Patrones de diseño aplicables a sistemas transaccionales". Resolverlo al ajustar los saberes.
- **Diagramas de secuencia:** mantener. En SDD sirven para **verificar** que el diseño del agente respeta los límites de transacción.

**¿Delegar el diseño a la IA o intentarlo primero?**

*Contexto de los estudiantes.* Están en sexto semestre. Ya vieron dos cursos de ingeniería de software (requisitos, HU, casos de uso, diagramas de clases y de secuencia), Sistemas intensivos en datos (modelo relacional) y el Seminario de ingeniería de software (desarrollo asistido por IA, nube y frontend con SDD). En paralelo cursan Ingesoft 3, que es básicamente arquitectura de software. Ver el perfil de entrada en la sección 1.

*Recomendación.* Ni delegarlo todo ni hacerlo todo a mano: **intentan primero lo que es nuevo y central del curso, y delegan lo que ya dominan.**

- **Por qué no delegarlo todo.**
  - La Justificación de diseño (10 %, individual, nivel 1 sin IA, semana 9) exige diseñar sin IA. Si el agente hizo el diseño todo el semestre, llegan sin práctica.
  - **Efecto ancla:** quien ve primero la propuesta de la IA tiende a aceptarla y revisarla por encima.
  - El diseño transaccional es justo donde el agente más falla.
- **Por qué no hacerlo todo a mano.** La notación UML y el diseño de partes CRUD ya los dominan. Repetirlos a mano duplica lo que en SDD genera el agente en `plan.md`, sin aprendizaje nuevo.

| Lo intentan ellos primero (boceto ligero, no un diagrama formal) | Se delega a la IA y ellos revisan |
|---|---|
| Límites de cada transacción de negocio: qué es atómico, qué se puede compensar | Diagramas de clases y de secuencia completos |
| Modelo de datos relacional **completo** con reglas de integridad (ya lo dominan por Sistemas intensivos en datos) | Partes CRUD sin lógica transaccional |
| Invariantes de negocio que cada transacción debe preservar | Traducción de los invariantes a restricciones, validaciones y pruebas |
| Decisiones de concurrencia: aislamiento, bloqueos, operaciones simultáneas | Estructura de paquetes, DTO y código repetitivo |
| Qué patrón aplicar y dónde (DAO/repositorio, Object Pool, etc.) | Documentación del diseño a partir de las decisiones ya tomadas |

*Flujo con spec-kit.*
1. Boceto propio del equipo, de unos 30–45 minutos.
2. `/speckit.plan` **sin mostrarle el boceto al agente**, para obtener una alternativa independiente.
3. Comparación decisión por decisión (propuesta del equipo / propuesta de la IA / decisión / por qué), registrada en el `research.md` que spec-kit ya genera con esa estructura.
4. Ajuste de `plan.md` con lo decidido.

*Retiro gradual del apoyo.*
- **Sprint 1:** boceto propio obligatorio en todas las especificaciones con lógica transaccional.
- **Sprints 2 y 3:** solo en las que traen un problema transaccional nuevo (concurrencia, transacciones distribuidas, asíncrono), al ritmo de los talleres.

*Coordinación con Ingesoft 3.*
- **Al inicio del semestre** todavía no han visto estilos arquitectónicos. El curso entrega una **arquitectura de referencia** en la constitución base: capas, dónde vive la lógica transaccional y cómo se accede a datos. Los equipos solo justifican si se apartan de ella.
- **Cuando Ingesoft 3 lo haya cubierto**, documentan sus decisiones de arquitectura como **ADR**, acordados con el profesor de Ingesoft 3 para que sirvan en ambos cursos.
- Esto atiende parcialmente el vacío de arquitectura señalado arriba.

**¿Cuándo y cómo se diseña la base de datos?**

*Recomendación.* Ni todo al comienzo ni solo por sprint: **tres niveles, cada uno en su momento.**

| Nivel | Qué | Cuándo | Quién | Evidencia |
|---|---|---|---|---|
| 1. Modelo conceptual | Entidades, relaciones e **invariantes de negocio** de todo lo que se sabe del dominio | Final del Sprint 0, después de la elicitación con el cliente | Todo el equipo: intento propio, consolidación y comparación con la IA | `docs/modelo-datos.md`, que la constitución declara fuente de verdad del esquema |
| 2. Esquema del núcleo transaccional | Solo las tablas con transacciones concurrentes o que cargan invariantes: claves, `CHECK`, `FOREIGN KEY`, `UNIQUE`, y qué invariante va en la BD y cuál en la lógica | Antes de la primera especificación (los talleres de definición de esquemas de las semanas 5–6 se aplican aquí) | Equipo, liderado por el arquitecto | Primera migración versionada |
| 3. Extensión incremental | Lo que necesitan las HU del sprint | En cada sprint | Dueño de la épica | `data-model.md` de la especificación y su migración |

*Funcionamiento en cada sprint.*
1. En la planeación, el equipo identifica qué épicas e HU tocan datos y cuáles modifican tablas compartidas.
2. En `/speckit.plan`, el `data-model.md` de cada especificación **parte del modelo de referencia**, no define uno propio.
3. Un cambio a una tabla compartida lo revisa el **arquitecto** antes de implementarse.
4. Todo cambio entra como **migración versionada**; nunca se edita el esquema a mano.
5. Al cierre del sprint se actualiza `docs/modelo-datos.md`.

*Por qué no solo por sprint.* spec-kit genera un `data-model.md` por especificación. Si cada estudiante diseña sus tablas desde su especificación, el esquema se fragmenta: entidades duplicadas (`Cliente` y `Usuario` con los mismos datos), invariantes repartidas de forma inconsistente y nadie con la visión de conjunto. En un sistema transaccional el aislamiento, los bloqueos y la integridad dependen justamente de esas tablas centrales.

*Por qué no todo completo al inicio.* Sería cascada: en la semana 4 el conocimiento del negocio es incompleto, y con IA rehacer el diseño cuesta poco. El riesgo no es el cambio, sino la **incoherencia**.

*Regla para los estudiantes.* Lo que tiene invariantes o concurrencia se diseña primero y en equipo; lo demás crece con las especificaciones; ningún cambio a una tabla compartida entra sin revisión del arquitecto.

*Implicaciones.*
- El modelo conceptual y el esquema del núcleo deben ser **entregables evaluados** del Sprint 0 o del primer sprint.
- En la rúbrica del weekly, el criterio de proceso técnico incluye los cambios al esquema y sus migraciones.
- Coordinar con el profesor técnico para que la sesión de modelado y restricciones del RDBMS coincida con el diseño del núcleo (decisión D16).

#### Unidad 3 — Persistencia y transacciones

- Es el **núcleo del dominio** y lo que más fácil se le escapa al agente: atomicidad, aislamiento, timeouts, conexiones sin cerrar, transacciones distribuidas.
- **Evitar repetir Sistemas intensivos en datos.** Revisar con quien dicta SID qué se vio de modelado y gestión de RDBMS. Los talleres de "definición de esquemas y creación de la BD" (semanas 5–6 en el Excel) podrían ser repaso o aplicarse directamente al proyecto, y concentrar el tiempo en lo nuevo: usuarios, roles y permisos, transacciones, concurrencia y NoSQL.
- **Ajuste:** agregar como desempeño explícito "**verificar** el comportamiento transaccional del código generado mediante pruebas manuales de integración y experimentos de concurrencia". Conecta con SIS-06.
- **Secuencia:** los talleres van de la semana 1 a la 15, pero los sprints empiezan en la semana 6. Con IA, los equipos implementan antes de haber visto los conceptos y el agente decide por ellos. Mitigación: fijar en la constitución reglas mínimas comunes (límites de transacción explícitos, nivel de aislamiento justificado, pool configurado, nada de superusuario) y ordenar las épicas según los talleres.
- **Despliegue (RAA6):** la unidad tiene asociado RAA6, pero **ningún saber del programa trata despliegue ni ambientes**. En este PBL el despliegue es manual, sin integración ni despliegue continuos. Propuesta: agregar saberes de ambientes, integración de ramas y despliegue manual con lista de chequeo, aquí o en la Unidad 5.
- El Excel incluye Hibernate/ORM (semanas 12–13), que no aparece en el programa. Decidir si se agrega a los saberes.

#### Unidad 4 — Interfaz de usuario

- La IA genera interfaces funcionales con mucha facilidad. Lo que gana valor es la **evaluación de usabilidad** (heurísticas de Nielsen y pruebas con usuarios reales), que ya está en el programa.
- **Ajuste:** agregar "evaluar críticamente interfaces generadas con IA frente a los requisitos y las heurísticas" y mantener las pruebas con usuarios reales (UX4) como evidencia no delegable.
- Los patrones de UI (MVVM, BLoC) y el manejo de estado funcionan igual que en el backend: el estudiante debe reconocerlos y validarlos en el código generado.

#### Unidad 5 — Calidad del software

- **El modelo en V encaja con el trabajo por especificaciones:** especificación ↔ pruebas de aceptación, plan técnico ↔ integración. Como las pruebas son manuales, el énfasis está en aceptación e integración. Conviene decirlo en la unidad, sin nombrar la herramienta.
- **Riesgo nuevo:** pruebas generadas por la IA que **confirman lo que hace el código en vez de lo que pide la especificación**. Agregar como saber la trazabilidad CA → caso de prueba manual y cómo revisar que los casos de prueba se derivan de la especificación y no del código.
- **Deuda técnica y análisis estático:** mantener. El código generado tiende a duplicar lógica y crecer rápido, así que el tema gana relevancia.

### 3.8 Medios educativos

**Situación actual.** Bibliografía de 2001–2018 con versiones desactualizadas: Scrum Guide 2017 (vigente: 2020), Spring 5 / Vue 2 / Spring Boot 2.0, Sommerville 8.ª ed. y Pressman con fecha 2006. No incluye PMBOK 8, aunque el Pre-Planeador lo usa desde la sesión 1. No hay referencias sobre IA, SDD ni spec-kit. Las herramientas listadas son solo de bases de datos.

**Ajustes propuestos.**
- Actualizar: Scrum Guide 2020, PMBOK 8.ª ed., SWEBOK v4 (2024) y ediciones recientes de Sommerville y Pressman.
- Retirar o reemplazar los libros de frameworks específicos por la documentación oficial del stack que se use.
- Agregar: el lineamiento institucional de IA y una referencia sobre SDD o ingeniería de software asistida por IA. La documentación de spec-kit y del agente va en el material de apoyo, no en el programa (principio 1).
- Ampliar las herramientas en términos genéricos: repositorio de código, herramienta de seguimiento, análisis estático y diseño de interfaces.

---

## 4. Inconsistencias encontradas (independientes de la IA)

| # | Inconsistencia | Dónde |
|---|---|---|
| 1 | RAA3 tiene dos redacciones distintas. | Programa: tabla de RAA vs tabla de evaluación |
| 2 | La presentación final se asocia a RAA7 en el programa y a RA5 y RA6 en el Excel. | Programa vs hoja `Evaluaciones` |
| 3 | Los nombres de las Unidades 2 y 3 difieren entre el programa y el Excel. | Programa vs `DistribucionTiempos` |
| 4 | El programa dice 128 h (4 sesiones de 2 h), pero la planeación suma 32 h más de seguimiento semanal (160 h). Aclarar si ese seguimiento cuenta dentro de la intensidad horaria. | Programa vs `DistribucionTiempos` |
| 5 | Los talleres disciplinares se evalúan según la metodología, pero no tienen peso en la tabla de evaluación. Se decidió que por ahora no tienen nota (D5, 14/12/2026), así que hay que ajustar el texto de la metodología. | Programa |
| 6 | Los PI de RAA5 (6-PI1 a 6-PI3) no indican nivel (Teach/Apply). | Programa |
| 7 | Los campos de docentes y NRC están vacíos. | Programa |
| 8 | El resumen de horas por tipo de profesor en `DistribucionTiempos` da 74 h al profesor técnico en vez de 80 (la fila de RDBMS no se suma). | Excel |

---

## 5. Decisiones para la reunión

| # | Decisión | Opciones | Estado |
|---|---|---|---|
| D1 | ¿Qué agente(s) de IA usarán los estudiantes y cómo se garantiza el acceso equitativo? | Herramienta única del curso / libre elección con requisitos mínimos | **Decidida (14/12/2026)**: agente que cada estudiante pueda pagar, sin garantía de equidad; gratuitas: Gemini CLI y OpenCode |
| D2 | ¿Nivel de IAG para los sprints? | Nivel 3 con registro en el repositorio / nivel 4 con citación | **Decidida (14/12/2026)**: nivel 3 con registro en el repositorio. Por precisar: "identificando nosotros las preguntas que le vamos a hacer" |
| D3 | ¿Herramienta de seguimiento? | Jira (como hoy) / GitHub Issues + Projects (integrado con spec-kit) | **Decidida (14/12/2026)**: Jira (Pi2tools) |
| D4 | ¿Cómo se calcula el factor individual de los sprints? | Ver la propuesta de 3.3 c) | **Pendiente**: el 14/12/2026 se había acordado en parte (sustentación, coevaluación y rúbrica del weekly); el 18/12/2026 volvió a quedar abierta |
| D5 | ¿Los talleres disciplinares tienen nota? ¿Con qué nivel de IAG? | Componente propio / dentro de los sprints / sin nota | **Decidida (14/12/2026)**: por ahora sin nota; el nivel de IA depende de cada taller |
| D6 | ¿Cómo se cubren arquitectura y despliegue (manual)? | Nuevos saberes en U2 y U3–U5 / talleres del líder técnico / arquitectura de referencia + ADR coordinados con Ingesoft 3 | Pendiente |
| D7 | ¿El curso entrega una **constitución base** común que cada equipo extiende? | Sí (reglas transaccionales mínimas) / cada equipo la define | **Pendiente**: se revisará en reunión |
| D8 | Si el cliente es real, ¿qué información se puede compartir con servicios de IA? | Definir con el cliente y el lineamiento institucional | **Decidida (14/12/2026)**: no se comparten datos reales; los datos son inventados. Los procesos sí se pueden usar |
| D9 | ¿Se mantienen ruta crítica, presupuesto base, valor ganado y puntos de historia tal como están en el programa? ¿Con qué profundidad? (ver 3.7, Unidad 1) | Mantener con una sola aplicación corta sobre el proyecto y discutir su distorsión con IA / mantener con la profundidad actual / modificar los saberes | **Parcial (21/12/2026)**: riesgos, costos y presupuesto no se trabajan en este PBL; serán temas del PBL Web. Pendiente: profundidad de ruta crítica, valor ganado y puntos de historia |
| D10 | ¿El tamaño de los equipos (5–6) sigue siendo adecuado? (ver 3.6) | Mantener y ampliar el alcance del proyecto / reducir a 4–5 | **Decidida (17/12/2026)**: equipos de 5. Con 29 estudiantes: 5 equipos de 5 y 1 de 4. Cuatro roles (calidad con dos personas) que rotan durante los sprints. Confirmada el 22/12/2026, con rotación en la semana 14 (en la planeación, no en el programa) |
| D11 | ¿Qué mínimos de reparto fija el curso? (ver 3.6) | Especificaciones por integrante por sprint, PR revisados, rotación de roles | **Decidida (17/12/2026)**: al menos una épica por estudiante por sprint; HU nuevas aprobadas en la weekly (de su épica o del backlog general); revisor distinto del autor |
| D12 | ¿Qué parte del diseño intentan los estudiantes antes de usar la IA? (ver 3.7, Unidad 2) | Boceto propio en decisiones transaccionales y comparación / delegar todo y revisar / todo a mano primero | **Pendiente**: se revisará en reunión |
| D13 | ¿Qué se vio exactamente en Sistemas intensivos en datos? (ver 1, Perfil de entrada) | Confirmar con su profesor para no repetir modelado ni gestión de RDBMS | Pendiente |
| D14 | ¿Cuántos equipos habrá por grupo y cómo se organiza el bloque de seguimiento? (ver Anexo C) | Hasta 6 equipos en un bloque de 2 h (20 min cada uno) / dos bloques / agenda reducida | **Decidida (17/12/2026)**: 6 equipos, 20 minutos por equipo. Pendiente: revisar los cruces de horario de los estudiantes |
| D15 | ¿Cómo entran la rúbrica del weekly y sus registros en la nota? (ver `Unidad 1 - Conformación de equipo y gestión de proyectos/Rúbrica weekly.md`) | Criterios individuales al factor individual y grupales a la nota de proceso del sprint / solo como evidencia cualitativa | **Pendiente**: el 14/12/2026 se había acordado que entrara al factor multiplicador individual; el 18/12/2026 volvió a quedar abierta |
| D16 | ¿Cuándo se entregan y evalúan el modelo conceptual y el esquema del núcleo? ¿Se ajusta la secuencia de los talleres de BD? (ver 3.7, Unidad 2) | Entregable del Sprint 0 + talleres de esquema aplicados al núcleo en semanas 5–6 / entregable del Sprint 1 | Pendiente |
| D17 | ¿Cómo se relacionan la épica, la HU y la especificación? (ver 3.6 y la Constitución del PBL) | Una especificación por HU o grupo pequeño de HU / una especificación por épica | **Decidida (18/12/2026)**: épica para asignar, HU para planear y seguir, especificación por HU o grupo pequeño de HU |
| D18 | ¿Quién conforma los equipos? (ver 3.6) | Los profesores / los estudiantes | **Decidida (22/12/2026)**: primero el taller de conformación de equipos y luego los estudiantes se eligen entre ellos |
| D19 | ¿Quién crea las épicas y las HU, y dónde quedan? (ver 3.6) | El equipo o la IA; en Jira o en el repositorio | **Decidida (22/12/2026)**: el equipo las crea de forma manual y luego las refina con la IA. Quedan en Jira (seguimiento) y en el repositorio (el agente las necesita). Los cambios que surgen en el desarrollo se llevan a Jira (MCP) |
| D20 | ¿La semana 16 se queda con 8 horas? (ver 3.7, Unidad 1) | Dejar 8 horas / reducir a 4 | **Decidida (22/12/2026)**: se dejan las 8 horas, también para poder hacer una súper entrega. Falta validar si se necesita tiempo para las actividades de evaluación de los SO |
| D21 | ¿El ciclo de vida se quita del programa o se incluye como tema? (ver 3.7, Unidad 1) | Quitarlo / incluirlo como tema | **Decidida (22/12/2026)**: el desempeño dirá "usando un modelo de ciclo de vida" en lugar de "seleccionando…". No se agrega como tema |
| D22 | ¿Cómo se incluye el uso responsable de la IA? (ver 3.4) | Un solo taller / varios talleres / consignas en talleres técnicos | **Parcial (22/12/2026)**: secuencia trabajo sin IA → revisión con IA → uso de la IA para completar → verificación o auditoría de lo generado. Falta definir en qué talleres se aplica y si hay un taller propio |

---

## Anexo A — Propuesta de redacción: párrafo para la introducción

*Actualizado el 18/12/2026 con el texto que ya está en el Word VRevProy (pendiente de discusión).*

> El proyecto se desarrolla con un enfoque de desarrollo asistido por agentes de inteligencia artificial y guiado por especificaciones: el equipo define los principios del proyecto, especifica cada funcionalidad, revisa el plan técnico que propone el agente y verifica lo que este implementa. El curso busca que el estudiante dirija ese trabajo con criterio de ingeniero: que comprenda el problema con el cliente, decida y justifique el diseño, verifique la calidad y el comportamiento transaccional del software, y responda por lo que entrega.

## Anexo B — Propuesta de redacción: uso de IAG en este curso

> En este curso la IAG es parte del proceso de desarrollo. Además de los niveles definidos para cada actividad, se establecen los siguientes acuerdos:
>
> 1. **Registro.** El repositorio del proyecto es el registro de uso de IAG: principios y reglas técnicas del proyecto, especificaciones, planes, tareas, descripciones de *pull request* y prompts relevantes por especificación.
> 2. **Responsabilidad.** Todo contenido generado con IAG debe ser revisado y probado antes de integrarse. Quien aprueba un *pull request* responde por su contenido.
> 3. **Decisiones no delegables.** Las decisiones de alcance y prioridad, la aceptación de criterios, la aprobación de cambios, la justificación de diseño y la comunicación con el cliente son responsabilidad del equipo.
> 4. **Comprensión.** Cualquier integrante debe poder explicar cualquier parte del producto de su equipo. Esto se verifica en las sustentaciones individuales.
> 5. **Datos ficticios.** No se comparten datos reales del cliente con servicios de IAG. Los datos del proyecto son inventados; los procesos del negocio sí se pueden describir.
> 6. **Fundamentos.** En los talleres de fundamentos que el profesor indique, el trabajo se hace sin IAG o con IAG solo para planificación, antes de usarla en el proyecto.

## Anexo C — Seguimiento semanal (weekly)

Detalle de la propuesta resumida en la sección 3.7, Unidad 1.

El programa ya exige una sesión presencial semanal por equipo, con todos los integrantes. En la planeación se alterna entre el profesor del curso y el líder técnico. Con IA cambia **qué se revisa**: no basta con preguntar "qué hicieron"; hay que comprobar con evidencia que entienden lo que entregan.

**Tres ritmos**

| Ritmo | Quién | Formato |
|---|---|---|
| **Check-in del equipo** (2–3 veces por semana) | Solo el equipo | Asíncrono y escrito, en el tablero o el canal: qué hice, qué haré, qué me bloquea. Reemplaza a las "dailies" como reunión diaria, que no son realistas con otras materias. El facilitador lo consolida. |
| **Weekly** (semanal) | Equipo + profesor del curso o líder técnico | Presencial, unos 20 minutos por equipo. |
| **Cierre de sprint** | Equipo + cliente + profesor | Review con el cliente, retrospectiva y planning (semanas 6, 9, 12 y 16). |

**El weekly**

- **Antes:** el facilitador publica, 24 h antes, un **informe semanal de una página** en el repositorio: compromisos y su estado, enlaces a la evidencia, métricas, impedimentos y próximos compromisos. El profesor lo lee y mira el repositorio antes de la reunión.
- **Durante (~20 min):**

| Min | Bloque | Qué se hace |
|---|---|---|
| 3 | Compromisos | ¿Se cumplió lo acordado? Se revisan los enlaces, no las promesas. |
| 7 | **Defensas cortas** | Dos de unos 3,5 minutos, cada una de un integrante elegido al azar. Con 3 o 4 weeklies por sprint, así alcanza para que cada integrante defienda al menos una vez. Lo que se defiende depende de quién conduce (*acordado el 15/12/2026*): con el **líder técnico**, una especificación o un PR de la semana elegido al azar (no necesariamente propio); con el **profesor del curso**, la épica del integrante vista por el usuario, sus compromisos y la evidencia de su rol transversal. Es el control más importante cuando el código lo genera un agente. |
| 4 | Métricas y estado | Tablero (épicas e HU), burndown, PR abiertos hace muchos días, estado del último despliegue manual. |
| 3 | Impedimentos y decisiones | Impedimentos, decisiones de diseño (ADR), problemas con el agente. |
| 3 | Próximos compromisos | Cada integrante nombra la HU de su épica y la especificación o el PR en que trabaja. Si alguien terminó su épica, el equipo con el profesor aprueba una HU nueva: de su épica o, si no quedan, del backlog general. |

- **Después:** el profesor registra sus observaciones con la rúbrica. Cómo entran en la nota está pendiente (D4 y D15).

**Qué mira cada profesor**
- **Profesor del curso** (semanas 2, 3, 5, 6, 9, 11, 12, 16 y 17): gestión del proyecto, trabajo en equipo y funcionalidades del software, sin entrar en la especificación técnica. Reparto del trabajo, cumplimiento, rotación de roles, relación con el cliente y métricas.
- **Líder técnico** (semanas 1, 4, 7, 8, 10, 13, 14 y 15): el producto, la especificación, los criterios de aceptación y el uso de la IA. También constitución, `plan.md`, decisiones transaccionales, calidad de los PR y pruebas manuales.

**Señales de alerta propias del trabajo con IA**
- Una persona concentra la mayoría de HU, especificaciones o PR (el héroe), o una épica no avanza.
- PR grandes aprobados sin comentarios de revisión.
- Especificaciones no actualizadas tras implementar.
- Pruebas que confirman lo que hace el código, no lo que pide la especificación.
- Violaciones a la constitución.
- Nadie, salvo el dueño, puede explicar una parte del código.

**Foco según la fase**
- **Sprint 0** (semanas 1–6): elicitación, backlog de épicas e HU, constitución y especificación piloto.
- **Sprints 1–3** (de 3 semanas; el 3 llega a la semana 16): entrega, calidad y avance de las épicas.
- **Cierre** (semanas 15–17): despliegue, validación con el cliente y presentación.

**Rúbrica.** Está propuesta en el archivo `Unidad 1 - Conformación de equipo y gestión de proyectos/Rúbrica weekly.md`, que responde al pendiente "Revisar la rúbrica de weekly" del Excel. Tiene criterios grupales e individuales, una lista de señales de alerta, una propuesta de cómo se usa en la nota y la plantilla del informe semanal.

**Logística.** Con equipos de 5 quedan 6 equipos (D10), con 20 minutos de seguimiento por equipo en un bloque de 2 h (decidido el 17/12/2026, D14). Falta revisar los cruces de horario de los estudiantes.
