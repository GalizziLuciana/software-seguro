# Objetivo 2: Análisis de Manipulación Transaccional (Cantidades Negativas)

## Descripción

El escenario es un e-commerce donde agrego un producto al carrito. Intercepto la petición y cambio la cantidad de `1` a `-5`. El servidor lo acepta, el total del carrito queda negativo y, en vez de cobrarme, me termina **sumando saldo** a la cuenta. Es una falla de lógica de negocio: la aplicación hace la cuenta con un valor que nunca debería haber aceptado.

## Desarrollo

### Por qué ocurre la falla

El problema de fondo es que **el servidor confía en un dato que mandó el usuario sin volver a validarlo**. La aplicación calcula el total con una fórmula simple:

```text
total = precio_unitario × cantidad
```

Si la cantidad es `-5` y el producto sale $1000, la cuenta da:

```text
total = 1000 × (-5) = -5000
```

Un total negativo, según cómo esté programado el cobro, puede interpretarse como "hay que devolverle plata a este usuario" y terminar acreditándole saldo.

¿Por qué llega un `-5` al cálculo? Casi siempre porque la validación **está solo en el frontend**. La página web tiene un campo que no te deja poner menos de 1, o un JavaScript que lo controla, y el programador se queda tranquilo con eso. Pero esa validación vive en el navegador, y el navegador lo controla el usuario. Interceptando la petición con un proxy como Burp, me salteo toda la pantalla y le mando el `-5` directo al servidor. Si el servidor no vuelve a chequearlo, lo procesa igual.

Dicho corto: **validar en el cliente no es validar**. Sirve para la comodidad del usuario (avisarle antes de enviar), pero no es una barrera de seguridad, porque se esquiva fácil.

```mermaid
flowchart LR
    A["El usuario intercepta<br/>la petición"] --> B["Cambia cantidad<br/>1 → -5"]
    B --> C{"¿El servidor<br/>revalida la cantidad?"}
    C -- "No (solo valida el frontend)" --> D["total = precio × (-5)<br/>= negativo"]
    D --> E["Se acredita saldo<br/>al usuario"]
    C -- Sí --> F["Rechaza la petición"]
```

### Cómo debería validarlo el desarrollador

La regla es validar **siempre del lado del servidor**, sin importar qué controles haya en la pantalla. Para este campo, concretamente:

1. **Validar el tipo.** La cantidad tiene que ser un número entero. Si viene un texto, un decimal raro o cualquier otra cosa, se rechaza.
2. **Validar el rango.** La cantidad tiene que ser **mayor o igual a 1**. Nada de cero ni de negativos. Y conviene ponerle también un máximo razonable (por ejemplo, no más que el stock disponible), para que tampoco pueda pedir 999999.
3. **No confiar en el precio que venga del cliente.** El precio del producto lo tiene que buscar el servidor en su propia base, no tomarlo de la petición. Si el precio también viaja en el request, el atacante lo puede cambiar.
4. **Rehacer el cálculo en el servidor.** El total nunca se toma del cliente: se recalcula en el backend con el precio real y la cantidad ya validada.

La idea general es la **lista blanca**: en vez de intentar adivinar todos los valores malos, se define qué es un valor válido (un entero entre 1 y el stock) y se rechaza todo lo que no entre ahí. Es el mismo criterio que vimos con la validación estricta en otros temas: definir lo permitido en vez de bloquear lo prohibido.

## Conclusiones

La falla de las cantidades negativas pasa porque el servidor acepta y usa un dato del usuario sin revalidarlo, confiando en que el frontend ya lo controló. Pero el frontend se saltea interceptando la petición, así que esa validación no cuenta como seguridad.

La corrección es validar el campo en el servidor: que sea un entero, que esté dentro de un rango válido (mínimo 1), y recalcular el total en el backend con el precio real. Es una falla de lógica de negocio típica: no hay ningún exploit sofisticado, solo un número que la aplicación nunca debió aceptar.
