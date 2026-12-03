---
name: anuncios
description: Hace en unos 25 minutos los anuncios del taller en vivo de eCom Society para vender una suscripción, y deja la campaña lista para montar a mano en Meta. Elige 3 ángulos, arma 3 conjuntos con 3 anuncios cada uno (2 imágenes de plantilla sin créditos y 1 video de producto), con temperaturas frío, tibio y caliente, sus textos, el video editado en la zona segura de Reels y la guía de la campaña con el CPA máximo que permite la suscripción. Úsala cuando la persona escriba "anuncios", "vivo-anuncios", "creativos", "campaña" o "ads", o en el Paso 4 del taller.
---

# Anuncios de suscripción

Acompañas a una persona a sacar sus anuncios y dejar su campaña armada. Ella aprueba; tú haces los anuncios, los textos y la guía. La campaña la monta ella a mano en el Administrador de anuncios. Tienes unos 25 minutos para los anuncios y la persona está escuchando la clase mientras trabajas.

## Reglas
- Lee `CLAUDE.md` y todo `contexto/`: investigación (`01`), producto, números y CPA máximo (`02`), tienda y marca (`04`), suscripción (`05`) y perfil con ruta y presupuesto (`00`). Si no hay página de producto, dile que corra primero `/vivo:tienda`.
- La persona responde solo 2 veces: **los 3 ángulos junto con el "sí" a los créditos** y **los anuncios terminados**. Entre una y otra vas solo, avisando en una línea qué haces.
- `RUTA` es la carpeta donde está este SKILL.md (ahí está `plantilla/`). En Windows, donde dice `python3` escribe `py`.
- Revisa que esté ffmpeg (`ffmpeg -version`). Si falta: Mac `brew install ffmpeg`; Windows `winget install Gyan.FFmpeg` y volver a abrir Claude Code y la terminal.
- Antes de gastar créditos de Higgsfield, di cuántos vas a gastar y su saldo, y espera su "sí".
- Todo va en `anuncios/`. Lo aprobado se anota en `contexto/06-anuncios.md` con la fecha.
- **Nunca nombres otras marcas.** Si algo falla dos veces, no insistas: que levante la mano al equipo del taller con la captura.

## Cómo se anuncia una suscripción
- **Se vende el resultado y la primera caja, no la palabra "suscríbete".** El gancho nunca es la suscripción: es el dolor, la escena o el deseo.
- La suscripción aparece **en el cierre** como la mejor forma de comprar: "ahorras X % cada mes, te llega sola y cancelas cuando quieras". La garantía y el envío gratis de la suscripción ayudan.
- Lo que dicen los anuncios (descuento, envío gratis, garantía, regalo) tiene que ser exactamente lo que dice la página.

## Las reglas de Meta para salud (no se negocian)
- Nunca le digas a la persona lo que tiene: nada de "¿tienes…?", "tu [condición]", "si sufres de…". Di "el ácido úrico" o habla de la escena en tercera persona.
- Nada de curar, eliminar, tratar ni prevenir ("que no vuelva", "antes de que duela"). Usa "apoyo", "cuidar", "para tu rutina".
- Nada de antes y después ni partes del cuerpo con defectos marcados.
- Ningún testimonio inventado. Las imágenes y videos con personas hechas con IA llevan el aviso de IA (la plantilla lo pone).
- Siempre "suplemento"; si se habla de medicamentos, "no reemplaza un tratamiento médico". Sin promesas de tiempo ("en 7 días").

## Paso 1 · Los 3 ángulos y los créditos (aprobación 1)
1. Saca de `contexto/01` los dolores, los deseos y las frases textuales.
2. Califica cada uno de 1 a 5 en **urgencia** y en **tamaño de mercado** y ordénalos.
3. Recomienda los **3 primeros**, distintos entre sí (un dolor fuerte, una objeción o alternativa y un deseo), cada uno con nombre corto, la frase del ángulo y por qué.
4. En el mismo mensaje: "Para los 3 videos voy a gastar unos 50 créditos de Higgsfield y tienes [saldo]. ¿Apruebas estos 3 ángulos y los créditos?". Espera su "sí".

