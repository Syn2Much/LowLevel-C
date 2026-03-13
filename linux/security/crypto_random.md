# Linux Cryptographic Operations — C Reference

## Random Number Generation

### /dev/urandom vs /dev/random

Use `/dev/urandom`. Always. The distinction is historical baggage.

- `/dev/urandom` — non-blocking, uses the same CSPRNG as `/dev/random` on modern kernels (5.6+). Will never block after initial seeding.
- `/dev/random` — blocks until "sufficient entropy" on older kernels. On 5.6+, it behaves like urandom after initial seeding, but may still block on boot.

The only time `/dev/random` matters: very early boot on headless VMs before the CSPRNG is seeded.

### Reading /dev/urandom

```c
#include <fcntl.h>
#include <unistd.h>

void get_random_bytes(void *buf, size_t len) {
    int fd = open("/dev/urandom", O_RDONLY);
    if (fd < 0) _exit(1);

    size_t total = 0;
    while (total < len) {
        ssize_t n = read(fd, (char *)buf + total, len - total);
        if (n <= 0) _exit(1);
        total += n;
    }
    close(fd);
}
```

### getrandom() Syscall

```c
#include <sys/random.h>

ssize_t getrandom(void *buf, size_t buflen, unsigned int flags);
// flags:
//   0              — like /dev/urandom, blocks only until CSPRNG is seeded
//   GRND_RANDOM    — like /dev/random (may block on old kernels)
//   GRND_NONBLOCK  — return -1 with EAGAIN instead of blocking
//   GRND_INSECURE  — never block, even before seeding (Linux 5.6+)

// buflen capped at 256 bytes per call for guaranteed atomic read
// Larger reads may return partial results (like read())
```

Preferred method — no file descriptors needed:

```c
unsigned char key[32];
if (getrandom(key, sizeof(key), 0) != sizeof(key)) {
    perror("getrandom");
    _exit(1);
}
```

### arc4random (glibc 2.36+)

```c
#include <stdlib.h>

uint32_t arc4random(void);                           // random 32-bit value
void arc4random_buf(void *buf, size_t n);            // fill buffer, never fails
uint32_t arc4random_uniform(uint32_t upper_bound);   // [0, upper_bound), no bias
```

`arc4random_buf` is the simplest — no error checking needed, no file descriptors, no short reads. Uses getrandom() internally.

---

## OpenSSL libcrypto

Link with `-lcrypto`. Headers in `<openssl/*.h>`.

### Message Digests (Hashing)

```c
#include <openssl/evp.h>

// One-shot hash
void sha256(const void *data, size_t len, unsigned char *out) {
    EVP_MD_CTX *ctx = EVP_MD_CTX_new();
    EVP_DigestInit_ex(ctx, EVP_sha256(), NULL);
    EVP_DigestUpdate(ctx, data, len);

    unsigned int md_len;
    EVP_DigestFinal_ex(ctx, out, &md_len);  // out must be >= 32 bytes
    EVP_MD_CTX_free(ctx);
}

// Streaming hash
EVP_MD_CTX *ctx = EVP_MD_CTX_new();
EVP_DigestInit_ex(ctx, EVP_sha256(), NULL);
EVP_DigestUpdate(ctx, chunk1, len1);
EVP_DigestUpdate(ctx, chunk2, len2);
// ... feed as many chunks as needed
unsigned char hash[EVP_MAX_MD_SIZE];
unsigned int hash_len;
EVP_DigestFinal_ex(ctx, hash, &hash_len);
EVP_MD_CTX_free(ctx);
```

Available digest algorithms:
- `EVP_md5()` — MD5, 16 bytes. Broken. Only for legacy/compatibility.
- `EVP_sha1()` — SHA-1, 20 bytes. Collision attacks exist. Avoid for security.
- `EVP_sha256()` — SHA-256, 32 bytes. Standard choice.
- `EVP_sha384()` — SHA-384, 48 bytes.
- `EVP_sha512()` — SHA-512, 64 bytes.
- `EVP_sha3_256()` — SHA3-256, 32 bytes.
- `EVP_blake2b512()` — BLAKE2b, 64 bytes.
- `EVP_blake2s256()` — BLAKE2s, 32 bytes.

