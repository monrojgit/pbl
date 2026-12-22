# Slide Specification Plan: Gestión de proyectos con IA en el PBL Transaccional

## Destination & Objectives
- **Target Audience**: profesores del bloque de gestión de proyectos (Universidad Icesi). Dominan Scrum, PMBOK, EDT, valor ganado y trabajo en equipo; probablemente no conocen el desarrollo guiado por especificaciones (SDD) ni spec-kit.
- **Objetivo**: socializar la propuesta como **borrador** y salir de la reunión con aportes y decisiones concretas sobre roles, seguimiento y Unidad 1.
- **Duración**: menos de 15 minutos (~1,5 min por diapositiva).
- **Target Slide Count**: 13
- **Output Files**:
  - Primary Deliverable: `slides/gestion-ia-pbl/gestion-ia-pbl.pdf`
  - HTML Canvas Medium: `slides/gestion-ia-pbl/gestion-ia-pbl.html`
- **Fuentes**: `Reporte ajustes programa - enfoque IA.md` (secciones 3.5, 3.6, 3.7 U1), `Rúbrica weekly.md`, `Propuesta semanas 1-4 (SDD con IA).md`.

## Decisions & Scope Boundary
- **In-Scope**: qué cambia en la gestión con SDD e IA; roles en dos capas; seguimiento semanal; cambios a la Unidad 1; preguntas para validar.
- **Out-of-Scope**: niveles de IAG por evaluación, Unidades 2–5, inconsistencias del programa, detalle sesión por sesión de las semanas 1–4, detalle de comandos de spec-kit; rúbrica del weekly y reglas del proyecto (constitución, acuerdos de IA, DoR/DoD), que quedan para trabajo interno.
- **Nota sobre la extensión**: la skill sugiere decks largos (25–35 diapositivas); se prioriza el límite de tiempo pedido por el usuario.

## Slide-by-Slide Map (1..13)

### Slide 1: Portada
- **Layout Function**: `icesi.titleSlideA(title, subtitle)`
- **Content**:
  - Título: "Gestión de proyectos con IA<br>en el PBL Transaccional"
  - Subtítulo: "Propuesta de roles y seguimiento · borrador para discusión"
- **Visual Assets**: ninguno adicional.

### Slide 2: Qué incluye el programa inicial
- **Layout Function**: `icesi.slideCards(title, cards)` con 3 tarjetas.
- **Content**: temas del programa original (.docx) en Trabajo en equipo, Gestión de proyectos y Prácticas ágiles; cada tarjeta cierra con su relación con la competencia o la nota.

### Slide 3: Qué cambia con SDD e IA
- **Layout Function**: `icesi.slideSidebarLeftBlue(title, content, sidebarVisual)` — 3 args; título ≤ 32 caracteres.
- **Content** (`.items-evenly`, 4 filas horizontales con icono):
  1. **Producir cuesta poco**: HU, diagramas, código y pruebas los genera el agente en minutos. — Icon: inline SVG — engranaje con chispa
  2. **El valor se mueve**: entender el problema, decidir, priorizar y verificar. — Icon: inline SVG — balanza
  3. **Modelo híbrido**: sprints por fuera; por dentro, una especificación por HU o grupo pequeño de HU. — Icon: inline SVG — ciclo dentro de ciclo
  4. **Riesgo principal**: un producto que funciona pero que el estudiante no entiende ni defiende. — Icon: inline SVG — señal de alerta
- **Visual Assets**: `sidebarVisual: {type:'graphic'}` — inline SVG vertical del flujo spec-kit (Constitución → Especificación → Plan → Tareas → Implementación), con nodos blancos sobre azul. Plan de la especificación: "diseño técnico y de pruebas" (no es la planeación del sprint ni el plan de pruebas del proyecto); Implementación: "código y pruebas: agente". Marcador amarillo "decide una persona" en Constitución, Especificación y Plan; marcador "verifica una persona" en Implementación.

