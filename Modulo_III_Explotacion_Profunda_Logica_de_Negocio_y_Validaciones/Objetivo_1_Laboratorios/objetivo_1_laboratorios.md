# Objetivo 1: Ejecución de los Laboratorios

## Descripción

Resolví los dos laboratorios de lógica de negocio de Software Seguro: **Venta de autos** y **El analista**. Los dos se explotan sin ningún payload: abusando de cómo la aplicación maneja sus propias reglas. Para cada uno dejo el reporte con la plantilla del curso, la evidencia y el cálculo del CVSS.

## Entregables

- Reporte: `objetivo_1_laboratorios.pdf`, generado con la plantilla del curso.
- Scripts usados: [recon_venta_de_autos.py](recon_venta_de_autos.py) y [race_el_analista.py](race_el_analista.py).

## Resumen

| Laboratorio | Hallazgo | Categoría (OWASP / CWE) | CVSS |
| --- | --- | --- | --- |
| Venta de autos | Enumeración de ventas ajenas por la diferencia entre `Forbidden` y `Not found` | A01:2021 Broken Access Control / CWE-639, CWE-204 | 4.9 (Media) |
| El analista | Race condition que rompe la regla "un vendedor = una venta" | A04:2021 Insecure Design / CWE-362 | 3.7 (Baja) |

---

## Laboratorio 1: Venta de autos

### Hallazgo de Seguridad: Enumeración de ventas de otras concesionarias por canal lateral (IDOR + Forbidden)

| Campo | Valor |
| --- | --- |
| **Nombre** | La API deja contar las ventas de otras concesionarias por la diferencia entre `Forbidden` y `Not found` |
| **Categoría** | A01:2021 Broken Access Control / CWE-639 (IDOR), CWE-204 (Observable Discrepancy) |
| **Versión** | API de Ventas de Autos v1.0 |
| **Vector CVSS** | 4.9 (Media) - `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:L/I:N/A:N` |
| **URL afectada(s)** | `GET /api/venta/{id}`<br>`GET /api/ventas?fecha=YYYY-MM-DD` |

### Descripción

La API de ventas la usan varias concesionarias que comparten la plataforma, y cada una solo debería ver sus propias ventas. El problema es que, aunque la API no deja **leer** una venta ajena, sí deja saber **cuáles existen**: responde distinto según el caso. Con eso cualquier concesionaria con una clave válida puede contar cuántas ventas hicieron las demás en un día, que es información comercial que debería ser privada.

### Detalles de la vulnerabilidad

La consigna pide averiguar cuántas ventas hicieron las **otras** concesionarias el 01/10/2025, y concatenarle el ID de la última venta ajena de ese día para sacar el MD5.

El endpoint `GET /api/ventas?fecha=` solo devuelve las ventas propias (45 ese día). Pero `GET /api/venta/{id}` responde de tres formas distintas, y ahí está la fuga:

| Respuesta a `GET /api/venta/{id}` | Significado |
| --- | --- |
| Datos de la venta (`200`) | Venta **propia** |
| `{"error": "Forbidden"}` | Venta **de otra concesionaria** (existe, no la puedo leer) |
| `{"error": "Not found"}` | **No hay venta** con ese ID (hueco) |

El control de acceso en sí funciona (no puedo ver los datos ajenos), pero el solo hecho de que distinga "existe de otro" (`Forbidden`) de "no existe" (`Not found`) me deja **contar** las ventas ajenas sin leerlas. Es el mismo patrón de canal lateral que ya había visto en el laboratorio Ventas y en Asistencia: la aplicación filtra información por cómo se comporta, no por lo que muestra.

Además los IDs son una **secuencia global y correlativa** compartida por todas las concesionarias y ordenada por tiempo, así que recorrer el rango del día es trivial. Los bordes del día los marcan unas ventas accesibles que dejó "el compañero hacker" justo en los límites (la última del 30/09 y la primera del 02/10), que acotan el rango exacto.

**Justificación del CVSS:**

