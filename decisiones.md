# Decisiones técnicas

[Gestiona](README.md) · [Galería](galeria/README.md) · [Arquitectura](arquitectura/README.md) · [Pruebas](validacion.md)

## Medir un recorrido completo

**Problema.** Sumar acciones de expedientes distintos permitiría llegar al 100 % repitiendo cuatro veces la recepción.

**Decisión.** Cada evidencia pertenece a un expediente de una práctica. Se muestra el caso más avanzado y, por separado, se cuentan las solicitudes recibidas y las respuestas emitidas.

**Límite.** El mejor caso puede ocultar trabajo pendiente. En la [captura final del panel](galeria/README.md#verificación-completa) aún quedan tres solicitudes sin responder. Un instructor que necesite evaluar todas debe revisar la bandeja.

## Mantener la respuesta ligada a la entrada

**Problema.** Con muchos trámites abiertos, un listado extenso dificulta identificar a qué solicitud corresponde la respuesta.

**Decisión.** La búsqueda y la paginación operan sobre los casos disponibles para quien realiza la práctica. Antes de registrar la salida, el servidor verifica de nuevo el caso y su clasificación. Un reenvío no crea una segunda respuesta.

**Límite.** El ejercicio contempla una respuesta por entrada. Un proceso con aclaraciones sucesivas requeriría modelar varias comunicaciones y su orden.

## Conservar el primer cierre

**Problema.** Volver a comprobar un expediente cerrado podía cambiar la fecha con la que se reconstruía el ejercicio.

**Decisión.** Se pueden verificar otra vez los archivos conservando el primer cierre. La aplicación compara las huellas SHA-256 calculadas sobre el contenido almacenado con las registradas al incorporarlo.

**Límite.** La comparación detecta diferencias respecto de la huella guardada. Por sí sola no acredita la identidad de quien produjo el archivo ni la veracidad de su contenido.

## Distinguir un reenvío de una nueva evaluación

**Problema.** Si la red tarda en responder, un segundo clic en «Guardar revisión» puede parecer otra evaluación.

**Decisión.** Cada operación de revisión tiene un identificador. Repetir la misma operación con el mismo contenido recupera el resultado guardado. Si cambia el contenido con el mismo identificador, se rechaza el intento. Una nueva evaluación deliberada utiliza otro identificador. La vista actualiza el historial al guardar.

**Consecuencia.** El instructor puede corregir su valoración sin perder el comentario anterior. La interfaz debe conservar el identificador durante el reintento y renovarlo al confirmar el guardado.

## Guardar los documentos junto al expediente

**Decisión.** El contenido, la huella y la referencia al índice se almacenan en la base de datos. Así se puede comprobar la correspondencia entre los archivos y el expediente sin depender de rutas en el servidor.

**Coste.** Los adjuntos aumentan el volumen de las copias de respaldo. Antes de ampliar el uso, mediría el tamaño de los archivos, el crecimiento semanal y el tiempo de restauración para decidir si conviene separar el almacenamiento.

[Ver las pruebas del caso](validacion.md) · [Volver a Gestiona](README.md)