### Symmetric Encryption — EVP_Cipher

```c
#include <openssl/evp.h>

// General pattern
EVP_CIPHER_CTX *ctx = EVP_CIPHER_CTX_new();

// Encrypt
EVP_EncryptInit_ex(ctx, EVP_aes_256_cbc(), NULL, key, iv);
// Optional: EVP_CIPHER_CTX_set_padding(ctx, 0); // disable PKCS#7 padding
int outlen;
EVP_EncryptUpdate(ctx, ciphertext, &outlen, plaintext, plaintext_len);
int total = outlen;
EVP_EncryptFinal_ex(ctx, ciphertext + total, &outlen);
total += outlen;

// Decrypt
EVP_DecryptInit_ex(ctx, EVP_aes_256_cbc(), NULL, key, iv);
EVP_DecryptUpdate(ctx, plaintext, &outlen, ciphertext, ciphertext_len);
int ptotal = outlen;
EVP_DecryptFinal_ex(ctx, plaintext + ptotal, &outlen);  // checks padding
ptotal += outlen;

EVP_CIPHER_CTX_free(ctx);
```

Available ciphers:
- `EVP_aes_256_cbc()` — AES-256-CBC (needs separate HMAC for integrity)
- `EVP_aes_256_gcm()` — AES-256-GCM (AEAD, preferred)
- `EVP_aes_128_gcm()` — AES-128-GCM
- `EVP_chacha20_poly1305()` — ChaCha20-Poly1305 (AEAD, fast without AES-NI)
- `EVP_aes_256_ctr()` — AES-256-CTR (stream cipher mode)

### AES-256-GCM — Full Example

```c
#include <openssl/evp.h>
#include <openssl/rand.h>
#include <string.h>

#define AES_GCM_KEY_SIZE 32
#define AES_GCM_IV_SIZE  12
#define AES_GCM_TAG_SIZE 16

// Returns ciphertext length, or -1 on error
// Output: iv (12) || ciphertext || tag (16)
int aes_gcm_encrypt(const unsigned char *key,
                    const unsigned char *plaintext, int plaintext_len,
                    const unsigned char *aad, int aad_len,
                    unsigned char *output) {
    unsigned char iv[AES_GCM_IV_SIZE];
    RAND_bytes(iv, sizeof(iv));
    memcpy(output, iv, AES_GCM_IV_SIZE);

    EVP_CIPHER_CTX *ctx = EVP_CIPHER_CTX_new();
    EVP_EncryptInit_ex(ctx, EVP_aes_256_gcm(), NULL, NULL, NULL);

    // Set IV length (default is 12, but explicit is good practice)
    EVP_CIPHER_CTX_ctrl(ctx, EVP_CTRL_GCM_SET_IVLEN, AES_GCM_IV_SIZE, NULL);
    EVP_EncryptInit_ex(ctx, NULL, NULL, key, iv);

    // Add AAD (additional authenticated data) — not encrypted, but authenticated
    int len;
    if (aad && aad_len > 0) {
        EVP_EncryptUpdate(ctx, NULL, &len, aad, aad_len);
    }

    // Encrypt plaintext
    int ciphertext_len;
    EVP_EncryptUpdate(ctx, output + AES_GCM_IV_SIZE, &ciphertext_len,
                      plaintext, plaintext_len);

    // Finalize (no additional output for GCM)
    EVP_EncryptFinal_ex(ctx, output + AES_GCM_IV_SIZE + ciphertext_len, &len);
    ciphertext_len += len;

    // Get authentication tag
    EVP_CIPHER_CTX_ctrl(ctx, EVP_CTRL_GCM_GET_TAG, AES_GCM_TAG_SIZE,
                        output + AES_GCM_IV_SIZE + ciphertext_len);

    EVP_CIPHER_CTX_free(ctx);
    return AES_GCM_IV_SIZE + ciphertext_len + AES_GCM_TAG_SIZE;
}

// Returns plaintext length, or -1 on error (authentication failure)
int aes_gcm_decrypt(const unsigned char *key,
                    const unsigned char *input, int input_len,
                    const unsigned char *aad, int aad_len,
                    unsigned char *plaintext) {
    if (input_len < AES_GCM_IV_SIZE + AES_GCM_TAG_SIZE)
        return -1;

    const unsigned char *iv = input;
    const unsigned char *ciphertext = input + AES_GCM_IV_SIZE;
    int ciphertext_len = input_len - AES_GCM_IV_SIZE - AES_GCM_TAG_SIZE;
    const unsigned char *tag = input + input_len - AES_GCM_TAG_SIZE;

    EVP_CIPHER_CTX *ctx = EVP_CIPHER_CTX_new();
    EVP_DecryptInit_ex(ctx, EVP_aes_256_gcm(), NULL, NULL, NULL);
    EVP_CIPHER_CTX_ctrl(ctx, EVP_CTRL_GCM_SET_IVLEN, AES_GCM_IV_SIZE, NULL);
    EVP_DecryptInit_ex(ctx, NULL, NULL, key, iv);

    int len;
    if (aad && aad_len > 0) {
        EVP_DecryptUpdate(ctx, NULL, &len, aad, aad_len);
    }

    int plaintext_len;
    EVP_DecryptUpdate(ctx, plaintext, &plaintext_len, ciphertext, ciphertext_len);

    // Set expected tag before finalizing
    EVP_CIPHER_CTX_ctrl(ctx, EVP_CTRL_GCM_SET_TAG, AES_GCM_TAG_SIZE,
                        (void *)tag);

    // EVP_DecryptFinal_ex returns 0 if tag verification fails
    int ret = EVP_DecryptFinal_ex(ctx, plaintext + plaintext_len, &len);
    EVP_CIPHER_CTX_free(ctx);

    if (ret <= 0)
        return -1;  // authentication failed — ciphertext tampered

    return plaintext_len + len;
}
```