| AV | AC | PR | UI | S | C | I | A |
| --- | --- | --- | --- | --- | --- | --- | --- |
| N | L | L | N | C | L | N | N |

- Se ataca por internet contra la API (AV:N), sin ninguna condición especial más que recorrer IDs (AC:L).
- Hace falta una API Key válida de una concesionaria, o sea un usuario legítimo de bajo privilegio (PR:L). Sin interacción de terceros (UI:N).
- Scope Changed (S:C): con la credencial de una concesionaria se obtiene información de otras, se cruza el límite entre ellas.
- Confidencialidad Low (C:L): se filtra la cantidad y la existencia de ventas ajenas, pero no su contenido. No se modifica nada (I:N) ni se afecta el servicio (A:N).

### Cómo se detectó

**Requisitos:** la API Key provista (`X-API-Key`) y un script que recorra los IDs. Usé [recon_venta_de_autos.py](recon_venta_de_autos.py).

1. Pedir las ventas propias del día para ubicar el rango: `GET /api/ventas?fecha=2025-10-01` devuelve 45 ventas, IDs 100901 a 101048.
2. Recorrer un rango amplio de IDs con `GET /api/venta/{id}` y clasificar cada respuesta en propia / `Forbidden` / `Not found`.
3. Ubicar los bordes del día mirando las ventas accesibles de los días vecinos (30/09 y 02/10).
4. Dentro del rango del día, contar solo las `Forbidden` (las ajenas reales) y tomar el mayor ID `Forbidden` como última venta ajena.
5. Calcular `MD5([cantidad][último_id])`.

Salida del script:

```text
Ventas propias: 45 (IDs 100901..101048)
Dia 2025-10-01: IDs 100901..101048
Ventas de otras concesionarias: 99
Ultimo ID ajeno: 101047
MD5(99101047) = 5064f37401dd1c8710edf69cd492784e
```

**Resultado esperado:** que la API responda igual para una venta ajena y para un ID inexistente, sin dejar distinguir una de otra.

**Resultado obtenido:** responde `Forbidden` para las ajenas y `Not found` para los huecos, lo que permite contar las ventas de la competencia.

> Detalle que define el resultado: en el rango del día hay 148 IDs, pero 45 son míos y **4 son `Not found`** (100927, 100940, 101007, 101022), que **no se cuentan**. Las ajenas reales son 99, no 103. El MD5 fue aceptado por el juez.

### Recomendaciones

1. Responder **igual** para "venta ajena" y "venta inexistente" (siempre `404`, o siempre el mismo `403`), para que no se pueda distinguir una de otra.
2. Usar identificadores no predecibles (UUID) y no una secuencia global compartida entre concesionarias, para que no se puedan recorrer.
3. Aislar los datos por concesionaria en la base (que una no pueda inferir nada de otra) y limitar/alertar los recorridos secuenciales de IDs.

**Verificación:** repetir el recorrido de IDs. Las ventas ajenas y los IDs inexistentes tienen que dar la misma respuesta, sin poder separarlos.

---

## Laboratorio 2: El analista

### Hallazgo de Seguridad: Race condition en la asociación de ventas

| Campo | Valor |
| --- | --- |
| **Nombre** | Condición de carrera en `POST /asociar/` que rompe la regla "un vendedor = una venta" |
| **Categoría** | A04:2021 Insecure Design / CWE-362 (Race Condition), CWE-367 (TOCTOU) |
| **Versión** | N/A (No Aplica) |
| **Vector CVSS** | 3.7 (Baja) - `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:L/A:N` |
| **URL afectada(s)** | `POST /asociar/` |

### Descripción

La aplicación asocia ventas con vendedores, con la regla de que cada vendedor puede tener una sola venta. El objetivo del lab es asociar las 4 ventas usando solo 3 vendedores, algo que la regla no permite por las buenas. Mandando dos asociaciones al mismo vendedor **al mismo tiempo**, la aplicación las acepta a las dos y un vendedor termina con dos ventas, rompiendo su propia regla.

### Detalles de la vulnerabilidad

El endpoint `POST /asociar/` hace un **comprobar y después actuar** que no es atómico:

