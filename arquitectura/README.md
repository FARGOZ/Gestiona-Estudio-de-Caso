# Arquitectura de Gestiona

[Gestiona](../README.md) · [Galería](../galeria/README.md) · [Decisiones](../decisiones.md) · [Pruebas](../validacion.md)

Gestiona es una aplicación web en PHP con páginas generadas en el servidor y acciones en JavaScript. Las siguientes vistas explican un mismo caso a distintas escalas. Se omiten las rutas internas, las credenciales y la configuración de los servidores.

## 01 · Contexto y responsabilidades

El aprendiz es responsable de su trámite. El instructor revisa las prácticas de sus fichas. La administración gestiona las cuentas y puede intervenir dentro de sus permisos. Una intervención administrativa no otorga automáticamente avance al aprendiz.

![Actores del simulador y comprobante académico.](contexto.svg)

## 02 · Componentes de la aplicación

Las vistas presentan formularios y resultados. Las acciones del servidor comprueban la sesión y el alcance de la operación antes de modificar el expediente. PHP accede a MySQL a través de PDO. Dompdf compone los comprobantes a partir de los datos registrados.

![Navegador, aplicación PHP, almacenamiento relacional y generación de PDF.](componentes.svg)

## 03 · Cálculo del avance

Cada fila representa un expediente. Si solo se completa la primera columna de las cuatro filas, el mayor avance es 25 %. La última fila muestra qué cambió al terminar la constancia de estudios.

![Tres expedientes con una etapa y uno con las cuatro evidencias completas.](avance.svg)

**Regla de cálculo** · Para cada expediente se cuentan las etapas acreditadas, hasta un máximo de cuatro. El panel toma el mayor conteo dentro de la selección activa y lo multiplica por 25. El resultado no representa el porcentaje de solicitudes atendidas.

## 04 · Secuencia de verificación

Al solicitar el cierre, el servidor comprueba los permisos, las etapas previas y las huellas de los archivos. Si un archivo difiere de lo registrado, la operación se detiene. La flecha discontinua representa una respuesta.

![Secuencia de consulta, verificación de archivos y registro de la evidencia final.](secuencia.svg)

## 05 · Estado del trámite y evidencia de aprendizaje

La solicitud puede figurar como respondida aunque el aprendiz todavía tenga una etapa pendiente. Esta separación permite conservar el estado del trámite y registrar quién hizo la verificación.

![El trámite avanza de Radicado a En trámite y Respondido. La verificación acredita una etapa adicional.](estados.svg)

## 06 · Modelo de datos

La práctica delimita el conjunto de casos. El radicado de entrada identifica un expediente y lo relaciona con sus archivos, su clasificación y una única salida. Cada revisión del instructor tiene su propio registro.

![Relaciones conceptuales entre la práctica, la ficha, el expediente y las revisiones.](datos.svg)

## 07 · Entrega de cambios

GitHub Actions comprueba PHP y JavaScript y prepara los archivos de la aplicación para su entrega. La configuración privada se mantiene fuera del paquete. Los cambios exclusivos de documentación no generan una nueva versión del aplicativo.

![Flujo de entrega de la aplicación privada con validaciones previas y configuración separada.](entrega.svg)

[Revisar las decisiones técnicas](../decisiones.md) · [Volver a Gestiona](../README.md)
