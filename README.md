**English** | [Español](README.es.md)

# User Registration and Credential Validation

> **Educational project.** This is an academic exercise to learn how hash functions work in Java.
> It is **not** a secure way to store passwords. It has known security issues (see [Known issues](#known-issues)).
> Production systems use standard, vetted password-hashing schemes such as PBKDF2, bcrypt or Argon2,
> through the JCA, Spring Security (`PasswordEncoder`) or Bouncy Castle.

## What it does

A small Java console application with two features:

- **Register:** asks for a username and password, computes the SHA-256 hash of the password,
  encodes it in Base64 and saves it to a file named `<username>credenciales.cred`.
- **Log in:** asks for the username and password, hashes the password again and compares it with
  the stored hash using `MessageDigest.isEqual` (constant-time comparison).

The UI messages are in Spanish.

## Why

To practise the basics of message digests with the Java Cryptography Architecture (JCA):
computing a hash, encoding it, storing it and verifying it later.

## Tech stack

- Java 21 (JDK only, no external dependencies)
- `java.security.MessageDigest` (SHA-256), `java.util.Base64`
- No build tool: plain `javac` / `java`, or IntelliJ IDEA

## How to run

Run the commands from the module folder. The app reads and writes credential files in
the relative `src/` folder, so the working directory matters.

```bash
cd RegistroYValidacionCredenciales
javac -d out src/*.java
java -cp out Main
```

## Usage example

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

After registration, `src/alicecredenciales.cred` holds the username on the first line and
the Base64-encoded SHA-256 hash on the second line.

## Known issues

These issues are known and left unfixed on purpose, because the project is archived as a learning exercise.

| Issue | Why it matters | How to fix it |
|---|---|---|
| **Unsalted SHA-256** | SHA-256 is fast and the same password always gives the same hash, so stored hashes are vulnerable to rainbow tables and GPU brute force. | Use a slow, salted algorithm: `PBKDF2WithHmacSHA256` from the JCA with a random 16-byte salt per user (`SecureRandom`) and a high iteration count, or bcrypt/Argon2. Store the salt and parameters next to the hash. |
| **Path traversal in the username** | The username goes straight into the file path, so a name such as `../../x` reads or writes files outside the intended folder. | Validate the username with an allow-list, for example `^[A-Za-z0-9_]{3,32}$`. Resolve the path with `Path.resolve(...).normalize()` and check that it stays inside the data folder. |
| **Duplicate registration** | The file is opened in append mode, so registering an existing user adds lines. Login only reads the first two lines, so the old password still works and the new one does not. | Reject the registration if the user already exists (`Files.exists`), or write with `CREATE_NEW` so the operation fails if the file is there. |
| **User enumeration** | A missing user gives a "file read error" message, which differs from "wrong password". This tells an attacker which usernames exist. | Return one generic message for both cases, such as "Invalid username or password". |

## License

[MIT](LICENSE) © Manuel Jesús Pascual
