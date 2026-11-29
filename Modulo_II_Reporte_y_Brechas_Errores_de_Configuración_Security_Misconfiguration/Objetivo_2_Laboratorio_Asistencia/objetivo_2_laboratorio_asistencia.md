# Objetivo 2: Ejecución del Laboratorio Asistencia

## Descripción

Resolví el laboratorio **Asistencia** de Software Seguro. Es una página con dos campos, un código de 3 dígitos y una clave, y un botón Verificar. La consigna pide averiguar cuántos asistentes hay sin tener la clave, sabiendo que no pasan de 200, y después calcular el MD5 de esa cantidad, que es el código ganador.

Lo documenté con la plantilla del curso. El entregable es el PDF.

## Entregables

- Reporte: `objetivo_2_laboratorio_asistencia.pdf`, generado con la plantilla del curso.
- Script de la prueba: [enumeracion_timing.py](enumeracion_timing.py).

---

# Hallazgo de Seguridad: Conteo de asistentes por tiempo de respuesta (canal lateral de temporización)

| Campo | Valor |
| --- | --- |
| Nombre | La demora del servidor revela qué códigos existen y permite contar los asistentes sin la clave |
| Categoría | A05:2021 Security Misconfiguration / CWE-208: Observable Timing Discrepancy |
| Versión | PHP 8.0.30 |
| Vector CVSS | 5.3 (Media) - `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:N/A:N` |
| URL afectada(s) | `POST /index.php` (parámetros `codigo` y `clave`) |
| Fecha | 2026-11-28 |

## Descripción

La aplicación no deja ver los datos de un asistente sin la clave, pero sí deja saber **cuántos hay y cuáles existen**, sin ninguna clave. Cuando el código que mandás corresponde a un asistente real, el servidor tarda alrededor de un segundo en contestar; cuando no existe, contesta casi al instante. El mensaje de error es el mismo en los dos casos, pero esa diferencia de tiempo alcanza para recorrer todos los códigos y contar los válidos. Es un dato del negocio que debería estar detrás de la clave, y lo puede sacar cualquiera. Conviene corregirlo.

## Detalles de la vulnerabilidad

El formulario hace un `POST /index.php` con `codigo` (3 dígitos) y `clave`. Pruebe con la clave que pruebe, mientras sea incorrecta, el servidor siempre devuelve el mismo HTML con el mensaje en rojo *"No se puede acceder a esta información"*. El cuerpo de la respuesta es idéntico y mide siempre lo mismo (4650 bytes), así que mirando la respuesta no se puede distinguir un código real de uno inexistente.

Lo que cambia es el tiempo. El backend se comporta así:

```mermaid
flowchart TD
    A["POST codigo + clave"] --> B{"¿El código<br/>existe?"}
    B -- No --> C["Responde al toque<br/>~60 ms"]
    B -- Sí --> D["Verifica la clave<br/>(hash / consulta)"]
    D --> E["La clave está mal,<br/>pero ya gastó ~1 s"]
    C --> F["Mismo mensaje de error"]
    E --> F
```

Solo gasta tiempo en verificar la clave cuando el código es de un asistente real. Esa diferencia se mide desde afuera: los válidos tardan ~1 s y los inexistentes ~60 ms, con una separación muy limpia y sin valores intermedios. Es el mismo principio por el que una comparación de contraseñas mal hecha deja distinguir usuarios que existen de los que no.

Como el código es de 3 dígitos, el espacio entero es de 000 a 999. Recorriéndolo y contando los que tardan ~1 s se obtiene la cantidad de asistentes. Un detalle: los códigos válidos **no son del 000 al 199**, están repartidos por todo el rango (hay en 205, 447, 683, 997...). El "no pasan de 200" es la cantidad, no el rango, así que hay que barrer los 1000.

En mi instancia la cantidad dio **159 asistentes**, y `MD5("159") = 140f6969d5213fd0ece03148e62e461e`, que la plataforma aceptó como código ganador.

**Justificación del CVSS:**

| AV | AC | PR | UI | S | C | I | A |
| --- | --- | --- | --- | --- | --- | --- | --- |
| N | L | N | N | U | L | N | N |

- Se hace por internet (AV:N), sin cuenta ni clave (PR:N) y sin que intervenga nadie más (UI:N).
- La complejidad es baja (AC:L): la diferencia de tiempo es enorme (~1 s contra ~60 ms), así que no hace falta ninguna condición especial para separarlos.
- Confidencialidad en Low: se filtra la cantidad de asistentes y qué códigos existen, pero no el contenido detrás de la clave. Integridad y disponibilidad no se tocan (I:N, A:N).

Calculado con la [calculadora de FIRST para CVSS 3.1](https://www.first.org/cvss/calculator/3.1#CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:N/A:N).

## Cómo se detectó

**Requisitos:** la URL del laboratorio y Python con la librería `requests`. No hace falta cuenta ni la clave.

1. Interceptar el formulario para ver el pedido: es un `POST /index.php` con el cuerpo `codigo=NNN&clave=XXXX`.
2. Comprobar que, con una clave inválida, la respuesta es igual para un código que existe y uno que no: mismo mensaje y mismo largo (4650 bytes). Lo único distinto es el tiempo.
3. Con el script [enumeracion_timing.py](enumeracion_timing.py), mandar los 1000 códigos de a uno midiendo cuánto tarda cada respuesta. Contar los que pasan de 0,40 s: esos son los asistentes.
4. Calcular el MD5 de esa cantidad y probarlo en la plataforma.

Mando los pedidos de a uno a propósito: si van en paralelo, el tiempo deja de ser confiable.

**Resultado esperado:** que la aplicación tarde lo mismo exista o no el código, para no delatar cuáles son reales.

**Resultado obtenido:** los códigos de asistente tardan ~1 s y los inexistentes ~60 ms, así que se pueden contar sin la clave.

## Recomendaciones

1. Que el tiempo de respuesta sea constante: verificar siempre un hash, aunque el código no exista, para que un código real y uno inventado tarden lo mismo. Es la corrección principal.
2. Pedir autenticación antes de consultar, para que alguien sin clave no pueda probar códigos.
3. Limitar la cantidad de intentos por IP y alertar cuando alguien recorre el espacio de códigos (1000 pedidos en segundos es un patrón fácil de detectar).
4. No usar identificadores cortos y fáciles de recorrer como los de 3 dígitos; mejor valores no predecibles.

**Verificación:** repetir la medición con el script. Los códigos válidos y los inexistentes tienen que tardar lo mismo, sin que se pueda separar una población de la otra.

## Evidencias

Salida del script: el barrido marca los códigos que tardan ~1 s (asistentes), y al final da la cantidad total y su MD5, que fue el código ganador aceptado por la plataforma:

![Salida del script: 159 asistentes y su MD5](evidencia_resultado.png)

---

## Conclusiones

El laboratorio muestra un error de configuración (Security Misconfiguration) que aparece como un canal lateral de temporización. Aunque el mensaje de error es siempre el mismo, el servidor tarda más cuando el código es de un asistente real, porque recién ahí verifica la clave. Midiendo ese tiempo se cuentan los asistentes sin tener la clave.

La lección es que la seguridad no está solo en lo que la aplicación muestra: si se **comporta** distinto (en el tiempo, en el tamaño, en las cabeceras) entre un caso válido y uno inválido, filtra información igual. La corrección pasa por uniformar el tiempo de respuesta y pedir autenticación antes de dejar consultar.
