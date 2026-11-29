# Objetivo 5: El Espejismo del Cifrado en el Cliente (Frontend Encryption)

## Descripción

El equipo de una app financiera cifra en el navegador, con JavaScript, todo el cuerpo de las peticiones POST y los parámetros sensibles antes de mandarlos al backend. Los arquitectos dicen que así es imposible interceptar y manipular los valores con un proxy como Burp, porque todo viaja encriptado.

La afirmación es una falsa sensación de seguridad. El problema no es el cifrado en sí, sino **dónde** se hace: en el navegador, que es justamente la máquina que controla el atacante. Si yo tengo el código que cifra y la clave para hacerlo (y los tengo, porque me los manda el servidor), puedo cifrar lo que quiera.

## Desarrollo

### El error de fondo: confiar en el cliente

Todo lo que corre en el navegador lo controla el usuario: el HTML, el JavaScript y cualquier clave que ese JavaScript use. Para que la página pueda cifrar el cuerpo de la petición, el servidor tiene que mandarle **el algoritmo y la clave** dentro del propio JavaScript. Y eso quiere decir que el atacante los recibe también, porque es él quien abre la página.

O sea: el sistema está tratando de esconderle un secreto a la misma persona a la que le entrega el secreto. No tiene cómo funcionar. El atacante no necesita "romper" el cifrado; usa el mismo que usa la página.

Es el mismo error que vimos con la validación en el frontend (Objetivo 2) y con el cifrado de JWT que cualquiera decodifica (Módulo II): **lo que corre o viaja del lado del cliente no es una barrera de seguridad**, porque el cliente lo controla el atacante. Cifrar en el navegador es "validación de frontend" disfrazada.

### Lo que el cifrado en el cliente no agrega

Hay que separar dos cosas:

- **Proteger los datos en tránsito** (que nadie en la red los vea): de eso ya se encarga **HTTPS/TLS**. Si la app usa HTTPS, el cuerpo ya viaja cifrado por la red, así que cifrarlo de nuevo con JavaScript no agrega nada para eso. Y si la app *no* usa HTTPS, entonces tiene un problema mucho peor y este cifrado casero no lo arregla.
- **Evitar que el usuario manipule su propia petición**: esto es lo que creen que logran, y es imposible, porque el usuario tiene el código y la clave.

Así que el cifrado en el cliente no suma seguridad real: donde hacía falta (la red) ya estaba TLS, y donde lo quieren usar (contra el propio usuario) no puede funcionar.

### Cómo lo evade un atacante, paso a paso

Burp sigue sirviendo igual; lo único que cambia es que ahora tengo que cifrar mi payload antes de mandarlo, usando el mismo mecanismo de la página. Hay dos caminos, y los dos son simples.

**Camino 1: usar la función de cifrado de la propia página.**

1. Abro las herramientas de desarrollador (F12) y miro el JavaScript de la página. Busco la función que cifra, por palabras como `encrypt`, `cipher`, `CryptoJS`, `AES`, o siguiendo desde el evento del botón de enviar.
2. Ahí encuentro **la clave** (suele estar hardcodeada o derivarse de algo que también está en el JS) y qué algoritmo usa.
3. Desde la **consola** del navegador llamo yo mismo a esa función con los valores que quiero manipular. Por ejemplo, si existe `encryptBody(data)`, hago `encryptBody({monto: 1, destino: "mi_cuenta"})` y me devuelve el texto cifrado listo.
4. Pego ese texto cifrado en la petición (en Burp Repeater) y la mando. El backend lo descifra, lo da por válido y procesa mis valores manipulados.

**Camino 2: leer y modificar antes de que cifre.**

1. En las herramientas de desarrollador, pongo un **breakpoint** en la función de cifrado, justo antes de que se ejecute.
2. Hago la acción en la página (por ejemplo, una transferencia). La ejecución se frena en el breakpoint, con los datos todavía **en claro**.
3. Ahí veo los valores reales y puedo **cambiarlos en ese momento** (editar la variable desde la consola) antes de dejar que la función los cifre y los mande.

```mermaid
flowchart LR
    A["El atacante abre la página"] --> B["Recibe el JS de cifrado<br/>y la clave (vienen del server)"]
    B --> C{"Dos opciones"}
    C --> D["Llama a la función encrypt()<br/>desde la consola con sus<br/>valores manipulados"]
    C --> E["Pone un breakpoint y edita<br/>los datos en claro antes<br/>de que se cifren"]
    D --> F["Manda el cifrado por Burp"]
    E --> F
    F --> G["El backend descifra y procesa<br/>los valores manipulados"]
```

En los dos casos termino mandando datos cifrados **válidos** que el servidor acepta, con los valores que yo elegí. El cifrado no me frenó; lo usé a mi favor.

### Lo que sí hay que hacer

El cifrado en el cliente no reemplaza lo único que de verdad protege: **la validación del lado del servidor**. El backend tiene que verificar cada valor como si viniera de un atacante, porque puede venir de uno: que el monto sea válido, que la cuenta de destino sea del usuario, que tenga permiso para la operación, etc. Eso no depende de si el dato llegó cifrado o no.

Y para proteger los datos en la red, la respuesta es **HTTPS/TLS** bien configurado, no un cifrado casero en JavaScript.

## Conclusiones

El cifrado en el cliente es un espejismo porque se hace en el lugar que controla el atacante. Para cifrar, el navegador necesita el algoritmo y la clave, y el servidor se los entrega a todos los que abren la página, incluido el atacante. Así que no hay ningún secreto: el atacante usa la misma función de cifrado de la página, o frena la ejecución antes de que cifre, y manda valores manipulados que el backend acepta como válidos.

El fallo de diseño es el de siempre: **confiar en el cliente**. La protección en la red ya la da TLS, y lo único que impide que un usuario manipule sus datos es que el servidor los valide. Cifrar en el frontend no cambia nada de eso.
