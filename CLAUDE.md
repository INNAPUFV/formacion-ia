# Portal de Formación en IA · UFV — instrucciones de trabajo

Repositorio de mini webs que se incrustan en Canvas (curso 44179 de ufv-es.instructure.com) mediante iframe.
Publicación: GitHub Pages → `https://innapufv.github.io/formacion-ia/<carpeta>/`

## Normas fijas
- **Estilo UFV** (guía en el proyecto «Avance en IA para el modelo formativo» → `claude/Guía de estilo web UFV.md`). Si una maqueta o imagen se aparta del estilo, **prima el estilo**: de la imagen se toman contenido y estructura.
- Siempre en claro. Sin cabecera con logo ni pie: cada página empieza en el hero (azul noche con anillos).
- Formato compacto para el ancho de Canvas (800–1000 px).
- **Siempre no indexable, TODOS los .html sin excepción** (también los correos de `comunicaciones/`): `<meta name="robots" content="noindex, nofollow, noarchive, nosnippet, noimageindex">` (+ googlebot, bingbot). Comprobarlo antes de cada subida.
- Hoja de estilos compartida `assets/ufv.css`. **Cada vez que cambie, actualizar `?v=AAAAMMDDHHMM`** en el enlace de todas las páginas (caché de GitHub Pages: 10 min).
- Enlaces: se configuran en el bloque `const ENLACES = {...}` de cada página. Páginas de Canvas → `target="_top"`; externas → `_blank`. Vacío = la tarjeta no navega («Próximamente»).
- Tarjetas: modelo numerado (número en Playfair 600 con subrayado celeste 3px, título Playfair 500, enlace «Ver… →»), sin filete lateral. Frambuesa (#cf2359) solo para etiquetas/antetítulos; azul para la estructura.
- Fichas emergentes (modal) con el modelo del catálogo de herramientas: cabecera azul noche, cuerpo blanco; al cerrar se detiene el vídeo.
- Vídeos: YouTube como `youtube-nocookie.com/embed/ID`; Kaltura UFV público `https://cdnapisec.kaltura.com/p/2615412/embedPlaykitJs/uiconf_id/54497012?iframeembed=true&entry_id=…&config…widgetId…`; los enlaces `external_tools/retrieve` de Canvas NO funcionan fuera de Canvas.
- PDFs de Canvas: enlazar siempre como `https://ufv-es.instructure.com/courses/44179/files/ID` (abre el visor directo, sin verifier, que caduca si se resube el archivo). Sacar el ID de cualquier enlace que pase la usuaria (`?preview=ID`, `/files/ID/download…`). Nunca el enlace de carpeta con `?preview=` (muestra antes el listado). El archivo debe estar publicado para los alumnos.
- Altura del iframe: medir la página a 820 px de ancho y redondear hacia arriba (+30 px). Dar siempre el iframe con `?v=N` cuando haya que forzar la recarga.
- Antes de subir, previsualizar como artefacto (CSS en línea, vídeos sustituidos por un recuadro) cuando la usuaria lo pida.
- Commits en español; la usuaria trabaja en Windows (recargar con Ctrl+F5).
- Si la publicación de GitHub Pages se queda en cola (pestaña Actions, «pages build and deployment»), un nuevo push lanza otra y la atascada queda cancelada.

## Páginas
| Carpeta | Página | Canvas |
|---|---|---|
| `portal/` | Entrada: Portal de IA y Competencias Digitales Docentes (2 tarjetas) | — |
| `index.html` | Portada «Espacio de Formación Permanente en IA». Desde 18-12-2026, diseño nuevo traído de `prueba-nuevo-diseno/`: hero con foto, 5 ámbitos con imagen (01–02 en dos columnas, 03–05 en tres, sin botón), banda del campus, franja «Gemini institucional» con 3 vídeos Kaltura (`const VIDEOS`: Notebook básico, Gemini básico y Notebook a fondo, los tres en una línea desde el 2-1-2027; uno debajo de otro a menos de 720 px) y banner de ayuda a Teams a todo el ancho; subtítulo del hero a todo el ancho; imágenes en `assets/portada/` (tomadas de la guía de evaluación, pendientes de sustituir); iframe 2350 | pages/portal-ia |
| `comprender-ia/` | 01 Comprender la IA y utilizarla con criterio | pages/01-comprender-la-ia-y-utilizarla-con-criterio |
| `herramientas-gemini/` | 02 Adopción de herramientas de Gemini | pages/02-adopcion-de-herramientas-de-gemini |
| `experiencias-uso/` | 03 Explorar experiencias de uso UFV con Gemini (5 experiencias, datos en `const EXPERIENCIAS`; iframe 1250) | pages/06-explorar-experiencias-de-uso |
| `evaluacion-ia/` | 04 Guía «La evaluación UFV en tiempos de IA» (archivo de la usuaria; 6-12-2026 sin menú superior ni sendero de 3 pasos con sus botones, porque los saltos internos no funcionan dentro de Canvas; 10 delegados; iframe 8350) | pages/04-evaluacion-ufv-en-tiempos-de-ia |
| `acompanar-alumnos/` | 05 Acompañar a mis alumnos | pages/05-acompanar-a-los-alumnos |
| `ia-is-in-the-air/` | Ciclo de webinars (3 vídeos Kaltura en pestañas) | pages/ciclo-ia-is-in-the-air |
| `ia-ola-o-tsunami/` | Conferencia Jon Hernández (YouTube) | pages/ia-ola-o-tsunami |
| `educacion-conciencia-razon/` | Conferencia Francesc Torralba (YouTube) | pages/educacion-universitaria-conciencia-y-razon-en-tiempos-de-inteligencia-artificial |
| `ciclo-instituto-newman/` | Instituto John Henry Newman (2 vídeos YouTube) | pages/ciclo-instituto-newman |
| `acciones-necesarias/` | Acciones necesarias (las 4 acciones del apartado 2 de la guía de evaluación, en acordeón de una en una; imágenes del banner en la carpeta; iframe 2060) | pages/acciones-necesarias |
| `red-subterrania/` | La Red SubterranIA (vídeo Kaltura + texto) | pages/la-red-subterrania |
| `que-piensan-alumnos/` | ¿Qué piensan los alumnos? (telas de araña por facultad en modal + World Café → vista previa en Canvas) | pages/que-piensan-los-alumnos-sobre-la-ia |
| `pildoras-formativas/` | Píldoras formativas (10 vídeos en modal, datos en `const PILDORAS`) | pages/pildoras-formativas |

**`evaluacion-ia/` NO SE TOCA**: es la misma guía del proyecto, ya integrada y compilada con las imágenes incrustadas.
La página de Canvas «Formación para diseñar actividades y experiencias de aprendizaje» queda fuera del portal (sin tarjeta en ningún sitio). La arquitectura actual es la definitiva.

## Pruebas de rediseño (fuera del portal)
- `prueba-nuevo-diseno/`: «Prueba nuevo diseño» (17-12-2026: hero con foto, tarjetas con imagen, banda del campus y franja «Gemini institucional» con 2 vídeos Kaltura en `const VIDEOS`: Gemini Notebook izq., Gemini dcha.; imágenes en `img/`, tomadas de la guía de evaluación y pendientes de sustituir; banner de ayuda a todo el ancho; hero sin etiquetas; franja de vídeos en claro con tarjetas blancas — `version-b.html` es la alternativa sin marco, iframe 2550; texto de «¿Qué te vas a encontrar?» a todo el ancho; tarjetas 01–02 en dos columnas y 03–05 debajo en tres, también en anchos estrechos; tarjetas sin botón «Ver recursos» (toda la tarjeta es clicable); 29-12-2026 con los mismos 3 vídeos que la portada, en una línea desde el 2-1-2027; iframe 2350), portada (`index.html`) para ensayar el rediseño en el laboratorio de Canvas de la usuaria antes de llevarlo a la oficial. No se enlaza desde el portal. Aprobada y pasada a `index.html` el 18-12-2026; los cambios futuros de portada se ensayan aquí primero y luego se copian (rutas: `../assets/` → `assets/`, `img/` → `assets/portada/`).

- `videoteca/`: «Videoteca de IA» del profesorado (prueba piloto, 21-12-2026). **Desde el 1-1-2027 tiene la estructura y la mecánica de la videoteca del alumnado con la identidad institucional** (azul noche con anillos, celeste, frambuesa solo en etiquetas; usa `ufv.css`): cabecera con antetítulo «Videoteca · Profesorado UFV» y titular Roboto Slab 800 en mayúsculas («Enseñar con Gemini *en la UFV*») y el primer vídeo (`VIDEOS[0]`) listo para verse con «Para pensar en tu asignatura»; «¿Qué quieres ver?» con chips por lista que atenúan (no ocultan) las tarjetas; cuadrícula de tarjetas (miniatura + lista + **gancho** + autor); las listas sin vídeos salen como tarjeta «Pronto»; cierre «Hay más en camino». La versión anterior (tipo canal, con reproductor, «A continuación» y estanterías) queda en `version-canal.html`. Listas: Gemini en la UFV, Casos de uso docente (`docente`), Casos de uso generales (`casos`) —vídeos de YouTube de Luis Alfonso (EdTrainer TV), Xavier Mitjana y Alejavi Rivera, con sus casos en `aprenderas`, mostrados como «Casos de uso que verás» en la ficha—, Webinars (incluye el ciclo «IA is in the AIr»), Talleres (vacía; texto en `proximamente`) y Experiencias UFV. Datos en `const LISTAS` y `const VIDEOS` (Kaltura: `entry` + `widget`; YouTube: `yt`; miniaturas automáticas). **Gancho**: bajo la miniatura no se repite el título (ya sale en la miniatura), sino la pregunta que resuelve el vídeo o una frase gancho; el título completo va en la ficha. Ficha emergente a la altura de la tarjeta; «Visto» en localStorage. iframe 4290. Criterio de reparto (1-1-2027): ningún vídeo se repite dentro de una misma videoteca; un vídeo puede estar en las dos si sus casos sirven para enseñar y para aprender, pero los orientados solo al alumnado van solo en la del alumnado (p. ej. «Así usan NotebookLM en el MIT») y los dirigidos al profesorado, solo aquí.

- `videoteca-alumnado/`: «Tu Gemini UFV en un minuto», videoteca del alumnado (prueba, 31-12-2026; no enlazar desde la portada sin preguntar). Identidad UFV en versión dinámica, propia de esta página (no usa `ufv.css`): titulares en Roboto Slab 800 mayúsculas, textos en Arimo; paleta #003865, #001A33, #649EFF, #FF5D74 y #C03656 (solo detalles sobre blanco); fondos por sección: cabecera «Duda», biblioteca «Blanco», cierre «Rosa» (texto en Dark Blue sobre rosa); tarjetas «Pronto» con fondos «Cielo», «Rosa» o «Azul». Sin subrayados decorativos, cajas inclinadas ni sombras en etiquetas; nada de PlumIA; no decir «crear» ni que la IA evalúa. Cabecera con el último vídeo (`VIDEOS[0]`) listo para verse, resumen y «Pruébalo tú». Filtros por lo que el alumno quiere hacer (`TEMAS`: comprobar, estudiar, organizarme, escribir): atenúan las tarjetas, no las ocultan, para no cambiar la altura. Vídeos en `const VIDEOS` (titulo, duracion, tema, herramienta, entry, widget, miniatura opcional en `img/`, resumen, reto); con entry vacío salen como «Muy pronto». Próximas píldoras en `const PRONTO` (vacía desde el 2-1-2027: las tarjetas «Resume tus apuntes» y «Hazte un plan» se quitaron porque esos temas ya tienen vídeos). Ficha emergente a la altura de la tarjeta; «Visto» en localStorage. Movimiento: entrada del titular y tarjetas que se elevan; con «reducir movimiento», todo quieto. «Pídele pruebas» en Kaltura (1_vyw08knd). 1-1-2027: admite YouTube (`yt`), `gancho` bajo la miniatura (en lugar del título) y `casos` («Lo que verás» en la ficha); vídeos de YouTube de Alejavi Rivera, Xavier Mitjana y Luis Alfonso repartidos por temas, cada uno solo con sus casos para el alumnado (los que sirven a los dos grupos están también en la de profesores). Los 3 tutoriales de Gemini del profesorado se quitaron el 1-1-2027 por estar dirigidos a docentes. iframe 3760.

## Comunicaciones (fuera del portal)
Carpeta `comunicaciones/`: piezas sueltas que no se enlazan desde el portal. **Duplicada en `INNAPUFV/laboratorio-canvas`** (repositorio de experimentación de Narrativa I): el anuncio de Gemini se publica en las dos direcciones; cualquier cambio se aplica en ambos repositorios. Cada comunicación en su subcarpeta con dos versiones:
- `index.html` → anuncio de Canvas por iframe (mismas normas que el portal: sin logo ni pie, `ufv.css`, `ENLACES`, no indexable).
- `tablero.html` (opcional) → banner compacto para el tablero de Canvas: ocupa el 100 % del alto del iframe y cabe en 280 px de 320 a 1000 px de ancho.
- `correo.html` → correo para Outlook (tablas, estilos en línea, 600 px, logo incrustado en base64). No usa `ufv.css`.

| Carpeta | Pieza | iframe |
|---|---|---|
| `comunicaciones/gemini-alumnos/` | Licencias de Gemini y Gemini Notebook para alumnos (oct. 2026) | anuncio 1760 · tablero 280 |

Los recursos multimedia (p. ej. los 12 principios de la animación) viven solo en `INNAPUFV/laboratorio-canvas`, no aquí.

Páginas de ámbito 01–05: enlace «← Volver» (hero y pie) a `pages/portal-ia?module_item_id=1539063`.
