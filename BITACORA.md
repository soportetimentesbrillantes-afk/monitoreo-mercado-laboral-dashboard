# Bitácora de cambios

Qué se cambió, cuándo y por qué. Lo más reciente arriba.

El historial de commits dice *qué línea* cambió; esta bitácora dice *qué problema
se estaba resolviendo*, que es lo que no se recupera leyendo un diff seis meses
después.

**Cómo agregar una entrada:** fecha, título corto, y debajo lo que cambió. Si se
corrigió un error, describe también cómo se detectó — eso es lo que evita
repetirlo.

## 2026-12-03 — Situación: egresado titulado o no titulado

Gael pidió distinguir a los egresados titulados de los no titulados. En la
Información inicial de Ágora y DIANA (`proceso.js`), «Situación» ahora ofrece
«Egresado titulado» y «Egresado no titulado» en lugar de «Egresado». Un
expediente guardado antes con «Egresado» lo sigue mostrando seleccionado (no
se pierde ni bloquea la fase) hasta que la persona elija una de las dos. Lo
elegido llega igual que antes a la columna «Situación» del expediente.

## 2026-12-02 — CV por industria, CVs guardados con su texto y fichas de Metalmecánica y TI

Gael pidió cuatro cosas: que el CV sin puesto saliera orientado a la
industria, que todo CV creado se guarde en la hoja, que todos los CVs que se
suben se guarden para análisis propios, y fichas de puesto para Metalmecánica
y TI con lo que se recaba cada semana.

**Arma tu CV · toda la industria.** Antes, con el puesto en blanco, el CV salía
sin título: las habilidades sugeridas eran de la industria, pero nada en el CV
la nombraba. Ahora, en «Toda la industria», el CV lleva arriba el nombre del
área («Logística y cadena de suministro», «Tecnologías de la información»…),
editable o borrable. Al cambiar de industria cambia solo, salvo que la
persona haya escrito el suyo. Borradores de antes reciben el título de su
industria.

**Copia de cada CV creado.** En el Paso 9 hay una casilla, marcada, «Guardar
una copia de mi CV en la base del Club al descargarlo». Al descargar el PDF o
el texto, el CV completo va a la pestaña «CVs recibidos» (página «Arma tu CV
(CV creado)»). Un id por borrador: volver a descargar actualiza la misma fila;
«Borrar todo» lo suelta. Con la casilla desmarcada no sale nada.

**Texto de los CVs subidos.** «Tu CV frente al mercado» y el autollenado de
«Arma tu CV» ya guardaban datos y archivo con consentimiento; ahora también el
texto completo, en la columna nueva **«Texto del CV»** (al final; si la hoja
es de antes, el script agrega su encabezado). La bolsa de trabajo ya guardaba
el CV de cada postulación.
**No se guardan** los CVs que una empresa sube en Comparación de CVs o
Selección Justa: son de terceros que no aceptaron el aviso del Club. Queda
como pregunta abierta a Gael.

**Fichas de Metalmecánica (7) y TI (7).** El Excel del panel no cubre estos
sectores, así que la descripción, la rúbrica y las guías son propuesta del
Club (`herramientas/fichas/conocimiento_7.py`, marca «Propuesta del Club»).
Los puestos salen de las categorías de la corrida semanal. Como el acervo no
se guarda en el repo, `fichas_puestos.py --semanal metalmecanica,ti` arma su
mercado con `data/sector_<sector>.json`: vacantes de la semana en la categoría
del puesto, títulos de la muestra y sueldo si hay 5 o más (la semana del 12
de noviembre no los hubo). No hay escolaridad ni idiomas por puesto: la
corrida semanal no guarda las descripciones. `fichas.html` y
`fichas-puestos.html` dicen de dónde sale cada dato. Para tenerlas al día,
correr `--semanal` después de la Etapa 4 de cada lunes.

**Aviso de privacidad**: finalidad secundaria de estadísticas propias y
párrafo «Su CV». La casilla de «Arma tu CV» viene marcada (consentimiento
tácito con aviso): **conviene que lo revise quien lleve lo legal**, sobre
todo si un CV trae datos sensibles.

**Para activarlo:** pegar `cuentas/apps-script-cuentas.gs` en el script de la
hoja de CVs y publicar una versión nueva (la URL no cambia). Mientras no se
haga, la hoja recibe todo menos la columna del texto.

Pruebas: `test_cv_enfoque` (19), `test_centro` (11, texto del CV y hoja
vieja), `test_fichas_puestos` (11).

## 2026-11-27 — Bolsa de trabajo conectada

Gael publicó el Apps Script de la bolsa como aplicación web y pasó su URL; ya
está en `bolsa.js` (`URL_BOLSA`). No se pudo probar desde la sesión de Claude
(su red no llega a script.google.com). Falta dar de alta las empresas desde
el menú «Bolsa del Club» de la hoja y volver a pegar `worker-ia.js` en
`cmb-ia`. Las pruebas siguen usando su servidor falso: en localhost la URL
real no se usa.

## 2026-11-27 — Bolsa de trabajo: página del empleador y del postulante

Gael pidió dos páginas: una para el empleador, como Comparación de CVs, donde
los CVs lleguen solos conforme la gente se postula y cada uno traiga su
Perfil DISC para ayudar a la IA a ver si el estilo de trabajo va con el
puesto; y otra para el postulante, con las vacantes, para postularse con su
CV y recibir por correo el DISC.

**Decisiones de Gael** (se le preguntó antes de construir): el DISC es **solo
informativo** —la IA lo comenta en el reporte, pero no entra a los duelos ni
cambia el ranking— porque el documento de método y los creadores del DiSC
desaconsejan usarlo para elegir; y cada empresa entra con una **clave** que
da de alta el Club.

- **vacantes.html** (nuevo): vacantes abiertas con búsqueda, ciudad y
  modalidad; detalle y formulario (nombre, correo, teléfono, ciudad, CV en
  PDF/Word/texto leído en el navegador, casilla de consentimiento que nombra
  a la empresa). Al enviar, el Apps Script manda el correo con el enlace al
  DISC y la página ofrece hacerlo ahí mismo. Quien ya tiene sesión en su
  cuenta llega con nombre y correo puestos.
- **empleador.html + empleador.js** (nuevos): la empresa entra con su clave,
  ve sus vacantes (postulaciones y cuántas con DISC) y abre una. Sigue el
  mismo flujo de Comparación de CVs, con tres cambios: en el paso 1, lo que
  ve el postulante, el estado y «Publicar» (avisa si los requisitos piden
  edad, sexo, estado civil o «buena presentación», LFT art. 133); en el
  paso 2, las postulaciones llegan solas cada minuto, con el nombre oculto, y
  se puede reenviar el correo del DISC; en el paso 5, «Contactar a los
  finalistas» pide el contacto aparte y queda registrado.
- **comparar-cvs.js**: modo empleador por ganchos (`CMB_COMPARAR_MODO`) para
  no tener dos copias del flujo. Los CVs pueden traer `disc`: se ve como
  etiqueta en la lista, una columna «Estilo (informativo)» en el filtro y
  otra en el ranking. El resumen que va a la IA para el reporte termina con
  «ESTILO DE TRABAJO … SOLO INFORMATIVO». Los duelos siguen recibiendo solo
  el texto del CV. La página suelta funciona igual que antes.
- **worker-comparar.js**: si el resumen trae estilos, el reporte agrega
  `estilo` por finalista (qué del puesto encaja y qué apoyo le ayudaría, sin
  juzgar si «sirve») y `nota_estilo`. Se volvió a armar `worker-ia.js`: hay
  que pegarlo de nuevo en `cmb-ia`.
- **postulacion-disc.js** (nuevo) en `disc-agora.html?postulacion=<token>`:
  dice para qué vacante es y, al terminar, «Enviar a la empresa» manda el
  resultado (puntajes, dominante, lectura y respuestas). Nada sale sin tocar
  el botón.
- **cuentas/apps-script-bolsa.gs** (nuevo), hoja propia con Empresas,
  Vacantes y Postulaciones. Claves solo como hash con pimienta; menú «Bolsa
  del Club» para dar de alta empresas y cambiar claves. La empresa nunca
  recibe correo ni teléfono con las postulaciones; cada empresa ve solo lo
  suyo; volver a postularse a la misma vacante actualiza el CV.
- **Aviso de privacidad**: párrafo «Bolsa de trabajo».

**Para activarlo:** instalar el Apps Script y poner su URL en `bolsa.js`
(pasos en `cuentas/LEEME-bolsa.md`), dar de alta las empresas y volver a pegar
`worker-ia.js`. Mientras `URL_BOLSA` esté vacía, las dos páginas dicen que la
bolsa todavía no está conectada.

Pruebas: `cuentas/pruebas/test_bolsa.mjs` (8) y una más en
`test_comparar_cvs.mjs` (14): el reporte con DISC pide comentar el estilo sin
cambiar el ranking. **Error de ayer detectado al correr las suites:**
`test_compartir.mjs` revisaba que el aviso de privacidad dijera «Octubre de
2026»; al actualizarlo a noviembre (entrada del 2026-11-26) dejó de pasar y no
se corrió después del cambio. Ya revisa la fecha nueva.

## 2026-11-26 — DISC y FODA en la cuenta, y centro de control

Gael pidió que el DISC y el FODA hechos sueltos se guarden en la cuenta de
cada persona, con un centro de control para ver los registros pasados. Hasta
hoy vivían solo en el navegador donde se hicieron.

- **cuenta-registros.js** (nuevo): al final del DISC (las dos versiones, y
  también dentro de Ágora) y del FODA aparece *Guardar en mi cuenta*. Usa la
  misma sesión de `index.html` (`cmb_sesion`). Nada se guarda solo: hay que
  tocar el botón. Sin sesión, la tarjeta invita a entrar
  (`index.html?entrar=1`) y no manda nada.
  - Cada DISC contestado trae id nuevo, así que queda como otro registro y se
    puede comparar. El FODA usa su id por dispositivo: guardarlo otra vez lo
    actualiza en vez de duplicarlo; "Borrar todo" suelta el id.
  - Se guarda el resultado completo: puntajes, respuestas crudas, versión de
    la clave y la lectura (dominante, empate o parejo) del DISC; los cuatro
    cuadros y el siguiente paso del FODA.
- **mi-centro.html** (nuevo), *Tu centro de control*: cifras, perfiles DISC
  (detalle con tablero de Ágora y tabla "Cómo ha cambiado tu perfil" cuando
  hay dos o más del cuestionario de Ágora), FODA, análisis de CV y vacantes
  guardadas. Cada registro se puede ver y borrar (dos toques).
- **index.html**: el panel *Mi cuenta* enlaza al centro de control y cuenta
  los DISC y FODA guardados. `?entrar=1` abre el acceso (o el panel si ya hay
  sesión) y, al entrar, muestra el panel.
- **Worker de cuentas**: `POST /cuenta/registro` y
  `POST /cuenta/registro/borrar`. Solo tipos `disc` y `foda`, id de letras y
  números (máx. 40) y datos de hasta 40,000 caracteres (una celda de Sheets
  aguanta 50,000). `GET /cuenta` trae ahora `registros`.
- **Apps Script de cuentas**: pestaña `autoconocimiento_usuario` (uid, id,
  tipo, fecha, actualizado, título, resumen, datos). Busca por uid **y** id,
  así que nadie pisa ni borra el registro de otra persona aunque adivine el id.
- **Aviso de privacidad**: párrafo "Guardar en su cuenta"; actualizado a
  noviembre de 2026. Conviene que lo revise quien lleve lo legal del Club.

**Para activarlo:** subir `cuentas/worker-cuentas.js` al Worker `cv-analisis`
y pegar `cuentas/apps-script-cuentas.gs` en el script de la hoja de cuentas,
con una versión nueva de la misma implementación. Las copias de la raíz
(`worker-cuentas.js`, `apps-script-cuentas.gs`) son iguales. Mientras no se
suban, el botón responde "No se pudo guardar ahora" y nada se pierde: el
resultado sigue en el dispositivo.

Pruebas: `cuentas/pruebas/test_centro.mjs` (10): la página habla con el Worker
real y este con el Apps Script real sobre una hoja falsa.

## 2026-11-26 — Rastreo de convocatorias automático (Apps Script versión 2)

Gael pidió automatizar el proceso del documento "Sistema de rastreo de
convocatorias de fondeo". El tablero (`convocatorias.html`) ya seguía el
flujo, pero todo dependía de que alguien entrara a buscar, registrar y
revisar plazos. Ahora:

- **Detección (pasos 1 y 3.2)**: cada mañana a las 7:00, `rastrearAutomatico`
  lee los feeds RSS/Atom de la pestaña nueva **Alertas** (Google Alerts con
  "Enviar a: Feed RSS", agregadores) y el correo del Club con la etiqueta de
  Gmail **Convocatorias** (boletines). Lo que parezca convocatoria y no esté
  ya (mismo enlace o mismo nombre) entra como "Detectada", con marca *Auto*.
  Propone área temática, fecha de cierre y monto si vienen en el texto; el
  equipo los confirma. Solo toma fechas ligadas a "cierre / fecha límite /
  hasta el…" y montos con "$" o "pesos" (para no leer "5 mil jóvenes" como
  dinero); en dólares no adivina.
- **Filtro de plazo (4.1)**: lo que cierra en menos de 15 días desde la
  detección se registra ya descartado, con motivo. Las que siguen en
  Detectada o En evaluación y ya cerraron se descartan solas.