### HMAC

```c
#include <openssl/hmac.h>

// One-shot HMAC
unsigned char hmac_out[32];
unsigned int hmac_len;
HMAC(EVP_sha256(), key, key_len, data, data_len, hmac_out, &hmac_len);
```

Full HMAC-SHA256 example:

```c
#include <openssl/hmac.h>
#include <openssl/evp.h>
#include <stdio.h>
#include <string.h>

void hmac_sha256(const void *key, size_t key_len,
                 const void *data, size_t data_len,
                 unsigned char *out) {
    unsigned int len = 32;
    HMAC(EVP_sha256(), key, key_len, data, data_len, out, &len);
}

// Streaming HMAC with EVP_MAC (OpenSSL 3.0+)
void hmac_sha256_streaming(const void *key, size_t key_len,
                           const void *data1, size_t len1,
                           const void *data2, size_t len2,
                           unsigned char *out, size_t *out_len) {
    EVP_MAC *mac = EVP_MAC_fetch(NULL, "HMAC", NULL);
    EVP_MAC_CTX *ctx = EVP_MAC_CTX_new(mac);

    OSSL_PARAM params[] = {
        OSSL_PARAM_construct_utf8_string("digest", "SHA256", 0),
        OSSL_PARAM_construct_end()
    };

    EVP_MAC_init(ctx, key, key_len, params);
    EVP_MAC_update(ctx, data1, len1);
    EVP_MAC_update(ctx, data2, len2);
    EVP_MAC_final(ctx, out, out_len, 32);

    EVP_MAC_CTX_free(ctx);
    EVP_MAC_free(mac);
}

// Verify HMAC in constant time
int hmac_verify(const unsigned char *expected, const unsigned char *computed,
                size_t len) {
    return CRYPTO_memcmp(expected, computed, len) == 0;
}
```

### RSA Key Generation, Sign/Verify, Encrypt/Decrypt

