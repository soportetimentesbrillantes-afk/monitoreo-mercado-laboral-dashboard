# Contexto del proyecto

Monitoreo del mercado laboral — Club de Mentes Brillantes.

Este archivo existe para que cualquiera (persona o asistente) entienda el estado
del proyecto sin rebuscar en conversaciones pasadas. Si algo aquí ya no es
cierto, corrígelo: un contexto desactualizado es peor que no tenerlo.

**Última revisión:** 16 de octubre de 2026

---

## 1. Qué es esto

Un sistema que revisa cada semana las vacantes publicadas en nueve sectores del
mercado laboral mexicano, las verifica, y publica los resultados en un sitio
estático. Está dirigido a recién egresados que buscan su primer empleo.

El sitio se sirve con GitHub Pages desde este repositorio:

- Repo: `soportetimentesbrillantes-afk/monitoreo-mercado-laboral-dashboard`
- Sitio: https://soportetimentesbrillantes-afk.github.io/monitoreo-mercado-laboral-dashboard/

## 2. Las páginas del sitio

| Archivo | Qué es |
|---|---|
| `index.html` | Tu CV frente al mercado laboral. Diagnostica un CV, recomienda vacantes y cursos. |
| `vacantes.html`, `empleador.html`, `empleador.js`, `bolsa.js`, `postulacion-disc.js` | Bolsa de trabajo: el postulante se postula con su CV y recibe su DISC por correo; la empresa (con clave) crea vacantes con el flujo de Comparación de CVs y recibe las postulaciones con su DISC, solo informativo. Apps Script: `cuentas/apps-script-bolsa.gs`; ver `cuentas/LEEME-bolsa.md`. |
| `mi-centro.html`, `cuenta-registros.js` | Centro de control de la cuenta: DISC, FODA, análisis de CV y vacantes guardados. `cuenta-registros.js` pone «Guardar en mi cuenta» al final del DISC y del FODA. |
| `cv-builder.html` | Arma tu CV. Constructor guiado paso a paso; se dirige a una industria y, opcional, a un perfil o a una posición. |
| `comparativo.html` | Dashboard que cruza indicadores entre los nueve sectores, con idiomas, carreras y nivel educativo que piden las vacantes (de la descripción de Adzuna). |
| `boletines.html` | Índice de boletines publicados, con buscador por fecha y por texto. |
| `disc.html` | Tu estilo de trabajo, versión corta: cuestionario DISC propio de 24 bloques. |
| `disc-agora.html` | Tu estilo de trabajo, cuestionario de Ágora Internacional: 5 secciones, 75 reactivos, puntuación por colores. |
| `foda.html` | Tu FODA. Cuatro cuadros libres que se guardan solo en el navegador; imprimible. |
| `agora.html` | Tu proceso Ágora (secundaria y bachillerato): 13 fases (el test vocacional, `test-vocacional.html` en marco, es la 6, entre Forma de relacionamiento y Crecimiento personal; la Síntesis de resultados con IA es la 12). Es solo configuración (`window.PROCESO`); el motor está en `proceso.js`. Ofrece los cuestionarios para papás de Ágora. |
| `diana.html` | Tu proceso DIANA (universidad y egresados): 5 fases (Descubrir, Iniciar, Alinear, Nutrir, Acompañar) y 35 pasos (la Síntesis de resultados va en Iniciar, después del Mapa de carrera), de la hoja "Proceso DIANA" (herramientas Agora y DIana v2). Mismas herramientas que Ágora: lo ya hecho no se repite. Los 35 pasos tienen herramienta. Casi todos los de Alinear, Nutrir y Acompañar se revisan con el mentor en la página (nombre, fecha, comentarios). |
| `proceso.js`, `proceso.css` | El motor y los estilos de los dos procesos: ruta (con fases agrupadas en DIANA), Información inicial, DISC y FODA en marco, revisión del mentor, envío al expediente. El avance de las herramientas se guarda en una sola llave (`cmb_agora`) para los dos. |
| `afinidad-estilo.js` | Tabla puesto → estilo DISC y cálculo de afinidad. Lo usan index.html y el Mapa de carrera de DIANA. |
| `agora/` | Una herramienta por archivo. Compartidas: `fase4-estilo.js`, `fase5-relacion.js`, `fase6-crecimiento.js` (con valores en DIANA), `fase7-escenarios.js`, `fase9-plan.js`, `fase10-resumen.js` (todos los reportes: Ágora y los de cada fase de DIANA, por `cfg.secciones`), `orientacion.js` (Síntesis de resultados, antes «asistente de orientación vocacional»: mapa de afinidades e índice de coherencia con reglas fijas; narrativa, micro escenarios y versiones para familia y orientador con la IA por `worker-orientacion.js`). De Ágora: `fase7b-presupuesto.js`, `fase8-ruta.js`, `carreras.js`. De DIANA: `diana-mapa.js`, `diana-tendencias.js`, `diana-formacion.js`, `diana-marca.js` (Iniciar), `diana-alinear.js`, `diana-nutrir.js` (con `FASES_AGORA.filas`, la captura en renglones), `diana-acompanar.js`. Se registran en `window.FASES_AGORA` y usan `AG`, definido en `proceso.js`. |
| `agora-embebido.js` | Lo cargan las herramientas: con `?en=agora` esconden su encabezado y su tarjeta de compartir y le avisan a `agora.html` (alto, avance, terminado, borrado). Sin el parámetro no hace nada. |
| `test-vocacional.html` | Test vocacional propio (intereses, aptitudes, motivos; 78 frases). Llena el formato del orientador y recomienda carreras de `agora/carreras.js`. Suelto se comparte con la casilla; dentro de Ágora es la fase 6 y va al expediente. En los dos casos llega a la pestaña "Test vocacional". |
| `seleccion.html` | Selección Justa: prototipo de selección de candidatos sin sesgo; IA opcional por el worker (`worker-calificar.js`). En el paso 1 la vacante se rellena con una ficha de puesto o se llena a mano. |
| `fichas-puestos.html`, `fichas-puestos.js` | Fichas de 75 puestos (60 del panel y 15 de Metalmecánica y TI propuestos por el Club, con la corrida semanal): lo que piden sus vacantes en la corrida, lo que dijo el panel y una rúbrica con matriz de métodos y guías. Lee `data/fichas_puestos.json` (lo arma `herramientas/fichas_puestos.py`). `fichas.html` enlaza cada puesto a su ficha. |
| `comparar-cvs.html`, `comparar-cvs.js` | Comparación de CVs: prompt de la vacante (categorías con puntos y seis niveles, desde una ficha o en blanco), CVs sin identidad (PDF, Word o texto), filtro ATS por palabras clave, duelos por pares con IA (cada par en los dos órdenes), ranking por duelos ganados y reporte. Los finalistas pasan a Selección Justa. |
| `worker-calificar.js`, `worker-orientacion.js`, `worker-comparar.js`, `worker-ia.js` | Rutas `/calificar-candidato`, `/orientacion-vocacional` y `/comparar-cvs`. Van juntas en el Worker aparte `cmb-ia` (`https://cmb-ia.soportetimentesbrillantes.workers.dev`), no en `cv-analisis`: `worker-ia.js` es el archivo único que se pega, armado con `node herramientas/armar_worker_ia.mjs`. Instrucciones en `INSTALAR-WORKER-IA.txt`. Se enganchan en su `fetch()`; usan la misma `ANTHROPIC_API_KEY`. Reciben datos sin nombre ni contacto y no guardan nada. |
| `convocatorias.html` | Rastreo de convocatorias de fondeo del equipo; guarda en una hoja por `cuentas/apps-script-convocatorias.gs`, que además busca convocatorias solas cada mañana y manda el resumen diario. |
| `informe.html` | Documento ejecutivo integral: DISC + FODA + plan de acción; lo del orientador se escribe, no se calcula. |
| `disc-interpretacion.js` | La interpretación DISC de Ágora, compartida por las tres páginas anteriores. Excepción a "páginas autocontenidas". |
| `compartir-club.js` | La opción de compartir DISC, FODA y test vocacional con el Club (casilla sin marcar) y el envío del expediente Ágora. Apunta a la aplicación web del Apps Script (`URL_CLUB`, publicada el 2026-10-28 desde la cuenta del Club); en localhost no manda nada. |