- **Paso 2 en la página**: al marcar los filtros, la ficha pasa sola a "En
  evaluación" (pasa los cuatro) o a "Descartada" con el motivo escrito (falla
  uno). Si se corrige el filtro antes de guardar, se deshace sin dejar rastro
  en el historial. Al pasar a Aplicando se llena la fecha límite interna
  (5 días hábiles antes del cierre).
- **Avisos (sección 5)**: en días hábiles a las 8:00, `avisoDiario` manda a
  `CORREOS_AVISO` un resumen: nuevas, plazos vencidos, decisiones por tomar,
  canales por revisar y fuentes con error. Si no hay nada, no manda correo.
- **Página**: botón "Buscar ahora" (tablero y Canales), tabla de fuentes
  automáticas con su estado, y aviso "Entró sola" en la ficha.

**Para activarlo (lo hace la cuenta del Club):** pegar el `.gs` nuevo,
correr `instalarAutomatizacion()` y autorizar; agregar la propiedad
`CORREOS_AVISO`; pegar las URL de los feeds en la pestaña Alertas; y publicar
una versión nueva de la implementación (la URL no cambia). Hasta entonces la
página funciona igual que antes y "Buscar ahora" avisa que falta publicar.

`convocatoriasmexico.com/feed/` queda precargado pero apagado: desde aquí no
se pudo comprobar que exista. Hay que probarlo antes de activarlo.

Pruebas: `cuentas/pruebas/test_convocatorias.mjs` (14, antes 8).

## 2026-11-26 — Arma tu CV: el puesto es opcional, basta la industria

Gael pidió que el CV se pueda dirigir solo a una industria. En el Paso 1
se elige la industria y luego, de forma opcional:

- **Toda la industria** (por omisión): sin título de puesto en el CV. La
  revisión ya no lo marca como falla.
- **Un perfil de puesto**: lista los perfiles de esa industria de
  `data/fichas_puestos.json`, muestra qué piden y pone su nombre como título.
- **Una posición concreta**: el texto libre de antes.

Los borradores guardados antes de este cambio abren como "posición" si
tenían puesto. Lo que llega de DIANA o del CV que se sube también entra como
posición, salvo que ya se hubiera elegido un perfil. Pruebas:
`cuentas/pruebas/test_cv_enfoque.mjs` (13).

## 2026-11-26 — Prueba de commits desde una sesión de Claude en la nube

Se verificó que una sesión de Claude Code en la nube puede hacer commit y push
en este repo. El commit va a la rama `claude/gracious-galileo-nor7o2`, no a
`main`; no cambia nada del sitio, solo agrega esta entrada.

## 2026-11-25 — Comparación de CVs: con la ficha no pasaba ningún CV

Gael reportó que en el filtro ATS no pasaba ningún CV. Causa: al rellenar con
una ficha, las palabras deseables eran frases exactas del panel
("contabilidad fiscal", "normativa contable"), que casi nunca aparecen así en
un CV, y con 3 frases y un mínimo de 40 % bastaba fallar dos.

- Ahora las palabras salen de lo que la corrida contó en las descripciones
  de las vacantes del puesto (habilidades con 10 % o más), con las mismas
  claves del diccionario: "fiscal*|impuest*|sat|iva|isr|tax". Lo que pide el
  60 % o más se sugiere como indispensable. Sin datos de corrida, se usa la
  raíz de las palabras del panel ("contab*|fiscal*").
- `data/fichas_puestos.json` trae las `claves` de cada habilidad
  (`herramientas/fichas_puestos.py`).
- Porcentaje mínimo de deseables por omisión: 25 % (antes 40 %).
- Si pasan menos de 2, un aviso dice qué indispensable falta en cuántos CVs y
  cuántos se quedan por el porcentaje.
- Lo guardado con la versión anterior se corrige solo al abrir la página, si
  el filtro seguía como lo dejó la ficha.

## 2026-11-24 — "Síntesis de resultados" y el test vocacional más temprano en Ágora

Gael pidió dos cambios:

- **El asistente de orientación vocacional ahora se llama "Síntesis de
  resultados"** en Ágora (fase 12) y DIANA (Iniciar), en su título, en el
  reporte y en la versión para la familia que se imprime. El id interno sigue
  siendo `orientacion`, así que el avance guardado de quien ya lo hizo no se
  pierde.
- **El test vocacional pasa a la fase 6 de Ágora**, entre Forma de
  relacionamiento y Crecimiento personal (antes iba en la 9, antes de Ruta
  profesional). También cambia de lugar en el Resumen ejecutivo.
- **Apps Script, versión 8**: el nombre nuevo de la fase en los dos procesos y
  la pestaña "Síntesis de resultados". Si ya existía "Orientación vocacional",
  se renombra la primera vez que llega una síntesis (`pestanaRenombrada`), en
  vez de crear otra vacía.
- **Cómo se detectó un error que ya estaba publicado**: al correr las pruebas
  de DIANA fallaba el Mapa de carrera. Desde el 2026-11-20, `fichas.html`
  pone el nombre de cada puesto dentro de un enlace a su ficha, y
  `agora/diana-mapa.js` leía solo el texto suelto de la celda: el mapa se
  quedaba sin los roles del panel. Ahora lee el texto del enlace.

## 2026-11-24 — Worker cmb-ia: modelo vigente y error detallado

Al instalar `cmb-ia`, la llave funcionó pero Anthropic respondió 404 a
`claude-sonnet-4-5` (el modelo por omisión de las tres rutas). Se detectó con
una llamada de prueba desde el sitio publicado. Cambios:

- Modelo por omisión: `claude-sonnet-5-5` en las tres rutas. Se puede
  cambiar sin tocar código con las variables `MODELO_CALIFICAR`,
  `MODELO_ORIENTACION` y `MODELO_COMPARAR` del Worker.
- Si Anthropic responde con error, el mensaje ahora trae su tipo y detalle
  (por ejemplo `not_found_error: model: …`, o el de la llave o el saldo), sin
  datos del CV. Antes solo decía "error 404".
- `worker-ia.js` se volvió a armar; hay que pegarlo de nuevo en `cmb-ia`.
- Ya pegado, Anthropic respondió 400 (`temperature` is deprecated for this
  model): `claude-sonnet-5-5` no acepta `temperature`. Se quitó de las tres
  rutas y se volvió a armar `worker-ia.js`.

## 2026-11-24 — Las rutas de IA nuevas van en un Worker aparte ("cmb-ia")

Gael no tenía claro dónde poner las líneas de las rutas nuevas dentro del
Worker `cv-analisis`, cuyo código no está en este repo. En lugar de editar
ese archivo, las tres rutas (`/calificar-candidato`, `/orientacion-vocacional`
y `/comparar-cvs`) van en un Worker nuevo, `cmb-ia`, con un solo archivo que
se pega completo: `worker-ia.js`.

- `herramientas/armar_worker_ia.mjs` arma `worker-ia.js` con los tres
  archivos de ruta, cada uno en su bloque para que sus nombres no choquen.
- `seleccion.html`, `agora/orientacion.js` y `comparar-cvs.js` ahora llaman a
  `https://cmb-ia.soportetimentesbrillantes.workers.dev/...`.
- `cv-analisis` no se toca: lo que ya funciona sigue igual.
- `INSTALAR-WORKER-IA.txt`: crear el Worker, pegar el archivo y agregar el
  secreto `ANTHROPIC_API_KEY`.

## 2026-11-24 — Comparación de CVs: filtro ATS y duelos por pares con IA

Gael pidió un sistema que primero filtre CVs con un ATS y luego compare a los
que pasan, uno contra otro, con IA, usando un prompt con las necesidades y
pesos de la vacante (como el ejemplo de rúbrica con categorías de 20 puntos y
niveles Outstanding … Insufficient), y que termine en un reporte. Eligió:
página nueva ligada a Selección Justa, CVs en PDF/Word o pegados, solo duelos
por pares y el prompt desde una ficha de puesto.

- **comparar-cvs.html / comparar-cvs.js** (nuevos), cinco pasos:
  1. *Vacante y prompt*: contexto, 3 a 8 categorías que suman 100, seis
     niveles por categoría (Sobresaliente, Excelente, Sólido, Competente, En
     desarrollo, Insuficiente) con rangos que se calculan solos (20 pts:
     19–20, 17–18, 14–16, 11–13, 6–10, 0–5, igual que el ejemplo) e
     instrucciones. Se rellena con una ficha de puesto o en blanco. El prompt
     final se ve y se copia.
  2. *CVs*: PDF (pdf.js), Word (mammoth) o texto. Antes de guardarlos se
     ocultan correo, teléfono, enlaces, edad, domicilio, CURP, RFC, estado
     civil, género y el nombre (primera línea si parece nombre, el que se
     escriba, y dos palabras seguidas del nombre del archivo si también van
     seguidas en el CV). Se guardan como CV-01, CV-02…, sin nombre de archivo.
  3. *Filtro ATS*, sin IA: indispensables y deseables por renglón («a|b»,
     «raíz*»), porcentaje mínimo y número de finalistas (máx. 10). Quien no
     pasa puede pasar a mano con razón escrita.
  4. *Comparación*: cada par de finalistas va a la IA con el prompt; cada
     duelo se repite con el orden invertido y, si las dos vueltas dan
     ganadores distintos, es empate (marcado con ⚠). Gana quien suma 2 o más
     puntos de rúbrica que el otro. Solo con la casilla de consentimiento.
  5. *Reporte*: ranking por duelos ganados (empate = medio), promedio por
     categoría, tabla cara a cara, detalle con citas de cada CV, reporte
     escrito por la IA (no cambia el orden) e impresión. Los finalistas
     pasan a Selección Justa con la vacante convertida en rúbrica.
- **worker-comparar.js** (nuevo): ruta `/comparar-cvs`, tipos `duelo` y
  `reporte`. El CV va entre etiquetas y no puede cerrarlas; la IA lo trata
  como dato. Los puntos se recortan al máximo de cada categoría. **Falta
  engancharla en Cloudflare**, como las otras dos rutas.
- **Cómo se detectó un error al ocultar datos**: en las pruebas el correo
  `fer.castillo@mail.com` quedaba como `fer.⟦nombre⟧@mail.com` porque se
  ocultaba el nombre antes que el correo. Ahora van primero correos,
  enlaces y teléfonos. También, «cv_contador_final.pdf» borraba la palabra
  «contador» del CV; por eso ahora se piden dos palabras seguidas.

Pruebas: `test_comparar_cvs.mjs` (11), con una IA simulada que favorece al
primero en un par para comprobar que la doble vuelta lo vuelve empate.

## 2026-11-20 — Fichas de puesto que rellenan la vacante en Selección Justa

Gael pidió fichas de cada puesto del Excel "Fichas Técnicas 7 Sectores" con lo
que suele pedir cada uno, según la corrida y conocimiento general, para
rellenar automáticamente la vacante en Selección Justa, o llenarla a mano.

- **herramientas/fichas_puestos.py** (nuevo) junta tres capas y escribe
  `data/fichas_puestos.json`:
  - *Panel* (`herramientas/fichas/panel.json`, del Excel): descripción,
    habilidades y certificaciones.
  - *Rúbrica y guías* (`herramientas/fichas/conocimiento_*.py`, propuesta de
    Claude): patrón para reconocer el puesto en los títulos, lo que se suele
    pedir, 5 competencias con descriptores 1/3/5, qué método mide cada una y
    guías de prueba, muestra y entrevista. El script valida que los pesos
    sumen 100 y que cada competencia se mida con el CV y otro método.
  - *Mercado*: vacantes del acervo del 12 de noviembre (52,058, los 9
    sectores juntos) cuyo título coincide. Sueldo (mediana y cuartiles con al
    menos 5 datos), escolaridad, experiencia, idiomas, carreras, temas de las
    descripciones, estados y títulos de ejemplo.
  - Gael eligió que esto **no** corra cada lunes; se vuelve a correr cuando
    se pida.
- **Cómo se detectaron dos sesgos en los conteos** al revisar las fichas:
  - A los choferes les salía "licenciatura 31 %": la descripción de Linde
    dice "líder mundial en gases industriales e ingeniería" y el patrón de la
    Etapa 4 cuenta "ingeniería" suelta. En las fichas solo cuenta "ingeniería
    en…", "ingeniero industrial", etc. **El tablero semanal sigue con el
    patrón viejo**; conviene corregirlo allá también.
  - "Atención al detalle 85 %" en contadores: las habilidades blandas del
    diccionario se infieren del título. En las fichas no se usan (las da el
    panel), y las técnicas se cuentan solo en la descripción.
  - Además, cada descripción distinta cuenta una vez (una empresa que publica
    la misma vacante en 30 ciudades pesaba 30 veces), y "mayor de 18 años,
    experiencia…" ya no se lee como 18 años de experiencia.
- **seleccion.html**, paso 1: banda "¿Cómo armas la vacante?" con sector y
  puesto, resumen de la ficha y dos botones: *Rellenar la vacante con esta
  ficha* y *Llenar a mano desde cero*. Si ya hay calificaciones pide
  confirmar y las borra (con otra rúbrica no se pueden comparar). El
  requisito legal (cédula, licencia federal, patente…) se muestra aparte y no
  se califica. `?ficha=<id>` preselecciona el puesto.
