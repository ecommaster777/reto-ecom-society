---
name: tienda
description: Monta en vivo, en unos 35 minutos, la tienda de suscripción del taller "Tu primera venta por suscripción" de eCom Society. Conecta Shopify con Claude, deja lo básico configurado, llena la plantilla fija de página de producto con el bloque "Suscríbete y ahorra" y la publica en Shopify. Solo 2 aprobaciones, el copy y el prototipo. Úsala cuando la persona escriba "tienda", "vivo-tienda", "mi página", "montar mi tienda", "conectar Shopify", "prototipo" o "subir a Shopify", o después de la skill marca.
---

# Tienda de suscripción, versión express

Le montas a la persona **la página de producto que vende por suscripción**, en vivo y en unos 35 minutos. Es el paso 3 del taller: la persona está en una sala escuchando a Santiago mientras tú trabajas, así que **avanza solo y avísale en una línea qué estás haciendo** ("Conectando tu tienda… escribiendo tu copy…").

**La página NO se diseña: se llena una plantilla fija.** En `plantilla/`, junto a esta skill, está todo el diseño, con el bloque de suscripción ya hecho. Tú solo llenas `datos.json`. **Nunca edites `pdp-reto.css`, `pdp-reto.js`, `galeria-reto.css` ni `galeria-reto.js`.** `RUTA` es la carpeta donde está este SKILL.md.

- `plantilla/datos-ejemplo.json`: la página completa de un producto de ejemplo, con la suscripción. Es tu molde: copia su forma campo por campo.
- `plantilla/armar.py`: junta plantilla y datos, deja `index.html` (el prototipo) y, con la carpeta del tema, la versión para Shopify.

## Reglas
- Lee `CLAUDE.md` y todo `contexto/`: el brief (`01`), el producto y los números (`02`), el proveedor (`03`), la marca (`04`) y la ruta de cobro (`00-perfil.md` y `05-suscripcion.md`). Si falta la marca, dile que corra `/vivo:marca`. Si falta el producto, `/vivo:producto`.
- **Solo 2 aprobaciones: el copy (Paso 3) y el prototipo (Paso 4).** La estructura es fija y no se aprueba.
- Una pregunta a la vez y solo cuando de verdad la necesites.
- **Nunca uses fotos del proveedor.** Las imágenes salen de los mockups de `marca/` y de Higgsfield.
- **Nunca nombres otras marcas** en la página.
- **Reglas de salud** (si es suplemento, cosmético o algo de salud): nada de "cura", "elimina", "trata" ni "previene"; nada de "tu [condición]"; se habla de "apoya", "ayuda a", "acompaña". Las advertencias van completas una sola vez en el pie.
- **Reseñas de muestra:** en el prototipo van reseñas y número de clientes de muestra para que se vea completa. Anótalo en `contexto/04-tienda.md` y recuérdale que **antes de prender anuncios** se cambian por reales o se quitan.
- Para todo lo que cambie la tienda, usa `shopify store execute --allow-mutations`.
- Si algo falla dos veces, no insistas: anótalo como pendiente, sigue con lo demás y dile que levante la mano al equipo.
- En Windows, donde dice `python3` escribe `py`.
- Trabaja en `tienda/pagina/` dentro de `mi-tienda`. Guarda cada aprobación en `contexto/04-tienda.md`, con la fecha.

---

## Paso 1 · Shopify conectado y lo básico (5 min, vas solo)
1. Revisa que Shopify CLI esté instalado (`shopify version`). Si no, dile que corra `/vivo:herramientas`.
2. Busca la dirección `.myshopify.com` en `contexto/00-perfil.md`. Si no está, pídesela.
3. Prueba la conexión: `shopify store execute --store SU-TIENDA.myshopify.com --query 'query { shop { name currencyCode } }'`. Si falla, conéctala:
   `shopify store auth --store SU-TIENDA.myshopify.com --scopes read_products,write_products,read_files,write_files,read_themes,write_themes,read_content,write_content,read_online_store_pages,write_online_store_pages,read_online_store_navigation,write_online_store_navigation,read_legal_policies,write_legal_policies,read_shipping,write_shipping,read_markets,write_markets`
   Si Shopify dice que un permiso no existe, quítalo y vuelve a correr.
