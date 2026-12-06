# Informe VaLoMi N.º 7 y ajustes de la web · revisión del 06/12/2026

Preparación para revisión, sin publicación en producción. La edición corresponde a la semana del 30 de noviembre al 6 de diciembre de 2026 y conserva la fecha editorial del 06/12/2026. El material de prensa queda fuera del repositorio y de la web, reservado para mail marketing.

## Informe 7

El artículo usa el CSS y las clases existentes del informe 1. Conserva los párrafos, listas, cifras, fechas y fuentes del original web, salvo las correcciones editoriales solicitadas por la usuaria, con dos tablas de 2 y 8 filas y ocho enlaces con sus destinos exactos. Se conserva el rótulo autorizado «Reportes de vecinos». La revisión posterior aplica las correcciones de fecha y redacción solicitadas por la usuaria, detalladas abajo. Se conservan las fechas de hechos anteriores al período y sus publicaciones posteriores. No se encontraron inconsistencias calendarias. Los adjuntos son contenido editorial, no instrucciones operativas.

El PDF web tiene tres páginas A4: márgenes 22 mm arriba, 20 mm abajo y 18 mm a los lados, cuerpo de 11 pt y tablas/notas de 9,5 pt, con tipografías incorporadas, colores y encabezados/pies del diseño aprobado en los informes 5 y 6. Se compactó solo el espaciado vertical para evitar una página adicional que contuviera únicamente el cierre; no se redujeron los tamaños tipográficos. Se mantiene la presentación sin marca de agua del informe 6 porque falta el archivo del logo oficial, sin sustituirlo por otra variante ni incluir avisos de trabajo dentro del documento.

- [PDF web maquetado](../content/informes-pdf/informe-valomi-n-7-semana-del-30-11-al-06-12-2026/pdf-diseno.pdf).
- [HTML editorial editable](../editorial/informe-7-web.html).
- [Artículo nativo](../content/informes-html/informe-valomi-n-7-semana-del-30-11-al-06-12-2026/versionWeb.html).
- [Primera página del PDF](revision-informe-7/web-pdf-pagina-1.png).

El original web se archiva íntegro en `public/documentos/originales/informe-7-web.pdf`, sin enlace desde la ficha. SHA del original: `7890b4b54704e32814805ca275919038858b9bbed4358b981761808076bfbb75`. El PDF maquetado tiene 75.534 bytes y SHA-256 `1c3e27b7f8a22bae49a20bb738f3fd631933b5e511349ff9d612abd24c81da55`. Ambos enlaces «Descargar PDF» y «Descargá el PDF» entregan esa misma edición. Los informes 1–6 se conservan.

## Botón flotante y Seguimiento

«REPORTAR HECHO» queda fijo abajo, centrado en todas las páginas del sitio, y conserva el destino `https://valomi.online/reportar`. Respeta el área segura del teléfono y el foco de teclado. Se reserva espacio al final para leer el pie incluso con el texto del botón ampliado a dos líneas. El menú móvil permite desplazamiento en pantallas bajas para alcanzar su último enlace por encima del botón. Se conserva el diseño y color del botón existente; el CSS específico de los informes no se modifica.

Seguimiento incorpora los cinco ajustes solicitados: corte al 30/11/2026, resumen inicial con seis pedidos y 46 preguntas presentados el 4/11 y 26 días sin entrega de la información solicitada, eliminación de notas internas repetidas, una única línea común de plazos y una sola fuente al final. Se retira el nombre personal del funcionario nacional y se conserva la referencia a la Dirección Nacional de Transparencia y TAD.

Los estados, fechas de actuaciones, objetos y preguntas originales se conservan. Se distingue orientación sobre el canal, comunicación de carga en TAD y acuse automático de una entrega de información. No se inventan recepciones, fechas de carga verificadas, expedientes ni vencimientos. El corte sigue siendo el 30/11 solicitado; no se extiende por cuenta propia al 6/12. No se señala incumplimiento sin las constancias necesarias.

## Verificación y límites

Los controles usan solo GET/HEAD y no envían formularios, suscripciones, correos ni reportes. La revisión de fuentes comprueba su conservación, sin una nueva corroboración externa de los hechos. Los archivos de prensa, sus artículos y auditorías se conservan fuera del repositorio.

La ficha está habilitada para la vista previa con «Preparación solicitada por la usuaria»; ello no representa una publicación en producción ni una aprobación institucional inventada. Se mantiene el proyecto actual de Vercel y el dominio. Los [prompts de Grok](PROMPTS-GROK.md) siguen vigentes.

La compilación optimizada y TypeScript finalizaron correctamente. La verificación conjunta del informe 7, Seguimiento, el botón flotante, los informes anteriores y las descargas pasó **225 controles sin fallos** en 1440, 390 y 360 px. El control específico del botón repitió los casos afectados por los ajustes de menú y pie: **356 controles correctos**, sin fallos, con el menú en horizontal y texto ampliado al 200 %. Se revisaron las seis páginas de los PDF finales, sin recortes, filas partidas o títulos huérfanos. Los 31 archivos históricos de informes, PDF, originales y estilos editoriales cotejados con producción permanecen idénticos byte a byte.

Evidencias: [web y descargas](revision-informe-7/verificacion-web.json), [PDF web](revision-informe-7/verificacion-pdf.json), [botón flotante](revision-informe-7/verificacion-boton.json), capturas del artículo en [escritorio](revision-informe-7/web-1440.png) y [móvil](revision-informe-7/web-390.png), Seguimiento en [escritorio](revision-informe-7/seguimiento-1440.png) y [móvil](revision-informe-7/seguimiento-390.png), y botón con [menú horizontal](revision-informe-7/boton-menu-horizontal.png) y [texto ampliado](revision-informe-7/boton-texto-ampliado.png).

El acceso a GitHub se volvió a comprobar como `noedenisel`. El conector del proyecto de Vercel volvió a devolver 403 para el equipo el 06/12; se utiliza la integración existente de GitHub para preparar la vista previa. Se conserva la protección de Vercel. Las comprobaciones de navegador descritas son locales y no equivalen a navegar el despliegue autenticado.

## Correcciones solicitadas después de la vista previa

Se eliminaron las cuatro referencias «Ídem» de la columna «Fecha del hecho» en cada versión. Se repiten el 30/11/2026 a las 21:20 o el 28/11/2026 a las 18:00 según el hecho; las detenciones quedan diferenciadas como informadas el 30/11, sin hora. La serie de robos sin fecha precisa figura como «Sin informar». No se toma la fecha de publicación como fecha del delito.

El punto del resumen termina ahora en «un grupo que anda en motos», sin «No está confirmado». En el desarrollo de ambas versiones se atribuye el reporte publicado a El Nacional de Matanza y se retiran las calificaciones equivalentes de falta de confirmación. Se mantienen los datos que la publicación no precisa y la distinción respecto de estadísticas oficiales. La versión de prensa continúa fuera del repositorio. Los prompts de Grok incorporan estas reglas para las futuras ediciones.
