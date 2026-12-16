# Ejemplos con spec-kit

**Estado:** borrador para revisar con los profesores del curso (15/12/2026).

**Uso:** material de apoyo para las sesiones de especificación y pruebas (semanas 3–5). En los bloques de código, los encabezados van en inglés porque así vienen en las plantillas de spec-kit.

## Ejemplo 1: reservar un producto

Muestra cómo queda una misma funcionalidad en cada archivo que genera spec-kit, desde la historia de usuario hasta la implementación. Amplía el ejemplo de la diapositiva 10 de la presentación de gestión con IA: historia de usuario → criterio de aceptación → invariante de negocio → prueba.

### Punto de partida: la historia de usuario

La historia está en el backlog de Jira. La clave PBL-23 es ilustrativa. El equipo la escribe primero, antes de usar la IA.

> **PBL-23 · Reservar un producto**
> Como cliente, quiero reservar un producto para recogerlo después, para asegurarme de que habrá unidades cuando llegue.

**Criterios de aceptación (borrador del equipo):**
- Si hay unidades disponibles, la reserva queda confirmada y el disponible disminuye.
- Si no hay unidades disponibles, la reserva se rechaza.

**Invariante de negocio:** lo reservado nunca supera el inventario.

Con este borrador, el dueño de la especificación le pide al agente la especificación:

```text
/speckit.specify Reservar un producto (PBL-23): como cliente, quiero reservar
un producto para recogerlo después. Si no hay unidades, la reserva se rechaza.
Lo reservado nunca supera el inventario, ni siquiera con reservas simultáneas.
```

### 1. Especificación: `specs/003-reservar-producto/spec.md`

Se genera con `/speckit.specify` y se afina con `/speckit.clarify`. Aquí está el **qué**, sin tecnología: la historia, los criterios, el invariante y los casos de prueba.

```markdown
## User Scenarios & Testing

### User Story 1 - Reservar un producto (Priority: P1)
Como cliente, quiero reservar un producto para recogerlo después.

**Independent Test**: reservar un producto con unidades disponibles y
verificar que la reserva queda registrada y el disponible disminuye.

**Acceptance Scenarios**:
1. **Given** un producto con 3 unidades disponibles, **When** el cliente
   reserva 1, **Then** la reserva queda confirmada y quedan 2 disponibles.
2. **Given** un producto con 0 unidades disponibles, **When** el cliente
   intenta reservar, **Then** la reserva se rechaza con un mensaje claro.

### Edge Cases
- Dos clientes reservan al mismo tiempo la última unidad: solo una
  reserva queda confirmada; la otra se rechaza.
- ¿Cuánto tiempo se guarda una reserva sin recoger?
  [NEEDS CLARIFICATION: preguntar al cliente]

## Requirements

### Functional Requirements
- **FR-001**: El sistema DEBE permitir reservar productos con unidades disponibles.
- **FR-002**: El sistema DEBE rechazar una reserva si no hay unidades disponibles.
- **FR-003 (invariante)**: Las unidades reservadas de un producto NUNCA
  superan su inventario, ni siquiera con reservas simultáneas.

### Key Entities
- **Producto**: inventario total.
- **Reserva**: cliente, producto, cantidad, estado, fecha.

## Success Criteria
- **SC-001**: En una prueba con 50 reservas simultáneas sobre 1 unidad,
  exactamente 1 queda confirmada.
```

La plantilla de spec-kit no tiene una sección de invariantes. Por eso aquí va como requisito marcado (FR-003). El curso podría pedir esa sección en la constitución o en una plantilla propia.

### 2. Plan de la especificación: `plan.md`, `data-model.md` y `quickstart.md`

Se genera con `/speckit.plan`. Aquí está el **cómo**: el diseño técnico y de pruebas.

```markdown
## Technical Context
Storage: PostgreSQL · Testing: JUnit + Testcontainers

## Constitution Check
- [x] Pruebas primero
- [x] Límite de transacción explícito: la reserva es una sola transacción
- [x] Nivel de aislamiento justificado: READ COMMITTED + bloqueo de fila
      (SELECT ... FOR UPDATE) sobre el producto

## Diseño de pruebas
- Aceptación: escenarios 1 y 2 de la spec.
- Integración/concurrencia: 50 hilos reservan la última unidad → 1 confirmada.
- Rollback: si falla el registro de la reserva, el disponible no cambia.
```

En `data-model.md`, el invariante se protege también en la base de datos con una restricción `CHECK (reservadas <= inventario)`.

### 3. Tareas: `tasks.md`

Se genera con `/speckit.tasks`. Las pruebas van primero.

```markdown
## Phase 3: User Story 1 - Reservar un producto (P1)

### Tests for User Story 1 (escribir primero; deben FALLAR)
- [ ] T010 [P] [US1] Prueba de aceptación: reserva con disponible
- [ ] T011 [P] [US1] Prueba de aceptación: reserva sin disponible se rechaza
- [ ] T012 [US1] Prueba de concurrencia: 50 reservas sobre la última unidad

### Implementation for User Story 1
- [ ] T013 [US1] Restricción CHECK en la tabla de reservas
- [ ] T014 [US1] Servicio de reserva en una transacción con bloqueo de fila
- [ ] T015 [US1] Endpoint y mensaje de rechazo
```

En las versiones recientes de spec-kit, la plantilla de tareas trata las pruebas como opcionales: solo las incluye si la especificación o la constitución las piden. Por eso conviene que la constitución traiga el principio "pruebas primero".