- **fichas-puestos.html** (nuevo): lista por sector con búsqueda y ficha
  completa (`#id`) con botón "Usar en Selección Justa". **fichas.html**
  enlaza cada puesto a su ficha.

Pruebas: `test_fichas_puestos.mjs` (10); `test_seleccion.mjs` (14) sin cambios.

## 2026-11-20 — Asistente de orientación vocacional con IA (Ágora y DIANA)

Gael pidió un asistente que, con el perfil de cada persona, entregue una
narrativa personalizada, un mapa de afinidades, un índice de coherencia, micro
escenarios de futuro y una versión para padres u orientadores. Se acordó que
los números salen de reglas fijas y que la IA solo escribe.

- **agora/orientacion.js** (nuevo): fase 12 de 13 en Ágora y paso de Iniciar
  en DIANA (35 pasos), después del Mapa de carrera.
  - *Mapa de afinidades*: las carreras de la ruta, la carrera de la persona y
    las cuatro primeras del test vocacional (hasta 8). Intereses, aptitudes y
    motivos salen de `cmb_vocacional.envio.afin`; el estilo, del DISC
    (alta 100, media 60, baja 25); el mercado, del monitoreo semanal del
    sector. Afinidad = 60 % test + 40 % estilo.
  - *Índice de coherencia* de la opción principal (ruta principal en Ágora;
    rol objetivo en DIANA): promedio de intereses, aptitudes, motivos, estilo
    y presupuesto frente a la mediana del sector. Con menos de dos
    componentes queda pendiente. Alta ≥ 75, media ≥ 55.
  - *Textos con IA*: solo con la casilla (sin marcar). Se manda el perfil sin
    nombre, correo, teléfono ni tutor; el nombre dentro de textos libres se
    cambia por [nombre]. La versión para la familia se imprime sola.
  - Si la IA no está activa, la fase se completa con el mapa y el índice.
- **test-vocacional.html**: el envío guarda `pts` y `afin` (afinidad por
  carrera y sus tres partes); los resultados viejos se rehacen al abrir. No
  se comparten fuera del expediente.
- **worker-orientacion.js** (nuevo): ruta `/orientacion-vocacional` del worker
  `cv-analisis`. Borra la identidad otra vez, pide JSON y limpia la salida
  (tres escenarios, solo los campos esperados). **Falta engancharla en
  Cloudflare**, igual que `/calificar-candidato`.
- **Apps Script**: fase `orientacion` en Ágora (13) y DIANA (35), pestaña
  "Orientación vocacional" con siete columnas. Publicado como versión 7 de la
  misma implementación.
- Resumen ejecutivo de Ágora y reportes de DIANA (Iniciar y final) incluyen la
  sección.

Pruebas: `test_orientacion.mjs` (9) y las demás suites al día.

## 2026-11-17 — El test vocacional entra al proceso Ágora

- **agora.html**: fase nueva, **Test vocacional** (la 9 de 12), entre Tu
  presupuesto y Ruta profesional. Abre `test-vocacional.html` en marco, como
  el DISC y el FODA (`?en=agora`): sin su encabezado ni su tarjeta de
  compartir, porque lo manda el expediente.
- **test-vocacional.html** guarda su resultado en `cmb_vocacional.envio` y
  avisa a Ágora (`agora-embebido.js`) al terminar, al contestar y al borrar.
  Un test hecho suelto cuenta en el proceso (`adoptarSueltos`), y uno
  terminado antes de este cambio arma su envío la próxima vez que se abre.
- **Ruta profesional**: si la persona no mencionó carreras, propone las del
  test vocacional, y siempre las muestra como referencia.
- **Resumen ejecutivo**: sección "Test vocacional" con la ficha y renglones
  para las observaciones del orientador.
- **Apps Script**: `vocacional` es fase de Ágora (12 en total). Llega a la
  pestaña Test vocacional con el ID del expediente y mueve el avance.
  Publicado como versión nueva de la misma implementación.
- Se corrigió `test_fases_agora`: esperaba 583 vacantes de Finanzas, el dato
  de una corrida vieja; ahora lo lee de `data/sector_finanzas.json`.

Pruebas: `test_vocacional.mjs` (13), `test_proceso_agora.mjs` (22),
`test_fases_agora.mjs` (20).

## 2026-11-17 — Selección Justa: matriz de cuatro métodos

Gael pidió que la selección no dependiera de un solo método sino de los que
plantea el documento "Selección de candidatos sin sesgo", combinados en una
matriz que decida.

- **seleccion.html** ahora tiene seis pasos: vacante y métodos, candidatos,
  CV anónimo, pruebas y entrevista, matriz de decisión y auditoría.
- Cuatro métodos miden a cada candidato: **revisión anónima del CV** (a
  todos; arma la lista corta), **prueba de competencias**, **muestra de
  trabajo** y **entrevista estructurada** (hasta tres evaluadores que se
  promedian). El quinto método del documento, **decisión por rúbrica y
  suma**, es la matriz.
- En el paso 1 la empresa marca qué competencias mide cada método y el peso
  de cada método, antes de ver candidatos. Avisa si una competencia se mide
  con un solo método o con ninguno.
- Cada método da un puntaje sobre 100 (promedio ponderado de las
  competencias que mide); la matriz los suma con sus pesos, recomienda al
  primero, marca empate técnico (menos de 3 puntos) y desacuerdo entre
  métodos (más de 25 puntos), y muestra el detalle por competencia.
  Contratar a alguien distinto del recomendado exige razón escrita y la
  auditoría lo registra.
- La auditoría agrega el promedio de cada método por grupo, para ver en qué
  método se abre una brecha.
- Lo guardado con la versión anterior (`cmb_seleccion_justa_v1`) se conserva:
  pasa como CV anónimo y los otros métodos quedan por calificar. La llave
  nueva es `cmb_seleccion_justa_v2`.
- El documento de investigación tiene una sección nueva, "Matriz de decisión:
  los cuatro métodos juntos", y su enlace al prototipo apunta ya a esta
  página.

Pruebas: `cuentas/pruebas/test_seleccion.mjs` (14).

## 2026-11-12 — Corrida a pedido (jueves), primera con acervo

Gael pidió correr la corrida completa ya, con idiomas, carreras y nivel
educativo calculados sobre todas las vacantes disponibles (ver la entrada de
abajo). Corrió en una sesión interactiva, no en la tarea de los lunes.

- Ventana: 2026-11-06 al 2026-11-12. Adzuna (API) y OCC (navegador de la
  computadora de Gael, el JavaScript sí corrió esta vez). Indeed no disponible.
- Topes de 2,500 en Adzuna: `gestion`, `sales`, `ventas`, `finance`,
  `logistica`. En esos sectores el conteo semanal es un piso.
- Acervo: 72,111 vacantes extraídas, 61,780 usadas tras la Etapa 2. Algunas
  son viejas (Adzuna las sigue listando desde 2022-2024); se usaron todas
  porque así se pidió.
- Total verificadas: 3,210.

| Sector | Verificadas | Adzuna / OCC | Mediana MXN/mes | Acervo usado | Inglés | Carrera más pedida | Licenciatura | Nivel no especificado |
|---|---|---|---|---|---|---|---|---|
| Automotriz | 611 | 594 / 17 | 12,350 | 5,347 | 1.9 % | Carrera técnica (5.6 %) | 10.5 % | 73.9 % |
| Turismo | 151 | 147 / 4 | 12,000 | 5,437 | 6.1 % | Turismo, hotelería y gastronomía (5.4 %) | 6.8 % | 84.1 % |
| Gestión y Administración | 442 | 432 / 10 | 14,000 | 10,998 | 3.5 % | Administración (3.6 %) | 13.8 % | 79.7 % |
| Ventas | 603 | 594 / 9 | 11,737 | 8,116 | 3.1 % | Carrera técnica (1.4 %) | 3.6 % | 79.2 % |
| Finanzas | 520 | 512 / 8 | 14,745 | 9,420 | 2.6 % | Contaduría (21.0 %) | 18.4 % | 72.2 % |
| Logística | 438 | 425 / 13 | 12,500 | 8,160 | 2.4 % | Logística y comercio internacional (2.9 %) | 7.1 % | 76.9 % |
| Legal | 230 | 209 / 21 | 16,000 | 4,923 | 4.6 % | Derecho (10.0 %) | 20.9 % | 73.8 % |
| Metalmecánica | 43 | 39 / 4 | 16,094 | 1,247 | 1.6 % | Carrera técnica (16.9 %) | 12.8 % | 71.9 % |
| TI | 172 | 162 / 10 | 21,000 | 8,132 | 4.7 % | Sistemas, software y TI (2.6 %) | 10.4 % | 87.2 % |

- **No comparable** con lo publicado (2026-10-16): faltan en la serie las
  corridas del 2026-10-26, 2026-11-02 y 2026-11-09 (esta última se hizo pero
  no se publicó y su ventana se traslapa con esta del 2026-11-06 al
  2026-11-09). Solo Automotriz y Turismo tenían verificados previos en
  `datos/` para detectar republicaciones.
- **"No lo especifica" pasa de 70 % en todos los sectores.** Revisadas a mano
  10 descripciones con nivel asignado: las 10 bien (por ejemplo
  "bachillerato o preparatoria concluida, licenciatura deseable" →
  bachillerato). Las que no lo especifican casi nunca llegan a los
  requisitos: Adzuna corta la descripción a ~500 caracteres y la mayoría se
  va en presentar a la empresa. No es un hueco de los patrones; no se cambió
  `NIVELES_EDU`.
- Por la misma razón, inglés sale bajo (2 a 6 %): es un piso.
- Se corrigió un falso positivo de carreras: "arquitecto de software",
  "arquitectura de datos" y similares contaban como la carrera de
  Arquitectura (en TI era la "carrera" más pedida). Ahora solo cuenta la
  carrera.
- `pct_con_habilidades` sigue en 0 (el crudo no trae habilidades
  explícitas), por eso el boletín dice "Cobertura: dato pendiente", igual que
  en ediciones anteriores.
- Boletín: `boletines/newsletter-2026-11-12` con aviso de que no es
  comparable.

## 2026-11-12 — Idiomas, carreras y nivel educativo desde todas las vacantes vigentes

Con solo las vacantes de la semana (y solo las de Adzuna traen descripción)
había pocas descripciones por sector. Gael pidió usar todas las vacantes
disponibles para esas tres cosas, sin mover lo demás.

- **Etapa 1** hace una segunda extracción de Adzuna, el **acervo**: los mismos
  términos sin `max_days_old` (todas las vacantes vigentes), hasta 100 páginas
  de 50 por término. Es lo más que pagina la API: a partir de la página ~100
  repite la misma página, así que en los términos grandes (ventas, gestión,
  finanzas, logística, TI) el acervo es una parte de lo vigente, no todo.
- El acervo pasa por la Etapa 2 sin `--prev-verified`; se usan sus
  verificadas **y** sus pendientes (empresa todavía no revisada): para saber
  qué piden las vacantes no hace falta haber verificado la empresa. Quedan
  fuera duplicados y empresas sin nombre.
- **etapa4_sector_json.py `--acervo`**: si se pasa, idiomas, carreras y nivel
  educativo salen del acervo; vacantes, salarios, empresas, habilidades,
  estados, evolución y boletín siguen siendo de la semana (comparables).
  Campo nuevo `base_descripciones` (`origen`: acervo o semana, vacantes, con
  descripción).
- **comparativo.html** dice de dónde salen esas cifras en las dos tarjetas.
- Adzuna da solo los primeros ~500 caracteres de la descripción: lo que la
  vacante pide más abajo no se alcanza a contar. Los porcentajes son un piso.
- El acervo no se guarda en el repo (decenas de MB por semana).
- La tarea programada de los lunes ya lo hace (~1.5 a 2 horas más de
  extracción).

## 2026-11-12 — Segmentación por nivel educativo en el comparativo

