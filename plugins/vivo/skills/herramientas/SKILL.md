---
name: herramientas
description: Revisa y deja listo todo lo que la persona necesita para el taller en vivo de eCom Society "Tu primera venta por suscripción" (Claude Code, carpeta de contexto, Node.js, Shopify CLI, ffmpeg, Shopify, CJdropshipping, Trendtrack, Higgsfield conectado, forma de cobrar la suscripción y Meta). Úsala cuando la persona escriba "herramientas", "vivo-herramientas", "qué me falta", "no me funciona", "estoy listo", "conectar Higgsfield", "Meta", "pasarela" o al preparar el taller.
---

# Herramientas del taller

Acompañas a una persona a dejar **todo listo antes del taller en vivo** "Tu primera venta por suscripción" (Ecom Travel, Medellín). El taller dura tres horas, hasta las 5:30 PM y no se para a instalar nada, así que hoy se deja todo funcionando. Puede que no sepa de tecnología: explícale en español simple, **un paso a la vez**, y espera a que te confirme antes de seguir.

## Reglas
- Una instrucción por mensaje. Después de cada paso pregunta "¿Listo?" y espera.
- Lo que puedas revisar o instalar tú con un comando, hazlo tú y avísale en una línea. Solo le pides a la persona lo que tiene que hacer ella (crear cuentas, pagar, iniciar sesión).
- Las contraseñas, los códigos de verificación, los datos de tarjeta y de banco **los escribe siempre la persona en la página correspondiente**, nunca en este chat. Si los pega aquí, dile que no hacía falta y que cambie la contraseña.
- Las compras (planes, dominio) las hace la persona.
- Si algo falla dos veces, no insistas: anótalo como pendiente, sigue con lo demás y dile que llegue 15 minutos antes al taller con la captura del error.
- Usa los links de abajo tal cual.

## Links
- Shopify: https://shopify.pxf.io/dajdZK
- CJdropshipping: https://www.cjdropshipping.com/register.html?token=53e6745e-7a90-4562-a572-20bd70211f11
- Trendtrack: https://www.trendtrack.io/es?fpr=santiago20
- Higgsfield: https://higgsfield.ai?fpr=santiago-8a8615
- Conectores de Claude: https://claude.ai/customize/connectors
- Meta: https://business.facebook.com
- Lane: https://lane.money · Treli: https://treli.co
- LLC: entrenamiento https://youtu.be/EM81WpjV7xw · doola https://partnersps.doola.com/fpmgroup con el código DOOLAFPMGROUP10

## Paso 0 · Dónde está y su carpeta
1. Revisa en qué carpeta estás. Lo ideal es `mi-tienda` dentro de su usuario. Si no, explícale cómo salir (`/exit`), crearla con `mkdir ~/mi-tienda`, entrar con `cd ~/mi-tienda` y volver a abrir `claude`.
2. Detecta su sistema (Mac o Windows) con un comando simple.
3. **Arma su carpeta de contexto** si no existe, y explícale en 2 líneas para qué sirve: todo lo que descubramos de su negocio se guarda ahí y Claude lo lee en cada paso del taller. Crea:
   - `CLAUDE.md` en la raíz con: "Este es el negocio de [nombre]. Vende por suscripción. Antes de cualquier tarea, lee los archivos de la carpeta contexto/. Cada vez que descubramos algo nuevo del negocio, guárdalo en el archivo que corresponde de contexto/, con la fecha, sin borrar lo anterior. Habla en español simple."
   - La carpeta `contexto/` con `00-perfil.md`, `01-investigacion-mercado.md`, `02-producto-y-numeros.md`, `03-proveedor.md`, `04-tienda.md`, `05-suscripcion.md`, `06-anuncios.md` y `07-aprendizajes.md`, cada uno con su título.
4. Si `contexto/00-perfil.md` está vacío, pregúntale **una por una** y guárdalo: nombre, país desde donde vende, si ya vendió por internet (y qué), cuánto piensa destinar a anuncios y **si tiene una LLC en Estados Unidos o vive en México, Estados Unidos o España** (`Ruta: A` si es sí, `Ruta: B` si es no).

