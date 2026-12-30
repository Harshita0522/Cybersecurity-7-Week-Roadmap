# Cryptography and Digital Certificates

## 1. Cryptography
Cryptography protects information using mathematical techniques.
Main objectives:
- Confidentiality
- Integrity
- Authentication
- Non-repudiation

## 2. Encryption

### Symmetric Encryption
Uses the same secret key for encryption and decryption.
Example: AES.

### Asymmetric Encryption
Uses a public key and private key.
Examples: RSA and elliptic-curve cryptography.

## 3. Encryption vs Hashing
- Encryption is reversible with the correct key.
- Hashing is designed to be one-way.
- Encryption protects confidentiality.
- Hashing supports integrity verification.

## 4. Hashing Algorithms
- MD5: Cryptographically broken.
- SHA-1: Cryptographically broken for collision resistance.
- SHA-256: Widely used secure general-purpose hash.
- SHA-512: Widely used secure general-purpose hash.
- bcrypt: Password hashing.
- Argon2: Modern password hashing.

Passwords should use dedicated password-hashing algorithms with unique salts.

## 5. File Hashing

```bash
sha256sum evidence.txt
sha512sum evidence.txt
```

Windows PowerShell:

```powershell
Get-FileHash .\evidence.txt -Algorithm SHA256
```

## 6. Digital Signatures
Digital signatures help establish:
- Authenticity
- Integrity
- Non-repudiation

They use private-key signing and corresponding public-key verification.

## 7. PKI and Certificates
PKI means Public Key Infrastructure.
Important terms:
- CA: Certificate Authority.
- CSR: Certificate Signing Request.
- TLS: Transport Layer Security.
- Certificate chain.
- Certificate expiry.

## 8. Inspect TLS Certificates

```bash
openssl s_client -connect example.com:443 -servername example.com
```

```bash
echo | openssl s_client -connect example.com:443 -servername example.com 2>/dev/null | openssl x509 -noout -subject -issuer -dates
```

## 9. AES Encryption Practical

```bash
echo "Confidential lab message" > message.txt
openssl enc -aes-256-cbc -salt -pbkdf2 -in message.txt -out message.enc
openssl enc -d -aes-256-cbc -pbkdf2 -in message.enc -out decrypted.txt
cat decrypted.txt
```

For real applications, prefer authenticated encryption such as AES-GCM.

## 10. SOC Relevance
Cryptography supports file integrity checks, malware hash analysis, certificate investigation and secure communication.
