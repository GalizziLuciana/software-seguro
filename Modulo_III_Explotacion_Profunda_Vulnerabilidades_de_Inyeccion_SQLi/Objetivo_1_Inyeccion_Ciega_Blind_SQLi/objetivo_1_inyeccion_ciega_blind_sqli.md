# Objetivo 1: El Arte de la Inyección Ciega (Blind SQLi)

## Descripción

En una inyección SQL "normal", la aplicación me devuelve algo que puedo leer: los datos de la consulta, o un error de la base que me deja ver qué pasó. En una **inyección ciega** no tengo nada de eso. La página responde siempre lo mismo, por ejemplo una pantalla genérica de "Cargando..." o un "Operación realizada", sin mostrar datos ni errores.

Que no vea la respuesta no significa que no haya inyección. Significa que no puedo leer los datos directamente, así que tengo que **deducirlos haciendo preguntas de sí o no**. La inyección sigue estando; lo que cambia es cómo saco la información.

## Desarrollo

### Las dos formas de inyección ciega

Las dos se basan en lo mismo: le mando a la base una condición y me arreglo para distinguir si esa condición dio verdadero o falso. La diferencia está en **qué señal uso** para notar la diferencia.

#### Boolean-Based (basada en verdadero/falso)

La uso cuando la página, aunque no muestre los datos, **reacciona distinto** según si la consulta devuelve algo o no. No hace falta que sea una diferencia grande: alcanza con que una respuesta no sea igual a la otra. Por ejemplo, un producto que aparece contra uno que no aparece, un "Bienvenido" contra un "Usuario incorrecto", o incluso que el HTML cambie de largo.

Entonces inyecto una condición y miro cómo queda la página:

```sql
-- la condición es verdadera: la página se ve "normal"
' AND 1=1 -- 

-- la condición es falsa: la página cambia (se vacía, falta un bloque, etc.)
' AND 1=2 -- 
```

Si `1=1` me devuelve la página completa y `1=2` me la devuelve distinta, ya tengo mi señal: aprendí a diferenciar un verdadero de un falso. A partir de ahí reemplazo el `1=1` por la pregunta que me interese.

#### Time-Based (basada en tiempo)

La uso cuando la página responde **siempre exactamente igual**, pase lo que pase. No hay diferencia en el texto, ni en el largo, ni en nada que pueda ver. El caso típico es la pantalla de "Cargando..." que queda igual tanto si la consulta encontró algo como si no.

Como no me sirve mirar la respuesta, cambio la señal: en vez de fijarme en **qué** me responde, me fijo en **cuánto tarda**. Le pido a la base que, si la condición es verdadera, se quede dormida unos segundos antes de contestar:

```sql
-- MySQL: si la condición es verdadera, tarda 5 segundos
' AND IF(1=1, SLEEP(5), 0) -- 

-- PostgreSQL
'; SELECT CASE WHEN (1=1) THEN pg_sleep(5) ELSE pg_sleep(0) END -- 

-- SQL Server
'; IF (1=1) WAITFOR DELAY '0:0:5' -- 
```

Si la respuesta tarda ~5 segundos, la condición era verdadera. Si vuelve al toque, era falsa. Es la misma idea del laboratorio Asistencia del módulo anterior: ahí el tiempo de respuesta delataba si un código existía, y acá soy yo el que fuerza esa demora para que el tiempo me conteste la pregunta.

La contra del time-based es que es lento y sensible a la red: una respuesta lenta por otro motivo me puede confundir, así que conviene usar demoras claras (5 s) y repetir si hay dudas.

### Cómo saco el nombre de la base letra por letra

Acá está el truco. No puedo pedirle a la base "decime cómo te llamás", porque no me muestra la respuesta. Pero sí puedo hacerle preguntas de sí o no sobre ese nombre, y con muchas preguntas lo reconstruyo.

El plan es ir **carácter por carácter**. Para cada posición del nombre, agarro esa letra y pregunto por su código ASCII. Para eso uso dos funciones:

- `SUBSTRING(texto, posición, 1)` me recorta un solo carácter.
- `ASCII(...)` me da el número de ese carácter (por ejemplo, la `a` es 97).

Entonces, para la primera letra del nombre de la base, voy preguntando:

```sql
' AND ASCII(SUBSTRING(DATABASE(),1,1)) > 109 --    -> ¿verdadero o falso?
```

Y según la pantalla cambie (boolean) o tarde (time-based), sé si la condición dio verdadero o falso.

Ahora, podría preguntar letra por letra "¿es la a? ¿es la b? ¿es la c?", pero serían hasta 100 y pico de preguntas por carácter. En vez de eso uso **búsqueda binaria**, que es ir partiendo el rango a la mitad:

1. ¿El código es mayor a 109 (la mitad del abecedario)? → supongamos que **no**. Entonces está entre 32 y 109.
2. ¿Es mayor a 70? → **sí**. Está entre 71 y 109.
3. ¿Es mayor a 90? → **no**. Está entre 71 y 90.
4. ...sigo partiendo a la mitad...

En unas **7 preguntas** por carácter llego al número exacto. Digamos que para la primera letra termino en 115, que es la `s`. Después repito todo para la posición 2 (`SUBSTRING(DATABASE(),2,1)`), la 3, y así hasta que una posición me dé 0 o vacío, que es la señal de que el nombre se terminó.

```mermaid
flowchart TD
    A["Para cada posición del nombre"] --> B["Recorto esa letra:<br/>SUBSTRING(DATABASE(), i, 1)"]
    B --> C["Pregunto por su ASCII<br/>partiendo el rango a la mitad"]
    C --> D{"¿Verdadero?<br/>(la página cambia<br/>o tarda ~5 s)"}
    D -- Sí --> E["Ajusto el rango hacia arriba"]
    D -- No --> F["Ajusto el rango hacia abajo"]
    E --> G{"¿Quedó un<br/>solo valor?"}
    F --> G
    G -- No --> C
    G -- Sí --> H["Ya tengo la letra;<br/>paso a la siguiente posición"]
```

Juntando las letras de todas las posiciones, armo el nombre completo. Por ejemplo, voy sacando `s`, después `h`, después `o`, hasta formar `shop`.

Son muchísimas preguntas (unas 7 por letra, por cada letra del nombre), así que a mano es tedioso. Por eso en la práctica se automatiza con un script o con Burp Intruder, pero la lógica es siempre esta: convertir un dato que no puedo ver en un montón de preguntas de sí o no.

## Conclusiones

La inyección ciega es la misma vulnerabilidad de siempre, solo que sin una respuesta visible. En vez de leer los datos, los deduzco preguntando de a una cosa por vez.

La diferencia entre las dos variantes es la señal que uso para leer el "sí o no": en la **boolean-based** me baso en que la página reaccione distinto, y en la **time-based**, cuando la página no cambia nunca, fuerzo una demora y me baso en el tiempo. Con esa señal y una búsqueda binaria carácter por carácter, puedo sacar el nombre de la base, los nombres de las tablas o cualquier dato, aunque la aplicación solo me muestre un "Cargando...".
