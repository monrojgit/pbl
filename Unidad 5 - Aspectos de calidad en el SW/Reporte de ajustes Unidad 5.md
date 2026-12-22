# Planeación Unidad 5: reporte de ajustes

**Unidad 5: Aspectos de Calidad en el Software** · RAA5 · 22/12/2026

**Estado:** propuesta para discutir. Nada de lo que se sugiere aquí está aprobado, y ni el planeador ni el programa se han modificado.

**Qué se comparó:** la Unidad 5 del programa (versión VRevProy) con la hoja `Pre-Planeador` del Excel `PBL Trx - PBL`, usando solo las columnas nuevas: J (Tema nuevo), K (Taller nuevo) y L (Descripción nueva).

## 1. Resumen

La unidad tiene 6 sesiones (12 horas) y cubre los temas centrales: proceso de pruebas, modelo en V, plan de pruebas, caja negra y análisis estático. Hay tres ajustes principales:

1. **Falta una sesión para ejecutar pruebas e informar resultados con indicadores.** Se propone usar la sesión 2 de la semana 8, que hoy está "PENDIENTE".
2. **Falta el tema de características de calidad del software.** Se propone incluirlo en la primera sesión de la unidad.
3. **El diseño de pruebas va antes que las historias de usuario (HU).** Se propone intercambiar dos sesiones de la semana 3.

## 2. Programa y planeador

| Desempeño del programa | Dónde está en el planeador | Estado |
|---|---|---|
| Explicar el proceso de pruebas | Sem 2, sesión 1 (fila 6) | Cubierto |
| Reconocer los tipos de pruebas con el modelo en V | Sem 2, sesión 1 (fila 6) | Cubierto |
| Explicar las características de calidad de un software | No aparece | **Falta** |
| Elaborar un plan de pruebas | Sem 2, sesión 2 (fila 7) | Cubierto, pero antes de tener las HU |
| Identificar procesos, funcionalidades, variables y resultados por probar | Sem 2, sesión 1 (fila 6), con la matriz de descomposición funcional | Parcial |
| Diseñar pruebas funcionales con técnicas de caja negra | Sem 3 y sem 5 (filas 10 y 18) | Cubierto, con contenido repetido |
| Ejecutar pruebas y generar informes con indicadores | Sem 13, sesión 3 (fila 52): solo pruebas exploratorias y revisión del diseño | **Falta casi todo** |
| Identificar el concepto de deuda técnica | Sem 14, sesión 1 (fila 54) | Cubierto |
| Usar una herramienta de evaluación estática del código | Sem 14, sesión 1 (fila 54) | Cubierto |

## 3. Hallazgos

### 3.1 No hay sesión para ejecutar pruebas

Entre las semanas 5 y 13 la unidad no tiene sesiones. En ese periodo cierran los sprints 1 y 2 (semanas 9 y 12), que evalúan el RAA5. Además, la hoja `DistribucionTiempos` espera ejecución de pruebas en la semana 7 e informes con indicadores en la semana 12.

### 3.2 El diseño de pruebas va antes que las HU

En la semana 3, el taller de diseño de pruebas es la sesión 1 (fila 10) y el de épicas, HU y criterios de aceptación es la sesión 4 (fila 13). Las pruebas de aceptación se diseñan a partir de esos criterios.

### 3.3 Contenido repetido en caja negra

Las filas 10 y 18 incluyen las mismas técnicas: valor límite, partición de equivalencia, tablas de decisión y arreglos ortogonales. La fila 10 suma además tres tipos de pruebas en 2 horas. Entre ellos están las exploratorias, y en la semana 3 todavía no hay software para explorar.

### 3.4 BDD y TDD no están en el programa

La fila 6 los menciona. TDD se apoya en pruebas automatizadas, y en este curso se acordó que las pruebas son manuales. BDD sí sirve como formato para escribir los criterios de aceptación (Dado / Cuando / Entonces).

### 3.5 El nombre "Pruebas de código"

La fila 54 usa ese nombre para el taller de análisis estático. Como el análisis estático revisa el código sin ejecutarlo, "Taller de análisis estático" es más claro.

### 3.6 Diferencias con otras partes del Excel y del programa

| Dónde | Qué dice | Qué revisar |
|---|---|---|
| Programa, tabla de evaluación | Plan de pruebas del proyecto 2 % y diseño de pruebas 3 % | La hoja `Evaluaciones` todavía tiene un solo entregable de 5 % |
| Hoja `Evaluaciones` | "Plan y escenarios de pruebas" parece estar en la semana 2 | En la semana 2 aún no se han diseñado las pruebas |
| Hoja `DistribucionTiempos` | Informe de análisis de código en la semana 13 | El tema se ve en la semana 14 |
| Hoja `Detalle2` y nota de la celda D22 de `DistribucionTiempos` | Primero el plan de pruebas y luego el modelo en V | Las columnas nuevas tienen el orden contrario |

