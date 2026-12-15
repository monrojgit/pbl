# Slide Specification Plan: Gestión de proyectos con IA en el PBL Transaccional

## Destination & Objectives
- **Target Audience**: profesores del bloque de gestión de proyectos (Universidad Icesi). Dominan Scrum, PMBOK, EDT, valor ganado y trabajo en equipo; probablemente no conocen el desarrollo guiado por especificaciones (SDD) ni spec-kit.
- **Objetivo**: socializar la propuesta como **borrador** y salir de la reunión con aportes y decisiones concretas sobre roles, seguimiento y Unidad 1.
- **Duración**: menos de 15 minutos (~1,5 min por diapositiva).
- **Target Slide Count**: 15
- **Output Files**:
  - Primary Deliverable: `slides/gestion-ia-pbl/gestion-ia-pbl.pdf`
  - HTML Canvas Medium: `slides/gestion-ia-pbl/gestion-ia-pbl.html`
- **Fuentes**: `Reporte ajustes programa - enfoque IA.md` (secciones 3.5, 3.6, 3.7 U1), `Rúbrica weekly.md`, `Propuesta semanas 1-4 (SDD con IA).md`.

## Decisions & Scope Boundary
- **In-Scope**: qué cambia en la gestión con SDD e IA; roles en dos capas; seguimiento semanal y rúbrica; cambios a la Unidad 1; preguntas para validar.
- **Out-of-Scope**: niveles de IAG por evaluación, Unidades 2–5, inconsistencias del programa, detalle sesión por sesión de las semanas 1–4, detalle de comandos de spec-kit.
- **Nota sobre la extensión**: la skill sugiere decks largos (25–35 diapositivas); se prioriza el límite de tiempo pedido por el usuario.

## Slide-by-Slide Map (1..15)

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
  3. **Modelo híbrido**: sprints por fuera; una especificación por funcionalidad por dentro. — Icon: inline SVG — ciclo dentro de ciclo
  4. **Riesgo principal**: un producto que funciona pero que el estudiante no entiende ni defiende. — Icon: inline SVG — señal de alerta
- **Visual Assets**: `sidebarVisual: {type:'graphic'}` — inline SVG vertical del flujo spec-kit (Constitución → Especificación → Plan → Tareas → Implementación), con nodos blancos sobre azul. Marcador amarillo "decide una persona" en Constitución, Especificación y Plan; marcador "verifica una persona" en Implementación.

### Slide 4: Del programa inicial a la propuesta
- **Layout Function**: `icesi.slideStandard(title, content)`
- **Content**: tabla de 8 propuestas numeradas (N.º / Programa inicial / Propuesta / Cambio / Detalle). Las diapositivas 5 a 13 llevan arriba a la derecha una etiqueta con el número y el nombre de la propuesta que amplían: 1 Roles (5 y 6), 2 Seguimiento semanal (7 y 8), 3 Planeación y costos (9), 4 Estimación y seguimiento ágil (10), 6 Especificaciones (11), 7 Constitución y acuerdos (12), 8 Equipo y reuniones (13). Tabla con etiqueta de color: se mantiene, se amplía, se ajusta, nuevo. Reemplaza la antigua diapositiva "Unidad 1: qué se mantiene, ajusta y agrega". Dos notas al pie: no se quita ningún tema del programa; de la planeación detallada siguen OKR, MoSCoW y riesgos, y sale TSP.

### Slide 5: Roles — capa 1, por funcionalidad
- **Layout Function**: `icesi.slideTwoCols(title, left, right)`
- **Content**:
  - Izquierda, dos `.icon-card` (azul y verde):
    - **Dueño de especificación**: especifica, revisa el plan del agente, dirige la implementación y la defiende. Mínimo 1 por integrante por sprint.
    - **Revisor**: revisa la especificación y el PR de otro integrante; lo aprueba y responde por él.
  - Derecha, `.icon-card` naranja **"El riesgo del héroe"**: con un agente, una persona puede construir casi todo. Solución: reparto **vertical por funcionalidad** (BD → lógica transaccional → interfaz), no por capas. Un rol transversal no exime de ser dueño.
- **Visual Assets**: Icons: inline SVG — documento con lápiz (dueño), lupa sobre documento (revisor), figura sola cargando bloques (héroe). Mini SVG debajo: 4 franjas verticales "una por integrante" cruzando las capas BD / lógica / UI.

### Slide 6: Roles — capa 2, transversales
- **Layout Function**: `icesi.slideStandard(title, content)`
- **Content**: tabla compacta (5 filas × 3 columnas: Rol / Responsabilidad / Evidencia):
  - Dueño de producto / enlace con el cliente — backlog, MoSCoW, aceptación — backlog priorizado, actas
  - Facilitador — reuniones, impedimentos, tablero, burndown y valor ganado — actas, métricas
  - Arquitecto / guardián de la constitución — constitución, arquitectura de referencia, esquema de BD, configuración del agente — `constitution.md`, ADR
  - Calidad — plan de pruebas, trazabilidad CA → pruebas, análisis estático — reporte de calidad
  - Integrador / DevOps — ramas, CI/CD, despliegue — *pipeline*, ambiente desplegado
  - Franja inferior de 3 chips: "Equipos de 4: Calidad + Integración = Calidad y entrega" · "Primera asignación según Belbin" · "Rotación en cada sprint (4 periodos)"
