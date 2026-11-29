# Objetivo 1: El Arte de la Evasión de Filtros (WAF Bypass)

## Descripción

Un desarrollador sin experiencia quiere frenar los ataques XSS en los comentarios, y se le ocurre un filtro que borra las etiquetas `<script>` y `</script>` del texto que mandan los usuarios. La idea parece lógica: si no hay `<script>`, no se puede ejecutar JavaScript. El problema es que está mal de entrada, porque **el XSS no necesita la etiqueta `<script>`**. Hay muchas otras formas de ejecutar código en el navegador.

## Desarrollo

### Por qué ese filtro no sirve

El filtro es una **lista negra**: bloquea una cosa puntual (`<script>`) y deja pasar todo lo demás. Y resulta que "todo lo demás" incluye un montón de maneras de correr JavaScript. El navegador ejecuta código en varios lugares, no solo adentro de un `<script>`:

- En los **manejadores de eventos** de casi cualquier etiqueta: `onerror`, `onload`, `onmouseover`, `onclick`, etc. Son atributos HTML que corren JavaScript cuando pasa algo.
- En las **URLs con `javascript:`**, por ejemplo en el `href` de un enlace.
- En etiquetas que ni se usan comúnmente para esto, como `<svg>` o `<iframe>`.

Como el filtro solo mira la palabra `<script>`, cualquiera de estas otras formas pasa derecho.

Y hay un problema más. Si el filtro solo hace **una pasada** borrando el texto `<script>`, se lo puede engañar anidándolo:

```html
<scr<script>ipt>alert(1)</scr</script>ipt>
```

Cuando el filtro borra el `<script>` del medio, lo que queda es `<script>alert(1)</script>`, o sea la etiqueta armada después de haber pasado por el filtro. Se saca el riesgo justo para volver a crearlo.

Por eso una lista negra para XSS no alcanza nunca: siempre queda una forma que no estaba en la lista.

### Payloads que funcionan sin `<script>`

**1. Imagen rota con `onerror`.** Pongo una imagen que apunta a algo que no existe. Cuando el navegador no puede cargarla, se dispara el evento `onerror`, y ahí meto mi código:

```html
<img src=x onerror="alert(document.cookie)">
```

El `src=x` no es una imagen válida, así que falla siempre y el `onerror` se ejecuta seguro. En un caso real, en vez de un `alert` pondría algo para robar la cookie de sesión y mandarla a un servidor mío.

**2. SVG con `onload`.** Una etiqueta `<svg>` ejecuta su `onload` apenas se carga:

```html
<svg onload="alert(document.cookie)">
```

No hay ningún `<script>` por ningún lado, así que el filtro no tiene nada que borrar.

Otras que también funcionan, por si una está filtrada:

```html
<body onload="alert(1)">
<a href="javascript:alert(1)">hacé clic acá</a>
<iframe src="javascript:alert(1)">
```

## Conclusiones

El filtro que borra `<script>` no sirve porque ataca un síntoma (una etiqueta) y no la causa. El XSS se puede ejecutar desde los manejadores de eventos (`onerror`, `onload`), desde URLs `javascript:` y desde un montón de etiquetas, así que siempre hay una vía que la lista negra no previó. Encima, si el filtro hace una sola pasada, se lo evade anidando la etiqueta para que se vuelva a formar después de filtrar.

Como mostré, con `<img src=x onerror=...>` o `<svg onload=...>` corro código sin usar `<script>` ni una vez. La conclusión es que a XSS no se lo frena bloqueando etiquetas, sino con las defensas del Objetivo 3: codificar la salida según el contexto y usar una CSP.