### Slide 4: Del programa inicial a la propuesta
- **Layout Function**: `icesi.slideStandard(title, content)`
- **Content**: tabla de 8 propuestas numeradas (N.º / Programa inicial / Propuesta / Cambio / Detalle). Las diapositivas 5 a 11 llevan arriba a la derecha una etiqueta con el número y el nombre de la propuesta que amplían: 1 Roles (5 y 6), 2 Seguimiento semanal (7), 3 Planeación y control (8), 4 Estimación y seguimiento ágil (9), 6 Especificaciones (10), 8 Equipo y reuniones (11). La propuesta 7 (constitución, acuerdos de IA, DoR/DoD) no tiene diapositiva de detalle. Navegación: cada número de diapositiva en la columna Detalle es un enlace a esa diapositiva, y las diapositivas de detalle (3 y 5 a 11) llevan abajo a la derecha el botón "Volver a las propuestas", que regresa a la 4. Tabla con etiqueta de color: se mantiene, se amplía, se ajusta, nuevo. Reemplaza la antigua diapositiva "Unidad 1: qué se mantiene, ajusta y agrega". Dos notas al pie: del programa solo sale el presupuesto base; de la planeación detallada siguen OKR y MoSCoW, y salen TSP y riesgos.

### Slide 5: Roles — capa 1, por épica
- **Layout Function**: `icesi.slideTwoCols(title, left, right)`
- **Content**:
  - Izquierda, dos `.icon-card` (azul y verde):
    - **Dueño de épica**: especifica las HU de su épica, revisa el plan del agente, dirige la implementación y la defiende. Al menos una épica por integrante por sprint.
    - **Revisor**: revisa la especificación y el PR de otro integrante; lo aprueba y responde por él.
  - Derecha, `.icon-card` naranja **"El riesgo del héroe"**: con un agente, una persona puede construir casi todo. Solución: reparto **vertical por épica** (BD → lógica transaccional → interfaz), no por capas. Un rol transversal no exime de ser dueño.
- **Visual Assets**: Icons: inline SVG — documento con lápiz (dueño), lupa sobre documento (revisor), figura sola cargando bloques (héroe). Mini SVG debajo: 4 franjas verticales "una por integrante" cruzando las capas BD / lógica / UI.

### Slide 6: Épica, historia de usuario y especificación (propuesta 1)
- **Layout**: standard. Diagrama SVG a lo ancho y franja de 3 chips.
- **Content**: a la izquierda, los tres niveles con su propósito (épica: para asignar, al menos una por persona y sprint; HU: para planear y seguir, se revisa en la weekly; especificación: para construir con el agente, una HU o un grupo pequeño de HU). A la derecha, el ejemplo de reservas: la épica "Reservas de productos" (estudiante A, Sprint 1) se abre en 4 HU; "Reservar" da la especificación 1, "Cancelar" y "Consultar" van juntas en la especificación 2, y "Vencer reservas" (punteada) vuelve al backlog o sigue si termina antes. Franja morada = herramienta de seguimiento (y también en el repositorio); franja verde = repositorio, con la cadena plan y tareas del agente → PR revisado por otro → pruebas manuales.
- Chips: "Una transacción de negocio no se parte entre dos especificaciones" · "Una HU pequeña sin regla propia puede ir con otra" · "«Funcionalidad» es lo que describe una especificación, no otro nivel".

### Slide 7: Roles — capa 2, transversales
- **Layout Function**: `icesi.slideStandard(title, content)`
- **Content**: tabla compacta (4 filas × 3 columnas: Rol / Responsabilidad / Evidencia), para equipos de 5 integrantes (calidad con dos personas):
  - Dueño de producto / enlace con el cliente — backlog, MoSCoW, aceptación — backlog priorizado, actas
  - Facilitador — reuniones, impedimentos, tablero, burndown y valor ganado — actas, métricas
  - Arquitecto / guardián de la constitución — constitución, arquitectura de referencia, esquema de BD, configuración del agente — `constitution.md`, ADR
  - Aseguramiento de la calidad — plan de pruebas, trazabilidad CA → pruebas, análisis estático — reporte de calidad
  - Sin rol de integrador (acordado el 16/12/2026): en este PBL las pruebas y el despliegue son manuales, sin CI/CD; la integración es de todo el equipo.
  - Franja inferior de 3 chips: "Sin integrador: integrar es parte de la DoD y el despliegue manual de cada cierre rota" · "Primera asignación según Belbin" · "Rotación: los roles rotan durante los sprints"
- **Visual Assets**: chips con inline SVG — dos piezas uniéndose, perfil de persona, flechas circulares.

