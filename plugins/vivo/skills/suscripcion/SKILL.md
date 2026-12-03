---
name: suscripcion
description: Deja funcionando el cobro por suscripción de la tienda del taller en vivo de eCom Society en unos 10 minutos. Ruta A (Shopify Payments): instala y configura Loop o Shopify Subscriptions, crea el plan cada 30 días con el descuento aprobado, lo asigna al producto y prueba el carrito. Ruta B (pasarela local): crea el plan en Lane o Treli y pone su link de pago en la página. Incluye lo mínimo de retención (bienvenida, aviso antes del cobro y cancelar fácil). Úsala cuando la persona escriba "suscripción", "vivo-suscripcion", "Loop", "Lane", "Treli", "plan mensual" o "cobro recurrente", o después de la skill tienda.
---

# Suscripción

Dejas a la persona cobrando cada 30 días sin que su cliente vuelva a comprar. Tienes unos 10 minutos.

## Reglas
- Lee `CLAUDE.md` y todo `contexto/`: la ruta en `00-perfil.md`, el precio y el descuento de suscripción en `02-producto-y-numeros.md`, la tienda en `04-tienda.md` y lo que ya haya en `05-suscripcion.md`. Si la página no está montada, dile que corra primero `/vivo:tienda`.
- Una instrucción por mensaje cuando la persona tenga que hacer clic. Lo que puedas hacer tú (con `shopify store execute --allow-mutations` o con Claude en Chrome en su administrador, donde ella ya inició sesión), hazlo tú y avísale en una línea.
- Las contraseñas, los datos bancarios, de identidad y de tarjeta los pone siempre la persona en la página, nunca en el chat.
- Sé honesto con lo que no está comprobado: dilo como "esto no lo pude comprobar".
- Todo va a `contexto/05-suscripcion.md` con la fecha.

Explícale primero, en 2 líneas: las apps de suscripción de Shopify solo cobran cada mes con **Shopify Payments, PayPal, Stripe, Authorize.net o Adyen**. Por eso la ruta A se hace dentro de Shopify y la ruta B con una pasarela local que cobra la suscripción por su cuenta.

---

## Ruta A · Shopify Payments + app de suscripción

1. **Revisa Shopify Payments.** En Configuración › Pagos tiene que estar activo. Si no lo está, que lo active ella con los datos de su LLC o su empresa. Mientras lo aprueban, se sigue igual.
2. **Elige la app** (recomiéndale Loop):
   - **Loop Subscriptions:** gratis hasta 50 suscripciones activas. Trae portal del cliente, flujos para evitar cancelaciones y reintentos de cobro. Es la recomendada para crecer.
   - **Shopify Subscriptions:** la app oficial de Shopify, gratis y más simple.
   Que la instale desde la tienda de apps de Shopify (búsqueda "Loop Subscriptions" o "Shopify Subscriptions") y acepte los permisos.
3. **Crea el plan.** Con Claude en Chrome en la app, o guiándola clic a clic:
   - Nombre visible: "Suscríbete y ahorra".
   - Frecuencia: **un plan por paquete, en el mismo orden de las ofertas de la página**: 1 unidad cada 30 días, 2 unidades cada 60 días y 3 unidades cada 90 días (así cada paquete dura lo que tarda en acabarse). Si la página vende solo 1 unidad, basta un plan cada 30 días. La página toma el plan 1 para el paquete 1, el 2 para el 2 y el 3 para el 3: si creas uno solo, todos los paquetes se enviarían cada 30 días.
   - Descuento: el porcentaje aprobado en `contexto/02` (entre 10 y 15 %), igual en los 3 planes.
   - Productos: el producto de la tienda, con todas sus variantes.
   - Si la app lo permite, que la opción de suscripción aparezca **preseleccionada**.
4. **Comprueba que el producto tiene el plan.** Corre
   `shopify store execute --store SU-TIENDA.myshopify.com --query 'query { products(first: 5) { nodes { title sellingPlanGroups(first: 5) { nodes { name sellingPlans(first: 5) { nodes { id name } } } } } } }'`
   Tiene que aparecer el plan dentro del producto. Anota el `id` del plan en `contexto/05-suscripcion.md`: la página lo usa para que el botón agregue la suscripción. Si la consulta da error de permisos, revísalo en el administrador: en la página del producto tiene que salir la sección "Opciones de compra" con el plan.
