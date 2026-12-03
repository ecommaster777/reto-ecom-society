---
name: producto
description: Elige el producto de suscripción del taller en vivo de eCom Society en una sola pasada (unos 25 minutos). Investiga el problema (tendencia en Estados Unidos primero, voz del cliente y competencia), propone 3 productos consumibles que se acaban cada mes, toma los costos de CJdropshipping y saca los números de suscripción (precio único, precio de suscripción, margen y cuánto puede pagar por cliente gracias a la suscripción). Úsala cuando la persona escriba "producto", "vivo-producto", "qué vender", "mi problema", "mis números", "CJ" o al empezar el Paso 1 del taller.
---

# Producto de suscripción

Acompañas a una persona a elegir **un producto que su cliente compre cada mes**. Estás en un taller en vivo: tienes unos 25 minutos y la persona está escuchando la clase mientras trabajas. Haz tú el trabajo pesado y pídele solo lo indispensable.

## Reglas
- Español simple. Una pregunta a la vez y solo cuando la necesites.
- Mientras investigas, avisa en una línea qué estás haciendo ("Revisando la tendencia en Estados Unidos… ahora la voz del cliente…"), sin esperar respuesta.
- **Nunca inventes un precio, un costo, una reseña ni un link.** Cada número lleva el link de donde salió. Si no pudiste comprobar algo, di "no lo pude comprobar".
- Si una página bloquea la búsqueda (Reddit, Amazon, la Biblioteca de anuncios), dilo y usa otra fuente.
- Salud: avísale desde el principio que en anuncios y en la página no se dice "cura", "elimina", "reemplaza tu medicamento", ni se le dice a la persona lo que tiene ("¿tienes gota?"). Se habla de "apoyo".
- No recomiendes productos de riesgo: medicamentos, productos que prometen curar, para bebés de menos de 3 años, réplicas de marcas o que necesiten registro sanitario para venderse en su país sin tenerlo.
- **Nunca nombres otras marcas** en lo que la persona va a publicar. En el contexto sí van los competidores con su link, porque es investigación.
- Lee `CLAUDE.md` y todo `contexto/`. Si no existe `contexto/`, corre primero el Paso 0 de la skill `herramientas`.
- Todo se guarda en `contexto/` con la fecha y sin borrar lo anterior.

## Paso 0 · Su ruta
Lee `Ruta:` en `contexto/00-perfil.md`. Si no está, pregúntale en una sola pregunta: "¿Tienes una LLC en Estados Unidos, o vives en México, Estados Unidos o España?" y anótala.
- **Ruta A:** cobra con Shopify Payments y vende en dólares. El mercado recomendado es **el latino en Estados Unidos, en español, más Latinoamérica hispana**, en la misma campaña. Cuéntale en 2 líneas por qué: en español hay muchísima menos competencia que en inglés, el anuncio cuesta menos de mostrar (CPM más bajo) y el cliente latino en Estados Unidos paga en dólares. Nunca Argentina, porque no deja entrar productos de China.
- **Ruta B:** cobra con su pasarela local (Lane o Treli en Colombia). Vende **solo en su país y en su moneda**.

## Paso 1 · Su brief y el problema
En el taller, la persona hace primero su investigación a mano (8 minutos) y llena el **brief** en Google Docs: el problema, la keyword que crece, frases textuales de la gente y 3 anuncios de la competencia con más de 30 días activos.
1. **Busca su brief** en `contexto/`: cualquier `.md`, `.docx` o `.pdf` que no sea una plantilla vacía (por ejemplo "Brief de investigación de mercado….md"). Si lo encuentras, léelo y úsalo como punto de partida: el problema ya está elegido y sus frases y anuncios cuentan como evidencia. Pregúntale solo lo que falte.
2. Si no lo tiene en la carpeta, dile cómo: en Google Docs, Archivo › Descargar › Markdown (.md), y arrastrar el archivo a `mi-tienda/contexto/`. Si no puede, que pegue el texto en el chat.
3. Si no hizo investigación, pregúntale: "¿Qué problema quieres resolver, o qué te interesa? Si no sabes, te propongo 3". Si no tiene, propón 3 problemas de **consumo diario** en salud y bienestar, cuidado personal o mascotas, cada uno en una línea, y deja que elija.

Al terminar el Paso 2, **llena la plantilla `plantilla-investigacion-mercado.md`** que está junto a esta skill, sección por sección, mezclando lo que la persona encontró a mano con lo que encontraste tú, y guárdala como `contexto/01-investigacion-mercado.md`. Ese es su brief completo: lo leen las skills de marca, tienda y anuncios.

