## Equipo o estudiante

Juan David Rodríguez García

## Proyecto revisado

Sistema web de control de producción semanal - Taller práctico JavaScript (Semana 11).

## Bugs principales encontrados

1. Error en la validación del producto (Alta): se utilizaba el operador de asignación (`=`) en lugar del operador de comparación (`===`), por lo que la validación no funcionaba correctamente.

2. Error en el cálculo del resumen (Media): la variable que acumulaba la cantidad total estaba inicializada como texto, generando resultados incorrectos al sumar los registros.

3. Error en la carga de datos de ejemplo (Alta): la función se ejecutaba al cargar la página en vez de hacerlo al hacer clic sobre el botón correspondiente.

## Evidencia

Se tomaron capturas del proyecto abierto en Visual Studio Code, del formulario funcionando correctamente, de la consola sin errores y de las pruebas realizadas, almacenadas en la carpeta `evidencias`.

## Correcciones aplicadas

Se corrigieron los operadores de comparación, se convirtió la cantidad ingresada a tipo numérico, se ajustó el ciclo que recorría los registros, se corrigió la llamada a las funciones y se verificó el funcionamiento ejecutando nuevamente el proyecto y realizando pruebas con datos válidos e inválidos.

## Pregunta para mis compañeros

¿Qué otra mejora recomendarían implementar para hacer el formulario más fácil de usar o fortalecer la validación de los datos?