- **etapa4_sector_json.py** (las dos copias) clasifica cada vacante con
  descripción en un nivel: secundaria, bachillerato o preparatoria, técnico
  o TSU, licenciatura o ingeniería, posgrado, o "no lo especifica". Lee solo
  la descripción (el título no lo dice). Si menciona varios niveles cuenta el
  **más bajo**, porque es el mínimo que se pide ("bachillerato, deseable
  licenciatura" = bachillerato). Los patrones están en `NIVELES_EDU`.
- Por nivel guarda vacantes, % sobre `vacantes_con_descripcion`, salario
  mediano (solo con 5 o más salarios, `MIN_SALARIOS_NIVEL`) y sus idiomas y
  carreras. Campo nuevo `nivel_educativo`; null sin descripciones.
- **comparativo.html**: tarjeta "Nivel educativo que piden las vacantes"
  (sector × nivel en % y salario mediano por nivel) y, en la tarjeta de
  idiomas y carreras, un selector de nivel que cambia la tabla de idiomas,
  el nivel de inglés y las carreras por sector. Con menos de 10 vacantes en
  un nivel el dato se marca como poco firme. Mientras ninguna corrida traiga
  descripciones, dice "dato pendiente" y el selector no aparece.
- La tarea programada de la corrida semanal revisa el nivel en 10
  descripciones, avisa si "no lo especifica" pasa de 70% y lo incluye en el
  reporte. Primera corrida con el dato: 2026-11-16, si el script nuevo ya
  está en GitHub.

Es una heurística por palabras: una prestación tipo "te apoyamos a terminar
tu preparatoria" se contaría como bachillerato. Por eso la revisión a mano.
Pruebas: `cuentas/pruebas/test_nivel_educativo.mjs` (7).

## 2026-11-10 — Test vocacional propio

Antes, al alumno se le mandaba a dos tests externos (el de orientación de la
UANL y el cuestionario de The Guardian) y después pasaba a mano su resultado
al formato del orientador. Ahora el Club tiene su propio test:
**test-vocacional.html**, herramienta suelta (no es fase de Ágora ni DIANA).

- 78 frases propias del Club en tres partes: intereses (8 áreas × 5),
  aptitudes autoevaluadas (10 × 2) y lo que te motiva (los seis tipos de
  Holland × 3). No se copiaron reactivos de los tests externos: solo se tomó
  el formato.
- El resultado llena los campos del formato: **Aplicación** (fecha y versión
  del test), **Habilidades**, **Aptitudes**, **Áreas de preferencia**,
  **Carreras derivadas** (de `agora/carreras.js`; la tabla `PERFIL_CARRERA`
  le da a cada carrera sus áreas y motivos), **Sugerencias** (automáticas) y
  **Observaciones** (las escribe el orientador en la hoja).
- Afinidad = 55% interés en las áreas de la carrera + 20% aptitudes que esas
  áreas piden + 25% motivos de la carrera. Si se cambian preguntas o pesos,
  hay que subir `VERSION`.
- Avance guardado en el navegador (`cmb_vocacional`). Si la persona contesta
  todo igual, el resultado lo avisa.
- **Compartir**: misma tarjeta de `compartir-club.js` (tipo `vocacional`,
  casilla sin marcar). El Apps Script de autoconocimiento tiene la pestaña
  nueva **Test vocacional**; reenviar la misma aplicación actualiza su fila y
  nunca toca la columna Observaciones.
- index.html enlaza el test en la barra de arriba.

Pruebas: `cuentas/pruebas/test_vocacional.mjs` (10).

## 2026-11-10 — Idiomas y carreras más solicitados en las vacantes

- **Etapa 1** (tarea programada) guarda ahora la columna `descripcion`: la
  descripción de la vacante que da la API de Adzuna, sin HTML. OCC e Indeed
  la dejan vacía (solo dan el título).
- **etapa4_sector_json.py** (en `herramientas/` y su copia en la raíz) cuenta
  en título + descripción los idiomas (con nivel de inglés cuando se dice) y
  19 grupos de carreras. Los porcentajes son sobre
  `vacantes_con_descripcion`. Sin descripciones, `idiomas` y `carreras` quedan
  en `null`: con solo títulos salían por debajo de 1% y engañaban.
- **comparativo.html**: tarjeta "Idiomas y carreras que piden las vacantes"
  (tabla sector × idioma y las 6 carreras más pedidas por sector). Muestra
  "dato pendiente" hasta la primera corrida con descripciones.

## 2026-11-05 — Selección Justa y rastreo de convocatorias

- **seleccion.html**: prototipo de selección sin sesgo (rúbrica por
  competencias, CV sin identidad, regla de los 4/5, prueba de nombres
  cambiados). La IA es opcional, por la ruta `/calificar-candidato` del worker
  (`worker-calificar.js`); si no está activa, se califica a mano.
- **convocatorias.html** + `cuentas/apps-script-convocatorias.gs`: tablero de
  convocatorias de fondeo con clave de equipo, guardado en una hoja de Google.
  La clave (`CLAVE_EQUIPO`) vive solo en las propiedades del script.
  Instalado el 2026-11-10: proyecto "Rastreo de convocatorias del Club"
  publicado como aplicación web (ejecuta como la cuenta del Club, acceso
  cualquiera; sin la clave no lee ni escribe), y su URL ya está en
  `URL_RASTREO`. La hoja "Rastreo de convocatorias (uso interno)" tiene sus
  pestañas Léeme, Convocatorias, Fuentes y Canales.

Pruebas: `test_seleccion.mjs` (9) y `test_convocatorias.mjs` (8).

## 2026-11-02 — Perfil DISC y FODA también como herramientas sueltas

Gael pidió que el DISC de Ágora y el FODA se puedan usar solos desde la página
principal, pero que lo hecho cuente si después se hace Ágora o DIANA. Esto
revierte, solo para estas dos, la decisión de octubre de quitar las
herramientas sueltas de la barra (más abajo).

- **index.html** vuelve a enlazar *Perfil DISC* (`disc-agora.html`, el
  cuestionario que usan los procesos) y *Análisis FODA*. La versión corta de
  24 bloques (`disc.html`) no se enlaza desde ahí: su resultado no cuenta en
  los procesos.
- **foda.html suelto** ahora tiene su botón *Completar mi FODA* (antes solo
  existía dentro del proceso). Deja la marca `cmb_foda_completo` y ofrece
  seguir con Ágora o DIANA. Sin tocar el botón, un FODA a medias sigue "En
  curso" en el proceso.
- **disc-agora.html suelto**, al mostrar el resultado, ofrece seguir con Ágora,
  DIANA o el FODA.
- **proceso.js, `adoptarSueltos`**: al abrir agora.html o diana.html toma el
  DISC (`cmb_disc`, instrumento Ágora) y el FODA completado sueltos, los da por
  hechos y los deja pendientes de envío. Llegan al expediente solo con la
  casilla aceptada y la Información inicial completa, una sola vez (si se
  vuelve a contestar el DISC, se manda el resultado nuevo).

Todo vive en el navegador de la persona: si hace el DISC en la computadora y
el proceso en el teléfono, no se cruzan. Pruebas: `cuentas/pruebas/test_sueltos.mjs` (6);
se actualizaron test_foda y test_proceso_agora, que comprobaban lo contrario.

## 2026-10-30 — Proceso DIANA completo: Alinear, Nutrir y Acompañar

Segundo bloque de DIANA: los 20 pasos que faltaban. Los 34 tienen herramienta.
Siguen las elecciones de Gael: mismas herramientas para Ágora y DIANA, la
revisión del mentor en la página, y para eventos, comunidades,
certificaciones y preguntas de entrevista solo guía y captura (sin listas
armadas). Todos los pasos de estas tres fases se revisan con el mentor, salvo
*Crea tu CV* y los reportes de fase, como dice la hoja.

**Alinear** (`agora/diana-alinear.js`).
- *Brechas frente a las vacantes*: compara su perfil (información inicial, el
  CV del constructor de este navegador o el texto que pegue) con las vacantes
  del monitoreo de su industria y muestra las diez que más se le parecen, con
  lo que ya tiene y lo que le falta; marca las que le interesan y concluye.
  Si su industria no está en el monitoreo, anota a mano las que revisó.
- *Brechas de competencias*: hasta cinco técnicas y cinco no técnicas, de lo
  que más piden las vacantes y de lo que su estilo ejercita menos.
- *Crea tu CV*: abre el constructor (`cv-builder.html?desde=diana`) con su
  industria, su rol y su propuesta de valor en los campos vacíos; revisa
  apartado por apartado lo que el constructor tiene, la alineación con su
  perfil en plataformas profesionales y pide el PDF. El constructor anota la
  fecha cuando se abre la impresión (`cmb_cv_pdf`).
- *Guía de entrevista*: temas que salen de su formación, sus brechas y su
  estilo; método STAR; las preguntas y respuestas las escribe ella (3 técnicas,
  3 no técnicas y 2 para el entrevistador).
- *Presentación efectiva*: introducción, elevator speech (cuenta palabras y
  segundos), experiencia y por qué el rol, con pistas de lo que ya hizo.
- *Ajuste de expectativas*: salario (comparado con el del monitoreo), plazo,
  nivel, modalidad, preocupaciones y confianza antes y después de la mentoría.

**Nutrir** (`agora/diana-nutrir.js`).
- *Selección de cursos*: prioriza (alta, media, baja, no por ahora) los cursos
  que cierran sus brechas, del catálogo del Club y de los que anotó; para las
  brechas no técnicas busca en todo el catálogo. Nunca cursos externos.
- *Aprender a aprender*: 10 preguntas propias (visual, auditivo, lectura y
  escritura, práctico) y 10 recomendaciones: 5 de su preferencia y 5 que le
  sirven a todos (practicar recordando, repaso espaciado…). Se presenta como
  preferencia, no como etiqueta.
- *Certificaciones*: qué es una certificación de competencia (CONOCER), de la
  industria, una microcredencial y una constancia, cómo encontrarlas; su lista.
- *Comunidades de aprendizaje*: qué son y dónde buscarlas; su lista con
  requisitos para unirse.
- *Plan de entrenamiento*: lo arma con su mentor agregando lo elegido antes,
  con fecha, horas por semana y cómo sabrá que lo logró.

**Acompañar** (`agora/diana-acompanar.js`).
- *Contacto con la industria*: cómo hacer contactos antes, durante y después
  de una feria; las empresas que más publican en su industria y dónde
  aparecen las vacantes (monitoreo); su lista con al menos una plataforma.
- *Investiga tu industria*: seis puntos guiados (cultura, valores,
  desarrollo, casos de éxito, retos, empresas), fuentes y preguntas para un
  asistente de IA con su rol y su industria.
- *Inscripción a comunidades*: arranca con las de Nutrir; estado, requisitos
  y qué va a aportar.
- *La resiliencia*: 12 frases en seis dimensiones; nivel y sugerencias para
  las más bajas. No es un instrumento clínico; si sale bajo, invita a
  platicarlo con su mentor o alguien de confianza.
- *Plan 30-60-90 del nuevo trabajo*: aprender, contribuir y proponer, con
  sugerencias que agrega o escribe.
- *Mentoría final*: fortalezas, áreas, recomendaciones y siguiente paso con
  las palabras del mentor; avisa qué pasos siguen esperando al mentor.
- *Reporte final*: junta lo principal de las cinco fases y todas las
  revisiones del mentor; pide los cuatro reportes de fase y los pasos de
  Acompañar.

Los renglones de captura (certificaciones, comunidades, eventos, plan) usan un
mismo componente, `FASES_AGORA.filas`. El Apps Script tiene una pestaña por
cada paso nuevo (hay que publicarlo como versión nueva y correr
`revisarPestanas`). Pruebas: `cuentas/pruebas/test_diana.mjs` (24).

## 2026-10-29 — Proceso DIANA: Descubrir e Iniciar

Gael compartió la hoja completa de DIANA (herramientas Agora y DIana v2) y
pidió hacerlo todo, integrando lo que ya existe. Eligió: dos procesos con las
mismas herramientas (Ágora para secundaria y bachillerato, DIANA para
universidad y egresados); la revisión del mentor en la página con nombre y
fecha; para las listas (eventos, comunidades, certificaciones, preguntas de
entrevista) solo guía y área de captura, sin listas armadas; y entregar por
fases. Este es el primer bloque: Descubrir e Iniciar. Alinear, Nutrir y
Acompañar ya aparecen en la ruta como "Próximamente".

**Motor compartido.** El código de agora.html pasó a `proceso.js` y
`proceso.css`; cada página solo define `window.PROCESO` (pasos, fases,
unidad). Las herramientas guardan en la misma llave del navegador, así que lo
que se hizo en Ágora (información, DISC, FODA, estilo…) cuenta en DIANA y al
revés. Una herramienta puede pedir más en un proceso: Crecimiento personal en
DIANA exige valores, intereses y motivaciones y, si se completó en Ágora sin
ellos, aparece "En curso".

**Revisión del mentor.** Los pasos marcados `mentor` traen un recuadro para
anotar que se revisó con el mentor (nombre, fecha, comentarios). El paso se
puede completar antes y queda "Falta mentor" en la ruta. Llega a la hoja en
las columnas *Mentor*, *Revisión del mentor* y *Comentarios del mentor*, y el
expediente lista los *Pendientes de mentor*. En Descubrir e Iniciar solo lo
pide Escenarios de vida ("área de captura para usuario y mentor"); casi todo
Alinear, Nutrir y Acompañar lo pide.

**Herramientas nuevas (Iniciar).**
- *Mapa de carrera*: lo que ya trae (estudios, experiencia, estilo) frente a
  los roles de su industria: los puestos del panel de expertos (fichas.html)
  y las categorías de puesto del monitoreo, con afinidad de estilo y vacantes.
  Elige rol objetivo y escribe qué la acerca y qué le falta.
- *Tendencias de la industria*: la "investigación automática" es el monitoreo
  del Club (vacantes por semana, habilidades, salario, empresas, estados,
  boletín). Marca las tendencias que le importan y qué hará. Si su industria
  no está en el monitoreo, preguntas guía y captura.
- *Plan de formación*: lista inicial no priorizada con las habilidades que
  piden las vacantes, las que su estilo ejercita menos y los cursos del
  catálogo del Club (nunca externos), más los suyos.
- *Marca personal y profesional*: expectativas, características personales y
  profesionales a desarrollar, y su propuesta de valor en una frase.
- El *Plan 30-60-90* sugiere con el rol, la formación y la marca.
- *Reporte de Descubrir* y *Resumen de Iniciar*: la misma herramienta de
  reportes de Ágora, ahora configurable por secciones, con tabla de
  revisiones del mentor.

**Otros.** `afinidad-estilo.js` saca de index.html la tabla puesto → estilo
para que la use también el Mapa de carrera. index.html enlaza los dos
procesos; al completar la Información inicial, si la etapa no corresponde al
proceso, se sugiere el otro. disc.html recupera la opción de compartir con el
Club (la versión del repositorio no la traía).

**Hoja.** Pestañas sin el prefijo "Ágora · " (las comparten los dos
procesos; `revisarPestanas` renombra las de antes), *Expediente DIANA* y las
pestañas de las herramientas de DIANA.

**Pruebas.** `test_diana.mjs` (12) reemplaza al de la primera versión de
DIANA. Se perdieron en el entorno de trabajo `test_agora.mjs` (puntuación del
cuestionario de Ágora e informe.html) y `test_apps_script_autoconocimiento.mjs`,
que nunca llegaron al repositorio; lo esencial de ambos está cubierto en
`test_proceso_agora.mjs` (la puntuación del DISC de Ágora y el DISC/FODA en
la hoja).

## 2026-10-28 — Cambios pedidos por Gael: presupuesto, cuestionarios para papás y textos

- **DISC, "Qué te conviene reforzar".** Va directo a los cursos: "Puedes
  reforzar con algunos de los siguientes cursos que se encuentran en nuestro
  catálogo". Se quitaron la nota y las etiquetas de habilidades; si el
  catálogo no tiene curso, lo dice nombrando las habilidades.
- **FODA.** Debilidades: "¿Qué te cuesta trabajo hacer, evades e incluso
  prefieres que los demás lo hagan por ti?". Amenazas: "Aquello externo que
  puede afectar tu presente, la forma en la que estás o vives" (Gael la
  escribió en primera persona; se pasó a "tú" como los otros tres cuadros).
  Al completar el FODA aparece ahí mismo un botón **Seguir**, y la página sube
  al aviso de "Fase completa".