Todas son archivos HTML autocontenidos: la lógica, los estilos y el marcado van
en el mismo archivo. No hay compilación ni empaquetador. Lo que está en el repo
es exactamente lo que corre en el navegador.

Las herramientas de autoconocimiento (DISC, FODA, informe) guardan todo en el
navegador de la persona (`localStorage`: `cmb_disc`, `cmb_foda`, `cmb_informe`)
y no mandan nada a ningún servidor, salvo que la persona marque la casilla
de compartir y toque "Enviar al Club": entonces el DISC o el FODA llegan a la
hoja interna "Autoconocimiento DISC y FODA (uso interno)" (ver
`cuentas/LEEME-autoconocimiento.md`). El resultado DISC se guarda con el mismo
formato venga del cuestionario que venga (`instrumento: 'bloques' | 'agora'`,
`escala`), y `index.html` lo lee para la afinidad de vacantes.

## 3. Los datos

| Archivo | Qué contiene |
|---|---|
| `manifest.json` | Lista de sectores, metadatos de la corrida y el catálogo de cursos del Club. |
| `data/sector_<clave>.json` | Un archivo por sector: vacantes verificadas, categorías, habilidades, fuentes. |
| `boletines.json` | Índice de ediciones del boletín. Lo actualiza el generador, no se edita a mano. |
| `boletines/` | Cada edición publicada, en HTML y PDF. |

