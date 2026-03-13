# Windows Cryptography APIs Reference

---

## BCrypt (CNG — Cryptography Next Generation)

Header: `<bcrypt.h>`
Link: `bcrypt.lib`

CNG is the modern crypto API. Prefer it over CryptoAPI for all new code.

### BCryptOpenAlgorithmProvider

```c
BCRYPT_ALG_HANDLE hAlg;
NTSTATUS status = BCryptOpenAlgorithmProvider(&hAlg, BCRYPT_SHA256_ALGORITHM, NULL, 0);
// Check: BCRYPT_SUCCESS(status)
// ...
BCryptCloseAlgorithmProvider(hAlg, 0);
```

### Algorithm Identifiers

#### Hash algorithms

| Identifier | String | Output size |
|---|---|---|
| `BCRYPT_MD5_ALGORITHM` | `"MD5"` | 16 bytes |
| `BCRYPT_SHA1_ALGORITHM` | `"SHA1"` | 20 bytes |
| `BCRYPT_SHA256_ALGORITHM` | `"SHA256"` | 32 bytes |
| `BCRYPT_SHA384_ALGORITHM` | `"SHA384"` | 48 bytes |
| `BCRYPT_SHA512_ALGORITHM` | `"SHA512"` | 64 bytes |
| `BCRYPT_MD2_ALGORITHM` | `"MD2"` | 16 bytes |
| `BCRYPT_MD4_ALGORITHM` | `"MD4"` | 16 bytes |

#### Symmetric ciphers

| Identifier | String | Key sizes |
|---|---|---|
| `BCRYPT_AES_ALGORITHM` | `"AES"` | 128, 192, 256 bit |
| `BCRYPT_DES_ALGORITHM` | `"DES"` | 64 bit |
| `BCRYPT_3DES_ALGORITHM` | `"3DES"` | 192 bit |
| `BCRYPT_RC4_ALGORITHM` | `"RC4"` | Variable |
| `BCRYPT_DESX_ALGORITHM` | `"DESX"` | 192 bit |
| `BCRYPT_3DES_112_ALGORITHM` | `"3DES_112"` | 128 bit |

#### Asymmetric algorithms

| Identifier | String |
|---|---|
| `BCRYPT_RSA_ALGORITHM` | `"RSA"` |
| `BCRYPT_DSA_ALGORITHM` | `"DSA"` |
| `BCRYPT_ECDSA_P256_ALGORITHM` | `"ECDSA_P256"` |
| `BCRYPT_ECDSA_P384_ALGORITHM` | `"ECDSA_P384"` |
| `BCRYPT_ECDSA_P521_ALGORITHM` | `"ECDSA_P521"` |
| `BCRYPT_ECDH_P256_ALGORITHM` | `"ECDH_P256"` |
| `BCRYPT_ECDH_P384_ALGORITHM` | `"ECDH_P384"` |
| `BCRYPT_ECDH_P521_ALGORITHM` | `"ECDH_P521"` |

#### Key derivation / agreement

| Identifier | String |
|---|---|
| `BCRYPT_SP800108_CTR_HMAC_ALGORITHM` | `"SP800_108_CTR_HMAC"` |
| `BCRYPT_SP80056A_CONCAT_ALGORITHM` | `"SP800_56A_CONCAT"` |
| `BCRYPT_PBKDF2_ALGORITHM` | `"PBKDF2"` |
| `BCRYPT_CAPI_KDF_ALGORITHM` | `"CAPI_KDF"` |
| `BCRYPT_XTS_AES_ALGORITHM` | `"XTS-AES"` (Win10+) |

#### RNG

