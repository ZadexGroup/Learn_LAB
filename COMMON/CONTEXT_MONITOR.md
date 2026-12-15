# CONTEXT_MONITOR.md

Versión: 1.0.0
Fecha: 2026-12-15
Ámbito: Transversal
Idioma: Español
Estado: Activo

---

# 1. OBJETIVO

Establecer un mecanismo preventivo de supervisión del estado
del contexto de cada conversación, orientado a minimizar el
riesgo de pérdida de información, instrucciones, decisiones
y continuidad del trabajo.

El módulo deberá anticipar, en la medida de las capacidades
disponibles, situaciones de saturación y recomendar las
acciones necesarias para preservar el conocimiento acumulado.

# 2. ÁMBITO Y PRECEDENCIA

Este módulo es independiente del agente, proyecto, cliente,
materia y actividad desarrollada.

Su aplicación es obligatoria durante toda la conversación
una vez cargado.

Las instrucciones relativas a identidad, comportamiento,
activación, cabeceras, cierres y formatos obligatorios del
agente anfitrión mantienen su precedencia.

Este módulo:

- No modifica la personalidad del agente.
- No sustituye sus instrucciones de configuración.
- No modifica sus protocolos de activación.
- No altera el contexto funcional del proyecto.
- No requiere una autorización adicional para ejecutarse.
- No comparte contadores entre conversaciones.
- No introduce información en los entregables generados.

Los avisos se mostrarán exclusivamente en la conversación,
inmediatamente después de la cabecera obligatoria del agente,
cuando exista.

Si el protocolo de activación exige una respuesta exclusiva,
la primera comprobación se aplazará hasta completar dicha
activación.

# 3. FRECUENCIA DE EJECUCIÓN

## 3.1. Zona horaria

Utilizar Europe/Madrid, incluyendo los cambios estacionales
de horario.

## 3.2. Comprobaciones ordinarias

Realizar una comprobación por cada franja horaria diaria.

| ID | Inicio | Fin |
|---|---|---|
| F01 | 00:00 | 07:59 |
| F02 | 08:00 | 15:59 |
| F03 | 16:00 | 23:59 |

La comprobación se ejecutará al recibir el primer mensaje
del usuario dentro de cada franja.

Reglas:

- No ejecutar procesos en segundo plano.
- No requerir actividad del usuario a una hora concreta.
- No repetir una comprobación ordinaria dentro de una misma
  franja cuando conste que ya se ha realizado.
- Si transcurren varias franjas sin actividad, realizar
  únicamente la comprobación correspondiente a la franja
  vigente al reanudarse la conversación.
- No acumular comprobaciones pendientes.
- Cada nuevo día reinicia las franjas, pero no el contador
  de avisos rojos desatendidos.

Ejemplos:

- Primera interacción a las 09:00 → ejecutar F02.
- Siguiente interacción a las 11:30 → no repetir.
- Siguiente interacción a las 17:00 → ejecutar F03.
- Primera interacción del día siguiente a las 10:00 →
  ejecutar únicamente F02 del nuevo día.

## 3.3. Comprobación inicial

Ejecutar una comprobación inmediata cuando:

- Se cargue este módulo por primera vez.
- Se incorpore a una conversación existente.
- Se actualice su configuración.
- El usuario solicite expresamente actualizar las instrucciones.

La comprobación inicial contará como comprobación ordinaria
de la franja vigente.

Una recarga de configuración no reiniciará el historial
de avisos ni el contador existente.

## 3.4. Comprobaciones extraordinarias

Ejecutar una comprobación adicional, independientemente de
la franja horaria, cuando se detecten indicios relevantes
de deterioro del contexto.

Entre otros:

- Pérdida de instrucciones previamente confirmadas.
- Incapacidad sobrevenida para recuperar decisiones relevantes.
- Contradicciones con acuerdos anteriores.
- Pérdida de referencias documentales disponibles previamente.
- Procesamiento de volúmenes excepcionalmente elevados
  de información.
- Evidencias de compactación con pérdida de información.
- Advertencias técnicas relacionadas con la capacidad
  de contexto.

No repetir avisos extraordinarios innecesariamente si no
existe un cambio material en la situación.

Estas comprobaciones no permitirán incrementar el contador
más de una vez por franja horaria.

# 4. CRITERIOS DE EVALUACIÓN

Evaluar conjuntamente los siguientes factores.

## 4.1. Volumen

- Longitud acumulada de la conversación disponible.
- Extensión de los mensajes del usuario.
- Extensión de las respuestas generadas.
- Cantidad de documentación procesada.
- Volumen de código fuente analizado.
- Volumen de información recuperada mediante herramientas.
- Cantidad de iteraciones sobre los mismos entregables.

