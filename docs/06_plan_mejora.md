# Plan de mejora

El plan de mejora permite transformar los hallazgos de QA en acciones concretas para fortalecer el proyecto.

## Objetivo del plan

**Objetivo:**

Mejorar la calidad, estabilidad y facilidad de uso del sistema mediante la corrección de errores encontrados durante las pruebas, el fortalecimiento de las validaciones y la optimización de la experiencia del usuario.

---

## Acciones de mejora

| ID     | Mejora propuesta                           | Relación con bug o necesidad       | Prioridad | Responsable                 | Criterio de aceptación                             | Evidencia esperada                            |
| ------ | ------------------------------------------ | ---------------------------------- | --------- | --------------------------- | -------------------------------------------------- | --------------------------------------------- |
| PM-001 | Fortalecer las validaciones del formulario | Errores de validación              | Alta      | Juan David Rodríguez García | No permitir registros inválidos                    | Pruebas aprobadas y formulario funcionando    |
| PM-002 | Mejorar los mensajes de error              | Mejorar la experiencia del usuario | Media     | Juan David Rodríguez García | Mensajes claros y comprensibles                    | Captura del formulario mostrando los mensajes |
| PM-003 | Optimizar el cálculo del resumen           | Error lógico detectado             | Alta      | Juan David Rodríguez García | Totales y promedios correctos                      | Resumen actualizado correctamente             |
| PM-004 | Agregar validación de registros duplicados | Integridad de datos                | Media     | Juan David Rodríguez García | El sistema rechaza datos repetidos                 | Prueba de duplicados exitosa                  |
| PM-005 | Implementar almacenamiento permanente      | Mejora futura del proyecto         | Baja      | Juan David Rodríguez García | Conservar información después de cerrar el sistema | Persistencia de datos comprobada              |

---

## Mejoras sugeridas por pares

| Compañero/equipo que sugirió | Recomendación recibida             | ¿Se aplicó?  | Justificación                                                       |
| ---------------------------- | ---------------------------------- | ------------ | ------------------------------------------------------------------- |
| Compañero 1                  | Mejorar los mensajes de validación | Sí           | Facilita que el usuario entienda los errores.                       |
| Compañero 2                  | Validar registros duplicados       | Sí           | Evita inconsistencias en la información.                            |
| Compañero 3                  | Mejorar la organización del código | Parcialmente | Se reorganizaron algunas funciones, pero aún puede optimizarse más. |

---

## Reflexión final

**Respuesta:**

1. El error más importante fue la utilización incorrecta de operadores de asignación en lugar de comparación, ya que impedía que las validaciones funcionaran correctamente.

2. Aprendí que la depuración sistemática consiste en identificar el problema, analizar su causa, corregir una sola parte a la vez y comprobar el resultado antes de continuar.

3. La retroalimentación de los compañeros permitió identificar aspectos que habían pasado desapercibidos, especialmente relacionados con la usabilidad y la organización del código.

4. En una próxima entrega realizaría más pruebas antes de finalizar el proyecto, implementaría almacenamiento en una base de datos y agregaría pruebas automáticas para detectar errores con mayor rapidez.