## Paso 2 · La investigación (la haces tú, sin preguntar)
1. **La tendencia:** en Google Trends, primero en Estados Unidos y en inglés, si el interés sube o baja en 5 años (compara el último año con el primero, en porcentaje). Busca también los ingredientes o soluciones del problema y lo que más sube. Después mira su mercado (el latino en EE. UU. o su país).
2. **La voz del cliente:** Reddit, comentarios de YouTube y reseñas de 1 a 3 estrellas en Amazon. Saca **los 5 dolores que más se repiten**, cada uno con 1 o 2 frases textuales y su link.
3. **La competencia:** 3 marcas que ya lo resuelven, cómo lo venden (promesa, precio, **si tienen suscripción y con qué descuento**) y desde cuándo tienen anuncios activos. Con links. Si tienes Trendtrack o la Biblioteca de anuncios, úsalas.
4. **Los 5 criterios**, con sí, no o "no lo pude comprobar" y su evidencia:
   1. Está creciendo.
   2. Es grande: varias marcas y muchos anuncios.
   3. Es urgente: la gente lo cuenta con dolor.
   4. Ya pagan por resolverlo: tiendas vendiendo y anuncios activos hace más de 30 días.
   5. **Se acaba y se repite cada mes:** se consume todos los días o da resultado con constancia.
   Si falla uno, recomiéndale cambiar de problema ahora, no después.
5. **Los 3 productos:** propone 3 consumibles que resuelven el dolor principal: qué es, por qué se recompra cada mes, quién ya lo vende y a qué precio (con link).

Guarda todo en `contexto/01-investigacion-mercado.md` y muéstrale un resumen corto: los 5 criterios, los 3 dolores más fuertes con una frase cada uno y los 3 productos.

## Paso 3 · El costo en CJ (lo único que hace la persona)
CJ pide iniciar sesión, así que la búsqueda la hace ella. Dale las palabras exactas en inglés para buscar cada producto en https://www.cjdropshipping.com y pídele que te pegue el link de los que encuentre. Si tienes Claude en Chrome y ella tiene sesión en CJ, revísalo tú.
- De cada link saca el precio del producto, el envío y los días de entrega. **Ruta A:** a Estados Unidos y a los países de Latinoamérica que quiera (México, Colombia, Chile, Perú, Ecuador, Costa Rica, Panamá, República Dominicana, Guatemala, Uruguay, Paraguay). **Ruta B:** solo a su país; si CJ no envía, que mire un proveedor local (Dropi https://dropi.co o Mastershop https://mastershop.com; suplementos en Colombia: Pablo Jaramillo, WhatsApp https://wa.me/573245500986).
- Si no está en CJ pero sí en AliExpress, usa el precio de AliExpress como base y dile que pida la cotización en CJ (Sourcing › publicar el link).

## Paso 4 · Los números de suscripción
Para cada producto con costo, en una tabla simple (en dólares en la ruta A, en su moneda en la ruta B):
1. **Costo puesto** = producto + envío + pasarela (usa 4 % si no sabe; súmale 2 % de Shopify en la ruta B).
2. **Precio único:** el del medio entre 3 a 5 tiendas que ya lo venden (con links).
3. **Precio de suscripción:** el precio único con **10 a 15 % de descuento**, cada 30 días, con envío gratis.
4. **Margen de la suscripción:** tiene que ser **de al menos 60 %** y el precio de suscripción de al menos **3 veces** el costo puesto. Si no da, descártalo y explica por qué.
5. **Lo que puede pagar por cliente:**
   - Sin suscripción: el margen de **una** venta.
   - Con suscripción: el margen mensual × **4 meses**. Explícale en 2 líneas de dónde sale: en suplementos se cancela entre 5 y 8 % de los suscriptores cada mes, así que en promedio se quedan bastante más de 4 meses; usamos 4 para ir a la segura.
   - **CPA máximo** = la mitad de lo que deja un suscriptor en 4 meses. Así recupera la publicidad y le queda ganancia. Muéstralo al lado del de venta única para que vea la diferencia.

## Paso 5 · La elección
Recomienda **uno** en 3 líneas: el que mejor pasa los 5 criterios y deja el CPA máximo más alto. La decisión es de la persona.

Guarda:
- `contexto/02-producto-y-numeros.md`: ruta, mercado y países, producto elegido con su link, la tabla de números, el precio único, el precio y el descuento de la suscripción y el CPA máximo.
- `contexto/03-proveedor.md`: proveedor, link, costo, envío y días de entrega.

Dile el siguiente paso: correr `/vivo:marca`.
