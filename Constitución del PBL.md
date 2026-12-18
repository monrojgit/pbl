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
| Especificación de una funcionalidad | `spec.md`, `/speckit.specify` |
| Plan técnico y tareas | `plan.md`, `tasks.md`, `/speckit.plan` |
| Archivo de contexto o configuración del agente | `CLAUDE.md`, *skills* de un agente específico |

- **Los términos de gestión que son estándar sí pueden ir en el programa**, porque no dependen de la herramienta de IA. Por ejemplo: Definition of Ready / Done, backlog, sprint, *pull request* y EDT.
- **El "acta de constitución del proyecto" del PMBOK es otra cosa.** Es el documento que autoriza el proyecto. Si el programa usa "constitución", debe quedar claro a cuál de las dos se refiere.

## 2. El programa dice qué se hace; las sesiones explican cómo

*Acordado el 17/12/2026.*

La metodología del programa se queda en un nivel general: trabajo en equipo con roles que rotan, responsabilidad individual sobre partes del producto, seguimiento semanal y sustentación del trabajo. Lo que sigue va en las guías y sesiones del curso:
- qué roles hay y cómo se asignan y rotan;
- la agenda y los tiempos del seguimiento semanal;
- los mecanismos concretos, como las defensas cortas o la rúbrica del weekly;
- los pasos del flujo de trabajo con IA.

Así el curso puede ajustar esos detalles cada semestre sin cambiar el programa.

## 3. Pruebas y despliegue manuales

*Acordado el 16/12/2026.*

En este PBL no hay pruebas automatizadas ni despliegue continuo (CI/CD): las pruebas y el despliegue se hacen de forma manual. Por eso:
- Los criterios de aceptación se convierten en **casos de prueba manuales**.
- **No hay rol de integrador.** La integración es responsabilidad de todo el equipo, a través de la Definition of Done.

## 4. Cobertura de Saber Pro compartida con el PBL Web

*Acordado el 16/12/2026.*

El curso no tiene que cubrir todos los temas de formulación, evaluación y gestión de proyectos que pregunta Saber Pro. Se reparten con el PBL Web:
- **Aquí:** EDT, cronograma, ruta crítica y las fases del proyecto.
- **En el PBL Web:** viabilidad, costo de oportunidad, DOFA, estudio de mercado y evaluación financiera.

## 5. Los cambios al programa son propuestas hasta que se decidan

*Acordado el 17/12/2026.*

Los cambios de redacción a los RAA, los saberes y la metodología se presentan como propuestas para discutir. No se dan por hechos ni se trasladan al resto del material hasta que se decidan en una reunión. Las decisiones tomadas se registran en el [reporte](Reporte%20ajustes%20programa%20-%20enfoque%20IA.md) y en la página de decisiones.
