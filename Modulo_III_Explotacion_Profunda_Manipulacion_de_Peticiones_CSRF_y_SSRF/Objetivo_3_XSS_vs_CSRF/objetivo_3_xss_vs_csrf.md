# Objetivo 3: XSS vs CSRF

## Descripción

El XSS y el CSRF se parecen en que los dos usan el navegador de la víctima y los dos buscan hacerle algo a su cuenta. Pero por dentro funcionan al revés. La forma más corta de verlo: en el **XSS**, el atacante logra que su código se ejecute en el navegador de la víctima; en el **CSRF**, el atacante hace que el navegador de la víctima mande una petición, pero sin poder ejecutar código ni ver la respuesta.

## Desarrollo

### Qué abusa cada uno

La diferencia de fondo está en **qué confianza aprovecha cada ataque**.

El **XSS abusa de la confianza que el usuario le tiene al sitio**. El sitio termina sirviendo código del atacante como si fuera propio, y el navegador de la víctima lo ejecuta porque confía en ese sitio. Pasa cuando la aplicación muestra datos del usuario sin codificarlos (lo que vimos en el tema de XSS).

El **CSRF abusa de la confianza que el sitio le tiene al navegador**. El sitio da por hecho que si llega una cookie de sesión válida, la petición la pidió el usuario. El atacante arma una petición desde otra página y el navegador adjunta la cookie solo (lo que vimos en el Objetivo 1).

### La diferencia clave: ejecutar código vs. forjar una petición

En el **XSS** el atacante **ejecuta su propio JavaScript** dentro de la página de la víctima. Eso le da control total sobre lo que pasa en ese navegador: puede leer la pantalla, robar la cookie de sesión (si no tiene `HttpOnly`), leer las respuestas del servidor, modificar la página y hacer acciones. Como su código corre adentro del sitio, **ve todo** lo que ve la víctima.

En el **CSRF** el atacante **no ejecuta nada** en el navegador de la víctima. Solo consigue que el navegador **mande una petición** ya armada. Y encima **no puede leer la respuesta**, porque la política de mismo origen se lo impide. Por eso el CSRF está limitado a **disparar acciones** (cambiar un email, hacer una transferencia), a ciegas.

De ahí sale algo importante: el XSS es más poderoso. Un atacante con XSS puede hacer todo lo que haría con CSRF **y más**, porque desde su JavaScript puede mandar peticiones al sitio y además leer las respuestas. Por eso, un token anti-CSRF no protege contra el XSS: si hay XSS, el código del atacante puede leer el token del formulario y usarlo igual.

### Comparación directa

| | XSS | CSRF |
| --- | --- | --- |
| Qué logra el atacante | Ejecutar su código en el navegador de la víctima | Que el navegador mande una petición ya armada |
| Confianza que abusa | La del usuario hacia el sitio | La del sitio hacia el navegador (la cookie) |
| ¿Ve la respuesta? | Sí, su código lee todo | No, actúa a ciegas |
| Qué puede hacer | Robar datos y sesión, modificar la página, hacer acciones | Solo disparar acciones que cambian estado |
| Pilar de la triada CIA | Confidencialidad e integridad | Integridad |
| Causa principal | Mostrar datos del usuario sin codificar | Confiar solo en la cookie, sin verificar la intención |
| Defensa principal | Codificar la salida + CSP | Token anti-CSRF + cookie `SameSite` |

## Conclusiones

Aunque los dos pasan por el navegador de la víctima, son opuestos. El **XSS** mete y ejecuta código del atacante en la página: es más potente porque le deja leer, robar y actuar, viendo todo lo que ve la víctima. El **CSRF** no ejecuta nada: solo fuerza una petición con la sesión de la víctima, a ciegas, así que queda limitado a ejecutar acciones.

Puesto simple: el XSS es un problema de que el sitio ejecuta **datos** como si fueran código, y el CSRF es un problema de que el sitio acepta **peticiones** sin verificar que las haya pedido de verdad el usuario. Por eso cada uno se arregla distinto: el XSS con codificación de salida y CSP, y el CSRF con tokens y `SameSite`.
