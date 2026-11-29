# Objetivo 3: La Única Mitigación Definitiva (Prepared Statements)

## Descripción

Para frenar las inyecciones SQL, muchos desarrolladores arman **listas negras** (bloquear palabras como `SELECT`, `UNION` o `DROP`) o se ponen a **escapar las comillas** del input. Las dos cosas son parches que se pueden evadir. Una lista negra siempre se le escapa algo, y cambia según la base; y escapar comillas a mano falla con distintas codificaciones o cuando el dato ni siquiera va entre comillas. Terminás tapando casos, pero nunca el problema de fondo.

La solución de verdad es la **consulta parametrizada** (prepared statement). No intenta adivinar qué input es peligroso: directamente hace que el input **no pueda** ser interpretado como parte de la consulta. Por eso funciona sin importar qué caracteres mande el usuario.

## Desarrollo

### El problema de fondo: mezclar código y datos

Una inyección SQL pasa porque la consulta se arma **pegando** el input del usuario dentro del texto de la consulta:

```python
# VULNERABLE: el input se concatena en el texto de la consulta
consulta = "SELECT * FROM usuarios WHERE email = '" + email + "'"
```

Acá el `email` pasa a ser parte del texto SQL. Si alguien manda `' OR '1'='1`, el texto que le llega a la base queda así:

```sql
SELECT * FROM usuarios WHERE email = '' OR '1'='1'
```

La base no tiene forma de saber qué parte era "el dato que escribió el usuario" y qué parte era "la consulta que escribió el programador". Para ella es todo un solo texto, y lo interpreta entero. Ese `OR '1'='1'` que debería haber sido un dato, lo lee como lógica de la consulta. Ese es el bug: **código y datos viajan mezclados en el mismo texto**.

### Cómo funciona una consulta parametrizada

La consulta parametrizada separa eso en **dos pasos**, y esa separación es la clave de todo.

```python
# SEGURO: la estructura va por un lado y el dato por otro
cursor.execute("SELECT * FROM usuarios WHERE email = ?", (email,))
```

```mermaid
flowchart TD
    A["1. PREPARE<br/>Mando la consulta con un hueco:<br/>SELECT * FROM usuarios WHERE email = ?"] --> B["La base la analiza y arma<br/>el plan de ejecución AHORA,<br/>con el hueco todavía vacío"]
    B --> C["2. EXECUTE<br/>Mando el dato aparte:<br/>email = ' OR '1'='1"]
    C --> D["La base mete el dato en el hueco<br/>YA como un valor, sin volver a<br/>analizar el texto de la consulta"]
    D --> E["El dato se compara como<br/>un string literal; nunca se<br/>ejecuta como SQL"]
```

**Paso 1 — Prepare.** Primero le mando a la base solo la **plantilla** de la consulta, con un hueco (`?` o `:email`, según el lenguaje) en el lugar del dato. La base agarra ese texto y lo **analiza y compila ahí mismo**: decide que es un SELECT, sobre la tabla usuarios, con un filtro por email. Arma todo el plan de la consulta **con el hueco todavía vacío**. En este momento define la estructura de forma definitiva.

**Paso 2 — Execute.** Recién después le mando el **dato** por un canal separado. La base lo agarra y lo mete en el hueco, pero **ya no vuelve a analizar el texto de la consulta**: la estructura ya quedó fijada en el paso anterior. El dato entra como un valor y nada más.

### Por qué esto neutraliza cualquier inyección

Porque cuando llega el dato, la base **ya decidió** cuál es la estructura de la consulta, y no la vuelve a mirar. El dato solo puede ocupar el lugar del hueco, como valor.

Entonces, si el usuario manda `' OR '1'='1`, ese texto completo se usa como el **valor** por el que se filtra. La base, en la práctica, va a buscar un usuario cuyo email sea, literalmente, el string `' OR '1'='1`. Como no existe ningún email así, no devuelve nada. Las comillas y el `OR` no hacen nada, porque en ese punto ya no se interpretan como SQL: son caracteres adentro de un dato.

Y acá está lo importante: **no importa qué mande el usuario**. Puede mandar comillas, `UNION`, `DROP TABLE`, punto y coma, lo que sea. Todo eso se trata como texto que va adentro del hueco, nunca como código. Por eso no hace falta una lista de palabras prohibidas ni escapar nada: el input, por diseño, no tiene forma de salirse de su lugar y convertirse en parte de la consulta.

La diferencia con escapar comillas es justamente esa. Escapar es seguir mezclando código y datos, pero tratando de "desactivar" los caracteres peligrosos uno por uno; siempre podés equivocarte o que se te escape un caso. La consulta parametrizada no desactiva nada: directamente **nunca deja que el dato entre al terreno del código**.

### Un detalle: lo que los parámetros no cubren

Los parámetros sirven para los **valores** (el email, un id, un precio). No se pueden usar para las partes que definen la **estructura** de la consulta, como el nombre de una tabla o de una columna, o el `ORDER BY`. Eso no se puede parametrizar.

Así que si la aplicación arma dinámicamente, por ejemplo, el nombre de la columna por la que ordena a partir de algo que manda el usuario, ahí sigue habiendo riesgo aunque use parámetros para los valores. Para esos casos la solución es una **lista blanca**: comparar lo que mandó el usuario contra un conjunto fijo de nombres permitidos y usar solo esos. Vale la pena aclararlo para no quedarse con la idea de que los parámetros tapan absolutamente todo.

## Conclusiones

Las listas negras y el escape de comillas son parches: atacan los síntomas (ciertos caracteres o palabras) y por eso siempre se pueden evadir. La consulta parametrizada ataca la causa, que es **mezclar código y datos en el mismo texto**.

Lo hace separando la consulta en dos pasos: primero la base compila la estructura con un hueco vacío, y después recibe el dato aparte y lo usa solo como valor, sin volver a interpretar el texto. Como el dato nunca puede salirse de su lugar, no importa qué caracteres mande el usuario: no hay forma de que se convierta en SQL. El único cuidado extra es que los parámetros van para los valores, no para nombres de tablas o columnas, que se resuelven con una lista blanca.