Las nueve claves de sector son: `automotriz`, `turismo`, `gestion`, `ventas`,
`finanzas`, `logistica`, `legal`, `metalmecanica`, `ti`.

Las páginas leen la lista de sectores del manifiesto, nunca la traen escrita.
Agregar un sector al manifiesto lo hace aparecer solo en todas las páginas.

## 4. El backend

Un Cloudflare Worker **en la cuenta del Club de Mentes Brillantes**, en `https://cv-analisis.soportetimentesbrillantes.workers.dev` con cinco
endpoints: `/recomendar-empleos`, `/recomendar-cursos`, `/mejorar-cv`,
`/revisar-cv` y `/extraer-cv`. Usa un modelo de Claude. La clave de API vive
como secreto en Cloudflare, nunca en este repo.

El código fuente del Worker **no está versionado en este repositorio**. Se
mantiene aparte y se despliega por separado. Eso es una deuda pendiente.

## 5. Decisiones que no se deben romper

Estas son restricciones de diseño, no preferencias de estilo. Si vas a cambiar
alguna, que sea a propósito y no por descuido.

**Nada inventado sobre el candidato.** Ninguna función de IA puede atribuirle a
una persona experiencia, habilidades, cifras o certificaciones que no haya
declarado. Cuando falta un dato medible, el sistema pregunta por él; nunca lo
sugiere. Aplica a `/revisar-cv`, `/mejorar-cv` y `/extraer-cv`.

**Cursos solo del catálogo propio.** Las recomendaciones de cursos salen
únicamente del catálogo del Club que vive en `manifest.json`. Está prohibido
sugerir plataformas externas. Hay dos candados independientes: uno en el Worker
y otro en el navegador, ambos validando que el id del curso exista en el
catálogo. Si un sector no tiene cursos, se dice honestamente en vez de rellenar.

**Los datos pendientes se dicen, no se estiman.** Un dato que no está confirmado
se imprime como "dato pendiente". Nunca se completa con una suposición
razonable.

**El boletín cabe en exactamente dos páginas.** El generador lo valida y falla
si no se cumple. Las hojas tienen alto fijo con `overflow:hidden` para que un
desbordamiento se note en lugar de empujar una tercera página en silencio.

**Cero lenguaje interno en lo que ve el lector.** Nada de "pipeline",
"manifest", "corrida de datos" ni fechas en formato `AAAA-MM-DD` en el boletín.

## 6. Cómo se publica

El sitio se edita desde la interfaz web de GitHub. Para archivos grandes, el
contenido se envía comprimido en trozos, se reconstruye en el navegador, se
verifica su hash SHA-256 contra el archivo local y solo entonces se escribe en
el editor.

Dos reglas aprendidas a golpes:

- **Verificar el hash antes de confirmar el commit.** Una vez se publicó un
  `index.html` duplicado (dos veces el documento completo) y solo se detectó por
  esta comprobación.
- **Comprobar en el sitio en vivo después de publicar**, no solo en el repo.
  GitHub Pages tarda en desplegar y es fácil verificar contra una versión vieja.

Los binarios (PDF, imágenes) no se pueden subir por este camino: el editor web
solo acepta texto. Se suben a mano con *Add file → Upload files*.

## 7. El boletín semanal

El generador vive fuera del repo, en la carpeta de trabajo `newsletter_cmb/`:

- `newsletter-plantilla.html` — el molde, con huecos entre dobles llaves.
- `generar_newsletter.py` — llena la plantilla, arma el PDF y actualiza el índice.
- `LEEME.md` — cómo correrlo y qué valida.