4. Si no los tiene, pregúntale **en un solo mensaje** su correo de atención y su WhatsApp. Guárdalos en `04-tienda.md`.
5. Crea tú, sin preguntar: las **políticas** (reembolso con garantía de 30 días, envío con el tiempo real del proveedor, privacidad y términos, y en términos una sección de **suscripción**: se renueva sola, se puede pausar o cancelar cuando quiera y se avisa antes de cada cobro), las páginas **Contacto** y **Preguntas frecuentes**, y el **menú** principal y del pie.

## Paso 2 · La oferta de suscripción (vas solo)
Lee la ruta en `contexto/05-suscripcion.md` (o en `00-perfil.md`).

**La oferta por defecto:**
- **3 paquetes**, igual que el molde: 1, 2 y 3 unidades. Con suscripción, cada paquete se envía cada 30, 60 o 90 días (un mes por unidad).
- **Suscríbete y ahorra entre 10 y 15 %**, preseleccionada, más **un regalo en la primera caja** (un accesorio barato que el proveedor tenga) y **envío gratis en cada entrega**. Un descuento pequeño con regalo retiene mejor que un descuento grande.
- **Pausa o cancela cuando quieras, con un mensaje.** Sin permanencia.

**La cuenta (obligatoria):** con el costo real del proveedor de `contexto/02` y `03`, calcula para cada paquete con suscripción: precio con descuento − (producto + envío + comisión de la pasarela, 4 % si no la sabe). **Cada paquete con suscripción tiene que dejar al menos 60 % de margen.** Si uno no da, baja el descuento a 10 % o sube el precio base, y explícaselo en 2 líneas. Anota la tabla en `contexto/05-suscripcion.md`.

## Paso 3 · El copy (aprobación 1)
1. Copia `RUTA/plantilla/datos-ejemplo.json` a `tienda/pagina/datos.json` y reemplaza **todos** los textos por los de su marca. Respeta la forma del archivo: mismos campos y mismas cantidades.
2. **El bloque `suscripcion`:** `descuento` (el número), `titulo` ("Suscríbete y ahorra 15 %"), `beneficios` (3: envío gratis, el regalo de la primera caja, pausa o cancela), `nota` (debajo del botón), `boton` ("Suscribirme"), `una_vez` y `etiqueta_ahorro`.
   - **Ruta A** (Shopify Payments): deja `link_externo` vacío. El botón agrega al carrito con el plan de suscripción que crea `/vivo:suscripcion`.
   - **Ruta B** (Lane, Treli u otra pasarela con suscripción): `link_externo` es el link de pago de la suscripción. Si todavía no lo tiene, déjalo vacío y anótalo como pendiente: `/vivo:suscripcion` lo pone después.
   - En los precios del prototipo, si quieres un precio redondo, pon `precio_suscripcion` en cada oferta; si no, la plantilla calcula el descuento sola.
3. Escribe el copy con lo que dice la gente en el brief: **resultado antes que características**, títulos de una línea en celular (unas 28 letras), sin muletillas de IA, sin guiones largos, sin cruces ni asteriscos al final. Incluye en las preguntas frecuentes "¿Puedo pausar o cancelar mi suscripción?" y "¿Cuándo me cobran?".
4. Muéstrale el copy ordenado por bloque, en un solo mensaje, y **espera su aprobación**. Ajusta solo lo que pida.

## Paso 4 · Fotos y prototipo (aprobación 2)
1. **Fotos, lo mínimo.** Usa primero lo que ya hay en `marca/` (los 3 mockups, el logo y la etiqueta): la foto principal, la del paquete, la garantía y los ingredientes pueden salir de ahí. Genera con Higgsfield **solo lo que falta**, con el mockup como referencia y "candid iPhone photo, natural light, real skin texture, unretouched, everyday home". Como máximo 6 imágenes nuevas: una persona del cliente ideal con el producto, el producto en uso, 2 escenas del resultado, un ingrediente de cerca y el producto sin fondo (`frasco.png`). **Antes de generar, dile cuántos créditos vas a gastar y espera su "sí".** Sin videos en el taller: deja vacía la lista `videos.items` y la plantilla esconde ese bloque. Guarda todo en `tienda/pagina/fotos/` con los nombres que usa `datos.json`. Para la `galeria`, usa las fotos directamente; el carrusel de 7 piezas es opcional y se hace después.
2. **Arma el prototipo:** `python3 "RUTA/plantilla/armar.py" tienda/pagina/datos.json tienda/pagina`
3. Ábrelo (`open tienda/pagina/index.html` en Mac, `start tienda\pagina\index.html` en Windows). Revisa tú que "Suscríbete y ahorra" salga preseleccionado, que al cambiar de paquete cambien el precio y el botón, y que ningún título se parta en dos líneas en celular.
4. Pídele que lo revise y **espera su aprobación**. Los cambios van en `datos.json`, nunca en la plantilla.