- **DISC, sección c (factores de aprendizaje).** Cada una de las 28 palabras
  muestra qué significa al pasar el mouse o al tocarla. Las definiciones son
  del Club, por revisar con Ágora.
- **Nueva fase 8, Tu presupuesto** (archivo `agora/fase7b-presupuesto.js`),
  entre Escenarios de vida y Ruta profesional: el proceso pasa a 11 fases. La
  persona calcula un mes de su vida independiente en 12 rubros. En la Ruta
  profesional se contrasta con los sueldos del sector de la ruta elegida
  (25% más bajo y mediana del monitoreo) y sale una **estrategia de vida**:
  empleabilidad, empleabilidad con crecimiento, o emprendimiento en servicios
  mediante outsourcing. El reporte la muestra en su sección 10.
- **Reporte.** Sección "Para el Orientador/Mentor DIANA"; frase final
  cambiada por la de Ágora Educación Internacional (proceso Ágora OV 4x4,
  Modelo DISC de dominio público).
- **Cuestionarios para papás** (modelo de bachillerato): OV1 después del
  FODA, OV2 después del DISC y el tercero después de la Ruta profesional. Se
  ofrecen al terminar esa fase solo a quien está en secundaria o bachillerato:
  abrir el formulario o mandarlo por correo al tutor. También aparecen en el
  Resumen ejecutivo.
- **Información inicial.** Nueva pregunta obligatoria, "¿En qué etapa
  estás?" (Secundaria o bachillerato / Universidad / Ya egresé), que llega a
  la hoja como columna **Etapa** en el expediente para segmentar. En "Lo que
  te interesa" se agregaron **Negocios** (cuenta para las carreras del área
  de negocios en la Ruta) y **No lo sé aún** (no se combina con otros).

Apps Script: pestaña nueva *Ágora · Presupuesto*; en *Ruta profesional*,
columnas *Costo de vida vs salario* y *Estrategia de vida*; *Etapa* en
información inicial y expediente. Como las pestañas ya existían, `pestana()`
ahora agrega al final las columnas que falten, para que esos datos no se
pierdan.

Pruebas: 22 en `test_proceso_agora.mjs` y 20 en `test_fases_agora.mjs`. Todas
las suites pasan.

## 2026-10-28 — Expediente activado: Apps Script publicado

Se publicó el Apps Script en la hoja interna desde la cuenta del Club
(soportetimentesbrillantes@gmail.com), con el navegador de la app y la
autorización de permisos hecha por Gael. Proyecto "Expediente Ágora y
autoconocimiento"; implementación "Expediente del proceso Ágora", versión 1,
aplicación web, ejecuta como la cuenta del Club, acceso "Cualquiera".
`revisarPestanas` creó las 12 pestañas. Comprobado: el URL contesta a GET y
rechaza una fase sin expediente ("falta información inicial") sin escribir
nada.

`compartir-club.js` ya trae la URL (`URL_CLUB`), así que desde hoy lo que la
persona acepta mandar llega a la hoja. Para que ninguna prueba escriba datos
inventados en la hoja real, en localhost/127.0.0.1 la URL no se usa (las
pruebas siguen usando su servidor falso).

Cambio menor en el script: `revisarPestanas` es la primera función del archivo
(y `encabezadosFase` pasó a ser la tabla `ENCABEZADOS_FASE`), porque el editor
de Apps Script elige la primera al abrir y su selector no respondía en el
navegador de la app. Mismo comportamiento.

Lo de "Próximamente" en las fases 4 a 10 que vio Gael era caché: el sitio en
vivo ya carga las siete fases.

## 2026-10-26 — Proceso Ágora: fases 4 a 10, el proceso completo

Gael pidió hacer de una vez todas las fases que faltaban para revisarlas
juntas. Cada una es un archivo en `agora/` (`fase4-estilo.js` …
`fase10-resumen.js`) que se registra en `window.FASES_AGORA` y usa las piezas
comunes que le da `agora.html` (objeto `AG`: leer las fases anteriores,
guardar, completar, avisar qué falta, mandar al expediente). Ninguna escribe en
el navegador ni manda nada por su cuenta. Ninguna pide un cuestionario nuevo:
se arman con lo que la persona ya contestó y lo dicen.

- **4 Estilo de trabajo.** Orientación frente a la tarea con los cuadrantes de
  la presentación de Ágora (D tareas, I ideas, S procesos, C información) y
  las descripciones de Ágora de su estilo. La persona marca solo lo que le
  describe (mínimo 3) y lo cuenta con un ejemplo.
- **5 Forma de relacionamiento.** Recomendaciones de Ágora para relacionarse:
  lo que le funciona y lo que no, su papel real en un equipo (el de su perfil
  se sugiere) y con qué estilo le cuesta más trabajar.
- **6 Crecimiento personal.** Frente a frente lo que espera desarrollar y lo
  que su perfil sugiere (áreas de crecimiento de Ágora y debilidades de su
  FODA); marca coincidencias y pide una primera prioridad. Cursos solo del
  catálogo del Club.
- **7 Escenarios de vida.** 5, 10 y 15 años (Construcción, Consolidación,
  Expansión, como el informe de ejemplo) en cuatro áreas, con una propuesta
  armada con sus datos que puede usar o cambiar. Mínimo dos áreas por
  horizonte.
- **8 Ruta profesional.** Mapa con las carreras que considera (prellenado con
  lo que escribió en la fase 1) y afines: afinidad con su estilo (alta, media,
  baja), si está en un sector que marcó y lo que el monitoreo del Club ve en
  el sector relacionado. Ella elige ruta principal y explica por qué. La lista
  de carreras (`agora/carreras.js`, 55) y sus estilos afines son **de trabajo,
  por revisar con Ágora**.
- **9 Plan de acción 30-60-90.** Acciones de educación, experiencia y conexión
  sugeridas desde las fases anteriores (siguiente paso del FODA, prioridad,
  ruta, habilidad que más pide el sector, curso del catálogo) más las suyas.
  Mínimo una por plazo.
- **10 Resumen ejecutivo.** El documento ejecutivo integral con la estructura
  del ejemplo de Ágora, solo con lo que se sostiene; lo que falta sale como
  pendiente y "Principal reto" y "Conclusiones" quedan con renglones para el
  orientador. Se imprime o guarda como PDF (solo el documento). "Terminar mi
  proceso" se habilita con las nueve fases completas.

**Envío a madre, padre o tutor (fases 6 y 10).** La página no manda correos.
La persona lo manda desde su propio correo (se abre con el mensaje listo), y
el orientador desde la hoja: menú **Proceso Ágora → Mandar resultados al tutor
(fila seleccionada)** en *Expediente Ágora*, que confirma antes, no manda a un
menor sin autorización del tutor y anota la fecha. Así el URL público sigue sin
poder hacer nada más que escribir, y no se puede usar para mandar correos a
terceros.

**Apps Script.** Una pestaña por fase (`Ágora · Estilo de trabajo` …
`Ágora · Resumen`) con el ID del expediente; solo se aceptan columnas
conocidas. El expediente suma *Proceso terminado* y *Resultados enviados al
tutor*. `revisarPestanas` crea todas.

**Detalles.** En teléfono el mapa de carreras se lee como tarjetas; las
tablas anchas se desplazan dentro de su caja en vez de sacar la página de la
pantalla. Al imprimir el reporte, carta a dos columnas y la sección del
orientador en hoja aparte.

Pruebas nuevas: `cuentas/pruebas/test_fases_agora.mjs`, 15 (11 de la página,
incluido el proceso completo de punta a punta, y 4 del Apps Script con el
correo al tutor). Todas las suites pasan.

## 2026-10-26 — Proceso Ágora: fases 2 (Perfil DISC) y 3 (Análisis FODA)

Gael aprobó la fase 1 y pidió seguir. Las fases 2 y 3 son herramientas que ya
existían, así que se pasaron juntas.

**Cómo entran al proceso.** `agora.html` abre `disc-agora.html` y `foda.html`
dentro de un marco, con `?en=agora`. Son las mismas páginas que funcionan
solas: con ese parámetro, `agora-embebido.js` esconde su encabezado, sus
enlaces a otras herramientas y su tarjeta de "Compartir con el Club" (en el
proceso, lo que llega al Club es el expediente de Ágora), y le avisa a
`agora.html` su alto, cuándo hay avance, cuándo se termina y cuándo se borra.
Así hay un solo código por herramienta y lo probado antes sigue valiendo.
Los enlaces entre herramientas (por ejemplo "Seguir con mi FODA") abren la
fase correspondiente en vez de salir del proceso.

**Perfil DISC.** Se usa el cuestionario de Ágora (5 secciones), no la versión
de 24 bloques, que en el proceso ya no se ofrece. La fase queda completa al
ver el resultado. Siguen pendientes de confirmar con Ágora los tres supuestos
de la clave (secciones a, c y d).

**Análisis FODA.** La fase queda completa con al menos una idea en cada uno de
los cuatro cuadros, con el botón "Completar mi FODA"; si falta algo, dice qué
cuadro. El nombre se toma de la fase 1. Borrar el FODA regresa la fase a
pendiente.

**Expediente.** Con la casilla aceptada, el DISC y el FODA se escriben en sus
pestañas de siempre (DISC, FODA) con el **mismo ID** del expediente, y el
expediente suma la fase. Ninguna fase se manda antes de completar la
información inicial (ahí están la edad y la autorización del tutor): se
guardan como pendientes y se mandan al completar la fase 1. El Apps Script
también lo revisa y rechaza una fase sin expediente.

**Otros cambios.** `agora.html#disc` abre directo esa fase. Las notas de
afinidad de las vacantes en la página principal ahora llevan ahí, en vez de a
`disc.html`. Al reabrir el proceso se abre la primera fase sin terminar.

Pruebas: `test_proceso_agora.mjs` pasa de 12 a 18 (las fases dentro del marco,
el envío pendiente, el FODA incompleto, las páginas sueltas sin cambios y el
Apps Script de DISC y FODA). `test_disc.mjs` revisa el enlace nuevo de la
afinidad. Todas las suites pasan.

## 2026-10-26 — Nueva página: Tu proceso Ágora (fase 1, Información inicial)

Gael compartió el documento "herramientas Ágora y DIANA" con los dos procesos
de orientación. Pidió sacar las herramientas sueltas de la página principal y
reunirlas en una sola página, por fases y mostrando el avance, construyendo una
herramienta a la vez para darle el visto bueno, y que el expediente de cada
persona se guarde en la hoja interna del Club.

Primero se construyó como proceso DIANA (Descubrir, Iniciar, 14 pasos). Gael
aclaró que el proceso es **Ágora**: la página se renombró de `diana.html` a
`agora.html` y la ruta pasó a las 10 fases de la hoja "Proceso Agora". DIANA y
su fase Alinear no se trabajan por ahora. Nada de DIANA se llegó a publicar.

**`agora.html`.** A la izquierda, la ruta: avance general (fases completas de
10) y las 10 fases con su estado (Completo, En curso, Pendiente,
Próximamente). En teléfono la lista se pliega para que la herramienta quede a
la vista. A la derecha, la herramienta de la fase abierta. Solo se pueden abrir
las que ya están construidas; hoy es una. El documento repite el número 8
(Crecimiento personal y Ruta profesional); aquí se numeran del 1 al 10 en el
orden en que aparecen. El avance se guarda en el navegador (`cmb_agora`) con
cada cambio.

**Fase 1 — Información inicial.** Datos personales, estudios actuales,
experiencia (empleo, prácticas, servicio social, voluntariado, proyecto
escolar, negocio propio), cursos y certificaciones, idiomas y sectores de
interés. Condición de cumplimiento del documento: "información personal
completa". El botón no da la fase por completa con huecos: lista qué falta y
marca los campos. Experiencia y cursos aceptan "todavía no tengo", porque a un
estudiante no se le puede exigir lo que no tiene.

