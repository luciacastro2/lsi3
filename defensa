# Resumen para la defensa — SSH y criptografía

> Práctica 3 de LSI · Equipos 10.11.48.42 (mi máquina) y 10.11.48.49 (compañero).

## 1. Tipos de criptografía

| Tipo | Claves | Finalidad |
|---|---|---|
| Asimétrica (RSA, Ed25519, ECDSA) | Pública y privada | Autenticar identidades mediante firmas. RSA también permite cifrar secretos. |
| Simétrica (AES, ChaCha20) | Una clave secreta por operación | Cifrar y descifrar el tráfico. |
| Intercambio de claves (Diffie-Hellman) | Valores públicos y privados | Establecer un secreto compartido. |

La criptografía simétrica es más eficiente para cifrar grandes cantidades de información.

**Firmar y verificar no es lo mismo que cifrar y descifrar:**

- **Cifrar:** utilizo la pública del destinatario; él descifra con su privada (en el caso del cifrado asimétrico RSA).
- **Firmar:** utilizo mi privada; el receptor verifica la firma con mi pública.
- La firma digital permite comprobar la autenticidad y la integridad, pero no oculta la información.

## 2. Ficheros SSH importantes

Ambos ordenadores tienen una identidad como servidor SSH y otra como usuario.

| Fichero | Función |
|---|---|
| `/etc/ssh/ssh_host_ed25519_key` | Clave privada del servidor. |
| `/etc/ssh/ssh_host_ed25519_key.pub` | Clave pública del servidor. |
| `/etc/ssh/ssh_known_hosts` | Claves públicas de servidores de confianza para todos los usuarios. |
| `~/.ssh/known_hosts` | Claves públicas de servidores de confianza del usuario particular. |
| `~/.ssh/id_rsa` | Clave privada del usuario. |
| `~/.ssh/id_rsa.pub` | Clave pública del usuario. |
| `~/.ssh/authorized_keys` | Claves públicas de los usuarios autorizados a acceder a esa cuenta. |
| `/etc/ssh/ssh_config` | Configuración global del cliente SSH. |
| `/etc/ssh/sshd_config` | Configuración del servicio SSH. |

**Las claves privadas nunca se transmiten al otro equipo.**

Cuando me conecto desde la máquina .42 a la .49:

- El servidor .49 utiliza su privada de host; yo verifico su firma con la pública de host guardada en mi `ssh_known_hosts`.
- Yo utilizo mi privada de usuario; el servidor .49 verifica mi firma con mi pública guardada en su `authorized_keys`.

Si mi compañero se conecta a mí, los papeles se invierten.

## 3. Autenticar al servidor — Apartado 1.a

Cuando me conecto a mi compañero:

1. El servidor presenta su clave pública.
2. Compruebo que coincide con la almacenada en `ssh_known_hosts`.
3. El servidor firma los datos del intercambio con su privada.
4. Verifico la firma con su pública.

Así compruebo que estoy hablando con el servidor legítimo. No basta con copiar su pública: hay que demostrar que se posee la privada correspondiente.

**Fingerprint:** huella digital de una clave pública que sirve para identificarla. Si acepto una clave desconocida escribiendo `yes`, normalmente se guarda en mi `~/.ssh/known_hosts` personal, no en el global. SSH consulta ambos ficheros por defecto.

En mi práctica eliminé o aparté el fichero personal para demostrar que la clave del servidor se reconoce gracias al fichero global que configuré. Esta línea lo prueba:

```text
Found key in /etc/ssh/ssh_known_hosts:6
```

Si hay que comprobar una huella por un canal de confianza, el compañero puede mostrar la suya:

```bash
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

## 4. Autenticar al usuario — Apartado 1.c

1. Ofrezco mi clave pública al servidor.
2. Comprueba que está en su `authorized_keys`.
3. Firmo los datos de autenticación con mi privada.
4. El servidor verifica la firma con mi pública.
5. Me permite acceder sin contraseña del usuario.

| Autenticación | Quién firma | Quién verifica |
|---|---|---|
| Servidor | Servidor, con su privada de host | Cliente, con la pública de host |
| Usuario | Cliente, con su privada de usuario | Servidor, con la pública del usuario |

La firma de usuario está vinculada a la sesión, lo que evita reutilizarla sin más en otra conexión. Si mi clave privada está protegida con una frase de paso, SSH puede pedírmela; no es la contraseña de la cuenta remota.

## 5. Establecimiento del secreto mediante RSA

1. El servidor proporciona su clave pública RSA autenticada.
2. El cliente genera un secreto K.
3. El cliente cifra K con la pública del servidor.
4. Envía K cifrado por la red.
5. El servidor descifra K con su privada.
6. Ambos conocen K.

![Establecimiento de un secreto mediante RSA: el cliente genera K, lo cifra con la pública del servidor y el servidor recupera K con su privada.](imagenes/rsa.png)

El secreto viaja por la red, pero cifrado. Este es un mecanismo clásico de transporte de claves, no el empleado en mi SSH moderno. En protocolos históricos como TLS con intercambio RSA, podía utilizarse la clave pública RSA del certificado para transportar el secreto. RSA permite también operaciones de firma, según el protocolo y los usos autorizados.

## 6. Establecimiento del secreto mediante Diffie-Hellman

Diffie-Hellman **no cifra ni descifra** los valores del intercambio, sino que realiza operaciones matemáticas para que ambos equipos calculen el mismo secreto.

![Diffie-Hellman explicado mediante colores: ambos conocen el amarillo, añaden sus privados, intercambian naranja y verde, y obtienen el mismo marrón.](imagenes/diffie_hellman.png)

| Color | Significado |
|---|---|
| 🟡 Amarillo | Parámetros públicos comunes del algoritmo. |
| 🔴 Rojo | Valor privado temporal del cliente. |
| 🔵 Azul | Valor privado temporal del servidor. |
| 🟠 Naranja | Valor público calculado por el cliente. |
| 🟢 Verde | Valor público calculado por el servidor. |
| 🟤 Marrón | Secreto compartido obtenido por ambos. |

**¿De dónde sale el amarillo?** Son los parámetros públicos del grupo matemático (por ejemplo, p y g en Diffie-Hellman clásico). Normalmente vienen definidos por el método negociado. En X25519 los parámetros del grupo están predefinidos.

| Cliente | Servidor |
|---|---|
| Amarillo + rojo = naranja | Amarillo + azul = verde |
| Envía naranja | Envía verde |
| Recibe verde | Recibe naranja |
| Verde + **rojo** = marrón | Naranja + **azul** = marrón |

El signo + representa una operación matemática, no una suma real.

**Dos reglas para memorizar:**

- Parámetros comunes + mi privado = mi público.
- Público del otro + mi privado = secreto compartido.

Siempre aplico **mi propio valor privado temporal**; nunca conozco el privado del otro. El secreto compartido nunca viaja por la red: los dos lo calculan independientemente.

### Ejemplo matemático sencillo

Con p = 23 y g = 5:

- Cliente: privado a = 6; público A = 5⁶ mod 23 = 8.
- Servidor: privado b = 15; público B = 5¹⁵ mod 23 = 19.
- Cliente calcula 19⁶ mod 23 = 2.
- Servidor calcula 8¹⁵ mod 23 = 2.

Ambos obtienen K = 2. Los números son pequeños solo con fines didácticos.

### Forward Secrecy y autenticación

Diffie-Hellman efímero proporciona *Forward Secrecy*: robar posteriormente la clave privada de identidad del servidor no basta para descifrar las sesiones antiguas, siempre que los secretos efímeros y las claves de sesión se hayan protegido y eliminado correctamente.

Diffie-Hellman **no autentica por sí solo**. Sin autenticación, un intermediario podría establecer un secreto diferente con cada extremo. En SSH, el servidor firma los datos del intercambio y el cliente verifica la firma con la pública de confianza de `ssh_known_hosts`.

## 7. Derivación de claves simétricas — KDF

Tanto K de RSA como el marrón de Diffie-Hellman permiten obtener las claves simétricas.

```text
Secreto compartido K + datos de la sesión
                    ↓
             KDF (derivación)
              ↙              ↘
       Clave simétrica A   Clave simétrica B
       Cliente → Servidor  Servidor → Cliente
              ↘              ↙
        Canal cifrado con AES o ChaCha20
