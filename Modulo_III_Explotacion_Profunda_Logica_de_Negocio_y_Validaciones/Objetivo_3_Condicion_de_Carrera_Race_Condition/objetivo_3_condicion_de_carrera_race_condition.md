# Objetivo 3: Anatomía de una Condición de Carrera (Race Condition)

## Descripción

Una **condición de carrera** (*race condition*) pasa cuando el resultado de una operación depende del orden o del momento en que llegan varias peticiones, y ese orden no está bien controlado. En seguridad, la variante que más se explota es la **TOCTOU** (*Time-Of-Check to Time-Of-Use*): hay un hueco de tiempo entre el momento en que el servidor **comprueba** algo y el momento en que **actúa** sobre eso. Si mando muchas peticiones a la vez, todas pasan la comprobación antes de que la primera termine de actualizar el estado.

El ejemplo clásico es el código de descuento de un solo uso que se logra canjear varias veces.

## Desarrollo

### El patrón vulnerable: comprobar y después actuar

Cuando canjeo un código de descuento, por dentro el servidor hace algo así:

```text
1. LEER   ¿el código ya fue usado?   -> no        (comprobación / check)
2. APLICAR el descuento
3. ESCRIBIR el código como "usado"              (acción / act)
```

Visto de a una petición por vez, funciona perfecto: la primera lo usa, lo marca como usado, y la segunda ya lo encuentra marcado y lo rechaza.

El problema es el **hueco entre el paso 1 y el paso 3**. Durante ese ratito, el código todavía figura como "no usado". Si en ese instante llegan muchas peticiones juntas, **todas leen "no usado" antes de que cualquiera llegue a marcarlo**, así que todas pasan la comprobación y todas aplican el descuento.

```mermaid
flowchart TD
    A["Llegan 50 peticiones<br/>casi al mismo tiempo"] --> B["Todas leen:<br/>¿código usado? -> NO"]
    B --> C["Todas pasan la comprobación<br/>(el estado todavía no se actualizó)"]
    C --> D["Todas aplican el descuento"]
    D --> E["Recién ahí se marca 'usado',<br/>pero el daño ya está hecho"]
```

### Cómo se explota con Turbo Intruder

El truco para ganar la carrera es que las peticiones lleguen **lo más juntas posible**, para que caigan todas dentro de ese hueco. Mandarlas una tras otra no sirve, porque la primera alcanza a marcar el código antes de que llegue la segunda. Hay que mandarlas **en paralelo**.

Para eso se usa el **Turbo Intruder** de Burp, que es una extensión pensada para enviar muchísimas peticiones con mucha concurrencia y muy poca diferencia de tiempo entre ellas. A grandes rasgos:

1. Agarro la petición que canjea el código (el `POST` con el código de descuento).
2. La mando a Turbo Intruder.
3. Lo configuro para disparar unas **50 peticiones iguales a la vez**, todas con el mismo código.
4. Las lanza casi simultáneamente, así que varias caen dentro de la ventana de carrera, pasan la comprobación y el descuento se aplica **varias veces** antes de que el servidor marque el código como usado.

Existe una técnica que afina más esto, el *single-packet attack*, que hace que varias peticiones lleguen prácticamente en el mismo instante para sacarle la mayor ventaja al hueco, pero la idea de fondo es la misma: concentrar las peticiones en el momento justo.

Es exactamente el mismo tipo de falla que exploté en el laboratorio "El Analista" de este módulo: ahí la regla era "un vendedor solo se asocia a una venta", y mandando dos asociaciones a la vez sobre el mismo vendedor, las dos pasaron la comprobación y el vendedor terminó con dos ventas.

### Por qué es tan grave en sistemas financieros o de inventario

Porque rompe una regla que el negocio da por garantizada: "esto solo se puede hacer una vez". Con el mismo patrón se puede canjear un cupón muchas veces, retirar plata más veces que el saldo, comprar más unidades que el stock, aplicar un reintegro varias veces o votar más de una vez. En plata o en inventario, eso es pérdida directa.

### Cómo se previene

La raíz del problema es que comprobar y actuar son dos pasos separados. La solución es que sean **uno solo e indivisible**:

- **Operación atómica (compare-and-set):** en vez de leer, decidir y después escribir, hacer un único `UPDATE` condicional, por ejemplo `UPDATE codigos SET usado = true WHERE codigo = ? AND usado = false`, y fijarse cuántas filas cambió. Si cambió 1, el canje es válido; si cambió 0, es porque ya estaba usado. Así no hay hueco entre la comprobación y la acción.
- **Bloqueos en la base (`SELECT ... FOR UPDATE`)** dentro de una transacción, para que las peticiones sobre el mismo código se procesen en fila, de a una.
- **Restricción de unicidad** en la base de datos, para que el motor rechace un segundo uso aunque la lógica de la aplicación falle.
- **Rate limiting** sobre el endpoint, que ayuda a frenar la ráfaga de peticiones.

## Conclusiones

Una race condition se aprovecha del hueco de tiempo entre que el servidor comprueba algo y que lo actualiza. Mandando muchas peticiones en paralelo con una herramienta como Turbo Intruder, todas leen el estado viejo ("código no usado") antes de que se actualice, y todas pasan la validación. Así un código de un solo uso se canjea varias veces.

Se previene haciendo que la comprobación y la acción sean una sola operación atómica (un `UPDATE` condicional, bloqueos o una restricción de unicidad en la base), para que no quede ningún hueco en el que colarse.
