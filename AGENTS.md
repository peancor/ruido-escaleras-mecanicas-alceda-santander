# Guia para agentes

Este repositorio organiza una base de conocimiento sobre los ruidos y chirridos de las escaleras mecanicas Alceda de Santander. El objetivo es ayudar a preparar reclamaciones administrativas y seguimiento documental con rigor.

## Principios de trabajo

- Trabaja siempre en espanol.
- Mantén la via administrativa como prioridad, salvo que el usuario pida expresamente preparar comunicacion publica, protesta o web.
- No afirmes titularidad, contrato, empresa de mantenimiento, niveles de ruido o incumplimientos normativos sin fuente o evidencia.
- Distingue con claridad entre hechos verificados, hipotesis, testimonios y tareas pendientes.
- No incluyas datos personales reales en ejemplos, plantillas o commits.
- No presentes escritos ni envies comunicaciones externas sin aprobacion humana expresa.
- Si actualizas informacion procedente de una web oficial, incluye enlace y fecha de consulta.

## Documentos clave

- `README.md`: vision general, estado y enlaces rapidos.
- `docs/00-contexto.md`: problema, ubicacion, afectados e incertidumbres.
- `docs/01-mapa-administrativo.md`: organismos, competencias y fuentes oficiales.
- `docs/02-evidencias.md`: protocolo de pruebas y cadena de custodia.
- `docs/03-vias-ayuntamiento.md`: tramites municipales y cuando usar cada uno.
- `docs/04-modelos-escritos.md`: borradores para adaptar.
- `docs/05-seguimiento.md`: expedientes, plazos y estado.
- `docs/06-escalado.md`: vias externas y movilizacion.
- `data/incidencias.csv`: registro estructurado de hechos.
- `data/tramites.csv`: registro estructurado de escritos y respuestas.

## Como citar fuentes

Usa este formato en Markdown:

```md
- Fuente: [Nombre de la fuente](https://ejemplo.test) (consultado el AAAA-MM-DD).
```

Cuando resumas normativa, evita copiar parrafos largos. Indica el articulo o seccion cuando sea posible y enlaza al documento oficial.

## Como registrar cambios de conocimiento

- Actualiza primero el documento tematico correspondiente.
- Si cambia el estado general, actualiza tambien `README.md`.
- Si se presenta un escrito o llega una respuesta, registra el hito en `docs/05-seguimiento.md` y `data/tramites.csv`.
- Si aparece una nueva evidencia, registra el dato minimo en `data/incidencias.csv` y enlaza el archivo de prueba si existe.
- Si una fuente queda obsoleta o inaccesible, marca `pendiente de reconfirmar` en vez de borrarla sin mas.

## Criterios de evidencia

Una incidencia util deberia tener:

- Fecha y hora.
- Punto de observacion.
- Descripcion del ruido.
- Duracion aproximada.
- Evidencia asociada: audio, video, foto, medicion o testimonio.
- Condiciones relevantes: lluvia, hora punta, obras cercanas, aglomeracion, funcionamiento intermitente.

Una reclamacion o denuncia debe apoyarse en hechos concretos, no solo en valoraciones generales.

## Rutas oficiales a mantener actualizadas

- Servicio de Atencion Ciudadana Santander SmartCitizen.
- Sede electronica de Quejas y sugerencias.
- Sede electronica para Presentar una denuncia.
- Sede electronica de Responsabilidad patrimonial.
- Reglamento organico de Participacion Ciudadana.
- Ordenanza municipal para el control ambiental de instalaciones y actividades.
- Delegacion del Gobierno en Cantabria para reuniones y manifestaciones.
- Defensor del Pueblo.
- Consejo de Transparencia y Buen Gobierno o canal competente para reclamaciones de acceso a informacion.

## Tareas pendientes recurrentes

- Confirmar titularidad de las escaleras mecanicas Alceda.
- Identificar contrato, expediente, concesionaria o empresa de mantenimiento.
- Localizar actas, acuerdos o licitaciones relacionadas.
- Verificar si existen mapas de ruido, planes acusticos o inspecciones aplicables a la zona.
- Preparar una primera solicitud de informacion publica si no hay datos suficientes.