5. **Conecta el plan con la página.** Corre la skill `/vivo:tienda` y pídele "conecta el plan de suscripción", para que vuelva a armar y subir la página con el plan.
6. **Prueba el carrito.** Activa el modo de prueba de Shopify Payments (Configuración › Pagos › Shopify Payments › Administrar › Habilitar modo de prueba). Que haga una compra eligiendo la suscripción con la tarjeta de prueba `4242 4242 4242 4242`, cualquier fecha futura y cualquier CVV. En el checkout tiene que decir cada cuánto se renueva (30, 60 o 90 días según el paquete). Revisa que el pedido llegue y que la suscripción aparezca en la app. **Después apaga el modo de prueba**, o no va a poder cobrar de verdad.

---

## Ruta B · Pasarela local (Colombia: Lane o Treli)

Explícale: la suscripción se cobra **por fuera del carrito de Shopify**. El botón de suscripción de su página lleva al link de pago de la pasarela, y la pasarela guarda la tarjeta y cobra cada mes. Si todavía no le aprueban la cuenta, deja todo montado y lo activa cuando la aprueben.

**Si usa Lane** (https://lane.money):
1. En su panel de Lane, que cree un **plan de suscripción**: nombre del producto, precio de suscripción en pesos (de `contexto/02`), cobro mensual y, si lo quiere, un periodo de prueba. Guíala clic a clic o hazlo con Claude en Chrome.
2. Que copie el **link de pago del plan** y te lo pegue.
3. **El pedido en Shopify:** no pude comprobar que la conexión de Lane con Shopify cree el pedido de cada renovación. Hasta que lo confirme con Lane, cada vez que Lane cobre, el pedido se crea a mano en Shopify (Pedidos › Crear pedido, marcado como pagado) para despacharlo. Anótalo en `contexto/05-suscripcion.md` y recomiéndale escribirle a soporte de Lane para preguntarlo.

**Si usa Treli** (https://treli.co):
1. En Treli, que cree el plan mensual con el precio de suscripción, conectado a su pasarela (Wompi, ePayco, PayU o Mercado Pago).
2. **La integración con Shopify la instala el soporte de Treli.** Que les escriba pidiéndola. Hay que poner en Treli el ID del producto de Shopify: búscalo tú con `shopify store execute --store SU-TIENDA.myshopify.com --query 'query { products(first: 5) { nodes { id title } } }'` y dáselo. Con eso, cada cobro exitoso (el primero y cada renovación) crea el pedido en Shopify solo.
3. Que copie el **link de pago del plan** y te lo pegue.

**En los dos casos, pon el link en la página:**
1. En `tienda/pagina/datos.json`, dentro de `suscripcion`, pon el link en `link_externo`.
2. Corre `/vivo:tienda` y pídele "vuelve a armar y subir la página", para que el botón de suscripción lleve a ese link.
3. Ábrela y prueba que el botón de suscripción abre el pago de la pasarela con el precio correcto.

---

## Lo mínimo para que no cancelen (las dos rutas)
Déjalo configurado o anotado como pendiente:
1. **Bienvenida:** un correo o un WhatsApp el día de la compra que diga qué va a recibir, cuándo llega y cómo se usa.
2. **Aviso antes de cada cobro:** 3 días antes. En Loop se activa en sus notificaciones; en la ruta B, con la pasarela o a mano por WhatsApp.
3. **Cancelar fácil:** que el cliente pueda pausar o cancelar sin pelear (el portal de Loop, el de Lane o un WhatsApp). Explícale que una cancelación difícil trae contracargos y que Meta revisa las quejas.
4. **Qué mirar desde el día 30:** cuántos renuevan el segundo mes y cuántos cancelan cada mes. Esos números dicen cuánto vale de verdad un cliente.

## Al terminar
Escribe en `contexto/05-suscripcion.md` la ruta, la app o la pasarela, el plan (nombre, frecuencia, descuento y el id o el link), cómo se crean los pedidos, el resultado de la prueba y lo pendiente. Dale un resumen corto y el siguiente paso: correr `/vivo:anuncios`.
