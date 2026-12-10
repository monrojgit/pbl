# Slide Specification Plan: Gestión de proyectos con IA en el PBL Transaccional

## Destination & Objectives
- **Target Audience**: profesores del bloque de gestión de proyectos (Universidad Icesi). Dominan Scrum, PMBOK, EDT, valor ganado y trabajo en equipo; probablemente no conocen el desarrollo guiado por especificaciones (SDD) ni spec-kit.
- **Objetivo**: socializar la propuesta como **borrador** y salir de la reunión con aportes y decisiones concretas sobre roles, seguimiento y Unidad 1.
- **Duración**: menos de 15 minutos (~1,5 min por diapositiva).
- **Target Slide Count**: 8
- **Output Files**:
  - Primary Deliverable: `slides/gestion-ia-pbl/gestion-ia-pbl.pdf`
  - HTML Canvas Medium: `slides/gestion-ia-pbl/gestion-ia-pbl.html`
- **Fuentes**: `Reporte ajustes programa - enfoque IA.md` (secciones 3.5, 3.6, 3.7 U1), `Rúbrica weekly.md`, `Propuesta semanas 1-4 (SDD con IA).md`.

## Decisions & Scope Boundary
- **In-Scope**: qué cambia en la gestión con SDD e IA; roles en dos capas; seguimiento semanal y rúbrica; cambios a la Unidad 1; preguntas para validar.
- **Out-of-Scope**: niveles de IAG por evaluación, Unidades 2–5, inconsistencias del programa, detalle sesión por sesión de las semanas 1–4, detalle de comandos de spec-kit.
- **Nota sobre la extensión**: la skill sugiere decks largos (25–35 diapositivas); se prioriza el límite de tiempo pedido por el usuario.

## Slide-by-Slide Map (1..8)

### Slide 1: Portada
- **Layout Function**: `icesi.titleSlideA(title, subtitle)`
- **Content**:
  - Título: "Gestión de proyectos con IA<br>en el PBL Transaccional"
  - Subtítulo: "Propuesta de roles y seguimiento · borrador para discusión"
- **Visual Assets**: ninguno adicional.

### Slide 2: Qué cambia con SDD e IA
- **Layout Function**: `icesi.slideSidebarLeftBlue(title, content, sidebarVisual)` — 3 args; título ≤ 32 caracteres.
- **Content** (`.items-evenly`, 4 filas horizontales con icono):
  1. **Producir cuesta poco**: HU, diagramas, código y pruebas los genera el agente en minutos. — Icon: inline SVG — engranaje con chispa
  2. **El valor se mueve**: entender el problema, decidir, priorizar y verificar. — Icon: inline SVG — balanza
  3. **Modelo híbrido**: sprints por fuera; una especificación por funcionalidad por dentro. — Icon: inline SVG — ciclo dentro de ciclo
  4. **Riesgo principal**: un producto que funciona pero que el estudiante no entiende ni defiende. — Icon: inline SVG — señal de alerta
- **Visual Assets**: `sidebarVisual: {type:'graphic'}` — inline SVG vertical del flujo spec-kit (Constitución → Especificación → Plan → Tareas → Implementación), con nodos blancos sobre azul. Marcador amarillo "decide una persona" en Constitución, Especificación y Plan; marcador "verifica una persona" en Implementación.

### Slide 3: Roles — capa 1, por funcionalidad
- **Layout Function**: `icesi.slideTwoCols(title, left, right)`
- **Content**:
  - Izquierda, dos `.icon-card` (azul y verde):
    - **Dueño de especificación**: especifica, revisa el plan del agente, dirige la implementación y la defiende. Mínimo 1 por integrante por sprint.
    - **Revisor**: revisa la especificación y el PR de otro integrante; lo aprueba y responde por él.
  - Derecha, `.icon-card` naranja **"El riesgo del héroe"**: con un agente, una persona puede construir casi todo. Solución: reparto **vertical por funcionalidad** (BD → lógica transaccional → interfaz), no por capas. Un rol transversal no exime de ser dueño.
- **Visual Assets**: Icons: inline SVG — documento con lápiz (dueño), lupa sobre documento (revisor), figura sola cargando bloques (héroe). Mini SVG debajo: 4 franjas verticales "una por integrante" cruzando las capas BD / lógica / UI.

