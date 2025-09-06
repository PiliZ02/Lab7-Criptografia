# Lab 7 — Criptografía práctica

## Cifrado con OpenSSL
Comando usado:
openssl enc -aes-256-cbc -salt -pbkdf2 -in secreto.txt -out secreto.enc
Resultado: archivo secreto.enc (cifrado con passphrase).

## Firma con GPG
Comando usado:
gpg --output firma.sig --sign documento.pdf
Resultado: archivo firma.sig (firma digital del PDF).

## Verificación de firma
Comando usado:
gpg --verify firma.sig documento.pdf
Resultado: verificación exitosa, autenticidad e integridad garantizadas.
