# Objetivo 2: Anatomía del DOM XSS

## Descripción

Hay tres tipos de XSS. En el **almacenado** el payload se guarda en el servidor (por ejemplo, en un comentario) y le llega a todos los que ven esa página. En el **reflejado**, el payload va en la petición y el servidor lo devuelve en la respuesta. En los dos casos el código malicioso **pasa por el servidor**, así que un WAF o un IPS tienen la chance de verlo y bloquearlo.

El **DOM-Based XSS** es distinto, y por eso se escapa de esas defensas: el payload nunca necesita llegar al servidor. Todo pasa en el navegador. El servidor manda una página normal, y es el JavaScript de esa página el que, ya en la máquina del usuario, agarra un dato y lo inserta mal en el DOM.

## Desarrollo

### La clave: el `#` de la URL no viaja al servidor

Una URL puede tener un fragmento al final, después de un `#`:

```text
https://sitio.com/pagina#seccion-2
```

Ese fragmento (`#seccion-2`) lo inventaron para moverse dentro de la misma página, por ejemplo para saltar a una sección. Y acá está lo importante: **el navegador no manda el fragmento al servidor**. Cuando pedís esa URL, el servidor solo recibe `/pagina`; todo lo que está después del `#` se queda en el navegador y nunca sale a la red.

Esto se puede comprobar mirando el tráfico: en la petición HTTP, la parte del `#` no aparece.

La consecuencia es directa: si el ataque va metido en el fragmento, **el servidor nunca lo ve**. Y si el servidor no lo ve, el WAF que está delante del servidor tampoco. No hay nada que filtrar, porque el payload jamás pasó por ahí.

### Cómo se ejecuta

El JavaScript de la página puede leer ese fragmento con `location.hash`. El problema aparece cuando agarra ese valor, que lo controla el atacante, y lo inserta en la página sin limpiarlo. El caso típico es usar `innerHTML`:

```javascript
// La página lee el # y lo escribe directo en el HTML
let seccion = location.hash.substring(1);          // saca el dato del #
document.getElementById("resultado").innerHTML = seccion;   // lo inserta sin limpiar
```

En seguridad a esto se le llama una **source** y un **sink**. La *source* es de dónde sale el dato que controla el atacante (acá `location.hash`); el *sink* es el lugar peligroso donde ese dato termina ejecutándose (acá `innerHTML`). El DOM XSS es, básicamente, un dato que va de una source a un sink sin pasar por ninguna limpieza en el medio.

Con ese código, un atacante arma una URL así:

```text
https://sitio.com/pagina#<img src=x onerror=alert(document.cookie)>
```

Cuando la víctima la abre:

1. El navegador pide `/pagina` al servidor. **El `#` y todo lo que le sigue se quedan en el navegador.**
2. El servidor devuelve la página normal, sin enterarse de nada.
3. Ya en el navegador, el JavaScript de la página lee el `location.hash`, saca `<img src=x onerror=...>` y lo mete en el HTML con `innerHTML`.
4. El navegador arma esa imagen, falla al cargar el `src`, dispara el `onerror` y ejecuta el código.

```mermaid
flowchart LR
    A["Víctima abre<br/>/pagina#payload"] --> B["El navegador pide /pagina<br/>(sin el #)"]
    B --> C["Servidor + WAF<br/>ven una petición normal"]
    C --> D["Devuelven la página sin cambios"]
    D --> E["El JS lee location.hash<br/>y lo mete en innerHTML"]
    E --> F["Se ejecuta el payload<br/>en el navegador"]
```

El WAF, que está entre la víctima y el servidor, solo vio pasar un pedido de `/pagina`, que es de lo más normal. Nunca tuvo el payload enfrente.

Lo mismo pasa con otras *sources* del lado del cliente, no solo el `#`: cosas como `document.URL` o `location.search` también las maneja el JavaScript en el navegador, y si terminan en un *sink* peligroso, el resultado es igual.

## Conclusiones

El DOM XSS es difícil de ver para un WAF o un IPS porque la vulnerabilidad vive **entera en el navegador**. El caso más claro es el del fragmento `#`: como el navegador no lo manda al servidor, el payload nunca pasa por la red donde el WAF podría filtrarlo. El servidor entrega una página limpia y es el propio JavaScript de la página el que, al leer `location.hash` y volcarlo en el DOM con algo como `innerHTML`, termina ejecutando el código.

Por eso el DOM XSS no se arregla del lado del servidor. Se arregla en el código JavaScript: no llevar datos que controla el usuario a *sinks* peligrosos, y cuando haga falta insertar algo, usar opciones seguras como `textContent` en lugar de `innerHTML`.
