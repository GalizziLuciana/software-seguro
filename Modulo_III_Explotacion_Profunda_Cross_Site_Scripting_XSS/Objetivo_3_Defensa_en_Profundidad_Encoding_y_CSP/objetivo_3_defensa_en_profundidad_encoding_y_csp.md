# Objetivo 3: Defensa en Profundidad (Encoding y CSP)

## Descripción

Como vimos en el Objetivo 1, filtrar etiquetas no sirve para frenar XSS. Las dos defensas que sí funcionan, y que conviene usar juntas, son el **output encoding** (codificar la salida) a nivel del código y una **Content Security Policy (CSP)** a nivel de las cabeceras HTTP.

La idea de usar las dos es la **defensa en profundidad**: el encoding evita que el XSS ocurra, y la CSP queda como red de contención por si algo se escapa. Si una falla, la otra sigue protegiendo.

## Desarrollo

### Por qué ocurre el XSS

El XSS pasa, igual que la inyección SQL, por mezclar datos con código. Cuando la aplicación agarra un dato del usuario y lo pega en el HTML sin tratarlo, el navegador no distingue qué era dato y qué era código, y si el dato trae `<script>` o un `onerror`, lo ejecuta. Las dos capas que siguen atacan esto desde dos lados distintos.

### Capa 1: Output Encoding (a nivel de código)

Codificar la salida es transformar los caracteres especiales del dato **justo cuando se inserta en la página**, para que el navegador los muestre como texto y no los interprete como HTML.

Los caracteres que sirven para armar etiquetas se reemplazan por sus entidades:

| Carácter | Se codifica como |
| --- | --- |
| `<` | `&lt;` |
| `>` | `&gt;` |
| `"` | `&quot;` |
| `'` | `&#x27;` |
| `&` | `&amp;` |

Así, si un usuario manda como comentario `<script>alert(1)</script>`, lo que termina en el HTML es:

```html
&lt;script&gt;alert(1)&lt;/script&gt;
```

El navegador muestra en pantalla el texto `<script>alert(1)</script>` tal cual, como si fuera un comentario cualquiera, pero **no lo ejecuta**, porque esos `&lt;` y `&gt;` son texto, no el principio de una etiqueta.

Lo importante es que el encoding **depende del contexto** donde se inserta el dato. No es lo mismo meterlo en el cuerpo del HTML, que adentro de un atributo, que dentro de un bloque de JavaScript o en una URL. Cada contexto tiene sus caracteres peligrosos y su forma de codificar:

- En el **cuerpo HTML** se usa el de la tabla de arriba.
- En un **atributo** hay que codificar también las comillas, para que el dato no se escape del atributo.
- Adentro de **JavaScript** o de una **URL** la codificación es distinta.

Por suerte no hay que hacer esto a mano: los frameworks modernos (React, Angular, Django, etc.) codifican la salida solos según el contexto. Lo peligroso es saltarse esa protección, por ejemplo usando `innerHTML` o el `dangerouslySetInnerHTML` de React con datos del usuario.

El encoding es la defensa **principal**, porque corta el XSS en el origen: el dato nunca llega a interpretarse como código.

### Capa 2: Content Security Policy (a nivel de cabeceras)

La CSP es una cabecera HTTP que el servidor manda y que le dice al navegador **qué código tiene permitido ejecutar** en esa página. Aunque un XSS logre inyectarse, si el navegador respeta la CSP puede negarse a ejecutarlo.

Un ejemplo de cabecera:

```http
Content-Security-Policy: default-src 'self'; script-src 'self'; object-src 'none'
```

Lo que dice, en criollo:

- `script-src 'self'`: solo ejecutá JavaScript que venga **del propio sitio** (de archivos `.js` servidos por este dominio). No ejecutes scripts de otros dominios.
- Al no incluir `'unsafe-inline'`, el navegador **bloquea el JavaScript inline**: los `<script>...</script>` escritos en el HTML y los manejadores de eventos como `onerror=...` no se ejecutan.

Y eso es justo lo que usa el XSS. Los payloads del Objetivo 1 (`<img src=x onerror=alert(...)>`, `<svg onload=...>`) son código inline, así que con una CSP que bloquea lo inline, aunque el payload se inyecte, **no corre**.

Para el código inline que sí es legítimo, en vez de permitir todo lo inline se usan **nonces** o **hashes**: un valor que marca los scripts propios como de confianza, de modo que solo esos se ejecutan y los inyectados no.

La CSP es una **segunda línea**, no un reemplazo del encoding. No evita que el XSS se inyecte; evita que se ejecute. Por eso es la red de contención: si al programador se le escapó codificar un dato, la CSP todavía puede frenar el ataque.

```mermaid
flowchart LR
    A["Dato del usuario<br/>con un payload XSS"] --> B{"Capa 1:<br/>¿se codificó<br/>la salida?"}
    B -- Sí --> C["Queda como texto,<br/>no se ejecuta"]
    B -- "No (se escapó)" --> D{"Capa 2:<br/>¿la CSP permite<br/>código inline?"}
    D -- No --> E["El navegador lo bloquea"]
    D -- Sí --> F["Recién acá se ejecuta<br/>el XSS"]
```

## Conclusiones

Contra XSS, las dos capas se complementan. El **output encoding** es la defensa de fondo: codifica los caracteres especiales según el contexto donde va el dato, así el navegador los muestra como texto y nunca los ejecuta. La **CSP** es la red de seguridad: con una cabecera que bloquea el JavaScript inline y solo permite scripts del propio sitio, aunque un payload se cuele, el navegador se niega a correrlo.

Usar las dos juntas es defensa en profundidad: para que un XSS funcione, tendrían que fallar las dos al mismo tiempo. El encoding evita que ocurra y la CSP lo ataja si ocurre.