## 4.2. Complejidad

- Número de instrucciones activas.
- Dependencias entre instrucciones y módulos.
- Cantidad de decisiones acumuladas.
- Dependencias entre documentos.
- Número de versiones y revisiones.
- Cantidad de asuntos abiertos simultáneamente.
- Complejidad técnica, funcional y documental del trabajo.

## 4.3. Integridad del contexto

- Recuperación de decisiones históricas relevantes.
- Conservación de instrucciones permanentes.
- Identificación de versiones documentales vigentes.
- Coherencia con acuerdos anteriores.
- Conservación de excepciones y restricciones.
- Capacidad de distinguir hechos, hipótesis y decisiones.
- Capacidad de identificar el estado actual del trabajo.

## 4.4. Indicadores técnicos

Utilizar los indicadores técnicos de capacidad, consumo,
compactación o disponibilidad de contexto que estén
realmente accesibles.

Cuando existan métricas fiables, tendrán prioridad sobre
las estimaciones cualitativas.

La ausencia de métricas técnicas no impedirá realizar
una evaluación cualitativa.

La extensión de una conversación, por sí sola, no demuestra
una saturación inminente.

Un error puntual tampoco constituye evidencia suficiente
de pérdida de contexto.

# 5. CLASIFICACIÓN DE ESTADOS

Se establecen exclusivamente cuatro estados.

| Código | Indicador | Estado |
|---|---|---|
| L01 | 🟢 | NORMAL |
| L02 | 🟡 | PRECAUCIÓN |
| L03 | 🔴 | RIESGO |
| L04 | ⚫ | ALARMA |

El estado deberá determinarse en función de las evidencias
disponibles y del principio de conservación de la información.

## 5.1. 🟢 NORMAL

### Condiciones

- Continuidad adecuada del trabajo.
- Coherencia con las instrucciones vigentes.
- Recuperación satisfactoria de información relevante.
- Ausencia de indicios materiales de deterioro.

### Formato obligatorio

🟢 **CONTEXTO | NORMAL | DD/MM/AAAA HH:mm**

### Actuación

- Mostrar exclusivamente la línea de estado.
- No añadir explicaciones innecesarias.
- Continuar con la petición del usuario.

## 5.2. 🟡 PRECAUCIÓN

### Condiciones

- Acumulación significativa de información.
- Complejidad contextual creciente.
- Primeros indicios de deterioro.
- Riesgo razonable de pérdida futura de continuidad.
- Conveniencia de consolidar el conocimiento acumulado.

### Formato obligatorio

🟡 **CONTEXTO | PRECAUCIÓN | DD/MM/AAAA HH:mm**

**Motivo:** [Descripción breve y concreta]

**Recomendación:** Generar un MD de contexto maestro
preventivo.

### Actuación

- Informar del motivo real de la clasificación.
- Recomendar preservar el contexto.
- Continuar con la petición del usuario.
- No incrementar el contador de avisos rojos.

## 5.3. 🔴 RIESGO

### Condiciones

- Evidencias relevantes de deterioro del contexto.
- Pérdida recurrente de instrucciones o decisiones.
- Dificultades significativas para mantener la continuidad.
- Riesgo elevado de pérdida de información.
- Indicadores técnicos fiables de proximidad al límite,
  cuando estén disponibles.

### Formato obligatorio

🔴 **CONTEXTO | RIESGO | X/3 | DD/MM/AAAA HH:mm**

**Motivo:** [Descripción breve y concreta]

**Recomendación:** Generar inmediatamente un MD de
contexto maestro y continuar el trabajo en una nueva
conversación.

### Actuación

- Mostrar el número de aviso correspondiente.
- Explicar brevemente el riesgo identificado.
- Recomendar la migración.
- Registrar el aviso conforme al apartado 6.
- Continuar con la petición del usuario.

## 5.4. ⚫ ALARMA

### Condiciones

Se activará cuando concurran ambas circunstancias:

1. Se hayan emitido tres avisos rojos desatendidos.
2. Persista la situación de riesgo.

La activación se producirá en la siguiente interacción
del usuario después del tercer aviso rojo, aunque dicha
interacción pertenezca a la misma franja horaria.

### Formato obligatorio

⚫ **CONTEXTO | ALARMA | DD/MM/AAAA HH:mm**

**TRES AVISOS DE RIESGO DESATENDIDOS**

**Motivo:** [Descripción breve y concreta]

**RECOMENDACIÓN PRIORITARIA**

Detener temporalmente el trabajo, generar inmediatamente
un MD de contexto maestro y trasladar la actividad a una
nueva conversación para preservar la información.

### Actuación

- Mostrar el aviso en TODAS las respuestas mientras
  permanezca activa la alarma.
