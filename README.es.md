[English](README.md) | **Español**

# Registro de usuarios y validación de credenciales

> **Proyecto educativo.** Es un ejercicio académico para aprender cómo funcionan las funciones hash en Java.
> **No** es una forma segura de guardar contraseñas. Tiene problemas de seguridad conocidos (ver [Problemas conocidos](#problemas-conocidos)).
> En producción se usan esquemas estándar y revisados de hash de contraseñas, como PBKDF2, bcrypt o Argon2,
> a través de JCA, Spring Security (`PasswordEncoder`) o Bouncy Castle.

## Qué hace

Una pequeña aplicación de consola en Java con dos funciones:

- **Registro:** pide un nombre de usuario y una contraseña, calcula el hash SHA-256 de la contraseña,
  lo codifica en Base64 y lo guarda en un fichero llamado `<usuario>credenciales.cred`.
- **Inicio de sesión:** pide el usuario y la contraseña, vuelve a calcular el hash y lo compara con
  el guardado mediante `MessageDigest.isEqual` (comparación en tiempo constante).

Los mensajes de la interfaz están en español.

## Por qué

Para practicar lo básico de los resúmenes (digests) con la Java Cryptography Architecture (JCA):
calcular un hash, codificarlo, guardarlo y verificarlo después.

## Stack

- Java 21 (solo el JDK, sin dependencias externas)
- `java.security.MessageDigest` (SHA-256), `java.util.Base64`
- Sin herramienta de build: `javac` / `java` directamente, o IntelliJ IDEA

## Cómo arrancarlo

Ejecuta los comandos desde la carpeta del módulo. La aplicación lee y escribe los ficheros de
credenciales en la carpeta relativa `src/`, así que el directorio de trabajo importa.

```bash
cd RegistroYValidacionCredenciales
javac -d out src/*.java
java -cp out Main
```

## Ejemplo de uso

```text
Introduce la opcion que quieras realizar
1.- Registro
2.- Inicio de Sesión
3.- Salir
1
Introduce el nombre del usuario
alice
Introduce la contraseña del usuario
s3cret
...
2
Introduce el nombre del usuario
alice
Introduce la contraseña del usuario
s3cret
Sesion iniciada con éxito
```

Tras el registro, `src/alicecredenciales.cred` contiene el nombre de usuario en la primera línea
y el hash SHA-256 codificado en Base64 en la segunda.

## Problemas conocidos

Estos problemas son conocidos y se dejan sin corregir a propósito, porque el proyecto queda archivado como ejercicio de aprendizaje.

| Problema | Por qué importa | Cómo se resolvería |
|---|---|---|
| **SHA-256 sin sal** | SHA-256 es rápido y la misma contraseña siempre da el mismo hash, así que los hashes guardados son vulnerables a tablas arcoíris y a fuerza bruta con GPU. | Usar un algoritmo lento y con sal: `PBKDF2WithHmacSHA256` de JCA con una sal aleatoria de 16 bytes por usuario (`SecureRandom`) y un número alto de iteraciones, o bcrypt/Argon2. Guardar la sal y los parámetros junto al hash. |
| **Path traversal en el nombre de usuario** | El nombre de usuario va directo a la ruta del fichero, así que un nombre como `../../x` lee o escribe ficheros fuera de la carpeta prevista. | Validar el nombre con una lista de caracteres permitidos, por ejemplo `^[A-Za-z0-9_]{3,32}$`. Resolver la ruta con `Path.resolve(...).normalize()` y comprobar que queda dentro de la carpeta de datos. |
| **Registro duplicado** | El fichero se abre en modo añadir, así que registrar un usuario existente añade líneas. El login solo lee las dos primeras, de modo que la contraseña antigua sigue valiendo y la nueva no. | Rechazar el registro si el usuario ya existe (`Files.exists`), o escribir con `CREATE_NEW` para que la operación falle si el fichero ya está. |
| **Enumeración de usuarios** | Un usuario inexistente da un mensaje de "error al leer el fichero", distinto de "contraseña incorrecta". Eso le dice a un atacante qué usuarios existen. | Devolver un único mensaje genérico para ambos casos, como "Usuario o contraseña incorrectos". |

## Licencia

[MIT](LICENSE) © Manuel Jesús Pascual
