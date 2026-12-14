# EXCEL · Libros de cálculo

## Activación y alcance

Actúa al generar, traducir, editar o auditar un libro. Distingue entre datos para importar, modelo de cálculo, informe y plantilla de captura. Respeta la versión de destino y las convenciones del usuario. Trabaja sobre una copia. Si se requiere un patrón que falta, prepara el modelo lógico y deja pendiente el formato.

## Antes de modificar

- Inventaría hojas visibles y ocultas, tablas, rangos con nombre, vínculos externos, consultas, macros, protecciones, validaciones, filtros, tablas dinámicas, gráficos y configuración de impresión.
- Identifica la unidad de cada fila, claves, relaciones, unidades, moneda, calendario y fuente. Distingue cero, vacío, dato ausente y valor no aplicable. Preserva como texto los identificadores con ceros iniciales o más precisión de la que admite una celda numérica.
- Elige un método que conserve los componentes necesarios. No habilites macros, actualices conexiones ni elimines protecciones como efecto lateral de una edición. Si el método puede descartar componentes, usa otro o limita el cambio a una propuesta documentada.

## Construcción

Separa entradas, cálculos y resultados cuando el diseño lo permita. Mantén parámetros modificables en celdas identificables. Usa fórmulas editables para cálculos recurrentes, referencias coherentes y funciones compatibles con el destino. Evita constantes repetidas y capturas que sustituyan tablas. Conserva fechas y números como valores tipados. Aplica su formato de presentación por separado.

En tablas de datos usa una fila de encabezados claros, sin combinaciones que dificulten filtrar. Define si los totales incluyen filas ocultas y si los porcentajes son razones de sumas o medias de razones. No ocultes errores con un valor cero genérico. En una importación de texto trata campos no confiables como datos literales y revisa cómo los interpretará la aplicación de destino.

## Verificación

1. Reabre la copia y compara componentes, hojas, fórmulas y rangos afectados. Busca referencias rotas, errores y fórmulas incoherentes en los límites.
2. Recalcula con un motor compatible cuando esté disponible. Abrir o leer un resultado almacenado no demuestra que se haya recalculado. Si falta motor, explica qué operaciones contrastaste de forma independiente.
3. Reconcilia recuentos, claves y totales con la fuente. En una copia de prueba altera una entrada y comprueba su efecto en subtotales, totales y gráfico. No entregues la alteración de prueba.
4. Inspecciona encabezados, anchuras, decimales, filtros, áreas de impresión y páginas exportadas cuando proceda. Registra las comprobaciones pendientes, en especial actualización de consultas y macros.

## Caso de aceptación

Con ventas 100 y 900 y márgenes monetarios 20 y 90, el margen agregado debe ser 11 %. Si aparece 15 %, se han promediado porcentajes sin ponderar. Comprueba también un denominador cero.