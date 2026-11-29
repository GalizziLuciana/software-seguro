# Objetivo 1: Man-in-the-Middle Local (Configuración y Certificado CA)

## Descripción

Configuré Burp Suite como proxy entre el navegador y el servidor para interceptar el tráfico del laboratorio **Aldeas Inseguras** de Software Seguro, detener una petición en vuelo antes de que llegue al servidor, y mapear los endpoints de la aplicación.

> La instalación y configuración de Burp (proxy en `127.0.0.1:8080` y certificado CA) ya quedó documentada en el [Objetivo 4 de Introducción al Pentesting](../../Modulo_I_Introducción_al_Pentesting_Web_y_Arquitectura_HTTP/Objetivo_4_Instalacion_Proxy/objetivo_4_instalacion_proxy.md).

## Laboratorio analizado

- **Nombre:** Aldeas Inseguras
- **URL:** `https://chl-<id>-aldeas-inseguras.softwareseguro.com.ar/`

## Intercepción de una petición en vuelo

Con **Intercept on**, al enviar el formulario de la aplicación Burp frenó la petición antes de que llegara al servidor. Es un `POST /src/ctl/enviar_mercancia.ctl.php`, que se quedó detenido mientras el navegador seguía "cargando":

![Petición POST interceptada en Burp antes de llegar al servidor](./evidencia_intercept.png)

En la petición se ve que viaja por HTTPS (y Burp la muestra en claro, así que el certificado CA está bien instalado), con la cookie de sesión `PHPSESSID`, el `Content-Type: application/x-www-form-urlencoded` y los parámetros del formulario en el cuerpo.

## Endpoints encontrados

Navegando la aplicación con Burp capturando el tráfico, estos son los endpoints **propios de la app** que aparecieron en el *HTTP history*:

| Método | Endpoint | Para qué sirve |
| --- | --- | --- |
| GET | `/` | Carga la página principal de Aldeas Inseguras (devuelve el HTML de la app). |
| POST | `/src/ctl/enviar_mercancia.ctl.php` | Procesa el formulario de envío de mercancía. Recibe los parámetros del formulario en el cuerpo y devuelve el HTML con el resultado. |

![HTTP history de Burp con los endpoints capturados](./evidencia_http_history.png)

### Tráfico que descarté (no es de la app)

En el historial también aparece tráfico que no pertenece a la aplicación y que conviene ignorar:

- `POST /cdn-cgi/rum?` (responde `204`): telemetría RUM de Cloudflare.
- `POST /cdn-cgi/challenge-platform/...`: el challenge de Cloudflare.
- Peticiones a `app.softwareseguro.com.ar` y `api.softwareseguro.com.ar` (`/start-challenge`, `/verify-challenge`): son de la plataforma del curso que arranca y valida el laboratorio, no de la aplicación que estoy analizando.

## Conclusiones

Poniendo Burp en el medio pude ver todo el tráfico del laboratorio y frenar una petición antes de que llegara al servidor, que es el punto de partida para después manipularla. Dejando de lado el ruido de Cloudflare y de la plataforma del curso, la aplicación expone dos endpoints: la página principal (`GET /`) y la acción que procesa el formulario (`POST /src/ctl/enviar_mercancia.ctl.php`). Esa acción, que recibe parámetros del usuario, es la candidata natural para seguir probando en el Objetivo 2 con el Repeater.
