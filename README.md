<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/portada-oscuro.png">
  <img src="assets/portada-claro.png" width="100%" alt="Gestiona · Simulador de gestión documental. Carpeta con documentos y sello de verificación.">
</picture>

<h1 align="center">¿Por qué cuatro solicitudes registradas solo suman un 25 %?</h1>

<p align="center">Sofía registró cuatro solicitudes en ventanilla. Todavía le falta clasificar, responder y verificar al menos una de ellas. En Gestiona, el avance se calcula sobre el expediente más completo de la práctica.</p>

<p align="center"><strong><a href="https://gestiona.cfmasoft.com/">Sitio oficial de Gestiona ↗</a></strong> &nbsp; · &nbsp; <a href="galeria/README.md">12 imágenes</a> &nbsp; · &nbsp; <a href="arquitectura/README.md">7 diagramas</a> &nbsp; · &nbsp; <a href="decisiones.md">Decisiones técnicas</a> &nbsp; · &nbsp; <a href="validacion.md">Pruebas e investigación</a></p>

![Panel de Sofía con cuatro solicitudes recibidas y una de cuatro evidencias verificadas en el mismo caso.](galeria/inicio.png)

*Panel del aprendiz en la práctica DEMO-01. Las cuatro entradas corresponden a trámites distintos.*

**Mi aporte** · Como desarrollador Full Stack, implementé la búsqueda y paginación de solicitudes pendientes de respuesta. Ajusté las alertas para retirar los avisos de casos respondidos. También trabajé en dos situaciones que podían distorsionar el historial del expediente al reenviar una rúbrica o repetir el cierre.

**Tecnologías** · PHP, JavaScript, MySQL, HTML, CSS, Dompdf y GitHub Actions.

## Del trazo al código

Sofía elige la solicitud de constancia de estudios. El documento de entrada y su anexo ya están registrados. Ahora debe elegir una clasificación del catálogo didáctico y asociar su respuesta al radicado correcto.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/boceto-oscuro.png">
  <img src="assets/boceto-claro.png" width="100%" alt="Boceto de las cuatro etapas del ejercicio. Entrada, clasificación, respuesta y verificación.">
</picture>

Al abrir el expediente, Sofía encuentra tres archivos. El radicado figura como **Respondido** y el panel todavía marca **75 %**. La última etapa requiere una acción explícita. Cuando Sofía pulsa «Verificar y completar el caso», el servidor revisa las evidencias y comprueba las huellas de los archivos.

![El expediente de la constancia reúne la solicitud, el soporte y la respuesta antes de la verificación.](galeria/expediente.png)

[Seguir el recorrido en la galería](galeria/README.md) · [Ver la vista móvil](galeria/README.md#vista-móvil)

## Un expediente completo aún puede mejorar

Sofía llega al **100 %** del recorrido y obtiene **7 de 8 puntos** en la rúbrica. El instructor le pide justificar por qué eligió esa subserie documental. La plataforma puede verificar que existe una clasificación. Evaluar su pertinencia requiere leer la solicitud.

![La aprendiz ve el 100 % del recorrido y la evaluación de 7 sobre 8 junto al comentario del instructor.](galeria/revision.png)

## Cómo se conserva la trazabilidad

El radicado de entrada vincula los archivos, la clasificación, la respuesta y las revisiones. Así se puede reconstruir qué hizo la aprendiz y qué observó el instructor, incluso después de un reintento.

![Modelo conceptual de prácticas, radicados, documentos y evaluaciones.](arquitectura/datos.svg)

[Explorar la arquitectura](arquitectura/README.md) · [Leer las decisiones técnicas](decisiones.md) · [Revisar las pruebas](validacion.md)

**Alcance** · Estudio de caso de un simulador académico. Las pantallas se capturaron en una ejecución local con cuentas y solicitudes ficticias. El comprobante es de práctica y las respuestas no se envían al exterior. El código de la aplicación es privado.

---

<p align="center">
  <a href="https://github.com/FARGOZ"><img src="assets/fargoz.jpg" width="72" height="72" alt="Firma de FARGOZ"></a>
</p>
<p align="center">
  <strong>Farley Giovanni González Londoño</strong><br>
  Ingeniería de sistemas y diseño gráfico · Colombia<br>
  <a href="https://github.com/FARGOZ">GitHub</a> &nbsp; · &nbsp; <a href="https://www.linkedin.com/in/fargoz/">LinkedIn</a> &nbsp; · &nbsp; <a href="https://www.behance.net/FARGOZ">Behance</a>
</p>
