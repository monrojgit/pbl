# Ejemplo en spec-kit: reservar un producto

**Estado:** borrador para revisar con los profesores del curso (15/12/2026).

**Uso:** material de apoyo para las sesiones de especificación y pruebas (semanas 3–5). Amplía el ejemplo de la diapositiva 10 de la presentación de gestión con IA: historia de usuario → criterio de aceptación → invariante de negocio → prueba.

El ejemplo muestra cómo queda una misma funcionalidad en cada archivo que genera spec-kit. Los encabezados van en inglés porque así vienen en las plantillas de spec-kit.

## 1. Especificación: `specs/003-reservar-producto/spec.md`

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

## 2. Plan de la especificación: `plan.md`, `data-model.md` y `quickstart.md`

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

## 3. Tareas: `tasks.md`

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

## 4. Implementación

Se hace con `/speckit.implement`. El agente escribe T010 a T012 y comprueba que fallan. Luego escribe el código hasta que pasan.

La persona verifica que la prueba de concurrencia de verdad lanza reservas simultáneas. Si no lo hace, aparece la señal de alerta "pruebas que confirman el código y no la especificación".

## Quién pregunta por cada parte en el weekly

- **La especificación** se puede discutir con cualquiera: es lenguaje de negocio. Ahí el profesor del curso pregunta por la funcionalidad.
- **El plan y las tareas** son el terreno del líder técnico: aislamiento, bloqueo y diseño de las pruebas.

## Relación con el planeador

| Sesión | Qué aporta el ejemplo |
|---|---|
| 2.2 Modelo en V y verificación en SDD | Aceptación en `spec.md`, integración en `plan.md`, unitarias en `tasks.md` |
| 3.4 Criterios de aceptación como pruebas | Escenarios Given/When/Then y casos límite |
| 4.1 Constitución | Pruebas primero, límites de transacción, aislamiento justificado |
| 4.2 `/speckit.specify` y `/speckit.clarify` | La especificación y la marca `[NEEDS CLARIFICATION]` |
| 4.4 Plan de pruebas | Estrategia del proyecto que este plan aplica a una funcionalidad |
| Semana 5 (`/speckit.plan`, `/speckit.tasks`, `/speckit.implement`) | Plan, tareas e implementación de la funcionalidad piloto |