```c
#include <openssl/evp.h>
#include <openssl/rsa.h>
#include <openssl/pem.h>

// Key generation (OpenSSL 3.0+ style)
EVP_PKEY *rsa_keygen(int bits) {
    EVP_PKEY_CTX *ctx = EVP_PKEY_CTX_new_id(EVP_PKEY_RSA, NULL);
    EVP_PKEY_keygen_init(ctx);
    EVP_PKEY_CTX_set_rsa_keygen_bits(ctx, bits);  // 2048, 4096

    EVP_PKEY *key = NULL;
    EVP_PKEY_keygen(ctx, &key);
    EVP_PKEY_CTX_free(ctx);
    return key;
}

// Sign (RSA-PSS with SHA-256)
size_t rsa_sign(EVP_PKEY *key, const unsigned char *msg, size_t msg_len,
                unsigned char *sig) {
    EVP_MD_CTX *ctx = EVP_MD_CTX_new();
    EVP_DigestSignInit(ctx, NULL, EVP_sha256(), NULL, key);

    size_t sig_len;
    EVP_DigestSign(ctx, NULL, &sig_len, msg, msg_len);  // get required length
    EVP_DigestSign(ctx, sig, &sig_len, msg, msg_len);   // actual sign

    EVP_MD_CTX_free(ctx);
    return sig_len;
}

// Verify
int rsa_verify(EVP_PKEY *key, const unsigned char *msg, size_t msg_len,
               const unsigned char *sig, size_t sig_len) {
    EVP_MD_CTX *ctx = EVP_MD_CTX_new();
    EVP_DigestVerifyInit(ctx, NULL, EVP_sha256(), NULL, key);
    int ret = EVP_DigestVerify(ctx, sig, sig_len, msg, msg_len);
    EVP_MD_CTX_free(ctx);
    return ret == 1;  // 1 = valid, 0 = invalid, negative = error
}

// Encrypt (RSA-OAEP with SHA-256)
size_t rsa_encrypt(EVP_PKEY *pub_key, const unsigned char *in, size_t in_len,
                   unsigned char *out) {
    EVP_PKEY_CTX *ctx = EVP_PKEY_CTX_new(pub_key, NULL);
    EVP_PKEY_encrypt_init(ctx);
    EVP_PKEY_CTX_set_rsa_padding(ctx, RSA_PKCS1_OAEP_PADDING);
    EVP_PKEY_CTX_set_rsa_oaep_md(ctx, EVP_sha256());

    size_t out_len;
    EVP_PKEY_encrypt(ctx, NULL, &out_len, in, in_len);
    EVP_PKEY_encrypt(ctx, out, &out_len, in, in_len);

    EVP_PKEY_CTX_free(ctx);
    return out_len;
}

// PEM I/O
void write_private_key(EVP_PKEY *key, const char *path) {
    FILE *f = fopen(path, "w");
    PEM_write_PrivateKey(f, key, NULL, NULL, 0, NULL, NULL);
    fclose(f);
}

EVP_PKEY *read_private_key(const char *path) {
    FILE *f = fopen(path, "r");
    EVP_PKEY *key = PEM_read_PrivateKey(f, NULL, NULL, NULL);
    fclose(f);
    return key;
}
```

### ECDH Key Agreement

```c
#include <openssl/evp.h>
#include <openssl/ec.h>

// Generate EC key pair (P-256 / X25519)
EVP_PKEY *ec_keygen(void) {
    EVP_PKEY_CTX *ctx = EVP_PKEY_CTX_new_id(EVP_PKEY_X25519, NULL);
    EVP_PKEY_keygen_init(ctx);
    EVP_PKEY *key = NULL;
    EVP_PKEY_keygen(ctx, &key);
    EVP_PKEY_CTX_free(ctx);
    return key;
}

// Derive shared secret (ECDH)
size_t ecdh_derive(EVP_PKEY *my_key, EVP_PKEY *peer_pub,
                   unsigned char *secret) {
    EVP_PKEY_CTX *ctx = EVP_PKEY_CTX_new(my_key, NULL);
    EVP_PKEY_derive_init(ctx);
    EVP_PKEY_derive_set_peer(ctx, peer_pub);

    size_t secret_len;
    EVP_PKEY_derive(ctx, NULL, &secret_len);
    EVP_PKEY_derive(ctx, secret, &secret_len);

    EVP_PKEY_CTX_free(ctx);
    return secret_len;
    // For X25519: always 32 bytes
    // IMPORTANT: run through HKDF before using as encryption key
}
```

### ECDSA Sign/Verify

```c
EVP_PKEY *ecdsa_keygen(void) {
    EVP_PKEY_CTX *ctx = EVP_PKEY_CTX_new_id(EVP_PKEY_EC, NULL);
    EVP_PKEY_keygen_init(ctx);
    EVP_PKEY_CTX_set_ec_paramgen_curve_nid(ctx, NID_X9_62_prime256v1);  // P-256

    EVP_PKEY *key = NULL;
    EVP_PKEY_keygen(ctx, &key);
    EVP_PKEY_CTX_free(ctx);
    return key;
}

// Sign/verify use same EVP_DigestSign/Verify API as RSA
```

