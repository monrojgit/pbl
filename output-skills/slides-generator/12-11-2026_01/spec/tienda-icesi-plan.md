# Slide Specification Plan: Propuesta a la Tienda Icesi como cliente del curso PBL

## Destination & Objectives
- **Target Audience**: la persona encargada de la Tienda Icesi. Administra un negocio; no es audiencia académica ni técnica.
- **Objetivo**: proponerle ser cliente real del curso y que salga sabiendo qué se le pide, cuándo y qué gana. Cerrar con próximos pasos.
- **Duración**: unos 5 minutos, tono breve. Las diapositivas apoyan la conversación.
- **Target Slide Count**: 8
- **Output Files**:
  - Primary Deliverable: `slides/tienda-icesi/tienda-icesi.pdf`
  - HTML Canvas Medium: `slides/tienda-icesi/tienda-icesi.html`
- **Fuentes**: `Reporte ajustes programa - enfoque IA.md` (3.6 roles y cliente, Anexo C ritmos, D8, D10), `Propuesta semanas 1-4 (SDD con IA).md`, programa oficial.

## Decisiones tomadas con el profesor
- Problema **abierto**: se define con ella. Se proponen tres ideas de reto: venta en línea o móvil, registro de inventario y pedidos a proveedores.
- **Varios equipos** trabajan el mismo reto (número no definido).
- Información: **entrevistas**; el número aún no se sabe.
- Revisiones de avance: semanas 6, 9, 12 y 16; formato y duración **a acordar**.
- Beneficios (como propuesta): prototipos funcionando, varias alternativas, análisis de sus procesos, formar talento Icesi.
- Límites explícitos: no es puesta en producción, sin soporte posterior, sin acceso a sus sistemas.

## Decisions & Scope Boundary
- **In-Scope**: qué es el curso, cómo trabajan, qué se le pide, qué gana, reglas y límites, próximos pasos.
- **Out-of-Scope**: spec-kit, SDD, roles internos, notas, rúbricas, tecnologías.
- **Trato**: tercera persona ("la tienda"), sin "usted" explícito.
- **Vocabulario**: "ciclo de trabajo" o "entrega" en vez de "sprint"; "lista priorizada de necesidades" en vez de "backlog"; "herramientas de inteligencia artificial" sin nombres de productos.
- **Nota sobre la extensión**: la skill sugiere decks largos; se prioriza el límite de 5 minutos.

## Slide-by-Slide Map (1..8)

### Slide 1: Portada
- **Layout Function**: `icesi.titleSlideA(title, subtitle)`
- **Content**:
  - Título: "Tienda Icesi:<br>cliente real de un proyecto de estudiantes"
  - Subtítulo: "Propuesta de participación · semestre 2027-1" + `.slide-footer-tag` "Ingeniería de Sistemas · Universidad Icesi"

### Slide 2: El curso en pocas palabras
- **Layout Function**: `icesi.slideSidebarLeftBlue(title, content, sidebarVisual)` — título "El curso en pocas palabras"
- **Content** (`.items-evenly`, 4 filas con icono):
  1. **Equipos de 4–5 estudiantes** de sexto semestre de Ingeniería de Sistemas. — Icon: inline SVG — grupo de personas
  2. **Un negocio real, un problema real**: construyen un sistema para manejar operaciones del día a día (ventas, pedidos, inventario). — Icon: inline SVG — tienda
  3. **17 semanas** de trabajo, acompañados por dos profesores. — Icon: inline SVG — calendario
  4. **Herramientas de inteligencia artificial** para construir más rápido; el equipo decide y responde por lo que entrega. — Icon: inline SVG — chispa / asistente
- **Visual Assets**: `sidebarVisual: {type:'icons'}` con 3 íconos blancos: "Escuchar", "Construir", "Mostrar".

### Slide 3: Ideas de reto para los equipos
- **Layout Function**: `icesi.slideCards(title, cards)` con 3 tarjetas + barra inferior
- **Content**:
  1. **Venta en línea o móvil**: catálogo desde el celular o la web, pedido en línea para recoger en la tienda, registro de cada venta. — Icon: celular
  2. **Registro de inventario**: entradas y salidas, existencias al día, aviso de productos por agotarse. — Icon: cajas
  3. **Pedidos a proveedores**: armar pedidos según existencias, seguir su estado, registrar lo recibido y actualizar el inventario. — Icon: camión
  - Barra inferior (inline SVG): Venta → descuenta del inventario → Inventario → lo que se agota se pide → Pedidos a proveedores. Texto: "Las ideas se conectan entre sí. El reto final se define con la tienda."