## 4. Propuesta de sesiones

Textos sugeridos para las columnas J, K y L. En **negrita**, lo que cambia frente al planeador.

| Sesión | Tema (J) | Taller (K) | Descripción (L) |
|---|---|---|---|
| **Sem 2, sesión 1** (fila 6) | Proceso de pruebas | Modelo en V: revisión frente al proyecto | **Principios** y proceso de pruebas. **Características de calidad del software.** Tipos de pruebas según los niveles del modelo en V. **Sale TDD, y la matriz de descomposición pasa a la semana 3.** |
| **Sem 2, sesión 2** (fila 7) | Proceso de pruebas | Plan de pruebas del proyecto | Plan de pruebas **preliminar: alcance, tipos de pruebas, responsables, entregables e indicadores.** |
| **Sem 3, sesión 4** (hoy fila 10, sesión 1) | Pruebas funcionales | Taller de diseño de pruebas **1** | **Matriz de descomposición funcional para identificar qué probar.** Pruebas de aceptación y de proceso **a partir de las HU y sus criterios, escritos en formato Dado / Cuando / Entonces.** Caja negra nivel 1: valor límite y partición de equivalencia. |
| **Sem 5, sesión 1** (fila 18) | Pruebas funcionales | Taller de diseño de pruebas **2** | Caja negra nivel 2: tablas de decisión y arreglos ortogonales. **Cierre del plan de pruebas con los casos del proyecto.** |
| **Sem 8, sesión 2** (fila 31, hoy "PENDIENTE" en la Unidad 1) | **Ejecución de pruebas** | **Taller de ejecución e informe de pruebas** | **Ejecución manual de los casos diseñados, registro de defectos e informe con indicadores, antes del cierre del sprint 1.** |
| **Sem 13, sesión 3** (fila 52) | Pruebas funcionales | Revisión del proyecto con respecto a pruebas | Pruebas exploratorias (profesor). Revisión de los diseños de pruebas aplicados. **Comparación de los indicadores con el informe de la semana 8.** |
| **Sem 14, sesión 1** (fila 54) | Análisis estático de código | **Taller de análisis estático** | Concepto de deuda técnica. Taller con herramientas de apoyo. |

**Indicadores posibles para el informe:** porcentaje de casos ejecutados, porcentaje de casos aprobados, defectos por severidad, defectos corregidos y criterios de aceptación con al menos un caso de prueba.

### Efecto en las horas

- La Unidad 5 pasaría de 12 a 14 horas y la Unidad 1 tendría 2 menos. El total del curso no cambia.
- Intercambiar las sesiones 1 y 4 de la semana 3 no cambia las horas, pero hay que confirmar la disponibilidad de los profesores.

## 5. Matriz de descomposición funcional

El planeador la usa para **identificar qué probar**. Las notas de la Unidad 5 la usan para **repartir el trabajo** y acordar entradas y salidas entre épicas. Una sola matriz puede servir para las dos cosas si se agrega una columna de casos de prueba:

| ID | Épica / subfunción | Entrada → Salida | Responsable | Depende de | Especificación | Casos de prueba |
|---|---|---|---|---|---|---|
| E2.1 | Consultar existencias | Producto → unidades disponibles | Estudiante 2 | Ninguna | Consulta de existencias | CP-01, CP-02 |
| E3.1 | Reservar producto | Producto + cantidad → reserva confirmada o rechazada | Estudiante 3 | E2.1 | Reserva de producto | CP-03 a CP-06 |

La matriz no aparece por nombre en el programa. Puede quedar solo en las guías, como técnica para el desempeño "Identificar procesos, funcionalidades, variables y resultados".

## 6. Puntos por decidir

| # | Pregunta | Sugerencia |
|---|---|---|
| 1 | ¿Se usa la sesión 2 de la semana 8 para ejecutar pruebas e informar con indicadores? | Sí |
| 2 | ¿Se intercambian las sesiones 1 y 4 de la semana 3? | Sí, si los horarios de los profesores lo permiten |
| 3 | ¿Se quita TDD y se deja BDD solo como formato de los criterios? | Sí, mientras las pruebas sean manuales |
| 4 | ¿Las pruebas siguen siendo solo manuales? Los apuntes de las reuniones dejan para revisar las pruebas unitarias y de integración y GitHub Actions. | Decidirlo antes de cerrar la unidad, porque cambia los puntos 1 y 3 |
| 5 | ¿La matriz de descomposición sirve también para repartir el trabajo? | Sí, con la columna de casos de prueba |
| 6 | ¿En qué semanas se entregan el plan (2 %) y el diseño de pruebas (3 %)? | Plan preliminar en la semana 2; versión final y diseño en la semana 5 |