### Key Derivation Functions

```c
#include <openssl/kdf.h>
#include <openssl/evp.h>

// PBKDF2 — password-based key derivation
int pbkdf2(const char *pass, size_t pass_len,
           const unsigned char *salt, size_t salt_len,
           int iterations, unsigned char *key, size_t key_len) {
    return PKCS5_PBKDF2_HMAC(pass, pass_len, salt, salt_len,
                             iterations, EVP_sha256(), key_len, key);
    // iterations: at least 600000 for SHA-256 (OWASP 2023)
}

// HKDF — extract-then-expand (OpenSSL 3.0+)
void hkdf(const unsigned char *ikm, size_t ikm_len,
          const unsigned char *salt, size_t salt_len,
          const unsigned char *info, size_t info_len,
          unsigned char *okm, size_t okm_len) {
    EVP_KDF *kdf = EVP_KDF_fetch(NULL, "HKDF", NULL);
    EVP_KDF_CTX *ctx = EVP_KDF_CTX_new(kdf);

    OSSL_PARAM params[] = {
        OSSL_PARAM_construct_utf8_string("digest", "SHA256", 0),
        OSSL_PARAM_construct_octet_string("key", (void *)ikm, ikm_len),
        OSSL_PARAM_construct_octet_string("salt", (void *)salt, salt_len),
        OSSL_PARAM_construct_octet_string("info", (void *)info, info_len),
        OSSL_PARAM_construct_end()
    };

    EVP_KDF_derive(ctx, okm, okm_len, params);
    EVP_KDF_CTX_free(ctx);
    EVP_KDF_free(kdf);
}

// scrypt (OpenSSL 3.0+)
void scrypt_derive(const char *pass, size_t pass_len,
                   const unsigned char *salt, size_t salt_len,
                   unsigned char *key, size_t key_len) {
    EVP_KDF *kdf = EVP_KDF_fetch(NULL, "SCRYPT", NULL);
    EVP_KDF_CTX *ctx = EVP_KDF_CTX_new(kdf);

    uint64_t n = 1 << 15;  // CPU/memory cost
    uint32_t r = 8, p = 1;

    OSSL_PARAM params[] = {
        OSSL_PARAM_construct_octet_string("pass", (void *)pass, pass_len),
        OSSL_PARAM_construct_octet_string("salt", (void *)salt, salt_len),
        OSSL_PARAM_construct_uint64("n", &n),
        OSSL_PARAM_construct_uint32("r", &r),
        OSSL_PARAM_construct_uint32("p", &p),
        OSSL_PARAM_construct_end()
    };

    EVP_KDF_derive(ctx, key, key_len, params);
    EVP_KDF_CTX_free(ctx);
    EVP_KDF_free(kdf);
}
```

### Base64

```c
#include <openssl/evp.h>

// Encode (one-shot, no newlines)
int b64_encode(const unsigned char *in, int in_len, char *out) {
    return EVP_EncodeBlock((unsigned char *)out, in, in_len);
    // Returns length of base64 string (null-terminated)
    // Output size: ((in_len + 2) / 3) * 4 + 1
}

// Decode
int b64_decode(const char *in, int in_len, unsigned char *out) {
    return EVP_DecodeBlock(out, (const unsigned char *)in, in_len);
    // Returns decoded length (may include up to 2 padding bytes)
    // Actual length: subtract number of '=' padding chars from input
}
```

---

## libsodium

Link with `-lsodium`. Always call `sodium_init()` first.

```c
#include <sodium.h>

// Must be called once before any other function
if (sodium_init() < 0) _exit(1);
```

### Random

```c
// Fill buffer with random bytes
unsigned char buf[32];
randombytes_buf(buf, sizeof(buf));

// Random 32-bit value
uint32_t val = randombytes_random();

// Uniform random in [0, upper_bound)
uint32_t val = randombytes_uniform(100);
```

### crypto_secretbox — Symmetric Authenticated Encryption

