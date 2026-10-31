# Bugfix spec: attachment-image-alpha-jpeg-branch

## Contexto
- Subida real desde web de `s-l1600.png` (700x700 RGBA, eBay, 99 KB) marco el adjunto
  `failed` con `ATTACHMENT_CONVERSION_FAILED` ("The image could not be normalized.")
  y el task `c9ea3b15` otorgo "Kyrae no pudo procesar la solicitud".
- No afecta a PNG/JPEG sin canal alfa ni PDF/HEIC (heif-dec produce RGB): la rama
  solo se activaba con imagenes con transparencia, por eso las pruebas previas
  (HEIC 9ed115f7 y PDF fd40daf8) no la detectaron.

## Causa raiz
- `parsers/image.py` `_encode()`: los candidatos usan el marcador de cadena
  `"none"`/`"steps"` pero la guarda se evaluaba `if compression:`. Para imagenes
  con alfa el primer candidato `("none", RGBA, image/png)` es truthy (string
  no vacio) y entraba al bucle JPEG: Pillow lanza
  `OSError: cannot write mode RGBA as JPEG` -> `WorkerError
  ATTACHMENT_CONVERSION_FAILED` antes de intentar el PNG correcto.
- Verificado en sandbox: `_candidates` devolvia orden correcto
  ([('none', RGBA, png), ('steps', RGB, jpeg)]) y el crash ocurria igualmente
  en la linea del bucle JPEG.

## Fix
- `if compression:` -> `if compression == "steps":` (1 linea). Sin cambios de
  contrato, entidad ni env.

## Validacion
- Sandbox repro: PNG RGBA 700x700 con alfa semitransparente -> PARSE OK con
  artifacts `out-0.png` (103,317 B) + `thumb-0.jpg` (92,448 B); antes fallaba.
- Test puro nuevo `test_alpha_png_normalizes_without_jpeg_branch` (crestes con
  Pillow en el propio test): suite `test_pure_worker.py` 22/22 (21 antes).
- E2E real (fase operatoria): requeue del adjunto 148e1243 + process job a37e1f8a
  -> `usable`; reset del context c9ea3b15 `failed->pending` (el dispatcher solo
  acepta `pending|prepared`, comportamiento tematico ya documentado) + requeue
  del dispatch 27f8a216 -> Hermes COMPLETED -> task `completed` y respuesta
  del asistente en el turno del usuario.

## Hallazgo relacionado (documentado, no corregido aqui)
- El ciclo del pump con context `failed` re-encola el dispatch indefinidamente
  (recover -> claim -> gate rechaza por estado) sin abandonar el job con error
  terminal: consumio CPU ciclica del SCHEDULER y attempts crecientes sin
  progreso. Pendiente: politiquear limite de intentos/estado terminal para
  dispatch con context irrecuperable.
- La edicion/grises de imagen es resposabilidad del provider (Hermes/modelo);
  el pipeline Kyrae entrego la imagen normalizada inline. Limitacion del
  proveedor reportada honestamente en el chat; no es un defecto del worker.
