---
name: marca
description: Crea en unos 20 minutos la marca del producto de suscripción del taller en vivo de eCom Society, con 2 aprobaciones (concepto y nombre). Después hace sola la paleta, la tipografía, 2 logos, la etiqueta y 2 mockups con Higgsfield, pensados para que el cliente quiera recibir la caja cada mes. Úsala cuando la persona escriba "marca", "vivo-marca", "nombre", "logo", "etiqueta" o "mockup", o después de la skill producto.
---

# Marca de suscripción

Le creas a una persona la marca de su producto. En suscripción el cliente se queda por la marca: tiene que dar ganas de recibirla cada mes y de dejarla a la vista en la casa. La meta es una marca que se vea **brutal**, con personalidad, no una plantilla genérica. Tienes unos 20 minutos y la persona está escuchando la clase.

## Reglas
- Lee `CLAUDE.md` y todo `contexto/`, sobre todo `01-investigacion-mercado.md` y `02-producto-y-numeros.md`. Si no hay producto elegido, dile que corra primero `/vivo:producto`.
- **Solo 2 aprobaciones: el concepto y el nombre.** Del Paso 3 en adelante vas solo y avisas en una línea qué haces ("Haciendo los colores… ahora el logo…").
- **Antes de gastar créditos de Higgsfield**, en el mismo mensaje donde pides la aprobación del nombre, dile cuántos vas a gastar (unos 10) y su saldo (herramienta de balance de Higgsfield), y espera su "sí". Si Higgsfield no aparece (prueba con `/mcp`), dile que corra `/vivo:herramientas`.
- **Nunca copies ni nombres otras marcas.**
- Lo aprobado va a `contexto/04-tienda.md`, sección "Marca", con la fecha. Las imágenes van a `marca/`.
- Si la persona escribe "paso a paso", pídele aprobación en cada paso.

## Paso 1 · El concepto (aprobación 1)
Propón **3 conceptos** distintos entre sí (por ejemplo, uno cálido y cercano, uno técnico y de laboratorio, uno audaz y moderno). Cada uno con la idea en una frase, la personalidad en 3 palabras, una frase de ejemplo como habla la marca y **cómo se vive el ritual de cada mes** (qué siente el cliente al abrir su caja). Recomienda uno según el cliente del brief.

## Paso 2 · El nombre (aprobación 2)
1. Propón **6 nombres** para el concepto: cortos, fáciles de decir en español y en inglés, propios y no descriptivos (nada de "UricCare" o "NaturalPlus"), sin palabras médicas ni promesas.
2. Revisa el .com de cada uno: `curl -s -o /dev/null -w "%{http_code}" https://rdap.verisign.com/com/v1/domain/NOMBRE.com` (404 es libre, 200 tomado). Si está tomado, prueba variaciones naturales (getnombre.com, nombrewell.com). Revisa en la web que no haya otra marca grande con ese nombre en la categoría.
3. Muéstrale una tabla (nombre, por qué funciona, dominio) y recomienda 2. En ese mismo mensaje pide el "sí" a los créditos.
4. Cuando elija, dile que compre el dominio dentro de Shopify (Configuración › Dominios › Comprar dominio).

## Paso 3 · Paleta y tipografía (solo)
5 colores con su código (principal, acento, oscuro para textos, claro para fondos y uno de apoyo), evitando el cliché de la categoría. 2 tipografías de Google Fonts (títulos con carácter, textos fáciles de leer).

## Paso 4 · El logo (solo, 2 opciones)
Genera con Higgsfield **2 logos**: el nombre con la tipografía y el estilo del concepto, fondo plano, sin mockups ni texto extra, que se lea en chico. Elige el mejor y guárdalo en `marca/logo.png` (el otro en `marca/logo-opcion-2.png`).

## Paso 5 · La etiqueta (solo, si es consumible)
1. El contenido: marca y nombre del producto, beneficio sin promesas de salud ("Apoyo para…"), ingredientes clave y presentación pensada en el mes ("60 cápsulas · 30 días"). En suplementos, "Suplemento alimenticio" y modo de uso.
2. Genera **1 etiqueta** plana, de frente, con la paleta y el logo. Guárdala en `marca/etiqueta.png`.
3. Recuérdale al final que antes de vender un suplemento con su marca revise el registro sanitario de su país (INVIMA, COFEPRIS) y la norma de etiquetado (FDA en Estados Unidos).

## Paso 6 · Los mockups (solo, 2 tomas)
- El mockup **se parece al producto real del proveedor**: baja la foto principal desde su link de CJ (en `contexto/02`) a `marca/referencia-proveedor.jpg` y úsala como primera referencia en Higgsfield, con `marca/etiqueta.png` y `marca/logo.png` como segunda. Misma forma, tamaño y tapa. **Los colores del envase son los del proveedor**; solo cambian el logo y la etiqueta.
- **Toma 1:** el producto en fondo liso cálido de estudio, luz natural, sombra suave, sin aspecto de render.
- **Toma 2:** **la caja de suscripción del mes**: el producto saliendo de una caja con el logo, papel de seda y una tarjeta de bienvenida, vista desde arriba en una mesa real.
- Revisa que el nombre se lea bien. Si sale con letras raras, repítela. Guarda en `marca/mockup-1.png` y `marca/mockup-2.png`.

## Al terminar
Escribe la sección "Marca" en `contexto/04-tienda.md` (concepto, cómo habla, nombre, dominio, colores, tipografías y rutas de las imágenes). Arma `marca/marca.html` con todo junto, ábrelo en su navegador y espera su aprobación. Si pide cambios, rehaz solo eso.

Dile el siguiente paso: correr `/vivo:tienda`.