### Slide 8: Seguimiento
- **Layout Function**: `icesi.slideTwoCols(title, left, right)`
- **Content**:
  - Izquierda, "Tres ritmos" (3 filas con icono) y una cuarta fila con el informe previo:
    - Check-in asíncrono del equipo (2–3 por semana) — reemplaza las dailies
    - **Weekly** presencial, ~20 min por equipo, profesor del curso o líder técnico, alternando
    - Cierre de sprint con el cliente (semanas 6, 9, 12 y 16)
    - Informe previo: una página en el repositorio, 24 h antes
  - Derecha, "Agenda del weekly": barra horizontal SVG de 20 min en 5 segmentos proporcionales: Compromisos 3 · **Defensas cortas 7** (resaltada) · Métricas 4 · Impedimentos 3 · Próximos 3. Debajo, tres tarjetas: dos defensas cortas (dos integrantes al azar explican su trabajo, con el enfoque de quien conduce); el profesor del curso pregunta por gestión del proyecto, trabajo en equipo y funcionalidades del software (no la especificación técnica); el líder técnico pregunta por el producto, la especificación, los criterios de aceptación y el uso de la IA.
- **Visual Assets**: inline SVG de la barra de agenda; iconos inline SVG — chat (check-in), calendario (weekly), bandera (cierre).

### Slide 9: Se ajusta — planeación y control de costos
- **Layout Function**: `icesi.slideStandard(title, content)`
- **Content**: detalle de la fila "Se ajusta" de la diapositiva 4. Tabla con EDT, cronograma y ruta crítica, y valor ganado (sin presupuesto base): qué cambia con IA y cómo se aplicaría. Al pie, un ejemplo de valor ganado (VP 100 h, VG 50 h, SPI 0,5) y la propuesta de una sola aplicación corta.

### Slide 10: Se ajusta — estimación y seguimiento ágil
- **Layout Function**: `icesi.slideTwoCols(title, left, right)`
- **Content**: izquierda, por qué se distorsionan puntos, velocidad y burndown, con un SVG ilustrativo del esfuerzo antes y con IA. Derecha, cómo se enseñarían y las métricas de flujo.

### Slide 11: De la historia de usuario a la especificación (propuesta 6)
- **Layout Function**: `icesi.slideTwoCols(title, left, right)`
- **Content**: ejemplo HU → criterio → invariante → prueba, y qué se amplía frente al programa.

### Slide 12: Equipo y reuniones: se mantiene y se practica (propuesta 8)
- **Layout Function**: `icesi.slideStandard(title, content)`
- **Content**: Tuckman, Belbin, moderación y seguimiento de acciones: qué se enseña y dónde se practica.

### Slide 13: Resumen: qué se mantendría, ajustaría y agregaría
- **Layout Function**: `icesi.slideCards(title, cards)`
- **Content**: cierre con los temas de la Unidad 1 en tres tarjetas, en condicional porque es una propuesta.

### Slide 14: Necesitamos sus aportes
- **Layout Function**: `icesi.slideSidebarLeftPurple(title, content, sidebarVisual)` — título ≤ 32 caracteres.
- **Content** (4 preguntas numeradas, filas horizontales):
  1. ¿Cómo creen que es mejor, que los roles transversales roten en cada sprint o cada dos?
  2. ¿Cómo enseñar puntos de historia, velocidad y valor ganado cuando la IA distorsiona la estimación?
  3. ¿Qué talleres del bloque pueden apoyar el curso? Por ejemplo, un taller de reuniones efectivas, además de gestión del tiempo y presentaciones efectivas.
  4. ¿Tienen alguna sugerencia de ajuste? ¿Los temas cubiertos se alinean con las pruebas Saber Pro?
- **Visual Assets**: `sidebarVisual: {type:'icons'}` — 3 iconos inline SVG blancos: "Roles", "Unidad 1", "Talleres".

## Internal Critique
- Cada diapositiva se entiende sola y tiene un ancla visual (SVG del flujo, franjas por funcionalidad, tabla, barra de agenda, tarjetas).
- Densidad: las diapositivas 4 y 6 (tablas) son las más cargadas; si se desborda en la fase 2, se reduce la columna de evidencia o se divide en dos diapositivas.
- Sin emojis; todos los iconos como inline SVG.
- Sin redirecciones a talleres externos.
