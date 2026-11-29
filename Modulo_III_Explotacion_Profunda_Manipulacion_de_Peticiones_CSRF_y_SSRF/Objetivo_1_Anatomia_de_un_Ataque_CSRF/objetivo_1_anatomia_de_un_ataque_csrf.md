# Objetivo 1: Anatomía de un Ataque CSRF (Cross-Site Request Forgery)

## Descripción

El CSRF es un ataque en el que el atacante **no ataca de frente**: aprovecha que la víctima ya tiene la sesión iniciada en un sitio y hace que su navegador mande, sin que se dé cuenta, una petición que ejecuta una acción en ese sitio. Como el navegador adjunta solo las cookies de sesión, el servidor cree que la acción la pidió la víctima.

Es el ataque que usé de ejemplo para la integridad en la triada CIA del Módulo II: el atacante no roba información, hace que la víctima ejecute una acción sin querer.

## Desarrollo

### El flujo de un ataque CSRF

Para que funcione tienen que darse un par de condiciones: la víctima está logueada en el sitio legítimo, y el sitio realiza acciones confiando solo en la cookie de sesión.

1. La víctima inicia sesión en el sitio legítimo, por ejemplo su banco o una tienda. El navegador guarda la cookie de sesión.
2. Sin cerrar esa sesión, la víctima entra a una página del atacante (le llegó por un mail, un mensaje, un link).
3. Esa página tiene escondido un formulario que apunta al sitio legítimo y que se envía solo:

```html
<form action="https://tienda.ejemplo/cuenta/email" method="POST">
  <input type="hidden" name="email" value="atacante@ejemplo.com">
</form>
<script>document.forms[0].submit();</script>
```

4. Al cargar la página, el formulario se manda solo al sitio legítimo. **El navegador, como siempre hace, adjunta la cookie de sesión de la tienda**, porque la petición va hacia ese dominio.
5. El servidor recibe la petición con una cookie válida, da por hecho que la pidió la víctima y cambia el email de la cuenta.

Listo: el email de la cuenta de la víctima ahora es el del atacante, y después puede pedir un "recuperar contraseña" y quedarse con la cuenta.

```mermaid
flowchart TD
    A["La víctima está logueada<br/>en la tienda (tiene la cookie)"] --> B["Entra a la página del atacante"]
    B --> C["Esa página manda sola un POST<br/>a la tienda"]
    C --> D["El navegador adjunta la cookie<br/>de la tienda automáticamente"]
    D --> E["La tienda ve una cookie válida<br/>y ejecuta la acción"]
    E --> F["Se cambió el email<br/>sin que la víctima se entere"]
```

### Por qué ocurre

La causa está en **cómo maneja las cookies el navegador**. Cuando hay una cookie para un dominio, el navegador la manda en **toda** petición que vaya a ese dominio, sin importar desde qué página se originó. No distingue si la petición la disparó el propio sitio o una página de otro lado.

El sitio vulnerable confía en algo que no alcanza: piensa que "si viene una cookie de sesión válida, entonces la acción la pidió el usuario". Y eso no es cierto, porque la cookie viaja sola aunque la petición la haya armado el atacante. Lo que falta es verificar la **intención** del usuario: que la acción la haya pedido de verdad desde el sitio, y no desde otra página.

Otra cosa importante: el atacante **no ve la respuesta**. La política de mismo origen le impide leer lo que devuelve la tienda. Por eso el CSRF sirve para **ejecutar acciones** (cambiar un email, hacer una transferencia), no para robar datos. Afecta la integridad, no la confidencialidad.

### Cómo lo mitiga SameSite

La bandera `SameSite` de la cookie le dice al navegador **cuándo mandar la cookie en peticiones que vienen desde otro sitio**. Es justo el punto que el CSRF necesita, así que configurarla bien corta el ataque casi de raíz. Tiene tres valores:

- **`SameSite=Strict`:** el navegador **nunca** manda la cookie si la petición viene desde otro sitio. Es el más seguro contra CSRF: el formulario del atacante se envía, pero va **sin la cookie de sesión**, así que para la tienda es un usuario no logueado y la acción no se ejecuta. La contra es que es incómodo: si llegás a la tienda desde un link externo, al principio aparecés como deslogueado.

- **`SameSite=Lax`:** un punto medio. La cookie **no se manda** en las peticiones cross-site que cambian estado (los POST, los formularios enviados desde otro sitio, las cargas en segundo plano), pero **sí** se manda cuando navegás directo al sitio haciendo clic en un link (una petición GET de nivel superior). Esto frena el CSRF típico, que casi siempre es un POST, sin romper la experiencia de llegar al sitio desde un link. Hoy la mayoría de los navegadores usan `Lax` por defecto.

- **`SameSite=None`:** la cookie se manda siempre, también cross-site. Es lo que vimos en la auditoría de cookies del Módulo II: LinkedIn y GitLab lo usan porque necesitan funcionar embebidos en otros sitios, pero entonces dependen de otras defensas contra CSRF. GitHub, en cambio, usa `Lax`.

Con `Lax` o `Strict`, el formulario del atacante llega al servidor sin la cookie de sesión, así que la tienda lo trata como alguien no logueado y no hace nada. Por eso SameSite es tan efectivo: ataca directamente el mecanismo del que depende el CSRF, que es que el navegador mande la cookie en una petición cross-site.

Igual, SameSite no es la única defensa. La clásica es el **token anti-CSRF**: un valor secreto y distinto para cada sesión que el sitio mete en sus formularios legítimos y que verifica al recibir la petición. El atacante no puede adivinarlo ni leerlo (otra vez, por la política de mismo origen), así que su formulario llega sin el token y la acción se rechaza. Lo ideal es usar las dos cosas: SameSite y token.

## Conclusiones

El CSRF funciona porque el navegador adjunta la cookie de sesión en toda petición hacia un dominio, aunque la petición la haya armado otra página. El sitio vulnerable confía solo en esa cookie y nunca comprueba si la acción la pidió de verdad el usuario, así que el atacante arma una página que manda la petición sola y ejecuta acciones en nombre de la víctima.

La mitigación más directa es la bandera `SameSite`: con `Strict` la cookie no viaja nunca cross-site, y con `Lax` no viaja en las peticiones que cambian estado, que son las que usa el CSRF. Sumado a un token anti-CSRF, el ataque deja de ser viable.
