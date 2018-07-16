# THIS FEATURE IS NOT RELEASED

Encrypted pastes are pastes which have **files** that are encrypted using [secret box cryptography][sbc] (`xsalsa20poly1305`) with a [password-derived secret key][pdsk] (`scryptsalsa208sha256`).

[sbc]: https://download.libsodium.org/doc/secret-key_cryptography/authenticated_encryption.html
[pdsk]: https://download.libsodium.org/doc/key_derivation/

## Plain English

The *files* in an encrypted paste are encrypted using a password. Only people who provide the password can decrypt and view the files. They are stored on the disk in their encrypted form, meaning that an attacker could not view their contents without the password.

### On the foundations of trust and security

You must trust the server that you upload encrypted pastes to. A malicious server could feasibly insert code into paste that creates an unencrypted (can be read by anyone) copy of the files or that stores the password in plain text for later use.

### HTTPS

Encrypted pastes are only secure if all communication with the server is done over HTTPS. Otherwise, the decrypted files being sent back to you can be read by anyone.

## In-depth

Encrypted pastes have files that are encrypted but metadata that is not.

### Encryption process

1. A password is supplied.
2. The password is hashed and stored with the paste.
3. A secret key is generated from the password.
4. A nonce is generated.
5. The secret key, the nonce, and the unencrypted data are combined to form a [secret box][sb].
6. The nonce is written to the disk.
7. The encrypted data from the secret box is written to the disk.
8. Repeat steps 4-7 for each file.

### Decryption process

1. A password is supplied.
2. The supplied password is checked against the password hash stored in the database.
    - If correct, the process continues.
    - If incorrect, the process ends.
3. A secret key is generated from the password.
4. An encrypted file is read from the disk.
5. The nonce is separated from the encrypted data.
6. The plaintext data is obtained by combining the secret key, the nonce, and the encrypted data.
7. Repeat steps 4-6 for each file.
8. The plaintext data is transmitted to the user.

It is important to note that all supplied passwords, secret keys, and plaintext data are only kept in memory for as long as necessary to complete these processes. They are never stored on the disk or in a memory store.

### Web UI differences

When decrypting via the web UI, having to provide the password for every request would be tedious. The password provided on the web UI, once verified, is stored in an encrypted, authenticated cookie. The cookie is only readable by the server.

The cookie is marked as `Secure`, `HttpOnly`, `SameSite`, it is `Path`-constrained, and it has an expiration date. This means the following:

- The cookie will only be served over secure connections (HTTPS)
- The cookie will only be sent in HTTP headers, never accessible via JavaScript.
- The cookie will only be sent in requests from the server to the server, never from the server to another server or from another server to the server.
- The cookie will only be sent to the specific paste it is intended for.
- The cookie will expire 15 minutes after the last request made to the encrypted paste via the web UI.

The server has two methods of cookie encryption: a static secret key or a random secret key.

Most servers will opt to use a static secret key. This means that the secret key remains the same between server restarts, keeping cookies (such as `user_id`, which keeps you logged in; `session`, which keeps track of your session; and any password cookies, which are used for encrypted pastes) valid between restarts.

However, using this method means that the secret key is stored in plaintext on the server's filesystem. If this is compromised, all cookies become readable by anyone with the secret key, and passwords stored in cookies are then considered compromised.

Random secret keys are used when no static secret key is set, and they are generated each time the server starts, cookies set previously. This means the secret key is only in the server's memory, which could still be compromised, but is more difficult.

Regardless of which method is being used, it is recommended to add an expiration date if the content is of a sensitive nature, in order to safeguard against potential future compromises.

If the data which is being uploaded is so sensitive in nature that these risks are unacceptable, please use a different method of sharing encrypted data.

[sb]: https://download.libsodium.org/doc/secret-key_cryptography/authenticated_encryption.html