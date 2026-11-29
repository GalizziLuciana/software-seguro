# Objetivo 2: Automatización vs Explotación Manual (sqlmap)

## Descripción

**sqlmap** es la herramienta más usada para explotar inyecciones SQL. Le pasás una petición, prueba miles de payloads sola, detecta el tipo de inyección, la base de datos, y te extrae los datos. Es rapidísima y para muchos casos resuelve todo.

El problema es depender solo de ella. sqlmap es muy buena probando payloads sobre un punto de inyección **que ya está claro y es directo**, pero se pierde cuando la vulnerabilidad está escondida detrás de alguna lógica de la aplicación. Ahí es donde una persona, mirando el comportamiento y manipulando la petición a mano en Burp, sí la explota. Abajo desarrollo tres escenarios reales donde pasa esto.

## Desarrollo

### Escenario 1: Inyección de segundo orden (second-order)

En una inyección común, el dato que mando se usa en una consulta **en la misma petición**, así que sqlmap manda el payload y ve el efecto enseguida. En una de **segundo orden** no es así: el dato que inyecto se **guarda** en la base en un momento (por ejemplo, al registrarme con un nombre de usuario raro), y recién se usa en una consulta **más tarde, en otra parte de la aplicación** (por ejemplo, cuando un admin ve el listado de usuarios, o cuando yo edito mi perfil).

Por qué falla sqlmap: sqlmap prueba un payload en un parámetro y mira la respuesta de **esa misma** petición. Como el payload no hace nada en el momento de guardarlo (se guarda y listo), sqlmap lo da por no vulnerable y sigue de largo. No tiene forma de saber que ese dato va a "explotar" después, en otra pantalla distinta.

Por qué sí la persona: yo entiendo el flujo de la aplicación. Me registro con un nombre tipo `juan'-- `, después voy a la pantalla donde ese nombre se vuelve a usar y veo el error o el cambio de comportamiento ahí. Relaciono las dos peticiones, que es algo que sqlmap no hace solo.

### Escenario 2: El dato pasa por una transformación antes de llegar a la consulta

Muchas aplicaciones no usan el valor tal cual lo mando. Lo transforman antes: lo decodifican de **Base64**, lo sacan de un **JSON** anidado, lo desarman de un token, le aplican algún encoding propio, o lo arman juntando varios campos. La inyección existe, pero el payload tiene que viajar **con el formato que la aplicación espera** para que llegue entero a la consulta.

Por qué falla sqlmap: sqlmap, por defecto, mete sus payloads como texto plano en el parámetro. Si la aplicación espera que ese parámetro venga en Base64, la herramienta manda `' OR 1=1` en claro, la app lo intenta decodificar, le sale cualquier cosa y nunca llega una inyección válida a la base. sqlmap concluye que no hay nada. Tiene *tamper scripts* para algunos casos, pero no cubren cualquier transformación propia que se le haya ocurrido al que programó la app.

Por qué sí la persona: en Burp veo que el parámetro es, por ejemplo, un Base64. Lo decodifico, le meto el payload adentro, lo vuelvo a codificar y lo mando ya en el formato correcto. La aplicación lo decodifica y mi inyección llega limpia a la consulta. Es cuestión de entender el formato y adaptarse, algo que a mano es simple.

### Escenario 3: Protección anti-automatización (tokens por petición y WAF)

Muchas aplicaciones ponen trabas que están pensadas justamente contra herramientas automáticas: un **token anti-CSRF que cambia en cada petición**, un nonce de un solo uso, un límite de intentos por IP, o un **WAF** que bloquea apenas detecta los payloads típicos y ruidosos.

Por qué falla sqlmap: sqlmap manda cientos de peticiones muy parecidas y muy rápido. Si cada petición necesita un token nuevo que se saca de la respuesta anterior, la herramienta manda el token viejo y el servidor le rechaza todo. Y si hay un WAF o un rate limiting, esa catarata de payloads conocidos hace que la bloqueen o la baneen enseguida. Termina sin poder ni empezar.

Por qué sí la persona: yo voy de a una petición en Burp, tomo el token fresco de la respuesta anterior y lo pongo en la siguiente, con calma, sin que salte el rate limiting. Y contra el WAF puedo **adaptar el payload** a mano hasta que pase: cambiar mayúsculas y minúsculas, meter comentarios en el medio (`UN/**/ION`), usar codificaciones, o reemplazar funciones por otras equivalentes. Voy ajustando según lo que el servidor me deje pasar, algo que la herramienta a ciegas no hace bien.

## Conclusiones

sqlmap es excelente cuando el punto de inyección es directo y la aplicación no se mete en el medio. Pero falla cuando la vulnerabilidad depende del **flujo** de la aplicación (segundo orden), cuando el dato tiene que viajar con un **formato particular** (Base64, JSON, encoding propio), o cuando hay **defensas pensadas contra la automatización** (tokens por petición, rate limiting, WAF).

En todos esos casos la diferencia la hace entender qué está haciendo la aplicación por dentro. sqlmap prueba payloads; una persona razona sobre el comportamiento, arma la petición a mano en Burp y se adapta. Por eso la herramienta conviene usarla para acelerar lo que ya entendí, no como reemplazo de entender la inyección. Lo ideal es al revés: encontrar y confirmar la inyección a mano, y después, si hace falta, usar sqlmap para automatizar la extracción.