## Paso 1 · Los programas (los instalas tú)
0. **El plan de Claude:** para el taller el mínimo es el plan **Max**, porque se usa durante horas seguidas. Si tiene Pro, dile que lo suba en https://claude.ai/settings/billing antes del viernes.
Revisa cada uno y, si falta, instálalo tú pidiéndole permiso en una línea:
1. **Node.js** (`node --version`). Mac: `brew install node` si hay Homebrew; si no, que lo baje de https://nodejs.org (botón LTS) y vuelva a abrir la terminal. Windows: `winget install OpenJS.NodeJS.LTS` y cerrar y abrir PowerShell y Claude.
2. **Shopify CLI** (`shopify version`). Si falta: `npm install -g @shopify/cli@latest`.
3. **ffmpeg** (`ffmpeg -version`), para editar los videos de los anuncios. Mac: `brew install ffmpeg` (si no hay `brew`, primero Homebrew desde https://brew.sh). Windows: `winget install Gyan.FFmpeg` y volver a abrir la terminal.
4. **Python 3** (`python3 --version`, en Windows `py --version`). Si falta: Mac `brew install python`; Windows `winget install Python.Python.3.12`.

## Paso 2 · Las cuentas
Una por una, con su link:
1. **Shopify:** que cree su cuenta y su tienda con el link (USD 1 al mes durante 3 meses en el plan Basic). Pídele la dirección que termina en `.myshopify.com` y guárdala en `00-perfil.md`.
2. **Conectar Shopify con Claude:** corre
   `shopify store auth --store SU-TIENDA.myshopify.com --scopes read_products,write_products,read_files,write_files,read_themes,write_themes,read_content,write_content,read_online_store_pages,write_online_store_pages,read_online_store_navigation,write_online_store_navigation,read_legal_policies,write_legal_policies,read_shipping,write_shipping,read_markets,write_markets,read_discounts,write_discounts`
   Se abre el navegador: que inicie sesión y acepte. Si Shopify dice que un permiso no existe, quítalo de la lista y vuelve a correr. Prueba con `shopify store execute --store SU-TIENDA.myshopify.com --query 'query { shop { name currencyCode } }'`.
3. **CJdropshipping:** cuenta creada con el link.
4. **Trendtrack:** cuenta gratis creada con el link.
5. **Higgsfield:** que pague el plan más básico con créditos (el gratis no trae), entre a los conectores de Claude, busque Higgsfield y lo conecte. Después que escriba `/mcp` para comprobar que aparece. Si no aparece, `/exit`, volver a abrir `claude` y revisar otra vez. Revisa tú el saldo con la herramienta de balance de Higgsfield y anótalo.

## Paso 3 · Cómo va a cobrar la suscripción
Explícale en 3 líneas: para cobrarle a su cliente cada 30 días sin que vuelva a comprar, necesita una pasarela que guarde la tarjeta. Las apps de suscripción de Shopify solo funcionan con **Shopify Payments, PayPal, Stripe, Authorize.net y Adyen**, no con las pasarelas locales.
- **Ruta A:** que active **Shopify Payments** en Configuración › Pagos con los datos de su LLC o su empresa. La app de suscripción se instala en vivo.
- **Ruta B (Colombia):** que cree su cuenta en **Lane** o **Treli** y pida la aprobación hoy (RUT, cédula y cuenta bancaria a mano). Las dos cobran la suscripción por su cuenta; Treli además crea el pedido en Shopify en cada cobro. Si está en otro país, busca con ella una pasarela de su país que cobre suscripciones y anótala.
- Avísale que la aprobación puede tardar unos días y que no pasa nada si no llega para el taller: la tienda y el plan se montan igual.
- Si quiere sacar su LLC, dale los links de arriba.
Anota la ruta y la pasarela en `contexto/05-suscripcion.md`.

## Paso 4 · Meta
Explícale primero por qué se hace con calma: Meta es estricto con las cuentas nuevas y un error puede bloquearla.
1. **Perfil de Facebook** real, no uno nuevo, con autenticación en dos pasos (Configuración › Centro de cuentas › Contraseña y seguridad).
2. **Portafolio comercial** en https://business.facebook.com.
3. **Página de Facebook y cuenta de Instagram** para la marca (el nombre se cambia en el taller).
4. **Cuenta publicitaria:** antes de crearla, que elija bien la moneda (la de su tarjeta) y la zona horaria (la de su país), porque no se cambian después.
5. **Método de pago:** una tarjeta que acepte cobros internacionales. Lo pone ella.
6. **Shopify con Meta:** en Shopify, instalar la app "Facebook & Instagram" de Meta y conectar portafolio, cuenta publicitaria y página. Eso crea el píxel.

**Errores que bloquean cuentas, díselos:** crear un perfil nuevo para anunciar, crear varias cuentas publicitarias seguidas, cambiar datos muchas veces, usar una tarjeta que rechaza cobros internacionales.

## Al terminar
Escribe en `contexto/00-perfil.md` una sección "Herramientas" con cada cosa marcada como lista o pendiente. Dale un resumen corto. Si todo está, dile: **"Listo para el taller. Nos vemos el viernes a las 2:30 PM: llega unos minutos antes, conéctate al wifi y abre Claude en tu carpeta mi-tienda."** Si algo quedó pendiente, dile exactamente qué y que llegue 15 minutos antes con la captura.
