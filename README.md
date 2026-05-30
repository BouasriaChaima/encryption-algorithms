# 🔐 Applied Cryptography — Lab Worksheets

A collection of hands-on lab sessions covering the core topics of applied cryptography, from classical ciphers to modern secure applications.

---

## 📦 Dependencies

```bash
pip install cryptography pycryptodome sympy
```

Standard libraries used: `hashlib`, `hmac`, `socket`, `threading`, `math`

---

## Topics Covered

### Classical Cryptography
- **César**: Encryption/decryption, brute-force attack across all 26 keys, frequency analysis using the coincidence index
- **Vigenère**: Encryption/decryption, Kasiski test to estimate key length, IC-based key recovery
- **Hill**: 2×2 and 3×3 block cipher with modular matrix inversion, known-plaintext attack
- **One-Time Pad (Vernam)**: XOR encryption, key-reuse vulnerability demonstration, crib dragging attack

### Symmetric Cryptography
- **RC4**: KSA + PRGA implementation, WEP weak IV vulnerability, statistical bias analysis
- **DES / 3DES**: ECB vs CBC mode comparison, visual ECB weakness on images, performance comparison DES vs 3DES
- **AES**: ECB/CBC/CTR mode comparison on images, avalanche effect in CBC, nonce-reuse attack in CTR, AES-128 vs 192 vs 256 throughput benchmark
- **NIST AES Finalists**: Architecture study of Rijndael, Twofish, Serpent, RC6, and MARS — encrypt the same message with all five and compare performance

### Asymmetric Cryptography
- **Diffie-Hellman**: Full key exchange simulation, Man-in-the-Middle attack, ECDSA-based countermeasure
- **RSA**: Key generation at 512/1024/2048 bits, hybrid RSA+AES encryption of a 1 MB file, OAEP padding discussion
- **ElGamal**: Non-deterministic encryption, malleability attack (forging E(2M) from E(M)), size comparison with RSA
- **ECC** *(bonus)*: Point addition on Weierstrass curves, ECDH on P-256, full hybrid ECIES encryption

### Hash Functions
- **MD5**: Hashing messages of varying sizes, avalanche effect (single-bit change → ~50% output difference)
- **SHA-256**: From-scratch implementation validated against `hashlib`, file integrity verification
- **SHA-512 & Comparison**: Side-by-side output and timing of MD5 / SHA-256 / SHA-512, 100 MB throughput benchmark

### Digital Signatures
- **RSA-PSS**: Signing and verifying with PKCS#1 v1.5 and PSS padding
- **ElGamal Signature**: Signature generation and verification
- **DSA and ECDSA**: Key generation, signing, and verification; security properties and use cases

### Secure Communication Application
- **TCP/IP Sockets**: SSL/TLS-secured client-server communication
- **Bluetooth (RFCOMM)**: Encrypted channel using pybluez
- **Wi-Fi / UDP Chat**: Encrypted messaging over UDP
- **E-Voting**: Anonymous secure voting system using homomorphic encryption


