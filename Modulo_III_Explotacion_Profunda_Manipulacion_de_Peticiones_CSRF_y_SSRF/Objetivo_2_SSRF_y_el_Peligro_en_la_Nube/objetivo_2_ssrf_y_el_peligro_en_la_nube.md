# Objetivo 2: SSRF y el Peligro en la Nube (AWS/GCP)

## Descripción

El **SSRF** (*Server-Side Request Forgery*) es cuando una aplicación agarra una URL que yo controlo y el **servidor** hace la petición a esa URL en mi nombre. En vez de atacar yo al servidor de frente, convierto al servidor en mi títere: le hago pedir cosas que yo desde afuera no podría pedir.

Eso es grave siempre, pero en la nube (AWS, GCP, Azure) es catastrófico, porque el servidor puede llegar a un lugar al que nadie de afuera llega: el **servicio de metadatos** de la instancia, que guarda, entre otras cosas, las credenciales de la máquina.

## Desarrollo

### Dónde aparece un SSRF

Aparece en cualquier función donde la aplicación va a buscar algo a una URL que puso el usuario. Por ejemplo: "importá tu foto de perfil desde una URL", un conversor de páginas a PDF, un webhook, o algo que trae datos de otro servicio. Si no validan esa URL, en vez de poner `https://mi-foto.com/foto.png` pongo una dirección interna y el servidor va a buscarla igual.

### La dirección mágica: 169.254.169.254

En AWS, cada instancia EC2 tiene un servicio interno llamado **IMDS** (*Instance Metadata Service*), que vive siempre en la dirección **`169.254.169.254`**. Ahí la máquina puede consultar información sobre sí misma: su configuración, su red y, lo más importante, **las credenciales del rol que tiene asignado**.

Esa dirección es especial (es *link-local*): solo responde **desde adentro de la propia instancia**. Desde internet no se puede llegar. Por eso el SSRF es la llave perfecta: yo no puedo pedirle nada a esa dirección, pero el servidor sí, y con el SSRF lo obligo a hacerlo por mí.

Entonces, si encuentro un SSRF, apunto la petición ahí:

```text
http://169.254.169.254/latest/meta-data/
```

### Qué busca extraer el atacante

Lo más valioso son las **credenciales temporales del rol IAM** de la instancia. Se piden así:

```text
# primero, el nombre del rol
http://169.254.169.254/latest/meta-data/iam/security-credentials/

# después, las credenciales de ese rol
http://169.254.169.254/latest/meta-data/iam/security-credentials/<nombre-del-rol>
```

Y la respuesta trae algo así:

```json
{
  "AccessKeyId": "ASIA...",
  "SecretAccessKey": "wJalrXUtn...",
  "Token": "IQoJb3JpZ2luX2Vj...",
  "Expiration": "2026-11-29T18:00:00Z"
}
```

Con esas tres cosas (`AccessKeyId`, `SecretAccessKey` y `Token`) me puedo autenticar en AWS **como si fuera el servidor**, con todos los permisos que tenga ese rol. Si el rol puede leer los buckets de S3, yo leo los buckets. Si puede tocar bases de datos o levantar máquinas, también. Por eso es catastrófico: un SSRF que parecía "solo hacer una petición" termina en el robo de las llaves de la infraestructura en la nube.

Además de las credenciales, por ahí también se puede sacar la **user-data** de la instancia (`/latest/user-data`), que es el script de arranque y que a veces trae contraseñas o claves metidas a mano, y datos de la red interna que sirven para seguir moviéndose.

GCP y Azure tienen su propio servicio de metadatos equivalente (en GCP es `metadata.google.internal`), así que el ataque es el mismo con otra dirección.

```mermaid
flowchart LR
    A["Atacante pone una URL interna<br/>en un campo que el server va a buscar"] --> B["El servidor EC2 hace la petición<br/>a 169.254.169.254"]
    B --> C["El IMDS le devuelve las<br/>credenciales del rol IAM"]
    C --> D["Esa respuesta vuelve al atacante"]
    D --> E["El atacante usa las credenciales<br/>para entrar a AWS como el servidor"]
```

### Cómo se mitiga

- **Usar IMDSv2.** AWS tiene una versión nueva del servicio de metadatos que, antes de dar nada, pide un token que hay que conseguir con una petición `PUT` y una cabecera especial. Un SSRF común solo hace un `GET` simple, así que no puede completar ese paso y se queda sin las credenciales. Conviene forzar que solo se pueda usar IMDSv2.
- **Validar la URL del lado del servidor.** No dejar que el usuario mande direcciones internas: usar una lista blanca de dominios permitidos y bloquear las direcciones privadas y link-local (`169.254.169.254`, `127.0.0.1`, rangos internos).
- **Permisos mínimos en el rol.** Si el rol de la instancia tiene solo lo justo, aunque roben las credenciales el daño es menor.

## Conclusiones

El SSRF convierte al servidor en un intermediario que pide cosas por el atacante. En la nube eso es gravísimo porque el servidor puede llegar a `169.254.169.254`, el servicio de metadatos de AWS, que desde afuera es inalcanzable. Ahí el atacante va a buscar las **credenciales temporales del rol IAM** y, con ellas, entra a AWS con los permisos del servidor: leer S3, tocar bases de datos, lo que el rol permita.

La defensa pasa por forzar IMDSv2 (que un SSRF simple no puede usar), validar del lado del servidor las URLs que pide la aplicación bloqueando las direcciones internas, y darle al rol los permisos mínimos.