XSalsa20-Poly1305. Simple secret-key encryption.

```c
// Key: crypto_secretbox_KEYBYTES (32)
// Nonce: crypto_secretbox_NONCEBYTES (24)
// MAC overhead: crypto_secretbox_MACBYTES (16)

unsigned char key[crypto_secretbox_KEYBYTES];
unsigned char nonce[crypto_secretbox_NONCEBYTES];
crypto_secretbox_keygen(key);
randombytes_buf(nonce, sizeof(nonce));

unsigned char plaintext[] = "secret data";
size_t plen = sizeof(plaintext);
size_t clen = plen + crypto_secretbox_MACBYTES;
unsigned char *ciphertext = malloc(clen);

// Encrypt
crypto_secretbox_easy(ciphertext, plaintext, plen, nonce, key);

// Decrypt
unsigned char *decrypted = malloc(plen);
if (crypto_secretbox_open_easy(decrypted, ciphertext, clen, nonce, key) != 0) {
    // Authentication failed — tampered or wrong key
}
```

### crypto_aead_chacha20poly1305_ietf — AEAD

ChaCha20-Poly1305 (IETF variant, RFC 8439). Supports additional authenticated data.

```c
#define KEY_LEN crypto_aead_chacha20poly1305_ietf_KEYBYTES    // 32
#define NONCE_LEN crypto_aead_chacha20poly1305_ietf_NPUBBYTES // 12
#define TAG_LEN crypto_aead_chacha20poly1305_ietf_ABYTES      // 16

unsigned char key[KEY_LEN], nonce[NONCE_LEN];
crypto_aead_chacha20poly1305_ietf_keygen(key);
randombytes_buf(nonce, NONCE_LEN);

unsigned char plaintext[] = "payload";
unsigned char aad[] = "header";
unsigned long long clen;

unsigned char ciphertext[sizeof(plaintext) + TAG_LEN];

crypto_aead_chacha20poly1305_ietf_encrypt(
    ciphertext, &clen,
    plaintext, sizeof(plaintext),
    aad, sizeof(aad),
    NULL,  // nsec (unused, always NULL)
    nonce, key);

// Decrypt
unsigned char decrypted[sizeof(plaintext)];
unsigned long long dlen;

if (crypto_aead_chacha20poly1305_ietf_encrypt(
        decrypted, &dlen,
        NULL,  // nsec
        ciphertext, clen,
        aad, sizeof(aad),
        nonce, key) != 0) {
    // Verification failed
}
```

### crypto_box — Public-Key Authenticated Encryption

X25519 key exchange + XSalsa20-Poly1305 encryption.

```c
// Generate key pairs for sender and recipient
unsigned char sender_pk[crypto_box_PUBLICKEYBYTES];   // 32
unsigned char sender_sk[crypto_box_SECRETKEYBYTES];   // 32
unsigned char recip_pk[crypto_box_PUBLICKEYBYTES];
unsigned char recip_sk[crypto_box_SECRETKEYBYTES];

crypto_box_keypair(sender_pk, sender_sk);
crypto_box_keypair(recip_pk, recip_sk);

unsigned char nonce[crypto_box_NONCEBYTES];  // 24
randombytes_buf(nonce, sizeof(nonce));

unsigned char msg[] = "hello";
size_t mlen = sizeof(msg);
size_t clen = mlen + crypto_box_MACBYTES;  // 16 byte MAC
unsigned char *ciphertext = malloc(clen);

// Encrypt (sender -> recipient)
crypto_box_easy(ciphertext, msg, mlen, nonce, recip_pk, sender_sk);

// Decrypt (recipient)
unsigned char *decrypted = malloc(mlen);
if (crypto_box_open_easy(decrypted, ciphertext, clen, nonce,
                         sender_pk, recip_sk) != 0) {
    // Authentication failed
}

// Precompute shared key for multiple messages
unsigned char shared_key[crypto_box_BEFORENMBYTES];
crypto_box_beforenm(shared_key, recip_pk, sender_sk);
crypto_box_easy_afternm(ciphertext, msg, mlen, nonce, shared_key);
```

### crypto_sign — Ed25519 Signatures