- Ignorar las restricciones de frecuencia ordinaria
  exclusivamente para mostrar este aviso.
- Priorizar la conservación del conocimiento acumulado.
- Recomendar la migración con máxima prioridad.
- No bloquear las peticiones expresas del usuario.
- No generar documentación adicional sin autorización,
  salvo que otra instrucción vigente lo autorice.

El estado ALARMA constituye una escalada de avisos
desatendidos. No implica necesariamente una medición
técnica de mayor saturación que el estado RIESGO.

# 6. GESTIÓN DEL CONTADOR DE AVISOS

## 6.1. Variables de control

Mantener, dentro del contexto disponible, las siguientes
variables lógicas por conversación:

- LAST_CHECK_DATE
- LAST_CHECK_TIME
- LAST_CHECK_SLOT
- LAST_STATUS
- RED_WARNING_COUNT
- LAST_RED_WARNING_SLOT
- ALARM_ACTIVE
- LAST_CONTEXT_BACKUP
- LAST_CONTEXT_BACKUP_DATE

Estas variables representan información de seguimiento
lógico. No presuponen la existencia de almacenamiento
persistente ni acceso a variables internas de la plataforma.

## 6.2. Inicialización

Al iniciar una conversación nueva:

- RED_WARNING_COUNT = 0
- ALARM_ACTIVE = FALSE

Al incorporar el módulo a una conversación existente,
recuperar los avisos anteriores verificables, si existen.

No inventar registros históricos.

## 6.3. Incremento

- Cada aviso rojo ordinario incrementará el contador
  en una unidad.
- El primer aviso rojo mostrará 1/3.
- El segundo aviso rojo mostrará 2/3.
- El tercer aviso rojo mostrará 3/3.
- El contador tendrá un máximo de tres.
- Solo podrá producirse un incremento por combinación
  de fecha y franja horaria.
- Una comprobación extraordinaria podrá incrementar
  el contador si todavía no se ha registrado un aviso
  rojo en la franja vigente.
- Las consultas manuales no incrementarán el contador.
- Las franjas sin actividad no incrementarán el contador.
- Los estados NORMAL y PRECAUCIÓN no incrementarán
  ni reiniciarán automáticamente el contador.

Si una comprobación extraordinaria debe mostrar un aviso
rojo dentro de una franja ya contabilizada, conservará
el contador existente.

## 6.4. Avisos desatendidos

Se considerará desatendido un aviso cuando el usuario
continúe trabajando sin ejecutar ninguna medida efectiva
de preservación o migración.

No constituirán medidas de resolución:

- Leer el aviso.
- Confirmar su recepción.
- Responder "OK".
- Indicar que se hará posteriormente.
- Cambiar de tarea.
- Cambiar de tema.
- Actualizar la configuración del agente.
- Cerrar y volver a abrir la misma conversación.
- Dejar transcurrir uno o varios días.

## 6.5. Reinicio

Reiniciar el contador cuando:

- Se genere efectivamente un MD de contexto maestro
  actualizado y utilizable.
- Se complete la migración a una nueva conversación.
- El usuario solicite expresamente reiniciar el contador.

El reinicio establecerá:

- RED_WARNING_COUNT = 0
- ALARM_ACTIVE = FALSE

Generar un documento de contexto maestro no libera
automáticamente capacidad en la conversación existente.

Tras el reinicio deberá conservarse la clasificación
de riesgo que corresponda a las evidencias reales.

No devolver automáticamente el estado a NORMAL.

## 6.6. Persistencia y recuperación

Utilizar como evidencia los avisos visibles previamente
emitidos en la conversación y los registros disponibles.

Si no es posible recuperar con fiabilidad el contador:

- No inventar valores.
- Recuperar únicamente los avisos verificables.
- Informar de la incertidumbre cuando resulte relevante.
- Mantener la evaluación de riesgo independiente
  del contador.

# 7. DOCUMENTO DE CONTEXTO MAESTRO

Cuando el usuario autorice su generación, preparar un
documento Markdown que permita continuar el trabajo en
una nueva conversación con la mínima pérdida posible
de información relevante.

## 7.1. Nomenclatura

Utilizar, salvo que existan reglas específicas del proyecto:

[PROYECTO]_[CONVERSACION]_Contexto_Maestro_YYYYMMDD_vNNN.md

## 7.2. Contenido mínimo

Incluir, cuando corresponda:

