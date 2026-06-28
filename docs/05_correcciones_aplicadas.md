# Correcciones aplicadas

| ID bug relacionado | Archivo modificado | Descripción de la corrección                         | Fragmento o explicación técnica                                                                                    | Prueba realizada                                           | Resultado  |
| ------------------ | ------------------ | ---------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------- | ---------- |
| BUG-001            | `js/app.js`        | Se corrigió la validación del producto.              | Se reemplazó el operador `=` por `===` para realizar la comparación correctamente.                                 | Intentar registrar sin seleccionar un producto.            | Corregido. |
| BUG-002            | `js/app.js`        | Se corrigió el nombre del arreglo de errores.        | Se cambió `errors.push()` por `errores.push()` para evitar el error de referencia.                                 | Registrar una cantidad menor o igual a cero.               | Corregido. |
| BUG-003            | `js/app.js`        | Se corrigió la validación de la cantidad.            | Se reemplazó `cantidad = 0` por `cantidad === 0` para comparar correctamente el valor.                             | Registrar una cantidad igual a cero y una cantidad válida. | Corregido. |
| BUG-004            | `js/app.js`        | Se ajustó el recorrido de la tabla.                  | El ciclo `for` pasó de `<= registros.length` a `< registros.length`, evitando acceder a posiciones inexistentes.   | Registrar varios datos y revisar la tabla.                 | Corregido. |
| BUG-005            | `js/app.js`        | Se corrigió el evento del botón de datos de ejemplo. | Se cambió `cargarDatosEjemplo()` por `cargarDatosEjemplo` para que la función se ejecute únicamente al hacer clic. | Presionar el botón "Cargar datos de ejemplo".              | Corregido. |

## Resumen técnico

**Respuesta:**

Después de aplicar las correcciones, el sistema valida correctamente los datos ingresados, registra únicamente información válida y muestra los registros sin errores en la tabla. También se solucionaron problemas de lógica, referencia y eventos, mejorando la estabilidad del proyecto y permitiendo que las pruebas se ejecutaran correctamente sin generar errores en la consola.

## Riesgos que quedaron pendientes

**Respuesta:**

Como mejora futura sería conveniente implementar validaciones más avanzadas, evitar registros duplicados, almacenar la información en una base de datos en lugar de memoria temporal y agregar más pruebas automáticas para detectar errores antes de publicar nuevas versiones del sistema.