**Menores de edad.** Ágora envía a los padres por correo los resultados de
Crecimiento personal y el reporte final. Si la edad es menor de 18 se piden
nombre y correo de la madre, padre o tutor, y para guardar el expediente hace
falta además que esa persona esté de acuerdo. El Apps Script lo vuelve a
revisar y rechaza al menor sin esa autorización. El envío a los padres se
construye con las fases 6 y 10.

**Expediente.** Al inicio hay una casilla, sin marcar, para que el Club guarde
el expediente. Con ella, cada fase completa se envía (`tipo: "agora"`) y el
Apps Script escribe dos pestañas nuevas en la hoja interna: **Expediente
Ágora**, una fila por persona con avance y fases completas (el tablero del
orientador), y **Ágora · Información inicial**, con los datos de la fase. Sin
la casilla, nada sale del navegador. Mientras el script no esté publicado, la
página funciona igual y no envía.

**La página principal** ya no enlaza DISC, FODA e informe en la barra de
arriba: ahora hay un solo enlace, "Tu proceso Ágora". `disc.html`, `foda.html`,
`informe.html` y `disc-agora.html` siguen existiendo hasta que cada uno se pase
a Ágora como su fase. La nota de afinidad de las vacantes todavía manda a
`disc.html`; cambia cuando el DISC sea la fase 2.

Aviso de privacidad: se agregó un párrafo sobre el expediente Ágora, los
menores y el envío de resultados a los padres. Igual que el anterior, conviene
que lo revise quien lleve lo legal.

Pruebas nuevas: `cuentas/pruebas/test_proceso_agora.mjs`, 12 (9 de la página y
3 del Apps Script). Las demás suites siguen en verde.

## 2026-10-16 — Corrida de la semana del 9 al 16 de octubre, con boletín

Primera corrida desde el 2026-09-14. Las cuatro semanas intermedias no tienen
datos: faltaban las credenciales de Adzuna y la tarea programada se detenía al
inicio (correctamente). Gael pegó las claves el 2026-10-16, pero en un Google Doc
nuevo en "Mi unidad" en vez de en el `.md` de la carpeta raíz. Se movió a la
carpeta raíz y la tarea semanal ahora apunta a ese Doc (id
`1v9jxdr-MvRROC3xNEk6wEMef4CHLQk0v7eVsp5rJInw`). Las llaves nunca se escribieron
en el chat, en el repositorio ni en los archivos de la corrida.

**Resultado:** 3,252 vacantes verificadas en los 9 sectores, de 22,923
entregadas por la Etapa 1 (Adzuna 22,232 · OCC 691 · Indeed 0).

| Sector | Verificadas | Antes (09-14) | Mediana mensual |
|---|---|---|---|
| Ventas | 723 | 324 | $11,500 |
| Finanzas | 583 | 227 | $15,000 |
| Automotriz | 513 | 234 | $13,000 |
| Gestión y Administración | 487 | 130 | $14,000 |
| Logística | 406 | 189 | $13,000 |
| Legal | 229 | 157 | $19,080 |
| TI | 165 | 72 | $17,000 |
| Turismo | 124 | 268 | $12,825 |
| Metalmecánica | 22 | 132 | $17,500 |

**No se puede comparar con el 2026-09-14, y eso quedó escrito en todos lados**
(control de cada sector, `meta.nota_corrida`, boletín, índice de boletines):

- Ventana fija de 7 días (2026-10-09 → 2026-10-16), Adzuna con `max_days_old=7`
  y hasta 50 páginas por término. No se sabe con qué profundidad se extrajo el
  09-14: en Drive sus crudos quedaron truncados a 600 filas.
- Metalmecánica y TI no tienen lista de empresas confiables en Drive, así que
  solo cuentan las empresas del maestro. Metalmecánica cae de 132 a 22 por eso,
  no por el mercado.
- Las listas de confiables de Automotriz, Logística y Legal tienen comas sin
  comillas y `pandas` no las podía leer. Se usó solo la primera columna (el
  nombre), que es la única que el script necesita. Hay que limpiar esos CSV en
  Drive.
- Los diccionarios de categorías y habilidades de Finanzas, Logística, Legal,
  Metalmecánica y TI no existían en ningún lado: el 09-14 se usaron unos que
  nunca se guardaron. Se reconstruyeron con los nombres exactos que publicó esa
  corrida (para que las categorías se llamen igual) y las palabras clave se
  escribieron de nuevo. La inferencia por categoría (`por_categoria`) se sacó de
  las vacantes que publicó el 09-14. Ahora están en `herramientas/` y en
  "05 Scripts pipeline" de Drive.
- Indeed: no hay conector en la sesión. 0 vacantes.

**Arreglo de paso: la mediana de TI del sitio estaba mal.** Lo publicado el 09-14
decía 141,000 MXN al mes. Con esta corrida es 17,000.

**OCC desde el navegador integrado de la app en la Mac de Gael.** Funciona igual
que Chrome: `fetch()` del mismo origen más `DOMParser`. Dos cosas nuevas: el
javascript corta a los 45 segundos (se lanza en segundo plano y se consulta
después), y para sacar los datos conviene devolver un JSON grande de una vez,
porque la herramienta lo guarda en un archivo legible desde el sandbox.

**Dónde quedaron los crudos.** Pesan 6 MB y por el conector de Drive se truncan
(eso pasó el 09-14). Se guardaron comprimidos en `datos/crudos/` del repositorio,
junto con los verificados en `datos/`. En Drive quedaron los controles de cada
sector y los diccionarios.

**Boletín.** Se generó con dos cambios al generador:

1. "Categoría top" y el hallazgo ya no cuentan "Otro". Es lo que el diccionario
   no supo clasificar, no una categoría del mercado. El primer borrador decía
   "en Legal una sola categoría concentra 78%", y era "Otro".
2. El hallazgo deja fuera sectores con menos de 50 vacantes, o con más de la
   mitad sin clasificar. La concentración de una categoría mide el diccionario
   si el diccionario no clasificó casi nada.

También tiene una opción nueva `--aviso-metodo`, que imprime arriba un aviso
para el lector cuando las cifras no se pueden comparar con otras ediciones.

**Pendiente para que esto corra solo:** la tarea `actualizar-dashboard-web` (en
la nube, lunes 9:03) busca los crudos en Drive, y desde esta corrida ya no
están ahí. Ver la propuesta en el reporte de la corrida.

## 2026-10-15 — DISC y FODA se pueden compartir con el Club, a una hoja interna

Pedido de Gael: "que los datos del llenado de DISC y FODA se guarden en un
excel para uso interno". Hasta hoy las tres páginas prometían que nada salía
del navegador, así que guardar implicaba pedir permiso. Gael eligió casilla
para aceptar, sin marcar, y una hoja nueva solo para esto.

**Cómo quedó.** Al final del DISC (las dos versiones) y del FODA hay una
tarjeta "Compartir con el Club (opcional)" con nombre, correo, la casilla
"Acepto compartir estos datos con el Club…" y el botón "Enviar al Club". Solo
se envía si la casilla está marcada y se toca el botón; terminar el
cuestionario o escribir en el FODA no manda nada, y hay una prueba para cada
caso. La tarjeta dice qué se manda, que no se comparte con empresas, que la
herramienta sirve igual sin compartir y a qué correo pedir el borrado.

