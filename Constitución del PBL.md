# Constitución del PBL Transaccional

Principios que guían las recomendaciones sobre el programa del curso y su material. Cada propuesta de ajuste se revisa contra ellos antes de llevarla a una reunión.

## 1. El programa es agnóstico de herramienta y de método

*Acordado el 17/12/2026.*

El programa no depende de una herramienta ni de un método de trabajo con IA en particular. Hoy se usa spec-kit, pero mañana puede ser BMAD u otro, y el programa no debería tener que cambiar por eso.

**Cómo se aplica:**
- **El programa nombra capacidades, no herramientas.** Por ejemplo: especificar, planear, revisar lo que propone un agente, verificar y justificar.
- **Los nombres de herramientas, comandos y artefactos propios de un método van en el material de apoyo:** guías, talleres, planeación semanal y ejemplos. Esto incluye `/speckit.specify`, `constitution.md` y los nombres de sus fases.
- **En el programa se usan términos genéricos:**

| En el programa (genérico) | No usar en el programa (propio de una herramienta) |
|---|---|
| Desarrollo asistido por agentes de IA y guiado por especificaciones | spec-kit, BMAD |
| Principios y reglas técnicas del proyecto | Constitución (`constitution.md`) |
| Especificación (de una historia de usuario o de un grupo pequeño de ellas) | `spec.md`, *feature* de spec-kit, *story* de BMAD, `/speckit.specify` |
| Plan técnico y tareas | `plan.md`, `tasks.md`, `/speckit.plan` |
| Archivo de contexto o configuración del agente | `CLAUDE.md`, *skills* de un agente específico |

- **Los términos de gestión que son estándar sí pueden ir en el programa**, porque no dependen de la herramienta de IA. Por ejemplo: épica, historia de usuario, Definition of Ready / Done, backlog, sprint, *pull request* y EDT.
- **El "acta de constitución del proyecto" del PMBOK es otra cosa.** Es el documento que autoriza el proyecto. Si el programa usa "constitución", debe quedar claro a cuál de las dos se refiere.

## 2. El programa dice qué se hace; las sesiones explican cómo

*Acordado el 17/12/2026.*

La metodología del programa se queda en un nivel general: trabajo en equipo con roles que rotan, responsabilidad individual sobre partes del producto, seguimiento semanal y sustentación del trabajo. Lo que sigue va en las guías y sesiones del curso:
- qué roles hay y cómo se asignan y rotan;
- la agenda y los tiempos del seguimiento semanal;
- los mecanismos concretos, como las defensas cortas o la rúbrica del weekly;
- los pasos del flujo de trabajo con IA.

Así el curso puede ajustar esos detalles cada semestre sin cambiar el programa.

## 3. Épica, historia de usuario y especificación

*Acordado el 18/12/2026. El 22/12/2026 se acordó que las épicas y las HU estén también en el repositorio.*

El trabajo se organiza en tres niveles, cada uno con un propósito distinto:

| Nivel | Qué es | Tamaño aproximado | Dónde vive | Para qué sirve |
|---|---|---|---|---|
| **Épica** | Una capacidad grande del negocio | El trabajo de una persona en un sprint | Herramienta de seguimiento y repositorio | **Asignar**: cada estudiante tiene al menos una por sprint |
| **Historia de usuario (HU)** | Algo que un usuario puede hacer y le da valor, con criterios de aceptación | Días; cabe en una semana | Herramienta de seguimiento y repositorio | **Planear y seguir**: se estima, se revisa en la weekly y allí se aprueban las HU nuevas |
| **Especificación** | La descripción verificable del comportamiento del sistema para esa HU: escenarios, criterios, reglas de negocio, casos límite y requisitos no funcionales | Una HU o un grupo pequeño de HU muy relacionadas | Repositorio | **Construir y verificar**: de ella salen el plan, las tareas, la implementación con el agente y las pruebas manuales |

**Cómo se agrupan las HU en una especificación:**
- Una transacción de negocio no se parte entre dos especificaciones.
- Dos transacciones distintas van en especificaciones distintas.
- Una HU pequeña sin regla propia (una consulta, un listado) puede ir con otra.

**"Funcionalidad" no es un nivel aparte.** Es la palabra general para lo que el sistema le entrega al usuario: lo que describe una especificación y se construye, prueba y despliega completo. En el programa y en las guías se usan épica, HU y especificación.

**Trazabilidad:** épica → HU con criterios de aceptación → especificación → plan y tareas del agente → PR revisado por alguien distinto del autor → pruebas manuales. Las épicas y las HU las crea el equipo de forma manual y luego las refina con la IA. Están en la herramienta de seguimiento, para el seguimiento, y en el repositorio, porque el agente las necesita. Los cambios que surgen en el desarrollo se llevan a la herramienta de seguimiento. Las tareas del agente quedan solo en el repositorio. Cada especificación y cada PR indican a qué HU pertenecen.

## 4. Pruebas y despliegue manuales

*Acordado el 16/12/2026.*

En este PBL no hay pruebas automatizadas ni despliegue continuo (CI/CD): las pruebas y el despliegue se hacen de forma manual. Por eso:
- Los criterios de aceptación se convierten en **casos de prueba manuales**.
- **No hay rol de integrador.** La integración es responsabilidad de todo el equipo, a través de la Definition of Done.

## 5. Cobertura de Saber Pro compartida con el PBL Web

*Acordado el 16/12/2026. El 22/12/2026 se precisó que riesgos, costos y presupuesto van en el PBL Web.*

El curso no tiene que cubrir todos los temas de formulación, evaluación y gestión de proyectos que pregunta Saber Pro. Se reparten con el PBL Web:
- **Aquí:** EDT, cronograma, ruta crítica y las fases del proyecto.
- **En el PBL Web:** gestión de riesgos, costos y presupuesto, además de viabilidad, costo de oportunidad, DOFA, estudio de mercado y evaluación financiera.

## 6. Los cambios al programa son propuestas hasta que se decidan

*Acordado el 17/12/2026.*

Los cambios de redacción a los RAA, los saberes y la metodología se presentan como propuestas para discutir. No se dan por hechos ni se trasladan al resto del material hasta que se decidan en una reunión. Las decisiones tomadas se registran en el [reporte](Reporte%20ajustes%20programa%20-%20enfoque%20IA.md) y en la página de decisiones.