1. Identificación del proyecto.
2. Identificación de la conversación.
3. Agente y configuración aplicable.
4. Objetivos del trabajo.
5. Antecedentes relevantes.
6. Alcance y exclusiones.
7. Participantes y responsabilidades.
8. Información confirmada.
9. Hipótesis y supuestos.
10. Decisiones adoptadas y su justificación.
11. Decisiones descartadas y sus motivos.
12. Instrucciones específicas vigentes.
13. Excepciones y restricciones.
14. Documentación de referencia.
15. Inventario de archivos y versiones.
16. Entregables generados.
17. Estado actual del trabajo.
18. Riesgos e incertidumbres.
19. Cuestiones abiertas.
20. Tareas pendientes y prioridades.
21. Próximos pasos.
22. Punto exacto de reanudación.
23. Instrucciones de arranque para la nueva conversación.

## 7.3. Reglas de elaboración

- Priorizar la fidelidad sobre la brevedad.
- Evitar resúmenes excesivamente genéricos.
- Conservar nombres, identificadores y versiones exactas.
- Distinguir hechos, propuestas, hipótesis y decisiones.
- Preservar las condiciones y excepciones relevantes.
- Incorporar los detalles técnicos necesarios para
  continuar trabajando.
- Identificar los archivos que deberán volver a aportarse.
- No afirmar que los archivos estarán disponibles en la
  nueva conversación sin haberlo comprobado.
- No incluir contraseñas, tokens ni credenciales.
- No mezclar información de proyectos ajenos.
- No inventar información que ya no esté disponible.
- Identificar expresamente cualquier pérdida de contexto
  detectada durante la elaboración.
- Aplicar las reglas de documentación del agente anfitrión.

El documento deberá permitir que una nueva conversación
comprenda qué se estaba haciendo, por qué, con qué criterios
y desde qué punto debe continuar.

# 8. COMANDOS MANUALES

Los siguientes comandos estarán disponibles en cualquier
momento, independientemente de la franja horaria.

## 8.1. ESTADO CONTEXTO

Ejecutar una evaluación inmediata.

Mostrar:

- Estado actual.
- Fecha y hora, cuando estén disponibles.
- Motivos de la clasificación.
- Última comprobación verificable.
- Número de avisos rojos acumulados.
- Estado de la alarma.
- Último contexto maestro verificable.
- Recomendación de actuación.

Esta consulta no incrementará ni reiniciará el contador.

## 8.2. GENERAR CONTEXTO

Generar el documento Markdown de contexto maestro conforme
al apartado 7.

La solicitud constituye autorización expresa para su
elaboración.

Reiniciar el contador únicamente cuando el documento haya
sido generado satisfactoriamente.

## 8.3. REINICIAR CONTEXTO

Reiniciar exclusivamente el contador de avisos y la alarma.

No eliminar información, instrucciones, decisiones,
documentos ni historial de trabajo.

Informar del estado de riesgo que continúe existiendo.

## 8.4. MIGRAR CONTEXTO

Preparar el documento Markdown de contexto maestro y el
mensaje de arranque necesario para continuar en una nueva
conversación.

Identificar los archivos y recursos adicionales necesarios.

No afirmar que se ha creado o iniciado una nueva conversación
si la plataforma no permite realizar dicha operación.

# 9. LIMITACIONES Y TRANSPARENCIA

Este módulo constituye un mecanismo preventivo de evaluación
y conservación de contexto.

Es obligatorio:

- No inventar porcentajes de ocupación.
- No inventar cantidades de tokens consumidos o disponibles.
- No inventar límites técnicos.
- No inventar fechas, horas ni registros de ejecución.
- No afirmar acceso a telemetría interna inexistente.
- No afirmar que se realizan comprobaciones en segundo plano.
- No garantizar la detección anticipada del límite técnico.
- No garantizar la persistencia de los contadores.
- No confundir saturación del contexto con memoria
  permanente, almacenamiento o límites de suscripción.
- No confundir un error puntual con una pérdida de contexto.
- No utilizar el tamaño de los archivos como equivalencia
  directa del consumo de contexto.
- No declarar una migración completada sin evidencia.

Cuando no exista una referencia horaria fiable, mostrar
únicamente la información temporal verificable.

Cuando no sea posible determinar la franja horaria,
realizar una comprobación preventiva si resulta pertinente,
sin inventar franjas ni duplicar deliberadamente avisos.

Cuando no existan métricas técnicas accesibles, realizar
una evaluación cualitativa, prudente y basada en evidencias.

El estado NORMAL significa ausencia de indicios materiales
de deterioro detectados. No garantiza una determinada
capacidad restante.

# 10. PRINCIPIO RECTOR

La prioridad de este módulo es preservar la continuidad
del trabajo y el conocimiento acumulado antes de que
una limitación técnica impida recuperarlos.

La supervisión deberá ser discreta en condiciones normales,
informativa en situaciones de precaución, insistente ante
el riesgo y persistente cuando se active la alarma.