Lo recibe un Apps Script nuevo (`cuentas/apps-script-autoconocimiento.gs`)
ligado a la hoja [Autoconocimiento DISC y FODA (uso interno)](https://docs.google.com/spreadsheets/d/1QRybfvknJWvmEgQWd5bBdl5jvr48aezxmZS90h2_GTU/edit),
creada en la carpeta raíz del proyecto con pestañas Léeme, DISC y FODA. Es un
script aparte del de CVs a propósito: así la hoja se puede compartir con
orientadores sin darles los CVs, y un error en uno no tumba al otro.

**Decisiones:**

- **Mismo id, misma fila.** Un DISC terminado tiene su id: reenviarlo actualiza
  la fila; contestarlo otra vez es otra fila. El FODA tiene un id por
  dispositivo: corregirlo y reenviarlo actualiza la fila y conserva "Primer
  envío"; "Borrar todo" suelta el id.
- **Se guardan las respuestas crudas del DISC**, no solo los puntajes. La clave
  de colores de Ágora tiene tres supuestos por confirmar; con las respuestas se
  puede volver a puntuar a todos si cambian. La columna "Versión de la clave"
  dice con cuál se calculó cada fila.
- **El script solo escribe.** La clave está a la vista en `compartir-club.js`
  y no protege nada; lo que protege la hoja es que no hay forma de leerla a
  través del script.
- **Inerte hasta publicar el script.** Con `COMPARTIR_ENDPOINT` vacío la
  tarjeta no aparece. Se puede subir el código hoy y activarlo después.

**Aviso de privacidad.** Se agregó la finalidad secundaria de orientación a
partir de las herramientas de autoconocimiento y un párrafo en la sección 2
que explica que funcionan en el navegador y qué se recibe solo si la persona
lo comparte. Última actualización: octubre de 2026. **Conviene que lo revise
quien lleve lo legal del Club**: lo redacté siguiendo la estructura del aviso
existente, pero no soy abogado.

Pruebas nuevas: `test_compartir.mjs` (10, en navegador, con un servidor falso
que registra todo lo que sale) y `test_apps_script_autoconocimiento.mjs` (9,
el script corriendo en Node con imitaciones de SpreadsheetApp). Las de DISC,
FODA y Ágora siguen en verde.

Pasos de instalación en `cuentas/LEEME-autoconocimiento.md`.

## 2026-10-12 — El DISC se alinea con Ágora: dos cuestionarios, una interpretación y el informe

Gael trajo el material de Ágora Internacional —el cuestionario "DISC As de
Diversidad" (5 secciones, 75 reactivos, puntuación por colores), su documento
de interpretación, el tablero de cuadrantes y un ejemplo de informe
ejecutivo— con ocho cambios de texto puntuales y la instrucción de "considerar
lo de estos documentos". Decidió dos versiones del cuestionario y un informe
"con lo que se sostiene; el resto lo llena el orientador".

**Los ocho cambios de texto** se aplicaron tal cual: el enfoque pasa de "tu
búsqueda de empleo" y "tu próxima entrevista" a "la construcción de tu plan
de vida"; "herramienta de orientación hecha por el Club" pasa a "herramienta
de autoconocimiento"; "no le sacas a decir" a "no evades decir"; y "donde un
curso rinde más" a "dónde puedes fortalecerte más".

**Una sola interpretación, en `disc-interpretacion.js`.** El texto de Ágora
(estilo, descripción, fortalezas, limitaciones potenciales, mayor temor,
motivadores, ambiente ideal, cómo comunicarse y cómo no, áreas de crecimiento)
vive en un archivo compartido que usan `disc.html`, `disc-agora.html` e
`informe.html`. Es la primera excepción a "páginas autocontenidas", y es a
propósito: ese texto es largo y tres copias terminan diciendo cosas distintas.
La redacción se limpió donde el original traía errores de traducción
("jugador de la selección", "dará en lugar de argumentar"); la sustancia no.
Los factores se llaman como en el informe de Ágora —Dominancia, Influencia,
Estabilidad, Cumplimiento— con sus colores rojo, amarillo, verde y azul, para
que la pantalla coincida con el papel. El resultado trae además el "tablero
de cuadrantes y tendencias": una recta por color, un punto por puntuación y
la línea que los une. Hay una prueba que verifica que las dos versiones del
cuestionario pintan exactamente la misma interpretación.

**`disc-agora.html`, el cuestionario de Ágora.** Las cinco secciones con sus
reglas: cuatro veces cada número en la a (el quinto se bloquea), siete
adjetivos y una estrella en la b, orden sin repetir con intercambio en la c,
par forzado en la d, escala TA–TD en la e. Una sección por pantalla. El
progreso se guarda a cada toque (`cmb_disc_agora_progreso`) porque son 20
minutos y cerrar la pestaña a la mitad no debe costar todo. El resultado
imprime la misma tabla "puntuación por sección" que cierra la hoja en papel,
para comparar.

**La clave de colores está en un solo lugar (`CLAVE`) y tiene tres
supuestos que Ágora debe confirmar:**

1. En la sección a, la hoja de puntuación no dice de qué color es cada
   columna. Se asumió el orden de las secciones b y e: Azul = 2, 7, 9, 14;
   Rojo = 3, 4, 12, 15; Amarillo = 5, 6, 10, 13; Verde = 1, 8, 11, 16.
2. En la sección c tampoco: se asumió columna 1 Azul, 2 Rojo, 3 Amarillo,
   4 Verde.
3. En la sección d se asumió un punto por elección.

Las secciones b y e sí traen los colores en la hoja y se transcribieron tal
cual. Si alguno de los tres supuestos está mal, se corrige en `CLAVE` y en
ningún otro lado. En el renglón 42 de la sección c, "Observado" del original
se escribió "Observador".

**`informe.html`, el documento ejecutivo.** Sigue la estructura del ejemplo
de Ágora —resumen, perfil DISC con tabla y tablero, FODA, estilo en el
trabajo, cómo se relaciona, áreas de crecimiento, plan de acción a 60–90
días, ruta profesional y plan de vida— con una diferencia deliberada: **las
secciones que en el ejemplo salen del juicio del orientador no se calculan.**
Carrera con mayor compatibilidad, segunda ruta, principal reto, plan de vida
a 0–5 / 5–10 / 10–15 años y estrategia de autonomía son campos que se
escriben con el orientador; si están vacíos, se imprimen con líneas para
llenar a mano y la leyenda "se trabaja con el orientador". Tampoco se
bautiza el perfil con un nombre ("Estratega Analítico-Relacional"): se dice
"perfil Estabilidad con Cumplimiento" y se listan los adjetivos de Ágora.
Generar esas conclusiones a partir de cuatro números sería inventar sobre la
persona. El plan de acción a 60–90 días (primer, segundo y tercer orden, con
reflexión) sí lo llena la persona en la misma página. Todo vive en el
navegador (`cmb_informe`); nada va a un servidor.

**Pendiente que esto deja:** el aviso de privacidad sigue sin mencionar
cuentas, DISC, FODA ni informe. Con el informe la omisión pesa más, porque
pide nombre, edad y programa. Aunque nada sale del dispositivo, hay que
decirlo ahí.

Suites: `test_disc.mjs` 21, `test_foda.mjs` 10, `test_agora.mjs` 13 (nueva:
puntuación contra un caso calculado a mano, reglas de cada sección, progreso,
misma interpretación en las dos versiones, el informe no inventa).

## 2026-10-08 — Nueva página: Tu FODA

Pedido de Gael: "otra página donde las personas puedan hacer un FODA". Eligió
el formato libre, cuatro cuadros, en vez de uno guiado con preguntas.

`foda.html` son cuatro cajas de texto, una idea por renglón, con los ejes
rotulados (depende de ti / está afuera; suma / hay que atender) y una pregunta
guía debajo de cada cuadro. Todo se guarda en el navegador con cada tecla
(`localStorage`, llave `cmb_foda`) y no sale de ahí: no hay servidor, no hay
cuenta, no hay IA. Se puede imprimir —la hoja impresa se arma aparte, con
listas en vez de cajas de texto, porque un `textarea` impreso recorta sin
avisar—, copiar como texto o descargar como `.txt`. Borrar pide dos toques en
el mismo botón; no se usa el diálogo del navegador.

**La prueba del ejemplo.** La página insiste en que cada idea traiga un caso
concreto ("organicé el evento de fin de curso para 80 personas", no "soy
proactivo"). Es la misma regla que rige el análisis de CV: nada que no se pueda
sostener con un hecho.

**Conexión con el DISC.** Si la persona ya contestó `disc.html`, aparece un
recuadro con dos pistas de su estilo dominante —una para Fortalezas, otra para
Debilidades— con botón "Agregar". Nada se agrega sin que lo toque, y lo que se
agrega es una preferencia que ella misma declaró al contestar, no una
conclusión nuestra. Si no contestó el DISC, el recuadro no existe.

**Lo que NO hace, a propósito.** No sugiere fortalezas ni debilidades a partir
del CV ni de las vacantes: eso sería inventar sobre el candidato. Los cuadros
de Oportunidades y Amenazas quedan en blanco hasta que la persona escriba.

También se enlazó desde `index.html` (barra superior) y desde el resultado de
`disc.html` ("Llevar esto a mi FODA"). De paso se corrigió en `disc.html` el
aviso "Ya contestaste este cuestionario el…", que imprimía la fecha en formato
AAAA-MM-DD; ahora dice "8 de octubre de 2026".

Suite nueva `cuentas/pruebas/test_foda.mjs`, 10 pruebas: lo escrito sobrevive
a recargar, conteo de ideas, exportación con las cuatro secciones, cero fechas
técnicas a la vista, hoja impresa escapa HTML, borrar exige dos toques, pistas
DISC solo con resultado guardado y sin agregar nada solas, y los enlaces desde
las otras páginas.

## 2026-10-08 — El cuestionario DISC muestra un solo bloque por pantalla

Pedido de Gael tras probar el orden del 1 al 4: "que solo aparezca un bloque en
la pantalla y cuando se acabe pase al otro".

Antes los 24 bloques iban en una sola página larga. Ahora se ve uno a la vez,
con "Anterior", "Siguiente" y el contador "Bloque n de 24". Al completar las
cuatro posiciones de un bloque, la página espera 0.65 segundos —lo suficiente
para ver el bloque en verde y corregir si se tocó mal— y pasa sola al siguiente.
Si la persona navega a mano, ese avance automático se cancela para no robarle
el bloque que acaba de pedir. "Anterior" conserva lo contestado.

"Ver mi resultado" aparece solo en el último bloque. Si se llega ahí con huecos,
la página lo dice y lleva al primer bloque incompleto, en lugar de enumerar
números de bloque que en este formato ya no se ven.

Nada cambió en la puntuación ni en los 96 reactivos. La suite pasó a 21 pruebas
con cinco nuevas: solo un bloque visible, avance automático al completar,
"Anterior" conserva respuestas, botón de resultado solo al final, y salto al
primer bloque incompleto.

## 2026-10-08 — El cuestionario DISC ahora se ordena del 1 al 4

Gael probó la versión anterior y reportó dos cosas. La segunda explica a la
primera.

**"No puedo seleccionar más de dos cosas por bloque."** No era un error: dos
marcas —una en Más y una en Menos— eran la respuesta completa. Pero si la
persona que encargó la página creyó que faltaba algo, cualquiera lo va a creer.
El formato no se explicaba solo, y los círculos atenuados de las opciones en
conflicto parecían bloqueados en vez de "ya no aplica".

**"Estaría mejor que hubiera más escala de más a menos."** De ahí salió el
cambio: en vez de marcar solo los dos extremos, ahora se ordenan las cuatro
frases del 1 al 4. Resuelve las dos quejas con un solo cambio — hay gradación,
y se marcan las cuatro filas, así que desaparece la sensación de que falta algo.

**Lo que NO se hizo, y por qué.** Una escala del 1 al 5 por frase, que era la
lectura literal de "más escala". En ese formato casi todo el mundo se califica
alto en todo y los cuatro factores salen empatados; el perfil se aplana y deja
de decir nada. El orden forzado del 1 al 4 da la gradación sin perder la
propiedad que hace que esto funcione: **en cada bloque los cuatro factores se
reparten las cuatro posiciones, así que siempre suman cero y nadie puede salir
alto en todo.** Hay una prueba que falla si esa suma deja de ser cero.

**Puntuación.** Primera posición +2, segunda +1, tercera −1, cuarta −2. Los
extremos pesan el doble porque dicen más que lo de en medio. La escala pasó de
±24 a ±48 y los umbrales de empate se duplicaron en consecuencia.

**Interacción.** Poner un número que ya estaba en otra frase **intercambia** las
dos en vez de borrar una. Eso era el fondo de la queja original: una marca que
desaparece sin explicación se siente como que la página falla. Volver a tocar el
mismo número lo quita. Un bloque completo se marca en verde.

El área para marcar quedó en 40×42 píxeles por botón, contra los 18×18 de la
versión anterior, donde el área sensible era solo el círculo del radio y un clic
al lado no hacía nada.

La suite pasó a 16 pruebas, y las de interacción hacen clic en el navegador en
lugar de llamar a las funciones desde JavaScript. Las anteriores validaban la
lógica y nunca tocaron la interfaz, que es por lo que dejaron pasar algo que
hacía la página inusable.

## 2026-10-06 — Arreglado: en el cuestionario DISC no se podían marcar bien las respuestas

Lo reportó Gael probando la página recién publicada: "no me deja seleccionar
bien las respuestas". Al reproducirlo en navegador, con viewport de escritorio y
de teléfono, resultaron ser dos fallas distintas.

**El área sensible medía 18×18 píxeles**, que es el tamaño del círculo del radio
y nada más. Un clic en la celda junto al círculo, o en el texto de la frase, no
hacía nada. En un teléfono eso se falla más veces de las que se acierta. Ahora
cada opción es una etiqueta que llena la celda: 56×46 píxeles, por encima del
mínimo cómodo para un dedo, y se ilumina al pasar por encima.

**Marcar la misma frase como "Menos" borraba el "Más" en silencio.** La regla
era correcta —una frase no puede ser a la vez la que más y la que menos te
describe— pero aplicarla sin avisar se siente como que la página se descompuso:
pones una marca y se te desaparece otra que ya habías puesto. Ahora la opción en
conflicto se deshabilita y se ve atenuada, así que queda claro que no se puede
en lugar de perder trabajo hecho. La lógica anterior se conservó como red de
seguridad.

Las tres pruebas que cubren esto están en `cuentas/pruebas/test_disc.mjs` y
miden el tamaño real del área sensible en el navegador, hacen clic en la esquina
de la celda, y verifican que forzar el clic sobre la opción bloqueada no borre
lo ya elegido. La suite pasó de 13 a 16.

**Lección:** las pruebas anteriores llamaban a `marcar()` desde JavaScript, así
que validaban la lógica y nunca tocaron la interfaz. Una prueba que no hace clic
donde hace clic una persona no prueba que se pueda usar.

## 2026-10-06 — OCC bloquea los centros de datos, y la búsqueda semanal ahora corre en la máquina de Gael

El filtro de salida de la organización ya permite `api.adzuna.com` y
`www.occ.com.mx`: Adzuna responde `AUTH_FAIL` con llaves falsas, que es
exactamente lo que debe responder cuando sí se le alcanza.

**Pero OCC sigue sin funcionar desde la nube, y no por el filtro.** Devuelve 403
a cualquier petición de un centro de datos — se probó con `curl` y con un
navegador Chromium headless real, y las dos veces 403 antes de servir una sola
tarjeta. Es OCC rechazando la IP, no la política de la organización. Las corridas
anteriores funcionaban porque OCC se abría desde el Chrome de Gael, con su IP
doméstica.

Por eso `busqueda-vacantes-semanal` se rehízo atada a su computadora. Adzuna
sigue corriendo desde la nube, que es donde funciona bien; solo OCC usa el
navegador local. La tarea anterior se borró en vez de modificarse porque una
tarea no puede empezar a requerir una computadora después de creada; estaba
deshabilitada y nunca había corrido, así que no se perdió historial.

**Si la computadora está apagada el lunes, la corrida no se cae:** hace Adzuna
sola y deja escrito "OCC no disponible en esta corrida" en el control de cada
sector y en el reporte. Ese registro es la parte importante. El reporte de
tendencias de septiembre tuvo que descartar medio análisis porque la caída de
Indeed solo estaba anotada en la bitácora y no en los datos, así que el cambio de
mezcla de fuentes se veía como movimiento del mercado. Registrar qué fuentes
aportaron es lo que evita repetirlo.

También se creó `credenciales_adzuna.md` en la carpeta raíz del proyecto en
Drive. Hasta ahora las llaves se pedían a mano en cada corrida, y esa era la
segunda razón por la que la extracción no podía correr sola. **Van en Drive y no
en este repositorio, que es público.**

## 2026-10-03 — Se reconstruyó el generador del boletín, y la edición dice que no hay datos nuevos

El generador vivía en una carpeta de trabajo fuera del repositorio y se perdió
con la sesión que lo tenía. Se reconstruyó desde la edición publicada del 24 de
septiembre —el HTML trae el diseño y los logos incrustados— y ahora vive en
`newsletter_cmb/`, versionado. Esa era la razón de la pérdida y queda cerrada.

**La edición del 3 de octubre imprime un aviso de datos viejos.** No hubo corrida
nueva: la extracción sigue sin poder correr porque la política de egress bloquea
`api.adzuna.com` y `www.occ.com.mx`, y las credenciales de Adzuna no existen en
Drive. La vacante más reciente de los datos publicados es del 17 de septiembre,
16 días antes de la edición. Como el sitio retira las vacantes por recencia a
los 10, 15 y 20 días según la fuente, repartirlas hoy sin decirlo mandaría a la
gente a postularse a plazas ya cerradas. El generador lo detecta solo y lo
imprime arriba del boletín, y lo antepone también al resumen del índice.

**Lo que valida el generador, con su motivo:** dos páginas exactas contadas
sobre el PDF renderizado (las hojas tienen alto fijo con `overflow:hidden`, así
que un desbordamiento recorta en silencio en vez de agregar página); la cifra
global contra la suma por sector (por la edición de septiembre que marcó 1,907
en vez de 6,281); cero lenguaje interno y cero fechas `AAAA-MM-DD` a la vista;
todas las fuentes que aportaron vacantes en el pie; y ningún `{{hueco}}` sin
llenar. Si algo falla no escribe el archivo.

El PDF se arma con el navegador y no con weasyprint porque weasyprint no se
puede instalar en todos los entornos. Si no hay navegador, el generador escribe
el HTML y **avisa que el largo no quedó validado** en vez de darlo por bueno.

**Contexto del mes.** El reporte `tendencias_2026-09.md`, generado el 1 de
octubre, concluye que no se deben publicar comparativos mes contra mes hasta que
haya dos corridas no acumuladas consecutivas con la misma mezcla de fuentes, y
su segunda recomendación es corregir la normalización salarial de OCC y
recalcular los cortes afectados — el mismo arreglo del 29 de septiembre, que
sigue sin publicarse.

## 2026-10-02 — Más columnas en la hoja de CVs, y "Tu estilo de trabajo"

**La hoja ya tenía 20 columnas; el sitio solo llenaba una parte.** `Ciudad`,
`Puesto objetivo` y `Años de experiencia` existían vacías porque `index.html`
nunca las mandaba. Ahora se mandan, y se agregaron al final `Nombre(s)`,
`Apellido paterno`, `Apellido materno`, `Estado`, `Carrera`, `Universidad`,
`Año de egreso`, `Nivel de inglés`, `Datos confirmados` y `Última
actualización`. Las columnas nuevas van al final a propósito: así los
registros viejos siguen cuadrando.

**El `#ERROR!` del teléfono.** El único registro real que había en la hoja
tenía `#ERROR!` en el teléfono. Un número que empieza con `+52` hace que Sheets
lo tome por una fórmula, falle al evaluarla y escriba el error en la celda. Se
corrigió anteponiendo un apóstrofo a cualquier valor que empiece con `=`, `+`,
`-` o `@`; el apóstrofo fuerza texto y no se muestra ni se devuelve al leer.

**La lectura del nombre estaba rota y nadie lo había notado.** La heurística
anterior tomaba la primera línea corta sin dígitos y la llamaba nombre. Probada
contra seis formatos reales de CV acertaba en tres: en los otros devolvía
"CURRICULUM VITAE", "Datos personales" o "Licenciado en Administración". Por eso
la columna `Nombre` estaba vacía. La nueva lectura descarta encabezados de
sección y títulos de puesto, mira también los pedazos de un renglón partido por
`·` o `|`, usa el correo como pista para desempatar, y parte el nombre en
nombres y apellidos con la convención mexicana (los dos últimos bloques son los
apellidos, y las partículas se pegan al que les sigue). Las pruebas están en
`cuentas/pruebas/test_extraccion.mjs` y leen el código directamente de
`index.html`, entre dos marcadores, para que no haya una copia que se
desincronice.

**Se guarda dos veces, no una.** Primero con lo detectado, en cuanto termina el
análisis, y otra vez si la persona corrige algo en el formulario nuevo
"Confirma tus datos". Las dos escrituras llevan el mismo `ID de envío`, así que
la segunda actualiza el renglón en vez de duplicarlo, y la columna `Datos
confirmados` dice cuál de las dos es la buena. Se hizo así y no al revés —pedir
confirmación antes de guardar— para no perder a quien cierra la pestaña sin
llenar el formulario.

**Página nueva: `disc.html`.** Cuestionario de estilo de trabajo, 24 bloques de
elección forzada (la que más y la que menos te describe). Se eligió ese formato
sobre una escala de 1 a 5 porque en una escala casi todo el mundo se califica
alto en todo y los cuatro factores salen empatados.

Los 96 reactivos están escritos desde cero para este sitio. El modelo DISC
(Marston, 1928) es de dominio público, pero los instrumentos comerciales que lo
implementan no lo son, así que no se reprodujo ninguno.

**El resultado se presenta con sus límites dichos, dos veces:** antes de empezar
y en el resultado. Es una herramienta de orientación, no una prueba psicométrica
validada; describe preferencias, no capacidades; no predice desempeño; y no
debe usarse para descartar a nadie de un proceso. Si los cuatro factores salen
parejos, se dice que no hay un estilo dominante en vez de inventar uno.

**La conexión con las vacantes etiqueta, nunca filtra.** Cada vacante
recomendada muestra "afinidad de estilo: alta / media / baja". Ordenar por
afinidad es opcional y lo activa la persona; por omisión manda la coincidencia
de habilidades, que es un dato del mercado, mientras que el estilo es una
preferencia declarada. La correspondencia entre puesto y estilo la escribimos a
mano sobre las categorías del pipeline y no sale de ningún estudio: por eso se
muestra como afinidad y nunca como una probabilidad. Hay una prueba que falla si
alguna vez llega a esconder una vacante.

**Pendiente:** el resultado del DISC vive solo en el navegador. Para que siga a
la persona entre dispositivos haría falta un endpoint en el Worker; se dejó
fuera a propósito de esta entrega.

## 2026-09-29 — Los salarios de OCC ya se convierten a mensual

`etapa4_sector_json.py` normalizaba a MXN mensual solo los salarios de Adzuna.
Los de OCC pasaban intactos e inflaban las medianas: TI publicó ~141,000
MXN/mes y metalmecánica ~77,000, cifras imposibles para vacantes de primer
empleo. Los percentiles lo gritaban: p75 de 442,491 en TI y 211,500 en
automotriz.

**La causa no era una heurística fallida sino una conversión sin deshacer.** El
`control_ultima_corrida.md` de cada sector lo dice: la Etapa 1 multiplica por 12
los salarios de OCC —que el portal publica mensuales— para hacerlos comparables
con Adzuna. La Etapa 4 nunca revertía esa multiplicación.

Por eso la corrección es incondicional, no por umbral. Se comprobó contra el
crudo `vacantes_gestion_occ_2026-09-14.csv`: los valores van de 72,000 a 600,000
y **todos** están anualizados, incluidas las becas. Un umbral de 90,000 habría
dejado sin convertir las vacantes de 72,000 y 84,000, que son 6,000 y 7,000 al
mes. La regla quedó en la constante `FUENTES_ANUALIZADAS`, separada del
`UMBRAL_SALARIO_ANUAL` que sigue aplicando solo a Adzuna, porque son dos
problemas distintos y confundirlos fue el error original.

**Ojo antes de volver a tocarlo:** si algún día la Etapa 1 deja de anualizar OCC,
hay que sacar "OCC" de `FUENTES_ANUALIZADAS` en el mismo cambio. Las dos etapas
están acopladas por esta convención y no hay nada que lo verifique solo.

Queda pendiente decidir si se recalcula la corrida 2026-09-14 ya publicada. Sus
CSV verificados nunca se subieron a Drive, así que rehacerla obliga a repetir la
Etapa 2 desde los crudos.

## 2026-09-24 — Corrida 2026-09-14 publicada y segunda edición del boletín

Se corrieron las Etapas 2 y 4 sobre los crudos de la corrida 2026-09-14 (los
9 sectores, vía Adzuna + OCC; Indeed no estuvo disponible en esta corrida) y
se publicaron los `sector_<clave>.json` resultantes. Se generó y publicó la
edición del 24 de septiembre del boletín con `generar_newsletter.py`.

**Antes de publicar el boletín se investigó una caída aparente de 6,281 a
1,733 vacantes verificadas.** No fue una regresión de esta sesión: los nueve
`sector_<clave>.json` que estaban en línea antes de esta corrida ya traían
`vacantes_detalle` vacío para los nueve sectores, con la nota "Sin vacantes
verificadas vigentes al 2026-09-21" — el mantenimiento semanal ya había
retirado esas vacantes por exceder el umbral de recencia por fuente, y el
sitio estaba esperando la próxima corrida completa. La cifra de
`vacantes_verificadas` que seguía mostrando el sitio (873, 1224, etc.) era un
acumulado histórico que ya no correspondía a ninguna vacante vigente. No hay
CSVs verificados previos con vacantes vigentes contra los cuales acumular
por hash, así que la corrida 2026-09-14 es, en los hechos, la línea base
nueva. **Pendiente:** decidir si se retoma el patrón de acumular entre
corridas consecutivas (como en agosto) o si el sitio pasa a mostrar solo la
corrida más reciente de forma explícita.

Queda pendiente también la validación DENUE/maestro de las ~1,455 empresas
nuevas sin match de esta corrida (no bloqueante) y el bug de normalización
salarial de OCC en `etapa4_sector_json.py` (solo divide entre 12 los salarios
anuales de Adzuna, no los de OCC).

---

## 2026-09-18 — El Worker se mudó a la cuenta de Cloudflare del Club

El backend de IA dejó de vivir en la cuenta personal. Nueva URL:
`https://cv-analisis.soportetimentesbrillantes.workers.dev` (antes
`cv-analisis.gael-ramav.workers.dev`). Se actualizó el endpoint en `index.html`
y `cv-builder.html`.

Con esta migración se cerraron dos pendientes que venían arrastrándose:

- **El arreglo de cursos quedó desplegado.** Hasta hoy el Worker en producción
  todavía podía sugerir plataformas externas; la versión que se subió a la cuenta
  nueva solo elige del catálogo del Club. Verificado en vivo: con un sector sin
  catálogo responde `sin_catalogo` sin llamar a la IA, y con uno que sí tiene
  devuelve únicamente ids del catálogo.
- **El origen CORS por defecto apuntaba al dominio viejo.** `ALLOWED_ORIGINS[0]`
  se usa cuando una petición llega sin origen reconocido, y encabezaba
  `gaelr777.github.io`. Ahora encabeza el dominio actual del sitio.

**Orden que se siguió, por si hay que repetirlo:** desplegar el Worker nuevo,
probarlo aislado mientras el sitio seguía apuntando al viejo, recién entonces
cambiar la URL en el sitio, verificar en vivo, y dejar el viejo encendido como
vuelta atrás. Los pasos completos están en
`migrar_worker_a_cloudflare_del_club.md`.

**Queda pendiente:** la cuenta de Anthropic sigue siendo la personal — se conservó
la API key actual, así que el consumo de IA se cobra a Gael aunque el hospedaje ya
sea del Club. También falta apagar el Worker viejo, que se dejó vivo a propósito
una semana por si algo se rompe sin que nadie lo note de inmediato.

## 2026-09-15 — Buscador en la página de boletines

Se agregó a `boletines.html` un buscador con dos controles: una lista desplegable
con las fechas de publicación, agrupadas por año, y un campo de texto libre que
busca en título, periodo, resumen y fecha.

Detalles de comportamiento que conviene conocer antes de tocarlo:

- El buscador **solo aparece cuando hay dos o más ediciones**. Con una sola no
  hay nada que filtrar y unos controles muertos nada más estorban.
- Con un filtro activo, la tarjeta destacada desaparece y la edición más reciente
  pasa a ser un resultado más. Si no, esa edición quedaría fuera de la búsqueda.
- La comparación ignora acentos y mayúsculas: buscar "logistica" encuentra
  "Logística".

Probado con 60 ediciones simuladas repartidas en dos años, porque con la única
edición real que existe hoy no se puede ver si el filtro sirve. Las pruebas están
en `pruebas/test_filtro.js` (25 casos).

## 2026-09-15 — Este archivo y CONTEXTO.md

Se agregaron `CONTEXTO.md` y `BITACORA.md` para no depender de buscar en
conversaciones pasadas cuál era el estado del proyecto y por qué se tomó cada
decisión.

## 2026-09-11 — Primera edición del boletín publicada

Se publicó la edición del 8 de septiembre (Tercer Trimestre 2026): 6,281 vacantes
verificadas en los nueve sectores, en HTML y PDF, enlazada desde `boletines.json`.

Dos correcciones durante la publicación:

- **Se subió primero la edición equivocada.** El PDF `newsletter-2026-09-07.pdf`
  era una prueba de maquetación hecha con datos clonados (metalmecánica copiaba a
  logística y TI copiaba a gestión), y marcaba 1,907 vacantes en vez de 6,281. Se
  detectó extrayendo el texto del PDF ya publicado y comparando la cifra global.
  Se borró y se subió el correcto. **Lección:** antes de publicar una edición,
  verificar su cifra global contra los datos de origen.
- El pie del boletín listaba como "Fuentes de vacantes" solo las que encabezaban
  algún sector, así que OCC no aparecía pese a aportar más de mil vacantes. Ahora
  lista todas las fuentes de las que salieron vacantes.

## 2026-09-10 — Plantilla y generador del boletín

Se construyó el sistema del boletín semanal: plantilla, generador en Python,
página índice en el sitio y validación automática contra la especificación.

Errores encontrados y corregidos en el camino:

- **El boletín salía en tres páginas.** El comentario de la plantilla contenía
  marcadores de comentario HTML dentro de sí mismo, así que el primero cerraba el
  bloque antes de tiempo y el resto del texto se imprimía como página 1. No
  escribas `<!--` dentro de un comentario.
- "Cobertura: 0%" aparecía en sectores que sí traían decenas de habilidades. Un
  0% ahí significa que el campo no se calculó, no que no haya datos; ahora se
  imprime como "dato pendiente".
- El folio se imprimía como `2026-09-07` en el pie. Lo detectó la propia
  validación, que prohíbe fechas técnicas a la vista del lector.

## 2026-09-08 — Cursos solo del catálogo propio

El sitio recomendaba cursos de plataformas externas y el catálogo que servía era
uno de prueba, etiquetado como ilustrativo. Se reemplazó por el catálogo real del
Club y se pusieron dos candados independientes (uno en el Worker, otro en el
navegador) que descartan cualquier curso cuyo id no exista en el catálogo.

Si un sector no tiene cursos, se muestra una línea honesta en vez de rellenar con
opciones de otras empresas.

**Pendiente desde entonces:** el Worker sigue corriendo la versión anterior. El
sitio está protegido por su propio candado, pero falta el redespliegue.

## 2026-09-08 — "Arma tu CV"

Se renombró el constructor de CVs, antes con un nombre más largo, y se simplificó
su lenguaje técnico. Se agregó el traspaso del CV desde la página de análisis: si
el diagnóstico determina que un CV está flojo, deriva al constructor y le pasa el
texto para no pedirlo dos veces.

## Antes de septiembre de 2026

El pipeline de nueve sectores, el dashboard comparativo, la página de análisis de
CV y el backend en Cloudflare Workers. Ese periodo está documentado en los
Entregables 1 a 5, en la carpeta de Drive del proyecto.