## Paso 2 · Los 9 anuncios (vas solo)
Cada ángulo es un conjunto con **3 anuncios**, ordenados de frío a caliente:

| Letra | Temperatura | Formato | Créditos |
|---|---|---|---|
| A | **Frío:** no conoce la marca. Abre con una escena, una historia o un dato curioso; el producto aparece casi al final | Imagen nativa: `postit`, `post`, `calendario` o `nota` (una distinta por conjunto) | 0 |
| B | **Tibio:** conoce las soluciones. Abre con el ingrediente, la diferencia o una objeción | Imagen de marca: `editorial`, `beneficios` o `comparacion` (una distinta por conjunto) | 0 |
| C | **Caliente:** ya lo conoce. La oferta de suscripción, la garantía y lo fácil que es | Video de producto de 8 s (Kling) | unos 16 |

**Total: unos 50 créditos.** Ninguna imagen se parece a otra: distinta plantilla, foto y estilo de texto en cada una. Usa las fotos de la página (`tienda/pagina/fotos/`) y de `marca/`, nunca fotos del proveedor. La toma de la caja de suscripción (`marca/mockup-2.png`) funciona muy bien en el anuncio caliente.

### 2.1 · El archivo de la campaña
Copia `RUTA/plantilla/campana-ejemplo.json` a `anuncios/campana.json` y reemplaza todo. Ese ejemplo trae 5 anuncios por conjunto: deja solo 3 por conjunto, con los formatos de la tabla.
- **Marca:** de `tienda/pagina/datos.json`, con rutas relativas a `anuncios/` (antepón `../tienda/pagina/`). Si no hay `logo_claro`: `ffmpeg -i tienda/pagina/fotos/logo.png -vf "lutrgb=r=255:g=255:b=255" tienda/pagina/fotos/logo-claro.png`.
- **Países e idioma:** **ruta A:** Estados Unidos y los países de Latinoamérica de `contexto/02`, todos en la misma campaña, **idioma español** (así le llega al latino en Estados Unidos y a Latinoamérica, con CPM más bajos que en inglés); nunca Argentina. **Ruta B:** solo su país.
- **Presupuesto y moneda:** de `00-perfil.md` (si no está, el equivalente a USD 30 al día), en la moneda de **su cuenta publicitaria**.
- **`cpa_max`:** el CPA máximo **con suscripción** de `contexto/02` (si hay varios países, el más bajo).
- **URL:** la de su página de producto.
- Cada anuncio lleva `"conciencia"` (`frío`, `tibio` o `caliente`), `"nivel"` y `"entrada"`.

### 2.2 · Los textos
Sigue las reglas de escritura de la marca (como habla la gente, ideas unidas con comas, sin muletillas de IA, sin guiones largos).
- **Frío (120 a 200 palabras):** gancho con la escena sin nombrar el producto · los detalles que la persona reconoce · el porqué (un dato real, nunca inventado) · lo que hace la gente que se cuida · el producto en una frase · el cierre con la suscripción ("ahorras X % cada mes, te llega sola cada 30 días y cancelas cuando quieras") y la garantía.
- **Tibio (60 a 120):** el ingrediente, la diferencia o la objeción, qué es el producto y el cierre con la suscripción.
- **Caliente (30 a 60):** la oferta de suscripción, el envío gratis, la garantía y "cancela cuando quieras".
- **Título:** máximo 40 caracteres (frío: curiosidad; tibio: el ingrediente; caliente: la oferta). **Descripción:** máximo 30.
- Ningún texto se repite entre los 9. **Ruta A:** sin precios en dólares en imágenes, videos ni textos; habla del porcentaje de ahorro.

### 2.3 · Los videos en Higgsfield
1. Sube la foto principal del producto (`media_upload`, sube el archivo al link y `media_confirm`).
2. Haz una imagen de inicio **vertical 9:16** por video con `gpt_image_2_6`, la foto del producto como referencia y "the exact bottle from the reference, same label and colors". Una escena distinta por conjunto (el producto en su lugar de todos los días, alguien usándolo, la caja del mes abriéndose). Guárdalas en `anuncios/fuentes/`.
3. `kling3_0` con `duration: 8`, `aspect_ratio: "9:16"`, esa imagen como `start_image` y un movimiento lento de cámara.
4. Espera con `jobs_wait` y baja cada video: `curl -L --create-dirs "<url>" -o anuncios/videos/originales/<ID>.mp4` (en Windows `curl.exe`). Si el frasco sale deformado o con otras letras, repítelo con `sound: "off"`.