- **Visual Assets**: chips con inline SVG — dos piezas uniéndose, perfil de persona, flechas circulares.

### Slide 7: Seguimiento semanal (weekly)
- **Layout Function**: `icesi.slideTwoCols(title, left, right)`
- **Content**:
  - Izquierda, "Tres ritmos" (3 filas con icono):
    - Check-in asíncrono del equipo (2–3 por semana) — reemplaza las dailies
    - **Weekly** presencial, ~20 min por equipo, profesor del curso o líder técnico, alternando
    - Cierre de sprint con el cliente (semanas 6, 9, 12 y 16)
  - Derecha, "Agenda del weekly": barra horizontal SVG de 20 min en 5 segmentos proporcionales: Compromisos 3 · **Defensas cortas 7** (resaltada) · Métricas 4 · Riesgos 3 · Próximos 3. Debajo: "Defensa corta: especificación o PR **al azar**, explicada por un integrante **al azar**." "Antes: informe semanal de una página en el repositorio, 24 h antes."
- **Visual Assets**: inline SVG de la barra de agenda; iconos inline SVG — chat (check-in), calendario (weekly), bandera (cierre).

### Slide 8: Rúbrica del weekly
- **Layout Function**: `icesi.slideThreeCards(title, c1title, c1body, c2title, c2body, c3title, c3body)` (verificar firma en la fase 2)
- **Content**:
  - **Grupales (por equipo)**: preparación; cumplimiento de compromisos; estado y métricas; riesgos; un quinto criterio según quién conduce: gestión y equipo, o proceso técnico.
  - **Individuales**: dos defensas cortas (integrantes al azar); compromisos propios; participación. Escala 0–3.
  - **Señales de alerta (no califican)**: el héroe; PR sin revisión; especificación desactualizada; pruebas que confirman el código y no la especificación; nadie más puede explicar el código.
  - Pie: "Propuesta: individuales → factor individual del sprint · grupales → nota de proceso del sprint".
- **Visual Assets**: Icons: inline SVG en el encabezado de cada tarjeta — grupo de personas, persona, triángulo de alerta.

### Slide 9: Se ajusta — planeación y control de costos
- **Layout Function**: `icesi.slideStandard(title, content)`
- **Content**: detalle de la fila "Se ajusta" de la diapositiva 4. Tabla con EDT, cronograma y ruta crítica, presupuesto base y valor ganado: qué cambia con IA y cómo se aplicaría. Al pie, un ejemplo de valor ganado (VP 100 h, VG 50 h, SPI 0,5) y la propuesta de una sola aplicación corta.

### Slide 10: Se ajusta — estimación y seguimiento ágil
- **Layout Function**: `icesi.slideTwoCols(title, left, right)`
- **Content**: izquierda, por qué se distorsionan puntos, velocidad y burndown, con un SVG ilustrativo del esfuerzo antes y con IA. Derecha, cómo se enseñarían y las métricas de flujo.

### Slide 11: De la historia de usuario a la especificación (propuesta 6)
- **Layout Function**: `icesi.slideTwoCols(title, left, right)`
- **Content**: ejemplo HU → criterio → invariante → prueba, y qué se amplía frente al programa.

### Slide 12: Reglas del proyecto y del trabajo con IA (propuesta 7)
- **Layout Function**: `icesi.slideCards(title, cards)`
- **Content**: constitución, acuerdos de IA y Definition of Ready / Done de ejemplo.

### Slide 13: Equipo y reuniones: se mantiene y se practica (propuesta 8)
- **Layout Function**: `icesi.slideStandard(title, content)`
- **Content**: Tuckman, Belbin, moderación y seguimiento de acciones: qué se enseña y dónde se practica.

### Slide 14: Resumen: qué se mantendría, ajustaría y agregaría
- **Layout Function**: `icesi.slideCards(title, cards)`
- **Content**: cierre con los temas de la Unidad 1 en tres tarjetas, en condicional porque es una propuesta.

### Slide 15: Necesitamos sus aportes
- **Layout Function**: `icesi.slideSidebarLeftPurple(title, content, sidebarVisual)` — título ≤ 32 caracteres.
- **Content** (5 preguntas numeradas, filas horizontales):
  1. ¿Equipos de 4–5 y los 5 roles transversales son adecuados? ¿Rotar en cada sprint o cada dos?
  2. ¿Cómo enseñar puntos de historia, velocidad y valor ganado cuando la IA distorsiona la estimación?
  3. ¿La rúbrica del weekly debe tener peso en la nota o ser solo evidencia?
  4. ¿Jira o GitHub Projects como herramienta de seguimiento?
  5. ¿Qué talleres del bloque (gestión del tiempo, presentaciones efectivas) pueden apoyar el curso?
- **Visual Assets**: `sidebarVisual: {type:'icons'}` — 3 iconos inline SVG blancos: "Roles", "Seguimiento", "Unidad 1".

## Internal Critique
- Cada diapositiva se entiende sola y tiene un ancla visual (SVG del flujo, franjas por funcionalidad, tabla, barra de agenda, tarjetas).
- Densidad: las diapositivas 4 y 6 (tablas) son las más cargadas; si se desborda en la fase 2, se reduce la columna de evidencia o se divide en dos diapositivas.
- Sin emojis; todos los iconos como inline SVG.
- Sin redirecciones a talleres externos.