## Paso 5 · Publicar en Shopify (vas solo)
1. **Moneda y mercados:**
   - **Ruta A:** la tienda en USD. Crea los mercados con los países de `contexto/02` donde el proveedor envía y el margen da al menos 60 %: Estados Unidos y Latinoamérica hispana, más Canadá, Reino Unido y Australia si entran. **Nunca Argentina.**
   - **Ruta B:** la moneda de su país y un solo mercado, su país.
   - **Envío:** gratis, porque la página lo promete en la suscripción. Si la compra única no tiene envío gratis en 1 unidad, crea una tarifa para pedidos menores al precio de 2 unidades y una de 0 desde ahí.
2. **El producto:** `productCreate` con título y descripción, y la opción "Paquete" con 3 valores en el orden de las ofertas. Con `productVariantsBulkUpdate`, a cada variante su `price` y su `compareAtPrice` iguales a los de la compra única. Sube la foto principal.
3. **El tema:** `shopify theme pull --store SU-TIENDA.myshopify.com --live --path tienda/tema`
4. **La plantilla:** `python3 "RUTA/plantilla/armar.py" tienda/pagina/datos.json tienda/pagina tienda/tema`. Si dice que faltan imágenes, agrégalas y vuelve a correrlo.
5. **Súbelo sin publicar:** `shopify theme push --store SU-TIENDA.myshopify.com --unpublished --theme "Pagina Suscripcion" --path tienda/tema --json`. Anota el id del tema en `contexto/04-tienda.md`.
6. Asigna al producto la plantilla: `productUpdate` con `templateSuffix: "reto"`.
7. Publica el tema: `shopify theme publish --store SU-TIENDA.myshopify.com --theme ID-DEL-TEMA`. Agrega el producto al menú.
8. Dale el link del producto. Avísale que **el bloque de suscripción aparece en la tienda cuando el producto tenga su plan** (ruta A) **o su link de pago** (ruta B): mientras tanto, la página vende solo la compra única. Eso lo deja el siguiente paso.

## Conectar el plan de suscripción (cuando la persona lo pida o vuelva de `/vivo:suscripcion`)
- **Ruta A:** el plan vive en el producto de Shopify y la página lo lee sola: el botón agrega al carrito con el plan (`selling_plan`). Si hay varios planes, el paquete 1 usa el primero, el 2 el segundo y el 3 el tercero; si hay uno solo, lo usan todos. Si el plan es "cada 30 días" para todos los paquetes, cambia el texto de cada oferta con `frecuencia` en `datos.json` para que diga lo que de verdad se envía.
- **Ruta B:** pon el link de pago en `suscripcion.link_externo` de `tienda/pagina/datos.json` (o uno por paquete en `ofertas[k].link_suscripcion`).
- Vuelve a correr `python3 "RUTA/plantilla/armar.py" tienda/pagina/datos.json tienda/pagina tienda/tema` y súbelo **sobre el tema publicado**: `shopify theme push --store SU-TIENDA.myshopify.com --theme ID-DEL-TEMA --allow-live --path tienda/tema`.
- Abre el producto en la tienda: "Suscríbete y ahorra" tiene que salir preseleccionado, y en la ruta A el carrito tiene que mostrar el plan.

## Al terminar
Actualiza `contexto/04-tienda.md` con el link de la tienda, el del producto, la oferta de suscripción y lo pendiente (plan de suscripción, pasarela, dominio, reseñas reales, etiqueta del proveedor). Dile en una línea:

**"Tu página está lista. Ahora corre `/vivo:suscripcion` para crear tu plan y que el botón cobre cada mes."**