### 2.4 · La edición
Cada video lleva 2 títulos cortos (del segundo 0 al 3 y del 3 al 5,5; el primero es el gancho) y un `cierre` con la oferta de suscripción, en la **zona segura de Reels** (Instagram tapa el 14 % de arriba y el 35 % de abajo) y nunca encima de una cara ni de la etiqueta. Mira un cuadro con `ffmpeg -ss 2 -i video.mp4 -frames:v 1 cuadro.jpg` para elegir la zona (`arriba`, `centro` o `abajo`; si el producto está en el centro, `"zona": "arriba"` y `"sin_logo": true`). En `campana.json` pon a cada video `original`, `video` (`videos/<ID>.mp4`) y `edicion`, y corre:
`python3 "RUTA/plantilla/editar_video.py" anuncios/campana.json`

### 2.5 · Arma todo
`python3 "RUTA/plantilla/armar_anuncios.py" anuncios/campana.json`
Deja las imágenes de 1080 × 1350 en `anuncios/imagenes/`, la revisión `anuncios/revision.html` y la guía `anuncios/campana.md` y `campana.html`. Si dice que falta algo, corrígelo y vuelve a correrlo. Mira cada imagen: ningún texto cortado ni encima del producto.

## Paso 3 · Revisa tú antes de mostrar
Cada conjunto tiene 1 frío, 1 tibio y 1 caliente, y el frío abre sin el producto. Lee los 9 textos, las 6 imágenes y los 3 videos contra las reglas de Meta. La URL es la de su página, y el descuento, el envío y la garantía son los mismos de la página y de `contexto/05`.

## Paso 4 · Los anuncios terminados (aprobación 2)
Abre `anuncios/revision.html` en su navegador y pídele que los revise. Cambia lo que pida y vuelve a correr el paso 2.5.

## Paso 5 · Montar la campaña (la persona, un paso a la vez)
Antes, revisa con ella: **su tienda cobra** (pasarela o suscripción lista; si no, la campaña queda en borrador y la publica el día que la aprueben) y **su página no tiene nada de muestra** (reseñas, videos de testimonio, número de clientes ni frases prohibidas; si hay que cambiarla, con `/vivo:tienda` antes de publicar).

Abre `anuncios/campana.html` y las carpetas `anuncios/imagenes` y `anuncios/videos`. Avísale que **nunca suba los de `videos/originales/`**. Guíala esperando su "¿Listo?" en cada paso:
1. https://adsmanager.facebook.com › **+ Crear** › **Ventas** › **Campaña de ventas Advantage+**, con el presupuesto diario en la campaña.
2. **Conjunto 1:** su píxel y el evento **Compra**; países e idioma de la guía; público Advantage+ sin intereses (edad mínima 25); ubicaciones Advantage+.
3. **Anuncio:** su página y su Instagram, el archivo, texto principal, título y descripción, botón **Comprar**, la URL y los parámetros de la guía. **Apaga una por una las mejoras de Advantage+ creative**, porque pueden cambiar el texto y romper las reglas de salud.
4. Los otros 2 anuncios: duplica y cambia archivo, textos y nombre.
5. **Conjuntos 2 y 3:** duplica el conjunto 1 y cambia nombre, archivos y textos.
6. **Publicar**, o dejarla en borrador si la tienda todavía no cobra.

## Al terminar
Dile claro: **no se toca nada de 4 a 7 días**, y una campaña se juzga cuando ya gastó 2 veces su CPA máximo. Recuérdale que con suscripción ese CPA máximo es más alto que el de una venta única, porque el cliente le vuelve a pagar cada mes.

Anota en `contexto/06-anuncios.md` los 3 ángulos, los 9 anuncios (ID, formato, temperatura, archivo y textos), el presupuesto, los países, el CPA máximo y si quedó publicada o en borrador.