| Identifier | String |
|---|---|
| `BCRYPT_RNG_ALGORITHM` | `"RNG"` |
| `BCRYPT_RNG_FIPS186_DSA_ALGORITHM` | `"FIPS186DSARNG"` |
| `BCRYPT_RNG_DUAL_EC_ALGORITHM` | `"DUALECRNG"` (don't use this) |

---

### Hashing

#### SHA-256 hash (single-shot)

```c
#include <bcrypt.h>
#include <stdio.h>
#pragma comment(lib, "bcrypt.lib")

void sha256(const BYTE *data, ULONG dataLen, BYTE hash[32]) {
    BCRYPT_ALG_HANDLE hAlg;
    BCRYPT_HASH_HANDLE hHash;
    DWORD hashObjSize, hashLen, cbResult;

    BCryptOpenAlgorithmProvider(&hAlg, BCRYPT_SHA256_ALGORITHM, NULL, 0);

    BCryptGetProperty(hAlg, BCRYPT_OBJECT_LENGTH, (PBYTE)&hashObjSize,
        sizeof(hashObjSize), &cbResult, 0);
    BCryptGetProperty(hAlg, BCRYPT_HASH_LENGTH, (PBYTE)&hashLen,
        sizeof(hashLen), &cbResult, 0);
    // hashLen == 32 for SHA-256

    PBYTE hashObj = (PBYTE)malloc(hashObjSize);
    BCryptCreateHash(hAlg, &hHash, hashObj, hashObjSize, NULL, 0, 0);
    BCryptHashData(hHash, (PUCHAR)data, dataLen, 0);
    BCryptFinishHash(hHash, hash, hashLen, 0);

    BCryptDestroyHash(hHash);
    free(hashObj);
    BCryptCloseAlgorithmProvider(hAlg, 0);
}
```

**Gotcha**: `BCryptCreateHash` requires a caller-allocated hash object buffer (`hashObj`). Query `BCRYPT_OBJECT_LENGTH` to get the size. This is a performance optimization — CNG avoids internal allocation.

#### SHA-256 with reusable flag (Win8+)

```c
// BCRYPT_HASH_REUSABLE_FLAG avoids needing to destroy/recreate between hashes
BCryptOpenAlgorithmProvider(&hAlg, BCRYPT_SHA256_ALGORITHM, NULL,
    BCRYPT_HASH_REUSABLE_FLAG);
BCryptCreateHash(hAlg, &hHash, hashObj, hashObjSize, NULL, 0,
    BCRYPT_HASH_REUSABLE_FLAG);

// First hash
BCryptHashData(hHash, data1, len1, 0);
BCryptFinishHash(hHash, hash1, 32, 0);

// Reuse — hash state auto-resets after FinishHash
BCryptHashData(hHash, data2, len2, 0);
BCryptFinishHash(hHash, hash2, 32, 0);
```

#### SHA-512 hash

```c
void sha512(const BYTE *data, ULONG dataLen, BYTE hash[64]) {
    BCRYPT_ALG_HANDLE hAlg;
    BCRYPT_HASH_HANDLE hHash;
    DWORD hashObjSize, cbResult;

    BCryptOpenAlgorithmProvider(&hAlg, BCRYPT_SHA512_ALGORITHM, NULL, 0);
    BCryptGetProperty(hAlg, BCRYPT_OBJECT_LENGTH, (PBYTE)&hashObjSize,
        sizeof(hashObjSize), &cbResult, 0);

    PBYTE hashObj = (PBYTE)malloc(hashObjSize);
    BCryptCreateHash(hAlg, &hHash, hashObj, hashObjSize, NULL, 0, 0);
    BCryptHashData(hHash, (PUCHAR)data, dataLen, 0);
    BCryptFinishHash(hHash, hash, 64, 0);

    BCryptDestroyHash(hHash);
    free(hashObj);
    BCryptCloseAlgorithmProvider(hAlg, 0);
}
```

#### MD5 hash

```c
void md5(const BYTE *data, ULONG dataLen, BYTE hash[16]) {
    BCRYPT_ALG_HANDLE hAlg;
    BCRYPT_HASH_HANDLE hHash;
    DWORD hashObjSize, cbResult;

    BCryptOpenAlgorithmProvider(&hAlg, BCRYPT_MD5_ALGORITHM, NULL, 0);
    BCryptGetProperty(hAlg, BCRYPT_OBJECT_LENGTH, (PBYTE)&hashObjSize,
        sizeof(hashObjSize), &cbResult, 0);

    PBYTE hashObj = (PBYTE)malloc(hashObjSize);
    BCryptCreateHash(hAlg, &hHash, hashObj, hashObjSize, NULL, 0, 0);
    BCryptHashData(hHash, (PUCHAR)data, dataLen, 0);
    BCryptFinishHash(hHash, hash, 16, 0);

    BCryptDestroyHash(hHash);
    free(hashObj);
    BCryptCloseAlgorithmProvider(hAlg, 0);
}
```

---

### HMAC

Open the algorithm provider with `BCRYPT_ALG_HANDLE_HMAC_FLAG`, then pass the key to `BCryptCreateHash`.

```c
void hmac_sha256(const BYTE *key, ULONG keyLen,
                 const BYTE *data, ULONG dataLen,
                 BYTE mac[32]) {
    BCRYPT_ALG_HANDLE hAlg;
    BCRYPT_HASH_HANDLE hHash;
    DWORD hashObjSize, cbResult;

    BCryptOpenAlgorithmProvider(&hAlg, BCRYPT_SHA256_ALGORITHM, NULL,
        BCRYPT_ALG_HANDLE_HMAC_FLAG);

    BCryptGetProperty(hAlg, BCRYPT_OBJECT_LENGTH, (PBYTE)&hashObjSize,
        sizeof(hashObjSize), &cbResult, 0);

    PBYTE hashObj = (PBYTE)malloc(hashObjSize);

    // Key is passed here, not to HashData
    BCryptCreateHash(hAlg, &hHash, hashObj, hashObjSize,
        (PUCHAR)key, keyLen, 0);

    BCryptHashData(hHash, (PUCHAR)data, dataLen, 0);
    BCryptFinishHash(hHash, mac, 32, 0);

    BCryptDestroyHash(hHash);
    free(hashObj);
    BCryptCloseAlgorithmProvider(hAlg, 0);
}
```

---

### Symmetric Encryption

#### Chaining Modes

Set via `BCryptSetProperty` on the algorithm handle before generating a key.

| Property value | Constant | Notes |
|---|---|---|
| `BCRYPT_CHAIN_MODE_CBC` | `"ChainingModeCBC"` | Default. Requires IV. Requires padding. |
| `BCRYPT_CHAIN_MODE_ECB` | `"ChainingModeECB"` | No IV. Deterministic. Don't use for real encryption. |
| `BCRYPT_CHAIN_MODE_GCM` | `"ChainingModeGCM"` | Authenticated encryption. Requires nonce + tag. |
| `BCRYPT_CHAIN_MODE_CCM` | `"ChainingModeCCM"` | Authenticated encryption. Less common than GCM. |
| `BCRYPT_CHAIN_MODE_CFB` | `"ChainingModeCFB"` | Cipher feedback mode. |

#### AES-CBC Encrypt/Decrypt

```c
#include <bcrypt.h>
#include <stdio.h>
#include <stdlib.h>
#pragma comment(lib, "bcrypt.lib")

// AES-256-CBC encrypt. Caller frees *out.
NTSTATUS aes_cbc_encrypt(const BYTE *key, ULONG keyLen,
                         const BYTE *iv, ULONG ivLen,
                         const BYTE *plaintext, ULONG ptLen,
                         BYTE **out, ULONG *outLen) {
    BCRYPT_ALG_HANDLE hAlg = NULL;
    BCRYPT_KEY_HANDLE hKey = NULL;
    NTSTATUS status;
    DWORD keyObjSize, cbResult;

    status = BCryptOpenAlgorithmProvider(&hAlg, BCRYPT_AES_ALGORITHM, NULL, 0);
    if (!BCRYPT_SUCCESS(status)) return status;

    // Set CBC mode
    status = BCryptSetProperty(hAlg, BCRYPT_CHAINING_MODE,
        (PUCHAR)BCRYPT_CHAIN_MODE_CBC,
        sizeof(BCRYPT_CHAIN_MODE_CBC), 0);

    BCryptGetProperty(hAlg, BCRYPT_OBJECT_LENGTH, (PBYTE)&keyObjSize,
        sizeof(keyObjSize), &cbResult, 0);

    PBYTE keyObj = (PBYTE)malloc(keyObjSize);

    status = BCryptGenerateSymmetricKey(hAlg, &hKey, keyObj, keyObjSize,
        (PUCHAR)key, keyLen, 0);
    if (!BCRYPT_SUCCESS(status)) goto cleanup;

    // IV is modified in-place by BCryptEncrypt, so copy it
    BYTE *ivCopy = (BYTE *)malloc(ivLen);
    memcpy(ivCopy, iv, ivLen);

    // First call: get output size
    status = BCryptEncrypt(hKey, (PUCHAR)plaintext, ptLen, NULL,
        ivCopy, ivLen, NULL, 0, outLen, BCRYPT_BLOCK_PADDING);
    if (!BCRYPT_SUCCESS(status)) goto cleanup;

    *out = (BYTE *)malloc(*outLen);
    memcpy(ivCopy, iv, ivLen);  // Reset IV copy

    // Second call: actual encryption
    status = BCryptEncrypt(hKey, (PUCHAR)plaintext, ptLen, NULL,
        ivCopy, ivLen, *out, *outLen, outLen, BCRYPT_BLOCK_PADDING);

cleanup:
    free(ivCopy);
    if (hKey) BCryptDestroyKey(hKey);
    free(keyObj);
    if (hAlg) BCryptCloseAlgorithmProvider(hAlg, 0);
    return status;
}

// AES-256-CBC decrypt. Caller frees *out.
NTSTATUS aes_cbc_decrypt(const BYTE *key, ULONG keyLen,
                         const BYTE *iv, ULONG ivLen,
                         const BYTE *ciphertext, ULONG ctLen,
                         BYTE **out, ULONG *outLen) {
    BCRYPT_ALG_HANDLE hAlg = NULL;
    BCRYPT_KEY_HANDLE hKey = NULL;
    NTSTATUS status;
    DWORD keyObjSize, cbResult;

    status = BCryptOpenAlgorithmProvider(&hAlg, BCRYPT_AES_ALGORITHM, NULL, 0);
    if (!BCRYPT_SUCCESS(status)) return status;

    BCryptSetProperty(hAlg, BCRYPT_CHAINING_MODE,
        (PUCHAR)BCRYPT_CHAIN_MODE_CBC,
        sizeof(BCRYPT_CHAIN_MODE_CBC), 0);

    BCryptGetProperty(hAlg, BCRYPT_OBJECT_LENGTH, (PBYTE)&keyObjSize,
        sizeof(keyObjSize), &cbResult, 0);

    PBYTE keyObj = (PBYTE)malloc(keyObjSize);

    status = BCryptGenerateSymmetricKey(hAlg, &hKey, keyObj, keyObjSize,
        (PUCHAR)key, keyLen, 0);
    if (!BCRYPT_SUCCESS(status)) goto cleanup;

    BYTE *ivCopy = (BYTE *)malloc(ivLen);
    memcpy(ivCopy, iv, ivLen);

    // Get output size
    status = BCryptDecrypt(hKey, (PUCHAR)ciphertext, ctLen, NULL,
        ivCopy, ivLen, NULL, 0, outLen, BCRYPT_BLOCK_PADDING);
    if (!BCRYPT_SUCCESS(status)) goto cleanup;

    *out = (BYTE *)malloc(*outLen);
    memcpy(ivCopy, iv, ivLen);

    status = BCryptDecrypt(hKey, (PUCHAR)ciphertext, ctLen, NULL,
        ivCopy, ivLen, *out, *outLen, outLen, BCRYPT_BLOCK_PADDING);

cleanup:
    free(ivCopy);
    if (hKey) BCryptDestroyKey(hKey);
    free(keyObj);
    if (hAlg) BCryptCloseAlgorithmProvider(hAlg, 0);
    return status;
}
```

**Gotcha**: `BCryptEncrypt`/`BCryptDecrypt` modify the IV buffer in-place (it becomes the last ciphertext block for CBC chaining). Always copy the IV before calling. If you reuse the original IV buffer, your second encryption will use the wrong IV.

**Gotcha**: `BCRYPT_BLOCK_PADDING` adds PKCS#7 padding. If your plaintext is already a multiple of the block size and you don't pass this flag, no padding is added and the output size equals the input size. With the flag, a full block of padding is added when the input is already aligned.

#### AES-GCM Encrypt/Decrypt

```c
// AES-256-GCM encrypt with authentication tag
NTSTATUS aes_gcm_encrypt(const BYTE *key, ULONG keyLen,
                         const BYTE *nonce, ULONG nonceLen,  // 12 bytes recommended
                         const BYTE *aad, ULONG aadLen,       // Additional authenticated data
                         const BYTE *plaintext, ULONG ptLen,
                         BYTE *ciphertext,                     // Same size as plaintext
                         BYTE *tag, ULONG tagLen) {            // 16 bytes typical
    BCRYPT_ALG_HANDLE hAlg = NULL;
    BCRYPT_KEY_HANDLE hKey = NULL;
    NTSTATUS status;
    DWORD keyObjSize, cbResult;

    status = BCryptOpenAlgorithmProvider(&hAlg, BCRYPT_AES_ALGORITHM, NULL, 0);
    if (!BCRYPT_SUCCESS(status)) return status;

    BCryptSetProperty(hAlg, BCRYPT_CHAINING_MODE,
        (PUCHAR)BCRYPT_CHAIN_MODE_GCM,
        sizeof(BCRYPT_CHAIN_MODE_GCM), 0);

    BCryptGetProperty(hAlg, BCRYPT_OBJECT_LENGTH, (PBYTE)&keyObjSize,
        sizeof(keyObjSize), &cbResult, 0);

    PBYTE keyObj = (PBYTE)malloc(keyObjSize);
    status = BCryptGenerateSymmetricKey(hAlg, &hKey, keyObj, keyObjSize,
        (PUCHAR)key, keyLen, 0);
    if (!BCRYPT_SUCCESS(status)) goto cleanup;

    // GCM uses BCRYPT_AUTHENTICATED_CIPHER_MODE_INFO
    BCRYPT_AUTHENTICATED_CIPHER_MODE_INFO authInfo;
    BCRYPT_INIT_AUTH_MODE_INFO(authInfo);  // Macro — sets dwInfoVersion and cbSize
    authInfo.pbNonce = (PUCHAR)nonce;
    authInfo.cbNonce = nonceLen;
    authInfo.pbAuthData = (PUCHAR)aad;
    authInfo.cbAuthData = aadLen;
    authInfo.pbTag = tag;
    authInfo.cbTag = tagLen;

    ULONG cbCiphertext = 0;
    // No padding flag for GCM — it's a stream cipher mode
    status = BCryptEncrypt(hKey, (PUCHAR)plaintext, ptLen,
        &authInfo,             // pPaddingInfo is overloaded for auth info
        NULL, 0,               // No IV param for GCM (nonce is in authInfo)
        ciphertext, ptLen,     // Output same size as input for GCM
        &cbCiphertext, 0);

cleanup:
    if (hKey) BCryptDestroyKey(hKey);
    free(keyObj);
    if (hAlg) BCryptCloseAlgorithmProvider(hAlg, 0);
    return status;
}

// AES-256-GCM decrypt with tag verification
NTSTATUS aes_gcm_decrypt(const BYTE *key, ULONG keyLen,
                         const BYTE *nonce, ULONG nonceLen,
                         const BYTE *aad, ULONG aadLen,
                         const BYTE *ciphertext, ULONG ctLen,
                         const BYTE *tag, ULONG tagLen,
                         BYTE *plaintext) {
    BCRYPT_ALG_HANDLE hAlg = NULL;
    BCRYPT_KEY_HANDLE hKey = NULL;
    NTSTATUS status;
    DWORD keyObjSize, cbResult;

    status = BCryptOpenAlgorithmProvider(&hAlg, BCRYPT_AES_ALGORITHM, NULL, 0);
    if (!BCRYPT_SUCCESS(status)) return status;

    BCryptSetProperty(hAlg, BCRYPT_CHAINING_MODE,
        (PUCHAR)BCRYPT_CHAIN_MODE_GCM,
        sizeof(BCRYPT_CHAIN_MODE_GCM), 0);

    BCryptGetProperty(hAlg, BCRYPT_OBJECT_LENGTH, (PBYTE)&keyObjSize,
        sizeof(keyObjSize), &cbResult, 0);

    PBYTE keyObj = (PBYTE)malloc(keyObjSize);
    status = BCryptGenerateSymmetricKey(hAlg, &hKey, keyObj, keyObjSize,
        (PUCHAR)key, keyLen, 0);
    if (!BCRYPT_SUCCESS(status)) goto cleanup;

    BCRYPT_AUTHENTICATED_CIPHER_MODE_INFO authInfo;
    BCRYPT_INIT_AUTH_MODE_INFO(authInfo);
    authInfo.pbNonce = (PUCHAR)nonce;
    authInfo.cbNonce = nonceLen;
    authInfo.pbAuthData = (PUCHAR)aad;
    authInfo.cbAuthData = aadLen;
    authInfo.pbTag = (PUCHAR)tag;       // Tag to verify
    authInfo.cbTag = tagLen;

    ULONG cbPlaintext = 0;
    // Returns STATUS_AUTH_TAG_MISMATCH (0xC000A002) if tag doesn't match
    status = BCryptDecrypt(hKey, (PUCHAR)ciphertext, ctLen,
        &authInfo, NULL, 0,
        plaintext, ctLen, &cbPlaintext, 0);

cleanup:
    if (hKey) BCryptDestroyKey(hKey);
    free(keyObj);
    if (hAlg) BCryptCloseAlgorithmProvider(hAlg, 0);
    return status;
}
```

**Gotcha**: GCM nonce MUST be unique per encryption with the same key. Nonce reuse breaks all security guarantees. 12 bytes is the recommended nonce size — other sizes work but require extra computation.

**Gotcha**: `BCRYPT_INIT_AUTH_MODE_INFO` is a macro. If it's not available, manually zero the struct and set `authInfo.cbSize = sizeof(authInfo)` and `authInfo.dwInfoVersion = 1`.

**Gotcha**: Do NOT pass `BCRYPT_BLOCK_PADDING` with GCM. GCM is a streaming mode and doesn't use padding. Passing the flag returns an error.

#### BCRYPT_AUTHENTICATED_CIPHER_MODE_INFO fields

| Field | Type | Purpose |
|---|---|---|
| `cbSize` | `ULONG` | Size of struct |
| `dwInfoVersion` | `ULONG` | Set to 1 |
| `pbNonce` | `PUCHAR` | Nonce/IV (12 bytes for GCM) |
| `cbNonce` | `ULONG` | Nonce length |
| `pbAuthData` | `PUCHAR` | Additional authenticated data (AAD) |
| `cbAuthData` | `ULONG` | AAD length |
| `pbTag` | `PUCHAR` | Authentication tag (output on encrypt, input on decrypt) |
| `cbTag` | `ULONG` | Tag length (4-16 bytes, 16 recommended) |
| `pbMacContext` | `PUCHAR` | For chained calls (partial encrypt/decrypt) |
| `cbMacContext` | `ULONG` | Mac context length |
| `cbAAD` | `ULONG` | Running AAD length for chained calls |
| `cbData` | `ULONGLONG` | Running data length for chained calls |
| `dwFlags` | `ULONG` | `BCRYPT_AUTH_MODE_CHAIN_CALLS_FLAG` for chaining |

---

### Random Number Generation

```c
// Generate random bytes
BYTE randomKey[32];
BCryptGenRandom(NULL, randomKey, sizeof(randomKey), BCRYPT_USE_SYSTEM_PREFERRED_RNG);
```

Flags:
| Flag | Use |
|---|---|
| `BCRYPT_USE_SYSTEM_PREFERRED_RNG` | Use default system RNG. First param (hAlg) should be NULL. |
| `BCRYPT_RNG_USE_ENTROPY_IN_BUFFER` | Mix existing buffer contents into the RNG output. |

You can also open an RNG provider explicitly:

```c
BCRYPT_ALG_HANDLE hRng;
BCryptOpenAlgorithmProvider(&hRng, BCRYPT_RNG_ALGORITHM, NULL, 0);
BCryptGenRandom(hRng, randomKey, sizeof(randomKey), 0);
BCryptCloseAlgorithmProvider(hRng, 0);
```

---

### Key Derivation: PBKDF2

```c
NTSTATUS derive_key_pbkdf2(const char *password, ULONG passLen,
                           const BYTE *salt, ULONG saltLen,
                           ULONG iterations,
                           BYTE *derivedKey, ULONG keyLen) {
    BCRYPT_ALG_HANDLE hAlg;
    NTSTATUS status;

    status = BCryptOpenAlgorithmProvider(&hAlg, BCRYPT_SHA256_ALGORITHM, NULL,
        BCRYPT_ALG_HANDLE_HMAC_FLAG);
    if (!BCRYPT_SUCCESS(status)) return status;

    status = BCryptDeriveKeyPBKDF2(hAlg,
        (PUCHAR)password, passLen,
        (PUCHAR)salt, saltLen,
        iterations,             // NIST recommends >= 600,000 for SHA-256 (2023)
        derivedKey, keyLen,
        0);

    BCryptCloseAlgorithmProvider(hAlg, 0);
    return status;
}

// Usage:
BYTE key[32];
BYTE salt[16];
BCryptGenRandom(NULL, salt, sizeof(salt), BCRYPT_USE_SYSTEM_PREFERRED_RNG);
derive_key_pbkdf2("mypassword", 10, salt, sizeof(salt), 600000, key, sizeof(key));
```

**Gotcha**: `BCryptDeriveKeyPBKDF2` requires the algorithm handle opened with `BCRYPT_ALG_HANDLE_HMAC_FLAG`. Without it you get `STATUS_INVALID_PARAMETER`.

---

### RSA Key Generation and Encrypt/Decrypt

```c
// Generate RSA key pair
BCRYPT_ALG_HANDLE hAlg;
BCRYPT_KEY_HANDLE hKey;

BCryptOpenAlgorithmProvider(&hAlg, BCRYPT_RSA_ALGORITHM, NULL, 0);
BCryptGenerateKeyPair(hAlg, &hKey, 2048, 0);  // 2048-bit key
BCryptFinalizeKeyPair(hKey, 0);  // Must call this before using the key

// Export public key
ULONG pubKeySize = 0;
BCryptExportKey(hKey, NULL, BCRYPT_RSAPUBLIC_BLOB, NULL, 0, &pubKeySize, 0);
PBYTE pubKey = (PBYTE)malloc(pubKeySize);
BCryptExportKey(hKey, NULL, BCRYPT_RSAPUBLIC_BLOB, pubKey, pubKeySize, &pubKeySize, 0);

// Export private key
ULONG privKeySize = 0;
BCryptExportKey(hKey, NULL, BCRYPT_RSAFULLPRIVATE_BLOB, NULL, 0, &privKeySize, 0);
PBYTE privKey = (PBYTE)malloc(privKeySize);
BCryptExportKey(hKey, NULL, BCRYPT_RSAFULLPRIVATE_BLOB, privKey, privKeySize, &privKeySize, 0);

// Import a public key for encryption
BCRYPT_KEY_HANDLE hPubKey;
BCryptImportKeyPair(hAlg, NULL, BCRYPT_RSAPUBLIC_BLOB, &hPubKey,
    pubKey, pubKeySize, 0);

// RSA-OAEP encrypt
BCRYPT_OAEP_PADDING_INFO oaepInfo = { BCRYPT_SHA256_ALGORITHM, NULL, 0 };
ULONG ctLen = 0;
BCryptEncrypt(hPubKey, plaintext, ptLen, &oaepInfo,
    NULL, 0, NULL, 0, &ctLen, BCRYPT_PAD_OAEP);
PBYTE ct = (PBYTE)malloc(ctLen);
BCryptEncrypt(hPubKey, plaintext, ptLen, &oaepInfo,
    NULL, 0, ct, ctLen, &ctLen, BCRYPT_PAD_OAEP);

// RSA-OAEP decrypt (requires private key)
ULONG ptOutLen = 0;
BCryptDecrypt(hKey, ct, ctLen, &oaepInfo,
    NULL, 0, NULL, 0, &ptOutLen, BCRYPT_PAD_OAEP);
PBYTE ptOut = (PBYTE)malloc(ptOutLen);
BCryptDecrypt(hKey, ct, ctLen, &oaepInfo,
    NULL, 0, ptOut, ptOutLen, &ptOutLen, BCRYPT_PAD_OAEP);

// Cleanup
free(ct); free(ptOut); free(pubKey); free(privKey);
BCryptDestroyKey(hPubKey);
BCryptDestroyKey(hKey);
BCryptCloseAlgorithmProvider(hAlg, 0);
```

RSA padding modes:
| Flag | Struct | Notes |
|---|---|---|
| `BCRYPT_PAD_PKCS1` | `BCRYPT_PKCS1_PADDING_INFO` | PKCS#1 v1.5 padding. Legacy, vulnerable to padding oracle. |
| `BCRYPT_PAD_OAEP` | `BCRYPT_OAEP_PADDING_INFO` | OAEP padding. Preferred. |
| `BCRYPT_PAD_PSS` | `BCRYPT_PSS_PADDING_INFO` | For RSA-PSS signatures. |

Key blob types:
| Constant | Contains |
|---|---|
| `BCRYPT_RSAPUBLIC_BLOB` | Public key only |
| `BCRYPT_RSAPRIVATE_BLOB` | Private key (partial — no CRT params) |
| `BCRYPT_RSAFULLPRIVATE_BLOB` | Full private key with CRT parameters |

---

### ECDH Key Agreement

```c
BCRYPT_ALG_HANDLE hAlg;
BCryptOpenAlgorithmProvider(&hAlg, BCRYPT_ECDH_P256_ALGORITHM, NULL, 0);

// Generate key pairs for both parties
BCRYPT_KEY_HANDLE hKeyA, hKeyB;
BCryptGenerateKeyPair(hAlg, &hKeyA, 256, 0);
BCryptFinalizeKeyPair(hKeyA, 0);
BCryptGenerateKeyPair(hAlg, &hKeyB, 256, 0);
BCryptFinalizeKeyPair(hKeyB, 0);

// Export B's public key
ULONG pubBSize;
BCryptExportKey(hKeyB, NULL, BCRYPT_ECCPUBLIC_BLOB, NULL, 0, &pubBSize, 0);
PBYTE pubB = (PBYTE)malloc(pubBSize);
BCryptExportKey(hKeyB, NULL, BCRYPT_ECCPUBLIC_BLOB, pubB, pubBSize, &pubBSize, 0);

// A imports B's public key
BCRYPT_KEY_HANDLE hPubB;
BCryptImportKeyPair(hAlg, NULL, BCRYPT_ECCPUBLIC_BLOB, &hPubB,
    pubB, pubBSize, 0);

// Derive shared secret (A's private + B's public)
BCRYPT_SECRET_HANDLE hSecret;
BCryptSecretAgreement(hKeyA, hPubB, &hSecret, 0);

// Derive usable key material from the shared secret
BCryptBuffer paramBuffers[] = {
    { sizeof(BCRYPT_SHA256_ALGORITHM), KDF_HASH_ALGORITHM,
      (PVOID)BCRYPT_SHA256_ALGORITHM }
};
BCryptBufferDesc params = {
    BCRYPTBUFFER_VERSION, 1, paramBuffers
};

BYTE derivedKey[32];
ULONG derivedLen;
BCryptDeriveKey(hSecret, BCRYPT_KDF_HASH, &params,
    derivedKey, sizeof(derivedKey), &derivedLen, 0);

// Cleanup
BCryptDestroySecret(hSecret);
BCryptDestroyKey(hPubB);
BCryptDestroyKey(hKeyA);
BCryptDestroyKey(hKeyB);
free(pubB);
BCryptCloseAlgorithmProvider(hAlg, 0);
```

### ECDSA Sign/Verify

```c
BCRYPT_ALG_HANDLE hAlg;
BCryptOpenAlgorithmProvider(&hAlg, BCRYPT_ECDSA_P256_ALGORITHM, NULL, 0);

BCRYPT_KEY_HANDLE hKey;
BCryptGenerateKeyPair(hAlg, &hKey, 256, 0);
BCryptFinalizeKeyPair(hKey, 0);

// Hash the message first (ECDSA signs hashes, not raw data)
BYTE hash[32];
sha256(message, messageLen, hash);  // Use our sha256 function from above

// Sign
ULONG sigLen;
BCryptSignHash(hKey, NULL, hash, sizeof(hash), NULL, 0, &sigLen, 0);
PBYTE sig = (PBYTE)malloc(sigLen);
BCryptSignHash(hKey, NULL, hash, sizeof(hash), sig, sigLen, &sigLen, 0);

// Verify (using public key)
NTSTATUS status = BCryptVerifySignature(hKey, NULL, hash, sizeof(hash),
    sig, sigLen, 0);
// STATUS_SUCCESS = valid, STATUS_INVALID_SIGNATURE = invalid

free(sig);
BCryptDestroyKey(hKey);
BCryptCloseAlgorithmProvider(hAlg, 0);
```

---

## Legacy CryptoAPI (wincrypt.h)

Header: `<wincrypt.h>`
Link: `advapi32.lib`, `crypt32.lib`

Deprecated but still widely used. Many Windows internals and older software still depend on it.

### CryptAcquireContext

```c
HCRYPTPROV hProv;

// Acquire default provider
CryptAcquireContextA(&hProv, NULL, NULL, PROV_RSA_AES, CRYPT_VERIFYCONTEXT);
// CRYPT_VERIFYCONTEXT = no private key access needed (for hash/random/verify only)

// With key container (for signing / key storage)
CryptAcquireContextA(&hProv, "MyContainer", NULL, PROV_RSA_AES, 0);

// Delete a key container
CryptAcquireContextA(&hProv, "MyContainer", NULL, PROV_RSA_AES, CRYPT_DELETEKEYSET);

// ...
CryptReleaseContext(hProv, 0);
```

Provider types:
| Type | Value | Algorithms |
|---|---|---|
| `PROV_RSA_FULL` | 1 | RSA, RC2, RC4, DES, SHA, MD5 |
| `PROV_RSA_AES` | 24 | RSA, AES, SHA-256/384/512, MD5 |
| `PROV_DSS_DH` | 13 | DSS, DH, SHA |
| `PROV_RSA_SCHANNEL` | 12 | RSA, SSL/TLS |

**Gotcha**: `CRYPT_VERIFYCONTEXT` is required when you don't need persistent keys. Without it, CryptoAPI tries to open/create a key container, which can fail with `NTE_BAD_KEYSET` if the container doesn't exist.

### Hashing with CryptoAPI

```c
HCRYPTPROV hProv;
HCRYPTHASH hHash;

CryptAcquireContextA(&hProv, NULL, NULL, PROV_RSA_AES, CRYPT_VERIFYCONTEXT);

// Create SHA-256 hash
CryptCreateHash(hProv, CALG_SHA_256, 0, 0, &hHash);
CryptHashData(hHash, data, dataLen, 0);

// Get hash value
BYTE hash[32];
DWORD hashLen = sizeof(hash);
CryptGetHashParam(hHash, HP_HASHVAL, hash, &hashLen, 0);

CryptDestroyHash(hHash);
CryptReleaseContext(hProv, 0);
```

Hash algorithm IDs:
| Constant | Algorithm | Size |
|---|---|---|
| `CALG_MD5` | MD5 | 16 |
| `CALG_SHA1` / `CALG_SHA` | SHA-1 | 20 |
| `CALG_SHA_256` | SHA-256 | 32 |
| `CALG_SHA_384` | SHA-384 | 48 |
| `CALG_SHA_512` | SHA-512 | 64 |

### CryptEncrypt / CryptDecrypt

```c
// Generate a random AES key
HCRYPTKEY hKey;
CryptGenKey(hProv, CALG_AES_256, CRYPT_EXPORTABLE, &hKey);

// Set IV
BYTE iv[16] = {0};  // Set your IV
CryptSetKeyParam(hKey, KP_IV, iv, 0);

// Set mode
DWORD mode = CRYPT_MODE_CBC;
CryptSetKeyParam(hKey, KP_MODE, (BYTE *)&mode, 0);

// Encrypt (in-place, buffer must be large enough for padding)
BYTE buf[1024];
memcpy(buf, plaintext, ptLen);
DWORD encLen = ptLen;
CryptEncrypt(hKey, 0, TRUE, 0, buf, &encLen, sizeof(buf));
// encLen now contains ciphertext length (with padding)

// Decrypt (in-place)
CryptDecrypt(hKey, 0, TRUE, 0, buf, &encLen);

CryptDestroyKey(hKey);
```

**Gotcha**: `CryptEncrypt` works in-place. The buffer must be larger than the plaintext to accommodate padding. Last param is buffer size; `encLen` is updated to actual output size.

### CryptGenRandom

```c
BYTE random[32];
CryptGenRandom(hProv, sizeof(random), random);
```

### Certificate Store Operations

```c
#include <wincrypt.h>
#pragma comment(lib, "crypt32.lib")

// Open system certificate store
HCERTSTORE hStore = CertOpenSystemStoreA(0, "MY");    // Personal certs
// Other stores: "ROOT", "CA", "Trust", "TrustedPeople"

// Enumerate all certificates
PCCERT_CONTEXT pCert = NULL;
while ((pCert = CertEnumCertificatesInStore(hStore, pCert)) != NULL) {
    char name[256];
    CertGetNameStringA(pCert, CERT_NAME_SIMPLE_DISPLAY_TYPE, 0, NULL,
        name, sizeof(name));
    printf("Cert: %s\n", name);
}

// Find certificate by subject name
PCCERT_CONTEXT pFound = CertFindCertificateInStore(
    hStore,
    X509_ASN_ENCODING | PKCS_7_ASN_ENCODING,
    0,
    CERT_FIND_SUBJECT_STR_A,
    "My Certificate Subject",
    NULL
);
if (pFound) {
    // Use pFound->pbCertEncoded / pFound->cbCertEncoded for DER data
    // pFound->pCertInfo has parsed fields
    CertFreeCertificateContext(pFound);
}

// Find by SHA-1 thumbprint
BYTE thumbprint[20] = { /* SHA-1 hash of cert */ };
CRYPT_HASH_BLOB hashBlob = { sizeof(thumbprint), thumbprint };
pFound = CertFindCertificateInStore(
    hStore,
    X509_ASN_ENCODING | PKCS_7_ASN_ENCODING,
    0,
    CERT_FIND_HASH,
    &hashBlob,
    NULL
);

CertCloseStore(hStore, 0);
```

Find types:
| Type | What it matches |
|---|---|
| `CERT_FIND_SUBJECT_STR_A` | Subject CN (partial match) |
| `CERT_FIND_ISSUER_STR_A` | Issuer CN |
| `CERT_FIND_HASH` | SHA-1 thumbprint (`CRYPT_HASH_BLOB`) |
| `CERT_FIND_ANY` | Return all (pvFindPara = NULL) |
| `CERT_FIND_SUBJECT_NAME` | Exact subject name blob |
| `CERT_FIND_EXISTING` | Find duplicate of a given cert context |
| `CERT_FIND_ENHKEY_USAGE` | By EKU OID |

### PFX (PKCS#12) Import

```c
// Read PFX file
HANDLE hFile = CreateFileA("cert.pfx", GENERIC_READ, 0, NULL,
    OPEN_EXISTING, 0, NULL);
DWORD fileSize = GetFileSize(hFile, NULL);
BYTE *pfxData = (BYTE *)malloc(fileSize);
DWORD bytesRead;
ReadFile(hFile, pfxData, fileSize, &bytesRead, NULL);
CloseHandle(hFile);

CRYPT_DATA_BLOB pfxBlob = { fileSize, pfxData };

// Verify it's a valid PFX
if (PFXIsPFXBlob(&pfxBlob)) {
    // Import into a temporary store
    HCERTSTORE hPfxStore = PFXImportCertStore(&pfxBlob, L"password",
        CRYPT_EXPORTABLE | PKCS12_ALLOW_OVERWRITE_KEY);

    if (hPfxStore) {
        // Enumerate certs in the PFX
        PCCERT_CONTEXT pCert = NULL;
        while ((pCert = CertEnumCertificatesInStore(hPfxStore, pCert)) != NULL) {
            // Each cert may have an associated private key
            DWORD keySpec;
            BOOL freeKey;
            HCRYPTPROV_OR_NCRYPT_KEY_HANDLE hCertKey;
            CryptAcquireCertificatePrivateKey(pCert,
                CRYPT_ACQUIRE_ALLOW_NCRYPT_KEY_FLAG,
                NULL, &hCertKey, &keySpec, &freeKey);
        }
        CertCloseStore(hPfxStore, 0);
    }
}
free(pfxData);
```

PFXImportCertStore flags:
| Flag | Meaning |
|---|---|
| `CRYPT_EXPORTABLE` | Imported keys are exportable |
| `CRYPT_USER_PROTECTED` | Keys require user consent for use |
| `PKCS12_ALLOW_OVERWRITE_KEY` | Overwrite existing key container |
| `PKCS12_NO_PERSIST_KEY` | Don't persist keys (temp import) |
| `PKCS12_INCLUDE_EXTENDED_PROPERTIES` | Include extended properties |

---

## DPAPI (Data Protection API)

Header: `<dpapi.h>` (included via `<windows.h>`)
Link: `crypt32.lib`

DPAPI encrypts data using keys derived from the user's logon credentials (or machine key). No key management needed.

### CryptProtectData / CryptUnprotectData

```c
#include <dpapi.h>
#pragma comment(lib, "crypt32.lib")

// Encrypt
DATA_BLOB plainBlob = { dataLen, (BYTE *)data };
DATA_BLOB entropy = { entropyLen, (BYTE *)entropyData };  // Optional extra secret
DATA_BLOB cipherBlob = {0};

BOOL ok = CryptProtectData(
    &plainBlob,
    L"Description",     // Optional description (stored in ciphertext, readable without decrypting)
    &entropy,           // Optional entropy (NULL if not using)
    NULL,               // Reserved
    NULL,               // CRYPTPROTECT_PROMPTSTRUCT (NULL = no UI)
    0,                  // Flags
    &cipherBlob
);
// cipherBlob.pbData / cipherBlob.cbSize contain the encrypted data
// Save cipherBlob to disk, registry, etc.

// Decrypt
DATA_BLOB decryptedBlob = {0};
LPWSTR description = NULL;

ok = CryptUnprotectData(
    &cipherBlob,
    &description,       // Receives the description string
    &entropy,           // Must match what was used for encryption
    NULL,
    NULL,
    0,
    &decryptedBlob
);
// decryptedBlob.pbData has the plaintext
printf("Description: %ls\n", description);

// Free all DPAPI-allocated memory with LocalFree
LocalFree(description);
LocalFree(decryptedBlob.pbData);
LocalFree(cipherBlob.pbData);
```

### Flags

| Flag | Value | Meaning |
|---|---|---|
| `CRYPTPROTECT_LOCAL_MACHINE` | 0x04 | Encrypt with machine key (any user on this machine can decrypt) |
| `CRYPTPROTECT_UI_FORBIDDEN` | 0x01 | Never show UI prompts |
| `CRYPTPROTECT_AUDIT` | 0x10 | Generate audit event on protect/unprotect |
| `CRYPTPROTECT_VERIFY_PROTECTION` | 0x40 | Verify protection level (unprotect only) |

### Scope behavior

- **Default (no flags)**: Encrypted with user's master key. Only the same user account on the same machine can decrypt. Tied to the user's password — if an admin resets the password (not the user changing it), old DPAPI blobs become unrecoverable without the DPAPI backup key from AD.
- **`CRYPTPROTECT_LOCAL_MACHINE`**: Any user/process on the machine can decrypt. Useful for services that run as different accounts.

**Gotcha**: DPAPI master keys are cached in `lsass.exe` memory. Tools like Mimikatz can dump them. DPAPI is secure against offline attacks if the user's password is strong, but not against a compromised SYSTEM-level attacker.

**Gotcha**: If entropy is used during encryption, the exact same entropy bytes must be provided during decryption. There is no error telling you the entropy was wrong — you just get `ERROR_INVALID_DATA`.

**Gotcha**: The encrypted blob is not portable between machines (unless CRYPTPROTECT_LOCAL_MACHINE is used with matching machine keys, which doesn't work either). Use roaming profiles + DPAPI backup keys for cross-machine scenarios.

### Common DPAPI targets for security research

| Path / Location | What's stored |
|---|---|
| `%APPDATA%\Microsoft\Credentials\*` | Windows Credential Manager vaults |
| `%APPDATA%\Microsoft\Protect\<SID>\*` | DPAPI master keys |
| `%LOCALAPPDATA%\Google\Chrome\User Data\Default\Login Data` | Chrome passwords (DPAPI-encrypted) |
| `%LOCALAPPDATA%\Microsoft\Edge\User Data\Default\Login Data` | Edge passwords |
| Registry `HKCU\Software\Microsoft\Internet Explorer\IntelliForms\Storage2` | IE saved passwords |

---

## Base64 Encoding/Decoding

Header: `<wincrypt.h>`
Link: `crypt32.lib`

```c
#include <wincrypt.h>
#pragma comment(lib, "crypt32.lib")

// Encode binary to base64
DWORD b64Len = 0;
CryptBinaryToStringA(data, dataLen, CRYPT_STRING_BASE64 | CRYPT_STRING_NOCRLF,
    NULL, &b64Len);
char *b64 = (char *)malloc(b64Len);
CryptBinaryToStringA(data, dataLen, CRYPT_STRING_BASE64 | CRYPT_STRING_NOCRLF,
    b64, &b64Len);
printf("Base64: %s\n", b64);

// Decode base64 to binary
DWORD binLen = 0;
CryptStringToBinaryA(b64, 0, CRYPT_STRING_BASE64, NULL, &binLen, NULL, NULL);
BYTE *bin = (BYTE *)malloc(binLen);
CryptStringToBinaryA(b64, 0, CRYPT_STRING_BASE64, bin, &binLen, NULL, NULL);

free(b64);
free(bin);
```

Format flags:
| Flag | Output format |
|---|---|
| `CRYPT_STRING_BASE64` | Standard base64 with line breaks |
| `CRYPT_STRING_BASE64 \| CRYPT_STRING_NOCRLF` | Base64 without line breaks |
| `CRYPT_STRING_HEX` | Hex dump with spaces and ASCII |
| `CRYPT_STRING_HEXRAW` | Raw hex without spaces (Win7+) |
| `CRYPT_STRING_BASE64HEADER` | PEM format (`-----BEGIN CERTIFICATE-----`...) |
| `CRYPT_STRING_HEXADDR` | Hex with address column |

**Gotcha**: `CRYPT_STRING_NOCRLF` is not available on XP. Only matters if you care about ancient targets.

---

## Full Working Examples

### SHA-256 Hash a File

```c
#include <windows.h>
#include <bcrypt.h>
#include <stdio.h>
#pragma comment(lib, "bcrypt.lib")

int sha256_file(const char *path) {
    HANDLE hFile = CreateFileA(path, GENERIC_READ, FILE_SHARE_READ, NULL,
        OPEN_EXISTING, FILE_ATTRIBUTE_NORMAL, NULL);
    if (hFile == INVALID_HANDLE_VALUE) {
        fprintf(stderr, "Cannot open %s: %lu\n", path, GetLastError());
        return 1;
    }

    BCRYPT_ALG_HANDLE hAlg;
    BCRYPT_HASH_HANDLE hHash;
    DWORD hashObjSize, cbResult;

    BCryptOpenAlgorithmProvider(&hAlg, BCRYPT_SHA256_ALGORITHM, NULL, 0);
    BCryptGetProperty(hAlg, BCRYPT_OBJECT_LENGTH, (PBYTE)&hashObjSize,
        sizeof(hashObjSize), &cbResult, 0);

    PBYTE hashObj = (PBYTE)malloc(hashObjSize);
    BCryptCreateHash(hAlg, &hHash, hashObj, hashObjSize, NULL, 0, 0);

    BYTE buf[65536];
    DWORD bytesRead;
    while (ReadFile(hFile, buf, sizeof(buf), &bytesRead, NULL) && bytesRead > 0) {
        BCryptHashData(hHash, buf, bytesRead, 0);
    }

    BYTE hash[32];
    BCryptFinishHash(hHash, hash, sizeof(hash), 0);

    for (int i = 0; i < 32; i++) printf("%02x", hash[i]);
    printf("  %s\n", path);

    BCryptDestroyHash(hHash);
    free(hashObj);
    BCryptCloseAlgorithmProvider(hAlg, 0);
    CloseHandle(hFile);
    return 0;
}

int main(int argc, char *argv[]) {
    if (argc < 2) {
        fprintf(stderr, "Usage: %s <file>\n", argv[0]);
        return 1;
    }
    return sha256_file(argv[1]);
}
```

### AES-256-CBC Encrypt/Decrypt (Complete Program)

```c
#include <windows.h>
#include <bcrypt.h>
#include <stdio.h>
#pragma comment(lib, "bcrypt.lib")

#define AES_KEY_SIZE 32
#define AES_IV_SIZE  16

static void print_hex(const char *label, const BYTE *data, ULONG len) {
    printf("%s (%lu bytes): ", label, len);
    for (ULONG i = 0; i < len && i < 64; i++) printf("%02x", data[i]);
    if (len > 64) printf("...");
    printf("\n");
}

int main(void) {
    BCRYPT_ALG_HANDLE hAlg = NULL;
    BCRYPT_KEY_HANDLE hKey = NULL;
    NTSTATUS status;
    DWORD keyObjSize, cbResult;

    // Generate random key and IV
    BYTE key[AES_KEY_SIZE], iv[AES_IV_SIZE], ivCopy[AES_IV_SIZE];
    BCryptGenRandom(NULL, key, sizeof(key), BCRYPT_USE_SYSTEM_PREFERRED_RNG);
    BCryptGenRandom(NULL, iv, sizeof(iv), BCRYPT_USE_SYSTEM_PREFERRED_RNG);

    print_hex("Key", key, sizeof(key));
    print_hex("IV ", iv, sizeof(iv));

    // Setup
    BCryptOpenAlgorithmProvider(&hAlg, BCRYPT_AES_ALGORITHM, NULL, 0);
    BCryptSetProperty(hAlg, BCRYPT_CHAINING_MODE,
        (PUCHAR)BCRYPT_CHAIN_MODE_CBC, sizeof(BCRYPT_CHAIN_MODE_CBC), 0);
    BCryptGetProperty(hAlg, BCRYPT_OBJECT_LENGTH, (PBYTE)&keyObjSize,
        sizeof(keyObjSize), &cbResult, 0);

    PBYTE keyObj = (PBYTE)malloc(keyObjSize);
    BCryptGenerateSymmetricKey(hAlg, &hKey, keyObj, keyObjSize,
        key, sizeof(key), 0);

    // Plaintext
    const char *message = "Secret message for AES-256-CBC encryption test.";
    ULONG ptLen = (ULONG)strlen(message);
    printf("Plaintext: \"%s\" (%lu bytes)\n\n", message, ptLen);

    // Encrypt
    memcpy(ivCopy, iv, AES_IV_SIZE);
    ULONG ctLen = 0;
    BCryptEncrypt(hKey, (PUCHAR)message, ptLen, NULL,
        ivCopy, AES_IV_SIZE, NULL, 0, &ctLen, BCRYPT_BLOCK_PADDING);

    PBYTE ciphertext = (PBYTE)malloc(ctLen);
    memcpy(ivCopy, iv, AES_IV_SIZE);
    status = BCryptEncrypt(hKey, (PUCHAR)message, ptLen, NULL,
        ivCopy, AES_IV_SIZE, ciphertext, ctLen, &ctLen, BCRYPT_BLOCK_PADDING);

    if (!BCRYPT_SUCCESS(status)) {
        fprintf(stderr, "Encrypt failed: 0x%08lX\n", status);
        goto cleanup;
    }
    print_hex("Ciphertext", ciphertext, ctLen);

    // Decrypt — need a fresh key handle (CBC state is consumed)
    BCRYPT_KEY_HANDLE hKey2;
    BCryptGenerateSymmetricKey(hAlg, &hKey2, NULL, 0, key, sizeof(key), 0);

    memcpy(ivCopy, iv, AES_IV_SIZE);
    ULONG ptOutLen = 0;
    BCryptDecrypt(hKey2, ciphertext, ctLen, NULL,
        ivCopy, AES_IV_SIZE, NULL, 0, &ptOutLen, BCRYPT_BLOCK_PADDING);

    PBYTE plainOut = (PBYTE)malloc(ptOutLen + 1);
    memcpy(ivCopy, iv, AES_IV_SIZE);
    status = BCryptDecrypt(hKey2, ciphertext, ctLen, NULL,
        ivCopy, AES_IV_SIZE, plainOut, ptOutLen, &ptOutLen, BCRYPT_BLOCK_PADDING);

    if (!BCRYPT_SUCCESS(status)) {
        fprintf(stderr, "Decrypt failed: 0x%08lX\n", status);
    } else {
        plainOut[ptOutLen] = '\0';
        printf("Decrypted: \"%s\" (%lu bytes)\n", plainOut, ptOutLen);
    }

    BCryptDestroyKey(hKey2);
    free(plainOut);

cleanup:
    free(ciphertext);
    if (hKey) BCryptDestroyKey(hKey);
    free(keyObj);
    if (hAlg) BCryptCloseAlgorithmProvider(hAlg, 0);
    return BCRYPT_SUCCESS(status) ? 0 : 1;
}
```

### Generate Random Key and Write to File

```c
#include <windows.h>
#include <bcrypt.h>
#include <wincrypt.h>  // for CryptBinaryToStringA
#include <stdio.h>
#pragma comment(lib, "bcrypt.lib")
#pragma comment(lib, "crypt32.lib")

int main(void) {
    BYTE key[32];  // 256-bit key
    BCryptGenRandom(NULL, key, sizeof(key), BCRYPT_USE_SYSTEM_PREFERRED_RNG);

    // Hex output
    printf("Key (hex): ");
    for (int i = 0; i < 32; i++) printf("%02x", key[i]);
    printf("\n");

    // Base64 output
    DWORD b64Len = 0;
    CryptBinaryToStringA(key, sizeof(key),
        CRYPT_STRING_BASE64 | CRYPT_STRING_NOCRLF, NULL, &b64Len);
    char *b64 = (char *)malloc(b64Len);
    CryptBinaryToStringA(key, sizeof(key),
        CRYPT_STRING_BASE64 | CRYPT_STRING_NOCRLF, b64, &b64Len);
    printf("Key (b64): %s\n", b64);

    // Write raw key to file
    HANDLE hFile = CreateFileA("key.bin", GENERIC_WRITE, 0, NULL,
        CREATE_ALWAYS, FILE_ATTRIBUTE_NORMAL, NULL);
    if (hFile != INVALID_HANDLE_VALUE) {
        DWORD written;
        WriteFile(hFile, key, sizeof(key), &written, NULL);
        CloseHandle(hFile);
        printf("Written to key.bin\n");
    }

    // Zero key material from memory
    SecureZeroMemory(key, sizeof(key));
    SecureZeroMemory(b64, b64Len);
    free(b64);
    return 0;
}
```

**Gotcha**: Always `SecureZeroMemory` key material. Regular `memset` can be optimized away by the compiler if the buffer isn't read afterward. `SecureZeroMemory` is a volatile write that the compiler cannot elide. In C11+, `memset_s` is the portable equivalent.

---

## NTSTATUS Error Codes (Common BCrypt errors)

| Code | Name | Meaning |
|---|---|---|
| `0x00000000` | `STATUS_SUCCESS` | OK |
| `0xC0000003` | `STATUS_INVALID_INFO_CLASS` | Bad info class |
| `0xC000000D` | `STATUS_INVALID_PARAMETER` | Bad parameter |
| `0xC0000008` | `STATUS_INVALID_HANDLE` | Bad handle |
| `0xC0000225` | `STATUS_NOT_FOUND` | Algorithm/property not found |
| `0xC0000023` | `STATUS_BUFFER_TOO_SMALL` | Buffer too small |
| `0xC000A002` | `STATUS_AUTH_TAG_MISMATCH` | GCM/CCM tag verification failed |
| `0xC0000017` | `STATUS_NO_MEMORY` | Allocation failed |

Check with `BCRYPT_SUCCESS(status)` macro or `NT_SUCCESS(status)`.
