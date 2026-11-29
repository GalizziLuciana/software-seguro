# Objetivo 3: Análisis de Automatización y Fuerza Bruta

## Descripción

Contra un formulario de login, dos de los ataques automáticos más comunes son la **fuerza bruta** y el **ataque de diccionario**. Los dos prueban muchas contraseñas hasta dar con la correcta, pero se diferencian en **de dónde sacan** las contraseñas que prueban.

## Desarrollo

### Fuerza bruta tradicional

La fuerza bruta prueba **todas las combinaciones posibles**, una tras otra. Empieza con `aaaa`, sigue con `aaab`, `aaac`, y así hasta recorrer todo: todas las letras, números y símbolos, en todos los largos.

La ventaja es que, si la dejás correr el tiempo suficiente, **siempre** termina encontrando la contraseña, porque no deja ninguna combinación afuera. La desventaja es que ese tiempo crece muchísimo con cada carácter que se agrega. Una contraseña corta y simple cae rápido, pero una de 12 caracteres con mayúsculas, números y símbolos puede tardar años. Por eso la fuerza bruta pura casi no se usa contra contraseñas largas: es demasiado lenta para ser práctica.

### Ataque de diccionario

El ataque de diccionario no prueba todo: prueba una **lista de contraseñas probables**. Esa lista (el "diccionario") suele venir de contraseñas comunes (`123456`, `password`, `qwerty`), de palabras del idioma, y sobre todo de **contraseñas filtradas** en brechas anteriores. La más conocida es `rockyou.txt`, que tiene millones de contraseñas reales que la gente usó.

La idea es que la mayoría de la gente no usa contraseñas aleatorias, sino cosas predecibles: el nombre de la mascota, una fecha, una palabra con un número al final. Entonces, en vez de probar todas las combinaciones, se prueban directamente las que es más probable que alguien haya elegido.

La ventaja es que es **mucho más rápido**: en vez de miles de millones de combinaciones, prueba unos pocos millones bien elegidos. La desventaja es que **no garantiza** encontrarla: si la contraseña es realmente aleatoria y no está en ninguna lista, el diccionario no la va a tener.

### La diferencia de fondo

La diferencia está en qué prueban. La **fuerza bruta** recorre a ciegas **todas** las combinaciones posibles; es exhaustiva pero lentísima. El **diccionario** prueba una **lista acotada de candidatos probables**; es rápido pero depende de que la contraseña sea "adivinable" y esté en la lista.

Dicho simple: la fuerza bruta apuesta a la paciencia (probar todo), y el diccionario apuesta a que la gente usa contraseñas malas (probar lo probable). En la práctica casi siempre se arranca por el diccionario, porque funciona en la mayoría de los casos y es rapidísimo; la fuerza bruta queda para cuando no hay otra. También existe un punto medio, el **ataque híbrido**, que agarra las palabras del diccionario y les suma variaciones (por ejemplo `password1`, `Password!`, `p4ssword`).

### Cómo defenderse

El punto débil que aprovechan los dos ataques es el mismo: el servidor **deja probar muchísimas contraseñas sin ponerle freno**. Así que la defensa principal es justamente cortar eso:

- **Rate limiting y bloqueo de cuenta.** Limitar cuántos intentos de login se aceptan por usuario o por IP en un período, y bloquear o frenar la cuenta después de varios fallos seguidos. Si después de 5 intentos fallidos la cuenta se traba un rato, un ataque que necesita probar millones de contraseñas se vuelve inviable. Es la misma idea del rate limiting que recomendé en el laboratorio Asistencia.

Otras defensas que ayudan, sumadas a la anterior:

- **CAPTCHA** después de algunos intentos fallidos, para cortar la automatización (una herramienta no resuelve el CAPTCHA).
- **Doble factor (MFA):** aunque adivinen la contraseña, sin el segundo factor no entran.
- **Política de contraseñas fuertes:** obligar a contraseñas largas y no comunes hace que el diccionario no las tenga y que la fuerza bruta tarde demasiado.
- **Monitoreo y alertas** ante muchos intentos fallidos, que es un patrón fácil de detectar.

## Conclusiones

La fuerza bruta y el diccionario buscan lo mismo (adivinar la contraseña probando muchas), pero son distintos en la estrategia: la fuerza bruta prueba **todas** las combinaciones, segura pero lentísima, y el diccionario prueba una **lista de contraseñas probables**, rápida pero sin garantía. Por eso en la vida real se usa más el diccionario, apoyándose en que la gente elige contraseñas malas.

Las dos dependen de poder hacer muchos intentos sin que nadie los frene. La defensa más directa es el **rate limiting con bloqueo de cuenta**, y encima de eso CAPTCHA, doble factor y contraseñas fuertes, que atacan el problema desde varios lados a la vez.
