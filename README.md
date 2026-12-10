# Kit del Reto de 4 días · eCom Society

Las skills que usamos en el reto para que Claude Code haga cada tarea contigo.

## Cómo instalarlo

Abre Claude Code en tu carpeta del reto y pega estos dos mensajes, uno a la vez:

```
/plugin marketplace add ecommaster777/reto-ecom-society
```

```
/plugin install reto@ecom-society
```

Después cierra Claude con `/exit` y vuelve a abrirlo con `claude`.

## Las skills

| Skill | Cuándo | Cómo se usa |
|---|---|---|
| Herramientas | Antes de cada clase | `/reto:herramientas` |
| Producto | Miércoles y jueves | `/reto:producto` |
| Shopify | Jueves | `/reto:shopify` |
| Marca | Jueves | `/reto:marca` |
| Copy | Jueves y viernes | `/reto:copy` |
| Tienda | Jueves | `/reto:tienda` |
| Anuncios | Viernes | `/reto:anuncios` |

Las skills nuevas llegan durante la semana. Para tenerlas, sal de Claude con `/exit` y en la terminal escribe:

```
claude plugin marketplace update ecom-society
claude plugin update reto@ecom-society
```

Después vuelve a abrir Claude con `claude`.

### ¿Te aparecen skills que empiezan por `/vivo:`?

Son de otro taller y no son del reto. Sal de Claude con `/exit` y en la terminal escribe:

```
claude plugin uninstall vivo@ecom-society
claude plugin marketplace update ecom-society
```

Después vuelve a abrir Claude con `claude`. Solo te quedan las del reto: `/reto:`.