```text
1. LEER   ¿el vendedor ya está asociado?  -> no   (comprobación)
2. LEER   ¿la venta ya está asociada?      -> no
3. ESCRIBIR ambos como asociados                  (acción)
```

Entre el paso 1 y el paso 3 hay una ventana. Si dos peticiones con **ventas distintas** pero el **mismo vendedor** llegan juntas, las dos leen "vendedor libre" antes de que cualquiera lo marque como usado, las dos pasan la validación y las dos se guardan. Es una race condition clásica (TOCTOU), lo mismo que expliqué en el Objetivo 3 de este módulo.

**Justificación del CVSS:**

| AV | AC | PR | UI | S | C | I | A |
| --- | --- | --- | --- | --- | --- | --- | --- |
| N | H | N | N | U | N | L | N |

- Se explota por internet contra el endpoint (AV:N), sin autenticación (PR:N) ni interacción de terceros (UI:N).
- Complejidad alta (AC:H): hay que ganar la ventana de tiempo mandando peticiones concurrentes que caigan justo en el momento, algo que no se controla del todo.
- No se filtra información (C:N) ni se afecta el servicio (A:N). Lo que se rompe es una regla de integridad de los datos (I:L): un vendedor queda con más ventas de las permitidas.

### Cómo se detectó

**Requisitos:** poder mandar varias peticiones a la vez. Usé [race_el_analista.py](race_el_analista.py), que las dispara en paralelo con hilos.

1. La venta 1 ya viene asociada al vendedor 1.
2. Disparar la carrera: muchas peticiones `venta2→vendedor2` y `venta3→vendedor2` en paralelo, todas a la vez.
3. Confirmar que el vendedor 2 quedó con dos ventas (la 2 y la 3).
4. Cerrar con `venta4→vendedor3`.
5. Estado final: 4 ventas asociadas, 3 vendedores usados, el 4º libre → aparece el flag.

Salida del script:

```text
Asociaciones exitosas en la carrera: 3
ventas: [(1, True), (2, True), (3, True), (4, True)]
vendedores: [(1, True), (2, True), (3, True), (4, False)]
```

Y el flag en la página principal:

```text
Felicitaciones. Pasaste el desafío: db1ab6987f0624b58ae72fa69aba4d14
```

**Resultado esperado:** que la segunda asociación sobre el mismo vendedor se rechace ("vendedor ya asociado"), sin importar lo rápido que lleguen.

**Resultado obtenido:** con las peticiones en paralelo, el vendedor 2 aceptó dos ventas, dejando 4 ventas repartidas entre 3 vendedores (Ana, el vendedor 4, quedó libre).

### Recomendaciones

1. Hacer la operación **atómica**: en vez de leer, decidir y escribir, usar un `UPDATE` condicional (`UPDATE vendedores SET asociado=true WHERE id=? AND asociado=false`) y actuar según las filas afectadas.
2. Usar bloqueos en la base (`SELECT ... FOR UPDATE`) dentro de una transacción para serializar las peticiones sobre el mismo recurso.
3. Agregar una restricción de unicidad en la tabla de asociaciones, para que la base rechace la segunda aunque la lógica falle.

**Verificación:** repetir el envío concurrente de asociaciones sobre el mismo vendedor. Solo una debería quedar; todas las demás tienen que rechazarse.

---

## Conclusiones

Los dos laboratorios son fallas de lógica de negocio: no hay inyección ni payload, solo el abuso de cómo la aplicación maneja sus reglas. En **Venta de autos**, la API protege los datos pero filtra información por la diferencia entre `Forbidden` y `Not found`, lo que deja contar las ventas de la competencia. En **El analista**, la comprobación y la escritura no son atómicas, así que mandando peticiones a la vez se rompe la regla "un vendedor = una venta".

Las dos son el tipo de falla que un escáner automático no encuentra (como desarrollé en el Objetivo 4): son peticiones perfectamente válidas que rompen una regla del negocio, y para detectarlas hay que entender qué hace la aplicación.
