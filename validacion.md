# Pruebas e investigación educativa

[Gestiona](README.md) · [Galería](galeria/README.md) · [Arquitectura](arquitectura/README.md) · [Decisiones](decisiones.md)

## Qué se comprobó

La demostración se ejecutó con PHP y MariaDB en un entorno local aislado, a partir de un esquema vacío y catálogos didácticos. Se usaron cuentas, solicitudes y archivos ficticios. La validación corresponde al simulador en ese entorno.

| Ejecución | Resultado |
| --- | --- |
| Integración con PHP y base de datos temporal | 160 comprobaciones superadas |
| Pruebas de JavaScript con Node.js | 9 pruebas superadas |
| Seguimiento de la solicitud de constancia | 25 %, 50 %, 75 % y 100 % en orden |
| Evaluación de ejemplo | 7 de 8 puntos con un comentario sobre la clasificación |

Los conteos describen las comprobaciones ejecutadas. No miden cobertura de código, rendimiento en producción ni aprendizaje de una población. Las pruebas automatizadas pertenecen al proyecto privado.

## Casos de control

| Situación | Comportamiento comprobado |
| --- | --- |
| Un aprendiz registra cuatro solicitudes independientes | El mejor caso permanece en 25 %. |
| Se intenta responder sin clasificación | El caso sigue en trámite. |
| Se abre el expediente respondido | El avance se mantiene en 75 % hasta verificar. |
| El contenido almacenado difiere de la huella registrada | Se bloquean la descarga y el cierre. |
| Se repite la verificación del expediente | Se conserva el cierre original. |
| Se reenvía la misma rúbrica | Se conserva una revisión. Una nueva evaluación intencional sí añade otra. |
| Un instructor ajeno a la ficha intenta evaluar | La operación se rechaza. |

## Ejercicio de lectura

Sofía terminó el expediente de la constancia. La biblioteca, los equipos y las prácticas siguen pendientes. ¿Qué porcentaje de solicitudes tiene respuesta y qué porcentaje muestra el indicador de avance?

<details>
<summary>Comparar mi respuesta</summary>

Una de cuatro solicitudes tiene respuesta, es decir, el **25 %**. En la constancia se cumplieron las cuatro etapas, por lo que el panel indica **100 %** de avance. El **7/8** corresponde al juicio del instructor sobre ese trabajo.

</details>

## Pregunta de investigación

**¿Una devolución que pide justificar la subserie mejora la clasificación de una solicitud nueva?**

Propondría un ejercicio con dos casos de dificultad comparable. Tras el primero, un grupo recibiría la puntuación y otro recibiría además una pregunta sobre la subserie elegida. Ambos resolverían luego una solicitud distinta y explicarían su elección. Al terminar, los dos grupos recibirían la devolución completa.

- **Medida principal.** Proporción de aprendices que alcanzan dos puntos en «Clasificación coherente» en el segundo caso.
- **Control.** Alternar el orden de los casos, usar la misma rúbrica y ocultar al evaluador qué devolución recibió cada participante.
- **Tratamiento de datos.** Trabajar con autorización, identificadores anónimos y resultados agregados. Conservar fuera de este repositorio las entregas individuales.

Es una propuesta de estudio. Las pantallas ilustran el funcionamiento del sistema y no aportan resultados de una intervención educativa.

[Volver al caso](README.md) · [Recorrer las capturas](galeria/README.md)
