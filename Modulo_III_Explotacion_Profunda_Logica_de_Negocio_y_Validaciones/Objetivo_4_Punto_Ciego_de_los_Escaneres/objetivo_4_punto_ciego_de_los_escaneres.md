# Objetivo 4: El Punto Ciego de los Escáneres Automatizados

## Descripción

Herramientas como Nessus, Acunetix o el escáner activo de Burp son muy buenas encontrando fallas **técnicas**: un XSS, una inyección SQL, una cabecera mal configurada, una versión vieja con un CVE conocido. Pero cuando se trata de fallas de **lógica de negocio**, fracasan casi siempre. Acá explico por qué la lógica de negocio es el mayor punto ciego de la automatización y por qué en esta etapa la auditoría manual es indispensable.

## Desarrollo

### Cómo trabaja un escáner

Un escáner automático busca **patrones conocidos**. Manda payloads típicos y mira la respuesta esperando una señal:

- Inyecta `<script>alert(1)</script>` y revisa si aparece reflejado y se ejecutaría → XSS.
- Inyecta una comilla y busca un error de base de datos en la respuesta → SQLi.
- Pide una URL y mira la versión del servidor en las cabeceras → CVE conocido.

En todos los casos hay una regla fija: "este payload produce esta señal, entonces hay vulnerabilidad". El escáner no entiende qué hace la aplicación; reconoce firmas.

### Por qué la lógica de negocio se le escapa

Una falla de lógica de negocio **no tiene una firma**. No es un carácter raro ni un payload: es una petición **perfectamente válida** que rompe una regla del negocio que el escáner no conoce.

Pensemos en el ejemplo del Objetivo 2: mandar `cantidad = -5` en un carrito. Para el escáner, esa petición es impecable: es un número, bien formado, en un campo que espera números, y el servidor responde `200 OK`. No hay error, no hay payload reflejado, no hay nada "técnico" mal. El problema es que **una cantidad negativa no tiene sentido para ese negocio**, y eso el escáner no lo sabe, porque no sabe que ahí se está comprando algo ni que comprar cantidades negativas es un absurdo.

Lo mismo con los otros casos del módulo:

- En **Venta de autos**, pedir una venta por su ID es una operación normal de la API; que la respuesta `Forbidden` deje contar las ventas de la competencia es algo que solo se entiende conociendo que hay varias concesionarias que no deberían verse entre sí.
- En **El Analista**, asociar una venta a un vendedor es la función normal de la app; que mandar dos a la vez rompa la regla "un vendedor = una venta" requiere entender esa regla.

El escáner no tiene forma de saber cuáles son las reglas del negocio: cuánto saldo debería poder tener una cuenta, cuántas veces se puede usar un cupón, quién puede ver qué, qué pasos hay que seguir en qué orden. Esas reglas no están escritas en ningún lado que la herramienta pueda leer; están en la cabeza de quien diseñó el sistema. Y si no se conocen las reglas, no se puede detectar cuándo se rompen.

### Por qué la auditoría manual es indispensable

Porque encontrar estas fallas requiere **entender qué hace la aplicación y para qué**, que es justo lo que la herramienta no hace. Una persona:

- Entiende el **objetivo del negocio** (esto es una tienda, esto es un sistema de ventas con varias concesionarias) y puede razonar qué cosas no deberían poder pasar.
- Se pregunta **"¿qué pasa si...?"**: ¿y si mando una cantidad negativa? ¿y si salteo un paso del flujo? ¿y si hago dos cosas a la vez? ¿y si uso el cupón dos veces?
- Encadena pasos y abusa del flujo de maneras que no son un "payload", sino una secuencia de acciones válidas con un resultado inválido.

Por eso lo ideal es combinar: el escáner barre rápido las fallas técnicas conocidas (y ahí es muy útil), y la persona se encarga de la lógica, que es donde la automatización está ciega. Una cosa no reemplaza a la otra.

## Conclusiones

Los escáneres automáticos buscan firmas de fallas técnicas: un payload que produce una señal reconocible. La lógica de negocio no tiene esa firma, porque una falla lógica es una petición válida que rompe una regla del negocio, y el escáner no conoce esas reglas (cuánto saldo es razonable, cuántas veces se usa un cupón, quién ve qué).

Por eso la lógica de negocio es el punto ciego de la automatización, y por eso la auditoría manual es imprescindible en esta etapa: encontrar estas fallas depende de entender qué hace la aplicación y preguntarse qué cosas no deberían poder pasar, algo que hoy solo hace una persona.