### 4. Implementación

Se hace con `/speckit.implement`. El agente escribe T010 a T012 y comprueba que fallan. Luego escribe el código hasta que pasan.

La persona verifica que la prueba de concurrencia de verdad lanza reservas simultáneas. Si no lo hace, aparece la señal de alerta "pruebas que confirman el código y no la especificación".

## Ejemplo 2: un CRUD

Responde a la pregunta de cuántas historias de usuario y cuántas especificaciones corresponden a un CRUD, y de cómo se decide el tamaño de una especificación.

### Granularidad: historia de usuario frente a especificación

**Lo que cambia es la unidad de trabajo.** En spec-kit, una especificación es una funcionalidad, no una HU. Cada especificación tiene su carpeta (`specs/00N-nombre/`), su rama, su plan y sus tareas. Por dentro agrupa varias HU con prioridad (P1, P2, P3), y cada una debe poder probarse sola.

| Nivel | Dónde vive | Para qué sirve |
|---|---|---|
| Épica | Jira | Agrupar el alcance (EDT de producto) |
| **Especificación** | Repositorio (`spec.md`) | La unidad que se planea, se implementa, se revisa y se defiende. Tiene un dueño |
| HU | Jira y dentro de la especificación | La unidad de valor y de priorización. En la especificación lleva escenarios Given/When/Then, casos límite e invariantes |

**El nivel de detalle de la HU sí cambia.** En el backlog la HU puede quedar corta. Dentro de la especificación se vuelve verificable: cada criterio pasa a ser un escenario y luego una prueba.

### Cómo se especifica un CRUD

La recomendación es **una especificación con 3 o 4 HU**, no 4 especificaciones ni una sola HU.

```text
specs/002-gestionar-productos/spec.md
  US1 (P1) Registrar un producto
  US2 (P1) Consultar el catálogo
  US3 (P2) Actualizar precio e inventario
  US4 (P3) Retirar un producto
```

- **No 4 especificaciones:** cada una repetiría el plan, el modelo de datos y las tareas de la misma entidad. Además saldrían especificaciones triviales para repartir, y eso choca con la regla de que cada integrante sea dueño de algo con núcleo transaccional.
- **No una sola HU "gestionar productos":** queda demasiado grande y sin criterios verificables.
- **En un sistema transaccional, el CRUD casi nunca es puro.** "Eliminar" suele volverse "retirar, si no tiene reservas activas", y "actualizar inventario" no puede dejar el disponible por debajo de lo ya reservado. Esas reglas son las que justifican cada HU.

Así se vería una de esas reglas dentro de la especificación:

```markdown
### User Story 4 - Retirar un producto (Priority: P3)
**Acceptance Scenarios**:
1. **Given** un producto sin reservas activas, **When** el administrador
   lo retira, **Then** deja de aparecer en el catálogo.
2. **Given** un producto con reservas activas, **When** el administrador
   intenta retirarlo, **Then** el sistema lo impide e indica cuántas hay.
```

### Criterio para el tamaño de una especificación

Es un criterio de trabajo para discutir entre los profesores, no una regla de spec-kit. Una especificación tiene buen tamaño si:

1. Un integrante, como dueño, puede implementarla con el agente y defenderla dentro de un sprint.
2. Tiene un modelo de datos coherente: una entidad principal y sus reglas.
3. Se puede aceptar sola: el cliente la ve funcionar.
4. Resultan entre 2 y 5 HU. Si salen más, se parte; si sale 1, probablemente se une a otra.

**Efecto en el reparto:** con 5 integrantes y la regla de "mínimo 1 especificación por integrante por sprint", el backlog de cada sprint necesita al menos 5 especificaciones de este tamaño. Los CRUD de catálogo se agrupan o van como parte de la especificación que los usa. Las especificaciones con núcleo transaccional (reservar, pagar, cancelar) se reparten para que todos toquen una.

**En Jira:** una opción es que cada especificación corresponda a una épica (o a una HU con subtareas) y que sus HU sean las historias. La clave de Jira va en el nombre de la rama y en la especificación, como se decidió para la trazabilidad.

## Quién pregunta por cada parte en el weekly

- **La especificación** se puede discutir con cualquiera: es lenguaje de negocio. Ahí el profesor del curso pregunta por la funcionalidad.
- **El plan y las tareas** son el terreno del líder técnico: aislamiento, bloqueo y diseño de las pruebas.

## Relación con el planeador

| Sesión | Qué aportan los ejemplos |
|---|---|
| 2.2 Modelo en V y verificación en SDD | Aceptación en `spec.md`, integración en `plan.md`, unitarias en `tasks.md` |
| 3.3 Backlog: HU, priorización, roadmap y riesgos | La HU de partida y cómo se agrupan las HU en especificaciones (granularidad) |
| 3.4 Criterios de aceptación como pruebas | Escenarios Given/When/Then y casos límite |
| 4.1 Constitución | Pruebas primero, límites de transacción, aislamiento justificado |
| 4.2 `/speckit.specify` y `/speckit.clarify` | La especificación y la marca `[NEEDS CLARIFICATION]` |
| 4.4 Plan de pruebas | Estrategia del proyecto que este plan aplica a una funcionalidad |
| Semana 5 (`/speckit.plan`, `/speckit.tasks`, `/speckit.implement`) | Plan, tareas e implementación de la funcionalidad piloto |
