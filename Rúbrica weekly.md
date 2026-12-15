# Rúbrica del seguimiento semanal (weekly)

**Curso:** Arquitectura e Ingeniería de Software para Sistemas Transaccionales (PBL) · 2027-1
**Uso:** la aplica el profesor del curso o el líder técnico en cada sesión semanal de seguimiento con cada equipo.
**Estado:** decidida en parte (14 y 15/12/2026); ver la sección 6. Responde al pendiente "Revisar la rúbrica de weekly" del Excel de planeación.

---

## 1. Cómo funciona

- **Duración:** unos 20 minutos por equipo (con un bloque de 2 h alcanza para 6 equipos).
- **Asistencia:** todos los integrantes deben estar presentes, como exige el programa. Una ausencia no justificada deja en 0 los criterios individuales de esa semana.
- **Preparación:** el facilitador del equipo publica el **informe semanal** (plantilla en el Anexo) en el repositorio **24 h antes**. El profesor lo lee y revisa el repositorio antes de la sesión.
- **Defensas cortas:** en cada weekly hay **dos defensas** de unos 3,5 minutos. El profesor sortea **quién defiende**: primero entre quienes todavía no han defendido en ese sprint. Así hay 6 a 8 defensas por sprint y cada integrante defiende al menos una vez. **Lo que se defiende depende de quién conduce** (*acordado el 15/12/2026*):
  - **Líder técnico:** una especificación o un PR de la semana, elegido al azar (no necesariamente del integrante que defiende): criterios de aceptación, decisiones técnicas y uso de la IA.
  - **Profesor del curso:** la funcionalidad del integrante vista por el usuario (qué hace, si ya fue aceptada y qué falta), sus compromisos y la evidencia de su rol transversal (tablero, riesgos, actas). No se pregunta por la especificación técnica.
- **Foco según quién conduce:**
  - Profesor del curso: gestión del proyecto, trabajo en equipo y funcionalidades del software, sin entrar en la especificación técnica (criterios 5G y 6C).
  - Líder técnico: el producto, la especificación, los criterios de aceptación y el uso de la IA (criterios 5T y 6T).

### Agenda

| Min | Bloque | Qué se revisa |
|---|---|---|
| 3 | Compromisos | Lo acordado la semana anterior, con enlaces como evidencia |
| 7 | Defensas cortas | Dos integrantes elegidos al azar (~3,5 min cada uno); el contenido depende de quién conduce (ver arriba) |
| 4 | Métricas y estado | Tablero y burndown de Jira, PR abiertos, estado de CI |
| 3 | Riesgos y decisiones | Impedimentos, ADR, problemas con el agente |
| 3 | Próximos compromisos | Cada integrante nombra su especificación o PR concreto |

---

## 2. Escala

| Nivel | Puntos | Significado general |
|---|---|---|
| Excelente | 3 | Cumple por completo, con evidencia clara y verificable |
| Bueno | 2 | Cumple en lo esencial, con vacíos menores |
| Básico | 1 | Cumple en parte o con evidencia débil |
| Insuficiente | 0 | No cumple o no hay evidencia |

---

## 3. Criterios grupales (uno por equipo)

| Criterio | Excelente (3) | Bueno (2) | Básico (1) | Insuficiente (0) |
|---|---|---|---|---|
| **1. Preparación** | Informe publicado a tiempo, completo y con enlaces a cada evidencia | Publicado a tiempo, con algunos enlaces faltantes | Publicado tarde o incompleto | Sin informe |
| **2. Cumplimiento de compromisos** | Todos los compromisos cumplidos, o los incumplidos están explicados con causa y acción | La mayoría cumplidos, con explicación de los demás | Menos de la mitad cumplidos, o sin explicación | Compromisos incumplidos sin explicación, o sin compromisos previos |
| **3. Estado y métricas** | Jira al día y coherente con lo que muestra el repositorio (claves de Jira en ramas y commits) | Jira al día, con métricas incompletas | Jira desactualizado o que no coincide con el repositorio | Sin Jira actualizado ni métricas |
| **4. Riesgos e impedimentos** | Identifican riesgos antes de que ocurran y tienen acciones en curso | Identifican riesgos, con acciones vagas | Solo reportan problemas ya ocurridos | No identifican riesgos ni impedimentos |
| **5G. Gestión y equipo** *(profesor del curso)* | Reparto equilibrado de especificaciones y revisiones; roles ejercidos y rotados; relación con el cliente activa | Reparto con desequilibrios menores; roles ejercidos | Una o dos personas concentran el trabajo; roles nominales | El trabajo lo hace una persona; roles no ejercidos |
| **5T. Proceso técnico** *(líder técnico)* | Constitución respetada; PR revisados con comentarios; CI en verde; especificaciones actualizadas tras implementar | Constitución respetada; revisiones superficiales o CI con fallas puntuales | Incumplimientos de la constitución o PR aprobados sin revisión | Sin revisiones, CI roto o especificaciones abandonadas |

