# DATA_GENERATION · Datos sintéticos reproducibles

## Especificación

Activa este módulo al crear datos ficticios para pruebas, demostraciones o ejercicios. Determina qué resultado o dificultad debe poder observarse. Define tamaño, periodo, idioma, moneda, precisión, formatos, relaciones y condiciones de aceptación. Los datos sintéticos deben estar identificados como tales y no presentarse como estadísticas reales.

Describe la unidad de cada fila, claves primarias y externas, tipos, valores permitidos, nulabilidad, restricciones, distribuciones y dependencias temporales. Define qué significa un duplicado. Si hay totales solicitados, comprueba su compatibilidad antes de generar.

## Generación

1. Usa identificadores artificiales, entidades inventadas y dominios reservados para ejemplos. Evita copiar o transformar superficialmente registros personales. No incluyas credenciales reales ni destinos de comunicación operativos.
2. Fija y registra semilla, algoritmo, parámetros y versiones relevantes si se requiere reproducción. Conserva el código o una receta suficiente. Ancla las fechas a una referencia fija.
3. Genera dimensiones antes de hechos y respeta cardinalidades. Introduce relaciones plausibles entre variables cuando el objetivo lo exija. No atribuyas a una población real los patrones simulados.
4. Calcula importes en unidades mínimas o con aritmética decimal. Define el momento del redondeo, distribuye residuos de forma determinista y reconcilia con el total.
5. Produce una base válida antes de insertar anomalías intencionadas. Registra regla incumplida, ID, valor original, valor alterado y efecto esperado en un control separado. Conserva el número de casos pedidos y comprueba interacciones.

## Validación y entrega

Vuelve a leer la exportación con el separador, codificación y configuración regional de destino. Verifica tipos, ceros iniciales, filas, claves, huérfanos, rangos, totales, extremos y resultados de las preguntas propuestas. Contrasta los cálculos por una vía independiente. Distingue anomalías diseñadas de defectos accidentales.

Entrega los datos con un diccionario proporcionado al encargo. Separa soluciones, consultas de control y catálogo de errores del material destinado a participantes. Evita que nombres de columnas, hojas ocultas o metadatos revelen la respuesta. Si no se ejecutó el generador, identifica el resultado como diseño pendiente de ejecución.

## Caso de aceptación

Reparte 100,00 entre tres filas iguales hasta céntimos. Una distribución válida es 33,34, 33,33 y 33,33. Comprueba el total tras reimportar. Introducir un duplicado intencionado no debe ocultar un segundo error accidental.