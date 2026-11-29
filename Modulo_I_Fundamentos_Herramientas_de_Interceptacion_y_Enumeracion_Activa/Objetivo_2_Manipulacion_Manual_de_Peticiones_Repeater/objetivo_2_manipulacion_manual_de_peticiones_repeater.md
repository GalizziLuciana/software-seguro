# Objetivo 2: Manipulación Manual de Peticiones (Uso del Repeater)

## Descripción

Tomé la petición que intercepté en el [Objetivo 1](../Objetivo_1_MITM_Local_Configuracion_y_Certificado_CA/objetivo_1_mitm_local_configuracion_y_certificado_ca.md), la mandé al **Repeater** de Burp y modifiqué parámetros a mano para ver cómo responde el servidor a cada cambio. El Repeater permite reenviar la misma petición las veces que quiera, cambiando lo que sea, sin tener que volver a usar la aplicación cada vez.

## Laboratorio analizado

- **Nombre:** Aldeas Inseguras
- **Petición usada:** `POST /src/ctl/enviar_mercancia.ctl.php`

El cuerpo de la petición es el formulario de envío de mercancía:

```text
id_jugador_origen=32568&select_jugador_destino=1901&txt_cantidad=120
```

Desde el HTTP history la mandé al Repeater con clic derecho → **Send to Repeater**.

## Pruebas realizadas

### Prueba de control: petición original

Primero la envié sin tocar nada, para tener una referencia. El servidor respondió `HTTP/2 200 OK` y devolvió el HTML de Aldeas Inseguras.

![Petición original en el Repeater](./evidencia_repeater_original.png)

### Prueba 1: modificar el User-Agent

Cambié solo el header `User-Agent`:

- **Cambio:** `Mozilla/5.0 (Windows NT 10.0; ...) Firefox/155.0` → `Prueba-Repeater`
- **Respuesta del servidor:** `HTTP/2 200 OK`, la misma página de siempre. Incluso se ve la sesión activa como el usuario "Pedro".
- **Qué aprendí:** el servidor no valida el User-Agent, así que cambiarlo no afecta en nada. Sirve para confirmar que la modificación llega al servidor y que la aplicación la ignora.

![User-Agent modificado en el Repeater](./evidencia_repeater_user_agent.png)

### Prueba 2: modificar la cookie PHPSESSID

Después cambié el valor de la cookie de sesión:

- **Cambio:** `PHPSESSID=3d0bc62bd3c03e7f8c852dffe6ca94a7` → `PHPSESSID=PruebaRepeaterCambiandoPHPSESSID`
- **Respuesta del servidor:** `HTTP/2 200 OK`, y la página siguió mostrándose igual, todavía con el usuario "Pedro".
- **Qué aprendí:** me llamó la atención que con una cookie de sesión inventada el endpoint siguiera respondiendo la página como si estuviera logueada. Para esta prueba alcanza con mostrar que el Repeater permite cambiar la cookie y reenviar; si fuera un pentest real, esto sería algo para mirar más de cerca (ver si realmente no valida la sesión), pero eso ya queda fuera del alcance de este objetivo.

![Cookie PHPSESSID modificada en el Repeater](./evidencia_repeater_cookie.png)

## Comparación

| Prueba | Qué cambié | Respuesta |
| --- | --- | --- |
| Control | nada | `200 OK`, página normal |
| Prueba 1 | User-Agent → `Prueba-Repeater` | `200 OK`, igual |
| Prueba 2 | PHPSESSID → valor inventado | `200 OK`, igual (sigue mostrando "Pedro") |

## Conclusiones

El Repeater resultó ser justo lo que dice la consigna: la mesa de trabajo para probar cosas a mano. Tomé una sola petición y la fui modificando (el User-Agent, la cookie) reenviándola con **Send** y comparando las respuestas, sin tener que repetir los pasos en el navegador.

De las pruebas, cambiar el User-Agent no tuvo ningún efecto, como era de esperar. Lo que sí me quedó anotado para revisar es que la petición respondió `200 OK` con la sesión activa aunque le puse un `PHPSESSID` inválido. Con el Repeater, ese tipo de pruebas se hacen en segundos, que es exactamente para lo que sirve la herramienta.