---

## 4. Criterios individuales

| Criterio | Excelente (3) | Bueno (2) | Básico (1) | Insuficiente (0) |
|---|---|---|---|---|
| **6C. Defensa corta** *(profesor del curso; los dos integrantes elegidos)* | Explica qué hace su funcionalidad para el usuario y en qué estado de aceptación está, con evidencia; da cuenta de sus compromisos y de su rol transversal con evidencia (tablero, riesgos, actas) | Explica la funcionalidad y su estado; evidencia parcial de su rol | Describe la funcionalidad en general, sin estado claro ni evidencia | No puede explicar su funcionalidad ni su rol |
| **6T. Defensa corta** *(líder técnico; los dos integrantes elegidos)* | Explica qué hace y por qué, justifica las decisiones (incluidas las transaccionales), distingue qué generó la IA y cómo lo verificó | Explica qué hace y justifica lo principal; dudas en detalles | Describe el código sin poder justificar decisiones | No puede explicar la especificación o el PR |
| **7. Compromisos propios** *(cada integrante)* | Cumplió su especificación, PR o revisión comprometida, con evidencia | Cumplió en parte, con avance verificable | Avance mínimo o sin evidencia | Sin avance o sin compromiso declarado |
| **8. Participación** *(cada integrante)* | Presente; aporta al estado, los riesgos y las decisiones | Presente; responde cuando se le pregunta | Presente sin aportar | Ausente sin justificación |

---

## 5. Señales de alerta (no se califican; se registran y se tratan)

Marcar si se observa. Dos semanas seguidas con la misma alerta se escalan a una conversación con el equipo.

- [ ] Una persona concentra la mayoría de especificaciones o PR (**el héroe**).
- [ ] PR grandes aprobados sin comentarios de revisión.
- [ ] Especificaciones no actualizadas después de implementar (el código y la especificación se separan).
- [ ] Pruebas que confirman lo que hace el código, no lo que pide la especificación.
- [ ] Violaciones a la constitución (p. ej., conexión con superusuario, transacciones sin límites claros).
- [ ] Nadie, salvo el dueño, puede explicar una parte del código.
- [ ] Uso de IA no registrado o incoherente con lo entregado.
- [ ] Se usaron datos reales con la IA (los datos del proyecto deben ser inventados).

---

## 6. Cómo se usa en la nota

**Decidido el 14/12/2026 (D15):** la rúbrica entra como parte del **factor multiplicador individual** de cada sprint, junto con la sustentación y la coevaluación (D4).

- **Criterios individuales (6–8):** se promedian por sprint y alimentan el factor multiplicador individual.
- **Criterios grupales (1–5):** *acordado el 15/12/2026*: no entran al factor multiplicador, porque darían el mismo puntaje a todos y el factor dejaría de diferenciar. Sirven como retroalimentación al equipo y como evidencia para la nota del sprint.
- **Alertas:** no restan puntos por sí solas, pero quedan registradas como evidencia para la coevaluación y para la defensa final.
- **Herramientas desiguales:** como el curso no garantiza el mismo agente para todos (D1), se califica lo que el estudiante entiende, justifica y cumple, no el volumen que genera.

**Pendiente:**
- Cómo se convierte el promedio 0–3 en el factor multiplicador (depende de D4).
- Si la defensa corta del weekly es la "sustentación" de D4 o una actividad distinta.

---

## 7. Registro del profesor (una fila por equipo y semana)

| Semana | Equipo | Conduce (C/T) | 1 | 2 | 3 | 4 | 5G/5T | Defensas 6C/6T: integrantes y puntajes | 7 por integrante | 8 por integrante | Alertas | Observaciones |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | | | | |

---

## Anexo — Plantilla del informe semanal (la publica el facilitador)

```markdown
# Informe semanal · Equipo <nombre> · Semana <n> · Sprint <n>

## Compromisos de la semana anterior
| Integrante | Clave de Jira | Compromiso | Estado (cumplido / parcial / no) | Evidencia (enlace) | Si no se cumplió: causa y acción |
|---|---|---|---|---|---|

## Métricas
- Especificaciones: en curso <n> · terminadas <n>
- PR: abiertos <n> (más antiguo: <días>) · fusionados esta semana <n>
- CI: <verde / rojo> · cobertura o indicador de calidad: <valor>
- Burndown del sprint en Jira: <enlace o resumen>

## Riesgos e impedimentos
| Riesgo o impedimento | Impacto | Acción | Responsable |
|---|---|---|---|

## Decisiones de la semana
- <decisión> — enlace al ADR o a `research.md`

## Uso de IA destacado
- <qué se le pidió al agente, qué se aceptó, qué se corrigió y por qué>

## Compromisos para la próxima semana
| Integrante | Clave de Jira | Especificación / PR / revisión | Rol transversal: tarea |
|---|---|---|---|
```
