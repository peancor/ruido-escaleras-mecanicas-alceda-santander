# Evidencias

## Proposito

Definir como recopilar pruebas utiles, ordenadas y respetuosas con la privacidad para sostener quejas, denuncias, solicitudes de inspeccion o escalados.

## Principios

- Registrar hechos concretos y repetibles.
- Separar percepcion subjetiva de mediciones o pruebas objetivas.
- Evitar grabar personas identificables si no es necesario.
- No manipular archivos originales.
- Conservar fecha, hora, ubicacion y contexto.

## Registro minimo de incidencia

Usar [data/incidencias.csv](../data/incidencias.csv) con estas columnas:

- `fecha`: formato AAAA-MM-DD.
- `hora`: formato HH:MM.
- `ubicacion`: punto de observacion.
- `tipo_ruido`: chirrido, golpe, vibracion, zumbido, otro.
- `intensidad_subjetiva`: baja, media, alta, muy alta.
- `evidencia`: ruta o enlace a audio, video, foto, medicion o testimonio.
- `testigos`: numero aproximado o referencia no personal.
- `observaciones`: duracion, condiciones, recurrencia, impacto.

## Protocolo de audio y video

1. Grabar desde un punto estable y reconocible.
2. Indicar en voz o en nota separada fecha, hora y punto aproximado.
3. Capturar al menos 20-30 segundos del ruido si es posible.
4. Evitar enfocar caras, matrículas o domicilios.
5. Guardar el archivo original sin editar.
6. Si se genera una version recortada para compartir, conservar tambien el original.

## Mediciones acusticas orientativas

Las apps de movil pueden servir como indicio, pero no sustituyen una medicion pericial o municipal.

Cuando se use una app:

- Anotar modelo de telefono y app usada.
- Registrar distancia aproximada al foco.
- Registrar si hay trafico, viento, lluvia, obras u otros ruidos.
- Hacer varias mediciones en franjas distintas.
- No presentar el valor como medicion oficial.

## Evidencia fuerte para reclamacion

Una primera reclamacion sera mas solida si incluye:

- Serie de incidencias en varios dias.
- Videos o audios fechados.
- Descripcion de impacto: descanso, molestias, uso de vivienda, actividad laboral o paso peatonal.
- Peticion concreta: inspeccion, mantenimiento, medicion, reparacion y respuesta por escrito.
- Solicitud de identificacion del area responsable y contrato de mantenimiento, si no consta.

## Evidencias registradas

| Fecha | Tipo | Enlaces | Observaciones |
| --- | --- | --- | --- |
| 2026-05-08 | Video | https://x.com/yoporsantander/status/2052763489698017396 | Aportado en queja a Vialidad; la queja menciona picos superiores a 90 dBA con medicion no homologada. |
| 2026-05-09 | Audio/video corto | https://www.youtube.com/shorts/ZT33htZhoYM / https://x.com/yoporsantander/status/2053135337589788906 | Audio de chirridos grabado y publicado el mismo dia; pendiente de completar hora, tramo exacto y condiciones. |

## Cadena de custodia practica

Para cada archivo:

- Guardar original en una carpeta no versionada si contiene datos sensibles.
- Registrar nombre de archivo en `data/incidencias.csv`.
- No alterar metadatos si se quiere conservar valor probatorio.
- Documentar cualquier edicion: recorte, compresion, ocultacion de caras, etc.
- Mantener copias de seguridad.

## Privacidad

No subir a este repositorio:

- DNI, telefonos, correos o domicilios.
- Caras identificables sin consentimiento.
- Grabaciones dentro de viviendas ajenas.
- Conversaciones privadas.
- Documentos administrativos con datos personales sin anonimizar.

## Enlaces relacionados

- [Contexto](00-contexto.md)
- [Modelos de escritos](04-modelos-escritos.md)
- [Seguimiento](05-seguimiento.md)
