# Cifrado Extremo a Extremo

## 1. Generar clave privada RSA

Primero ejecutamos este comando (esto nos va a crear nuestra clave privada empleando el algoritmo **RSA**):
```bash
openssl genpkey -algorithm RSA -out server-key.key -aes256
```
> Nos pedirá una contraseña que será la clave del algoritmo, por ejemplo: **data123**.

**Explicación:**  
Esta instrucción genera una nueva clave privada RSA.

- `-algorithm RSA` → especifica el uso del algoritmo RSA.
- `-out server-key.key` → indica que la clave generada se guardará en un archivo llamado `server-key.key`.
- `-aes256` → cifra la clave privada con el algoritmo AES-256, añadiendo una capa de seguridad al requerir contraseña para acceder a la clave.

## 2. Generar una solicitud de firma de certificado (CSR)

Con la clave privada creada, ahora generamos una CSR:
```bash
openssl req -new -key server-key.key -out server.csr
```
> Te pedirá la contraseña (**data123**) y lo demás puedes dejarlo en blanco (Enter).

**Explicación:**

- `-new` → indica que es una nueva solicitud.
- `-key server-key.key` → se usará la clave privada generada previamente.
- `-out server.csr` → guarda la CSR en un archivo llamado `server.csr`.
    
La **CSR (Certificate Signing Request)** es necesaria para solicitar un certificado digital a una Autoridad Certificadora (CA).

## 3. Crear un certificado autofirmado

Con el archivo `.csr` y la clave privada podemos crear un certificado autofirmado:
```bash
openssl x509 -req -days 365 -in server.csr -signkey server-key.key -out server-cert.pem
```
**Explicación:**

- `x509` → estándar que define el formato de los **certificados digitales** .
- `-req` → indica que se está procesando una CSR.
- `-days 365` → establece la validez del certificado por un año.
- `-in server.csr` → especifica la CSR de entrada.
- `-signkey server-key.key` → usa la clave privada para firmar el certificado.
- `-out server-cert.pem` → guarda el certificado generado en un archivo llamado `server-cert.pem`.

## 4. Desbloquear la clave privada para uso automático del servidor (opcional)

Para que el servidor pueda iniciarse sin tener que pedir la contraseña cada vez:
```bash
openssl rsa -in server-key.key -out server-key.key
```
> Te pedirá la contraseña (**data123**) una última vez y después ya no la volverá a pedir.

**Explicación:**

- `-in server-key.key` → archivo de la clave privada cifrada (entrada).
- `-out server-key.key` → guarda la clave privada sin cifrar en el mismo archivo, sobrescribiendo la versión cifrada.

Esto es conveniente para no tener que indicar la contraseña manualmente o dejarla hardcodeada en el código.

## Nota importante

Todos estos recursos (archivos generados) deben estar en el **mismo directorio de trabajo**.

# Uso

Una vez generadas las claves y el certificado, ya puedes ejecutar el chat seguro.

1. Inicia el servidor:
```bash
python3 server.py
```
> El servidor se encargará de manejar las conexiones de los clientes y establecer el canal seguro utilizando el certificado generado.

2. Ejecuta el cliente (en otra terminal o en otro equipo de la red):
```bash
python3 client.py
```
> Cada cliente se conectará al servidor a través de un canal cifrado **TLS/SSL**