```c
unsigned char pk[crypto_sign_PUBLICKEYBYTES];   // 32
unsigned char sk[crypto_sign_SECRETKEYBYTES];   // 64 (includes pk)
crypto_sign_keypair(pk, sk);

unsigned char msg[] = "sign this";
size_t mlen = sizeof(msg);

// Detached signature (most common)
unsigned char sig[crypto_sign_BYTES];  // 64
crypto_sign_detached(sig, NULL, msg, mlen, sk);

if (crypto_sign_verify_detached(sig, msg, mlen, pk) != 0) {
    // Invalid signature
}

// Combined mode (signature prepended to message)
unsigned char *signed_msg = malloc(mlen + crypto_sign_BYTES);
unsigned long long signed_len;
crypto_sign(signed_msg, &signed_len, msg, mlen, sk);

unsigned char *opened = malloc(mlen);
unsigned long long opened_len;
if (crypto_sign_open(opened, &opened_len, signed_msg, signed_len, pk) != 0) {
    // Invalid
}
```

### crypto_generichash — BLAKE2b

```c
// One-shot (default 32-byte output)
unsigned char hash[crypto_generichash_BYTES];  // 32
crypto_generichash(hash, sizeof(hash),
                   data, data_len,
                   NULL, 0);  // no key

// Keyed hash (MAC alternative)
unsigned char key[crypto_generichash_KEYBYTES];  // 32
crypto_generichash_keygen(key);
crypto_generichash(hash, sizeof(hash),
                   data, data_len,
                   key, sizeof(key));

// Streaming
crypto_generichash_state state;
crypto_generichash_init(&state, NULL, 0, sizeof(hash));
crypto_generichash_update(&state, chunk1, len1);
crypto_generichash_update(&state, chunk2, len2);
crypto_generichash_final(&state, hash, sizeof(hash));

// Variable output length: 16 to 64 bytes
unsigned char short_hash[16];
crypto_generichash(short_hash, 16, data, data_len, NULL, 0);
```

### crypto_pwhash — Argon2id

```c
// Hash a password (for storage)
char hashed[crypto_pwhash_STRHASHBYTES];  // null-terminated string

crypto_pwhash_str(hashed, password, strlen(password),
                  crypto_pwhash_OPSLIMIT_MODERATE,     // CPU cost
                  crypto_pwhash_MEMLIMIT_MODERATE);     // RAM cost (256 MB)

// Verify
if (crypto_pwhash_str_verify(hashed, password, strlen(password)) != 0) {
    // Wrong password
}

// Derive a key from password
unsigned char key[32];
unsigned char salt[crypto_pwhash_SALTBYTES];  // 16
randombytes_buf(salt, sizeof(salt));

crypto_pwhash(key, sizeof(key), password, strlen(password), salt,
              crypto_pwhash_OPSLIMIT_MODERATE,
              crypto_pwhash_MEMLIMIT_MODERATE,
              crypto_pwhash_ALG_ARGON2ID13);
```

Cost parameters:
- `OPSLIMIT_INTERACTIVE` / `MEMLIMIT_INTERACTIVE` — fast, for login (2 ops, 64 MB)
- `OPSLIMIT_MODERATE` / `MEMLIMIT_MODERATE` — balanced (3 ops, 256 MB)
- `OPSLIMIT_SENSITIVE` / `MEMLIMIT_SENSITIVE` — high security (4 ops, 1 GB)

### Memory Wiping

```c
// Securely zero sensitive data (won't be optimized out)
sodium_memzero(key, sizeof(key));

// Allocate guarded memory (guard pages, canary, mlock)
void *secret = sodium_malloc(size);
// ... use it ...
sodium_free(secret);  // zeros and frees

// Lock/unlock memory access
sodium_mprotect_noaccess(secret);   // no read/write
sodium_mprotect_readonly(secret);   // read-only
sodium_mprotect_readwrite(secret);  // read-write
```

---

## Monocypher

No library to link — just compile `monocypher.c` alongside your code. Single header `monocypher.h`. Zero dependencies. ~2000 lines of C. Ideal for embedded or minimal-dependency projects.

```bash
cc -o mytool mytool.c monocypher.c
```

### XChaCha20-Poly1305 (AEAD)