```

Ambos ordenadores ejecutan la misma función con los mismos datos, obteniendo las claves correspondientes sin transmitírselas. Cada clave se entrega al algoritmo de cifrado para que cifre o descifre.

La derivación en SSH utiliza, de forma simplificada, expresiones como:

```text
HASH(K || H || letra || identificador_sesión)
```

- K: secreto compartido.
- H: hash de los datos del intercambio.
- Letra: distingue las distintas claves y valores derivados.
- Identificador de sesión: identifica la sesión SSH.
- ||: concatenación de datos.

Las claves de sesión se almacenan temporalmente en RAM, no en los ficheros permanentes de SSH. Las dos direcciones pueden utilizar claves distintas, y las claves pueden renovarse durante una conexión.

## 8. Orden completo de una conexión SSH

1. **Conexión TCP** al puerto 22.
2. **Negociación:** acuerdan los algoritmos criptográficos (intercambio de claves, autenticación de host, cifrado, integridad y compresión).
3. **Intercambio de claves:** obtienen el secreto compartido.
4. **Autenticación del servidor:** durante el intercambio se verifica su firma mediante la clave pública de confianza.
5. **Derivación de claves y activación del cifrado simétrico.**
6. Ya tenemos el tubo cifrado y el servidor autenticado.
7. **Autenticación del usuario:** contraseña o clave pública mediante el mecanismo de `authorized_keys`.
8. **Inicio de la sesión remota.**

El usuario se autentica después de establecer el canal cifrado, así sus credenciales y los mensajes de autenticación viajan protegidos.

**Negociar el algoritmo no es lo mismo que establecer la clave:** negociar es acordar que se usará, por ejemplo, AES-256; establecer la clave es obtener el secreto concreto con el que ese algoritmo cifrará esta conexión.

## 9. Lo que utilicé realmente en mi práctica

| Función | Algoritmo utilizado |
|---|---|
| Autenticación del servidor | Ed25519 |
| Autenticación del usuario | RSA |
| Intercambio de claves | ML-KEM + X25519 (mlkem768x25519-sha256) |
| Cifrado simétrico | ChaCha20 |
| Integridad | Poly1305 |
| Cifrado seleccionado en SCP | AES-256-CTR |

RSA en esta práctica se utiliza para autenticar al usuario mediante firma, **no para transportar el secreto de sesión**.

Para demostrar los apartados 1.a y 1.c:

```bash
ssh -v lsi@10.11.48.49
```

Busca estas dos líneas de mi prueba real:

```text
Found key in /etc/ssh/ssh_known_hosts:6
Authenticated to 10.11.48.49 ([10.11.48.49]:22) using "publickey".
```

Para justificar el cifrado en SCP:

```bash
scp -v -o Ciphers=aes256-ctr lsi@10.11.48.49:/home/lsi/prueba49.txt ./descarga49.txt
```

## 10. Aclaraciones importantes para la defensa

### No todas las claves tienen la misma finalidad

| Tipo de clave | Finalidad | Dónde se mantiene |
|---|---|---|
| Asimétricas permanentes del servidor | Autenticar el servidor. | Ficheros de host en /etc/ssh/ |
| Asimétricas permanentes del usuario | Autenticar el usuario. | Ficheros del usuario en ~/.ssh/ |
| Temporales de Diffie-Hellman | Establecer el secreto compartido. | RAM |
| Secreto compartido K | Derivar las claves de sesión. | RAM durante el establecimiento |
| Simétricas derivadas mediante KDF | Cifrar la comunicación. | RAM mientras se utilizan |

### Autenticación, confidencialidad e integridad

| Propiedad | Qué garantiza |
|---|---|
| Autenticación | Verifico con quién estoy hablando. |
| Confidencialidad | Un tercero sin las claves no puede leer mis mensajes. |
| Integridad | Puedo detectar modificaciones no autorizadas del tráfico. |

### Preguntas típicas del profesor

- **¿Una clave pública que coincide basta para autenticar?** No, también debe verificarse una prueba de posesión de la privada, como una firma.
- **¿Qué viaja por la red en RSA y en Diffie-Hellman?** En RSA clásico viaja el secreto cifrado. En Diffie-Hellman intercambiamos valores públicos, no el secreto.
- **¿Qué privado se aplica en Diffie-Hellman?** Siempre mi propio privado temporal, tanto para calcular mi público como para calcular el secreto.
- **¿Diffie-Hellman autentica al servidor?** No por sí solo, hace falta verificar su firma.
- **¿El marrón es directamente la clave simétrica?** Es el secreto compartido del que se derivan las claves simétricas, mediante KDF.
- **¿Qué ocurre si borro el known_hosts personal?** Si el global contiene la clave pública de confianza, SSH reconoce al servidor igualmente.
- **¿Qué fichero evita pedir la contraseña del usuario?** La clave pública autorizada en el authorized_keys del usuario remoto, junto con la posesión de la privada en el cliente.
- **¿Por qué se autentica al usuario después del establecimiento del canal?** Para que sus credenciales y mensajes de autenticación viajen protegidos.

---

## Quédate con estas cinco frases

- **Autenticar el servidor:** compruebo con quién estoy hablando.
- **Autenticar el usuario:** compruebo quién quiere acceder.
- **Intercambiar claves:** conseguimos un secreto compartido.
- **KDF:** transformamos ese secreto en claves simétricas.
- **Cifrado simétrico:** protegemos todo el tráfico de la conexión.

**En una conexión SSH se usan firmas digitales para autenticar identidades, un intercambio de claves para establecer un secreto compartido y criptografía simétrica para proteger el tráfico.**
