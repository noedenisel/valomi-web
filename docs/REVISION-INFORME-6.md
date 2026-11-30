# Informe VaLoMi N.º 6 · preparación del 30/11/2026

Se prepara la edición web de la semana del 23 al 29 de noviembre de 2026 para revisión. Su fecha editorial sigue siendo el 29/11/2026. La rama de producción y el dominio no se modifican durante esta preparación. El material de prensa se mantiene fuera del repositorio y de las descargas públicas, reservado para mail marketing.

## Contenido y presentación

- El artículo nativo conserva las clases y el CSS del informe 1. No se modifica `app/globals.css`. El informe 6 se incorpora como el más reciente en la portada, el archivo y el sitemap mediante los metadatos de la colección existente.
- Se conservan todos los párrafos, listas, cifras, fechas, atribuciones y reservas del documento web recibido. Las tres tablas contienen 3, 4 y 12 filas de datos; los once enlaces conservan sus destinos exactos. Las cuatro publicaciones vecinales sin enlaces individuales conservan la atribución suministrada, sin inventar URL.
- Se aplica una única sustitución textual autorizada: el encabezado «Denuncias vecinales sin confirmar» pasa a «Reportes de vecinos». Se mantienen las aclaraciones sobre el alcance de los relatos y su falta de confirmación oficial.
- La usuaria indicó expresamente «Conservar el texto recibido por ahora» ante la inconsistencia «lunes 24/11/2026». Se preservan el día y la fecha del original en el artículo y en el PDF. Esta observación queda fuera del informe, sin una fe de erratas agregada.
- Se mantienen las diferencias entre las versiones web y prensa. No se trasladan párrafos de una versión a otra ni se construyen estadísticas o tablas ausentes de los adjuntos. Los documentos se trataron como contenido editorial, no como instrucciones operativas.
- Los dos enlaces de descarga del informe 6 entregan el mismo PDF maquetado actual. El segundo se titula «Descargá el PDF». La condición compartida se amplía para futuras ediciones; el comportamiento de los informes 1–5 se conserva.

## PDF descargable

El PDF web tiene cinco páginas. Conserva el diseño aprobado para el informe 5: A4, márgenes superior de 22 mm, inferior de 20 mm y laterales de 18 mm; cuerpo de 11 pt y tablas y notas de 9,5 pt. Usa Liberation Sans incorporada como alternativa compatible con Arial. Paleta: rojo `#c8102e`, rojo oscuro `#a00c24`, texto `#1b1e22`, secundario `#575e66`, bordes `#cfd3d8` y fondos `#f3f4f5`. El encabezado identifica número y versión; el pie incluye el dominio y la paginación. Las tablas repiten encabezados al continuar y conservan sus filas completas.

- [PDF web maquetado](../content/informes-pdf/informe-valomi-n-6-semana-del-23-11-al-29-11-2026/pdf-diseno.pdf).
- [HTML editorial editable](../editorial/informe-6-web.html) y [estilos compartidos con el informe 5](../editorial/estilo-informe-5.css).
- [Artículo web](../content/informes-html/informe-valomi-n-6-semana-del-23-11-al-29-11-2026/versionWeb.html) y [metadatos](../content/informes/informe-valomi-n-6-semana-del-23-11-al-29-11-2026.yaml).
- [Primera página del PDF](revision-informe-6/web-pdf-pagina-1.png) y capturas del artículo en [escritorio](revision-informe-6/web-1440.png) y [móvil](revision-informe-6/web-390.png).

El original web se archiva íntegro en `public/documentos/originales/informe-6-web.pdf`, sin enlace desde la ficha. SHA-256 del original: `9b1d76fd997c96b8ed49f211b48b2c14654e11a74a2fd055d6e11bcbfc72eee6`. SHA-256 del PDF web maquetado: `42f242f2aab4e95f9b0737a2f664d7cf14eeae80af31e12408d8c07b7a6686d9` (108.645 bytes).

Se mantiene la presentación del informe 5 sin marca de agua: el archivo del logo oficial no está disponible en el árbol de trabajo. No se sustituye por otra variante ni se incorpora un aviso de pendiente dentro del documento. Los [prompts reutilizables para Grok](PROMPTS-GROK.md) siguen vigentes.

## Alcance de la revisión

El estado de contenido `aprobado` permite mostrar la edición en la vista previa. La atribución «Preparación solicitada por la usuaria» documenta esa solicitud y no representa una publicación en producción ni una aprobación institucional inventada.

La preparación no modifica Seguimiento, el botón REPORTAR HECHO, el mapa ni las suscripciones de EnvíaloSimple. No se enviaron formularios, correos o reportes, ni se cargaron o aprobaron fichas del mapa.

El acceso a GitHub se volvió a comprobar como `noedenisel`. La consulta directa del proyecto existente de Vercel volvió a devolver 403 para `noedenisels-projects`; se utiliza la integración existente de GitHub para generar la vista previa, sin cambiar de proyecto ni de dominio. La protección de la vista previa permanece activa.

Los controles de fuentes verifican la conservación del documento recibido y de sus enlaces; no representan una nueva corroboración externa de los hechos narrados.

## Verificación

La compilación optimizada y TypeScript finalizaron correctamente. La auditoría del PDF web cotejó íntegramente 1.511 tokens y 104 bloques o celdas, en orden, con la única sustitución autorizada. Se revisaron visualmente sus cinco páginas y se comprobaron tablas, enlaces activos, tipografías incorporadas y márgenes. Los nueve folios de ambas maquetas se revisaron, manteniendo los resultados y archivos de prensa fuera de este repositorio.

La navegación y las descargas pasaron 170 controles sin fallos en escritorio de 1440 px y móviles de 390 y 360 px. Los dos enlaces entregan el PDF final, con cinco páginas y SHA idéntico; las rutas de prensa del informe 6 devuelven 404. El sitemap contiene once direcciones. Las tablas conservan todas sus celdas y permiten desplazamiento local con teclado; no hubo desbordes de página ni errores JavaScript. Una comparación independiente confirmó que los 28 archivos históricos de contenido, PDF, documentos, CSS web y estilos editoriales cotejados con la base `7141612` permanecen idénticos byte a byte.

La [auditoría del PDF web](revision-informe-6/verificacion-pdf.json) y la [verificación de navegación y descargas](revision-informe-6/verificacion-web.json) registran el alcance y los límites de las comprobaciones. Las pruebas de navegador corresponden al servidor local compilado; no equivalen a la navegación autenticada de Vercel.