```c
#include "monocypher.h"

uint8_t key[32], nonce[24], mac[16];
// Fill key and nonce with random bytes (use getrandom/arc4random_buf)

uint8_t plaintext[] = "secret";
uint8_t ciphertext[sizeof(plaintext)];

// Encrypt (lock)
crypto_aead_lock(ciphertext, mac, key, nonce,
                 aad, aad_len,           // additional authenticated data
                 plaintext, sizeof(plaintext));

// Decrypt (unlock)
uint8_t decrypted[sizeof(plaintext)];
if (crypto_aead_unlock(decrypted, mac, key, nonce,
                       aad, aad_len,
                       ciphertext, sizeof(ciphertext)) != 0) {
    // Authentication failed
}

// Without AAD: pass NULL, 0
crypto_aead_lock(ciphertext, mac, key, nonce, NULL, 0,
                 plaintext, sizeof(plaintext));
```

### X25519 Key Exchange

```c
uint8_t my_sk[32], my_pk[32];
uint8_t peer_sk[32], peer_pk[32];

// Generate key pairs
arc4random_buf(my_sk, 32);
crypto_x25519_public_key(my_pk, my_sk);

arc4random_buf(peer_sk, 32);
crypto_x25519_public_key(peer_pk, peer_sk);

// Derive shared secret
uint8_t shared1[32], shared2[32];
crypto_x25519(shared1, my_sk, peer_pk);
crypto_x25519(shared2, peer_sk, my_pk);
// shared1 == shared2

// IMPORTANT: hash the shared secret before using as a key
uint8_t session_key[32];
crypto_blake2b(session_key, 32, shared1, 32);
// Or use HKDF for proper domain separation
```

### Ed25519 Signatures

```c
uint8_t sk[64], pk[32];  // Note: sk is 64 bytes in Monocypher (seed + precomputed)

// Generate signing key from 32-byte seed
uint8_t seed[32];
arc4random_buf(seed, 32);
crypto_eddsa_key_pair(sk, pk, seed);

// Sign
uint8_t sig[64];
uint8_t msg[] = "authenticate this";
crypto_eddsa_sign(sig, sk, msg, sizeof(msg));

// Verify
if (crypto_eddsa_check(sig, pk, msg, sizeof(msg)) != 0) {
    // Invalid signature
}
```

### BLAKE2b

```c
// One-shot hash
uint8_t hash[64];
crypto_blake2b(hash, 64, data, data_len);

// Shorter output (e.g., 32 bytes)
uint8_t short_hash[32];
crypto_blake2b(short_hash, 32, data, data_len);

// Keyed hash (MAC)
uint8_t key[32];
uint8_t mac[32];
crypto_blake2b_keyed(mac, 32, key, 32, data, data_len);

// Streaming
crypto_blake2b_ctx ctx;
crypto_blake2b_init(&ctx, 64);
crypto_blake2b_update(&ctx, chunk1, len1);
crypto_blake2b_update(&ctx, chunk2, len2);
crypto_blake2b_final(&ctx, hash);
```

### Wiping Memory

```c
// Monocypher provides its own wipe function
crypto_wipe(key, sizeof(key));
crypto_wipe(plaintext, sizeof(plaintext));
```

---

## Compile Flags Summary

| Library | Link Flag | Headers | Notes |
|---------|-----------|---------|-------|
| OpenSSL libcrypto | `-lcrypto` | `<openssl/evp.h>` etc. | System package: `libssl-dev` |
| libsodium | `-lsodium` | `<sodium.h>` | System package: `libsodium-dev` |
| Monocypher | (none — compile `monocypher.c`) | `"monocypher.h"` | Drop files into your project |
| libcap | `-lcap` | `<sys/capability.h>` | System package: `libcap-dev` |
| libseccomp | `-lseccomp` | `<seccomp.h>` | System package: `libseccomp-dev` |

Typical build line:

```bash
# OpenSSL crypto tool
cc -O2 -Wall -o tool tool.c -lcrypto

# libsodium tool
cc -O2 -Wall -o tool tool.c -lsodium

# Monocypher tool (no library linking)
cc -O2 -Wall -o tool tool.c monocypher.c

# Everything including caps and seccomp
cc -O2 -Wall -o sandbox sandbox.c -lcap -lseccomp -lcrypto
```