### Slide 4: Cómo trabajan durante el semestre
- **Layout Function**: `icesi.slideStandard(title, content)`
- **Content**: línea de tiempo horizontal (inline SVG, 17 semanas) con tres tramos:
  - **Semanas 1–4 · Entender el negocio**: entrevistas con la tienda, mapa de sus procesos y lista priorizada de necesidades.
  - **Semanas 5–16 · Construir por ciclos**: cada ciclo de unas 3 semanas termina con una **revisión del avance con la tienda** (marcas en semanas 6, 9, 12 y 16).
  - **Semana 17 · Cierre**: presentación final de los prototipos.
  - Nota inferior: "La forma de trabajar juntos queda abierta: por ejemplo, reuniones con los equipos, según su disponibilidad." (Decisión del profesor: la interacción no está definida; no mencionar un enlace por equipo.)
- **Visual Assets**: inline SVG de la línea de tiempo con los 4 puntos de revisión resaltados en amarillo.

### Slide 5: Qué le pedimos
- **Layout Function**: `icesi.slideThreeCards(title, cards)` — título "Qué le pedimos a la tienda"
- **Content** (3 tarjetas con ícono):
  1. **Contarnos cómo funciona la tienda** · Semanas 1–4. Entrevistas sobre ventas, inventario y pedidos; el número se acuerda con la tienda. — Icon: inline SVG — conversación
  2. **Validar las prioridades** · Semanas 3–4. Revisar la lista de necesidades que arman los equipos y decir qué es más importante. — Icon: inline SVG — lista con check
  3. **Ver el avance** · Semanas 6, 9, 12 y 16. Cuatro revisiones donde los equipos muestran lo construido; formato y duración a acordar. — Icon: inline SVG — pantalla con ojo
- **Visual Assets**: íconos en tarjetas.

### Slide 6: Qué gana la tienda
- **Layout Function**: `icesi.slideStandard(title, content)` con `.icon-grid-2` (4 `.icon-card`)
- **Content** (encabezado pequeño: "Lo que proponemos"):
  1. **Prototipos funcionando** al final del semestre, no solo documentos. — Icon: inline SVG — monitor con check (azul)
  2. **Varias alternativas**: varios equipos proponen soluciones distintas al mismo reto. — Icon: inline SVG — tres caminos (verde)
  3. **Una mirada a los procesos**: mapas de cómo opera hoy y una lista priorizada de necesidades, útiles aunque la tienda no adopte el software. — Icon: inline SVG — diagrama de flujo (morado)
  4. **Formar talento Icesi**: aporta a la formación de estudiantes de la universidad con un caso real. — Icon: inline SVG — birrete (naranja)

### Slide 7: Reglas claras
- **Layout Function**: `icesi.slideTwoCols(title, left, right)` — título "Reglas claras desde el inicio"
- **Content**:
  - Izquierda, "La información de la tienda" (2 filas con ícono verde):
    - Solo lo conversado en las entrevistas. Los estudiantes **no se conectan** a los sistemas de la tienda. — Icon: candado
    - **Datos inventados**: con herramientas de inteligencia artificial no se usan datos reales de la tienda; los estudiantes trabajan con datos inventados (D8, decidida el 14/12/2026). — Icon: escudo
  - Derecha, "Lo que no incluye" (`.icon-card` naranja, 2 filas):
    - Son **prototipos académicos**: no se instalan para el uso diario de la tienda. — Icon: caja con X
    - **No hay soporte** ni mantenimiento después del semestre. — Icon: llave inglesa tachada
- **Visual Assets**: íconos en filas.

### Slide 8: Próximos pasos
- **Layout Function**: `icesi.sectionSlideEBlue(title, content)` — título "Próximos pasos"
- **Content**: 3 pasos numerados en blanco sobre azul:
  1. Confirmar su interés.
  2. Acordar número de entrevistas y formato de las revisiones.
  3. Definir juntos el reto para los equipos.
- **Visual Assets**: chips numerados (inline SVG o HTML) con buen contraste.

## Pedagogical critique pass
- Lenguaje de negocio; sin "sprint", "backlog", "spec-kit" ni "SDD".
- Beneficios y límites se presentan como propuesta, solo los confirmados por el profesor.
- Cada diapositiva tiene un ancla visual (íconos, línea de tiempo o tarjetas) y máximo 4 ideas.