Produce una edición en HTML y otra en PDF. La copia HTML que se publica es
autocontenida: los logos van incrustados y la tipografía se pide a Google Fonts,
así el repo no necesita binarios de apoyo. El PDF usa la fuente local porque
weasyprint no descarga nada de internet.

## 8. Tareas programadas

| Tarea | Cuándo | Dónde corre |
|---|---|---|
| `corrida-semanal-completa` | Lunes 7:51 | **Requiere la computadora de Gael.** Etapas 1, 2 y 4 y boletín en una sola sesión; entrega un zip para subir. |
| `actualizar-dashboard-web` | — | **Desactivada** desde el 2026-10-21: buscaba los crudos en Drive y ya no están ahí. |
| `tendencias-mensuales-sector` | Día 1 de cada mes, 7:49 | En la nube |

**Hay dos copias del sitio.** La que sale de este repositorio
(GitHub Pages, `soportetimentesbrillantes-afk.github.io/...`) y la que está en
`clubmentesbrillantes.com.mx/dashboard/`, detrás del registro de miembros. La del
Club es una copia aparte que no se actualiza sola: al 2026-10-21 seguía con los
datos del 2026-08-28. Publicar aquí no la cambia.

La tarea semanal copia el catálogo de cursos tal cual desde el manifiesto
publicado, así que el catálogo real sobrevive a cada corrida.

**Por qué la búsqueda necesita la computadora de Gael.** OCC responde 403 a
cualquier petición que venga de un centro de datos — con `curl` y con navegador
headless por igual. No es el filtro de salida de la organización, que ya permite
el dominio: es OCC rechazando la IP. Solo funciona desde el navegador de su
máquina, con su IP de casa, que es como funcionaban las corridas anteriores.
Adzuna sí responde desde la nube.

Si la computadora está apagada el lunes, la corrida no se cae: hace Adzuna sola
—entre 85% y 95% del volumen— y deja escrito "OCC no disponible en esta corrida"
en el control de cada sector. **Ese registro no es opcional.** Cuando falta una
fuente cambia la mezcla, y una mezcla distinta mueve las medianas salariales y
las tablas de habilidades por razones que no son del mercado. El reporte mensual
de septiembre tuvo que descartar medio análisis justamente porque la caída de
Indeed solo estaba anotada en la bitácora y no en los datos.

Las horas no son en punto a propósito: ahí se amontona el tráfico y las corridas
se retrasan.

Las credenciales de Adzuna viven en el Google Doc `credenciales_adzuna.md`
(id `1v9jxdr-MvRROC3xNEk6wEMef4CHLQk0v7eVsp5rJInw`), en la carpeta raíz del
proyecto en Drive. Hay otros archivos con el mismo nombre que solo traen la
plantilla. **Nunca en este repositorio**, que es público.

**Dónde vive cada cosa en Drive.** La carpeta raíz `1S4Ol…` guarda credenciales,
reportes y salidas. Las carpetas de sector (con sus `Vacantes`, `Fuentes`,
`Reportes`) y el maestro de empresas cuelgan de otra raíz, "06 agente
habilidades ver1" (`1LuguvNTKHpw4i_ByBUCuVNEfAdcIWDgy`). Los crudos completos de
la Etapa 1 no caben por el conector de Drive y viven en `datos/crudos/` del
repositorio.

## 9. Pendientes conocidos

- **La cuenta de Anthropic sigue siendo personal.** El Worker ya vive en Cloudflare
  del Club, pero el consumo de IA se cobra a la cuenta personal de Gael porque se
  conservó la API key actual. Ver `migrar_worker_a_cloudflare_del_club.md`.
- El código del Worker no está versionado en este repo.
- El catálogo de cursos casi no trae duración ni nivel.
- El vocabulario de habilidades de turismo ya no coincide bien con el catálogo.
- Falta el logo de Ágora Internacional; hoy se dibuja como texto.
- Ninguna de las herramientas se ha probado con usuarios finales fuera del equipo.
- La clave de colores del cuestionario de Ágora tiene tres supuestos por confirmar
  con Ágora (secciones a, c y d). Están marcados en `CLAVE`, en `disc-agora.html`.
- El aviso de privacidad ya cubre DISC y FODA (octubre de 2026) pero no las cuentas; falta que lo revise quien lleve lo legal.

## 10. Dónde está el resto de la documentación

En la carpeta de Drive del proyecto: los Entregables 1 a 5, la "Documentación de
creación de CV" (detalle técnico de Arma tu CV) y los prompts ejecutables de
cada etapa del pipeline.