### Slide 4: Roles — capa 2, transversales
- **Layout Function**: `icesi.slideStandard(title, content)`
- **Content**: tabla compacta (5 filas × 3 columnas: Rol / Responsabilidad / Evidencia):
  - Dueño de producto / enlace con el cliente — backlog, MoSCoW, aceptación — backlog priorizado, actas
  - Facilitador — reuniones, impedimentos, tablero, burndown y valor ganado — actas, métricas
  - Arquitecto / guardián de la constitución — constitución, arquitectura de referencia, esquema de BD, configuración del agente — `constitution.md`, ADR
  - Calidad — plan de pruebas, trazabilidad CA → pruebas, análisis estático — reporte de calidad
  - Integrador / DevOps — ramas, CI/CD, despliegue — *pipeline*, ambiente desplegado
  - Franja inferior de 3 chips: "Equipos de 4: Calidad + Integración = Calidad y entrega" · "Primera asignación según Belbin" · "Rotación en cada sprint (4 periodos)"
- **Visual Assets**: chips con inline SVG — dos piezas uniéndose, perfil de persona, flechas circulares.

### Slide 5: Seguimiento semanal (weekly)
- **Layout Function**: `icesi.slideTwoCols(title, left, right)`
- **Content**:
  - Izquierda, "Tres ritmos" (3 filas con icono):
    - Check-in asíncrono del equipo (2–3 por semana) — reemplaza las dailies
    - **Weekly** presencial, ~20 min por equipo, profesor del curso o líder técnico, alternando
    - Cierre de sprint con el cliente (semanas 6, 9, 12 y 16)
  - Derecha, "Agenda del weekly": barra horizontal SVG de 20 min en 5 segmentos proporcionales: Compromisos 3 · **Defensa corta 7** (resaltada) · Métricas 4 · Riesgos 3 · Próximos 3. Debajo: "Defensa corta: especificación o PR **al azar**, explicada por un integrante **al azar**." "Antes: informe semanal de una página en el repositorio, 24 h antes."
- **Visual Assets**: inline SVG de la barra de agenda; iconos inline SVG — chat (check-in), calendario (weekly), bandera (cierre).

### Slide 6: Rúbrica del weekly
- **Layout Function**: `icesi.slideThreeCards(title, c1title, c1body, c2title, c2body, c3title, c3body)` (verificar firma en la fase 2)
- **Content**:
  - **Grupales (por equipo)**: preparación; cumplimiento de compromisos; estado y métricas; riesgos; un quinto criterio según quién conduce: gestión y equipo, o proceso técnico.
  - **Individuales**: defensa corta (quien fue elegido); compromisos propios; participación. Escala 0–3.
  - **Señales de alerta (no califican)**: el héroe; PR sin revisión; especificación desactualizada; pruebas que confirman el código y no la especificación; nadie más puede explicar el código.
  - Pie: "Propuesta: individuales → factor individual del sprint · grupales → nota de proceso del sprint".
- **Visual Assets**: Icons: inline SVG en el encabezado de cada tarjeta — grupo de personas, persona, triángulo de alerta.

### Slide 7: Unidad 1 — qué se mantiene, ajusta y agrega
- **Layout Function**: `icesi.slideThreeCards(...)` con colores verde / amarillo / azul.
- **Content**:
  - **Se mantiene**: Tuckman y Belbin; enfoques y reuniones; interesados y OKR; elicitación con el cliente; HU y criterios de aceptación; MoSCoW; riesgos.
  - **Se ajusta**: EDT a nivel de producto y roadmap por sprint; ruta crítica y presupuesto sobre hitos (están en el programa); puntos de historia y velocidad se enseñan **y se discute su distorsión con IA**; estimación por incertidumbre y esfuerzo de revisión. Sale TSP.
  - **Se agrega**: SDD como enfoque híbrido; constitución del proyecto y acuerdos de IA; roles de un equipo con IA; Definition of Ready / Done de una especificación; invariantes de negocio en las especificaciones.
- **Visual Assets**: Icons: inline SVG — candado (se mantiene), llave inglesa (se ajusta), signo más (se agrega).

### Slide 8: Necesitamos sus aportes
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
- Densidad: la diapositiva 4 (tabla de 5 filas) es la más cargada; si se desborda en la fase 2, se reduce la columna de evidencia o se divide en dos diapositivas.
- Sin emojis; todos los iconos como inline SVG.
- Sin redirecciones a talleres externos.
