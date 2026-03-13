# TLS/SSL — OpenSSL & mbedtls — Linux C Reference

## OpenSSL Initialization

```c
#include <openssl/ssl.h>
#include <openssl/err.h>
#include <openssl/x509.h>

// Legacy (OpenSSL < 1.1.0)
SSL_library_init();
SSL_load_error_strings();
OpenSSL_add_all_algorithms();

// Modern (OpenSSL >= 1.1.0) — auto-initializes, but explicit call is fine
OPENSSL_init_ssl(OPENSSL_INIT_LOAD_SSL_STRINGS | OPENSSL_INIT_LOAD_CRYPTO_STRINGS, NULL);
// In 1.1.0+, calling SSL_library_init() still works (maps to OPENSSL_init_ssl internally)
```

---

## SSL_CTX — Context Setup

```c
// Methods
const SSL_METHOD *method;
method = TLS_client_method();   // client only, negotiates highest version
method = TLS_server_method();   // server only
method = TLS_method();          // both client and server (general)
// SSLv23_*_method() — legacy alias for TLS_*_method()

SSL_CTX *ctx = SSL_CTX_new(method);
if (!ctx) {
    ERR_print_errors_fp(stderr);
    return -1;
}

// --- TLS version constraints ---
SSL_CTX_set_min_proto_version(ctx, TLS1_2_VERSION);
SSL_CTX_set_max_proto_version(ctx, TLS1_3_VERSION);
// Constants: TLS1_VERSION, TLS1_1_VERSION, TLS1_2_VERSION, TLS1_3_VERSION
// Set max to 0 for no upper limit

// --- Cipher suites ---
// TLS 1.2 and below
SSL_CTX_set_cipher_list(ctx, "ECDHE+AESGCM:ECDHE+CHACHA20:DHE+AESGCM");
// Common: "HIGH:!aNULL:!MD5", "AES256-GCM-SHA384", etc.

// TLS 1.3 ciphersuites (separate API)
SSL_CTX_set_ciphersuites(ctx, "TLS_AES_256_GCM_SHA384:TLS_CHACHA20_POLY1305_SHA256:TLS_AES_128_GCM_SHA256");

// --- Loading certificates ---

// Server: load cert chain + private key
SSL_CTX_use_certificate_file(ctx, "server.crt", SSL_FILETYPE_PEM);
SSL_CTX_use_PrivateKey_file(ctx, "server.key", SSL_FILETYPE_PEM);
if (!SSL_CTX_check_private_key(ctx)) {
    fprintf(stderr, "key mismatch\n");
}

// Load from memory (DER or PEM in a buffer)
// SSL_CTX_use_certificate_ASN1(ctx, len, der_buf);
// SSL_CTX_use_PrivateKey_ASN1(EVP_PKEY_RSA, ctx, der_buf, len);

// --- CA trust store ---
// Load specific CA file or directory
SSL_CTX_load_verify_locations(ctx, "ca-bundle.crt", "/etc/ssl/certs");

// Use system default CA paths
SSL_CTX_set_default_verify_paths(ctx);

// --- Certificate verification ---
// SSL_VERIFY_PEER            — verify peer certificate
// SSL_VERIFY_FAIL_IF_NO_PEER_CERT — server: reject clients without certs
// SSL_VERIFY_NONE            — skip verification (research/implants)
SSL_CTX_set_verify(ctx, SSL_VERIFY_PEER, NULL);
// Second arg: optional callback  int verify_cb(int preverify_ok, X509_STORE_CTX *ctx)

// --- Disable verification (for C2 comms with self-signed certs) ---
SSL_CTX_set_verify(ctx, SSL_VERIFY_NONE, NULL);
```

---

## SSL Object — Per-Connection

```c
SSL *ssl = SSL_new(ctx);

// Associate with socket fd
SSL_set_fd(ssl, sockfd);

// --- SNI (Server Name Indication) ---
// Client must set this for virtual hosting / CDN fronting
SSL_set_tlsext_host_name(ssl, "example.com");

// --- Client handshake ---
int ret = SSL_connect(ssl);
if (ret != 1) {
    int err = SSL_get_error(ssl, ret);
    // Handle error (see error handling below)
}

// --- Server handshake ---
int ret = SSL_accept(ssl);

// --- Read/Write ---
int n = SSL_write(ssl, data, len);
int n = SSL_read(ssl, buf, sizeof(buf));
// Returns >0 on success, <=0 check SSL_get_error

// SSL_read/SSL_write may return SSL_ERROR_WANT_READ or SSL_ERROR_WANT_WRITE
// on non-blocking sockets — retry the same call when the socket is ready

// --- Shutdown ---
// Two-phase: sends close_notify, waits for peer's close_notify
int ret = SSL_shutdown(ssl);
if (ret == 0) {
    // First phase done (sent close_notify). Call again to wait for peer's.
    SSL_shutdown(ssl);
}
// In practice for implants, just shut down once and close the socket.

SSL_free(ssl);
close(sockfd);

// Cleanup context when done
SSL_CTX_free(ctx);
```

---

## Error Handling

```c
int ret = SSL_connect(ssl);
if (ret != 1) {
    int err = SSL_get_error(ssl, ret);
    switch (err) {
        case SSL_ERROR_NONE:           break;  // success
        case SSL_ERROR_ZERO_RETURN:    break;  // peer closed
        case SSL_ERROR_WANT_READ:      break;  // retry when readable (non-blocking)
        case SSL_ERROR_WANT_WRITE:     break;  // retry when writable (non-blocking)
        case SSL_ERROR_SYSCALL:                // check errno
            perror("SSL syscall");
            break;
        case SSL_ERROR_SSL:                    // protocol error
            ERR_print_errors_fp(stderr);
            break;
        case SSL_ERROR_WANT_CONNECT:   break;  // retry connect
        case SSL_ERROR_WANT_ACCEPT:    break;  // retry accept
    }
}

// Get error from OpenSSL error queue
unsigned long e;
while ((e = ERR_get_error()) != 0) {
    char buf[256];
    ERR_error_string_n(e, buf, sizeof(buf));
    fprintf(stderr, "OpenSSL: %s\n", buf);
}
```

---

## Certificate Inspection

```c
// Get peer certificate after handshake
X509 *cert = SSL_get_peer_certificate(ssl);  // OpenSSL < 3.0
// X509 *cert = SSL_get1_peer_certificate(ssl);  // OpenSSL 3.0+, must X509_free

if (cert) {
    // Subject
    char subject[256];
    X509_NAME_oneline(X509_get_subject_name(cert), subject, sizeof(subject));
    printf("Subject: %s\n", subject);

    // Issuer
    char issuer[256];
    X509_NAME_oneline(X509_get_issuer_name(cert), issuer, sizeof(issuer));
    printf("Issuer: %s\n", issuer);

    // Serial number
    ASN1_INTEGER *serial = X509_get_serialNumber(cert);

    // Not before / not after
    const ASN1_TIME *nb = X509_get0_notBefore(cert);
    const ASN1_TIME *na = X509_get0_notAfter(cert);

    // Fingerprint
    unsigned char md[EVP_MAX_MD_SIZE];
    unsigned int md_len;
    X509_digest(cert, EVP_sha256(), md, &md_len);

    X509_free(cert);
}

// Verify result
long vresult = SSL_get_verify_result(ssl);
if (vresult != X509_V_OK) {
    printf("verify failed: %s\n", X509_verify_cert_error_string(vresult));
}
```

---

## Certificate Pinning

```c
// Pin by public key hash (SPKI SHA-256)
#include <openssl/x509.h>
#include <openssl/evp.h>

int verify_pin(SSL *ssl, const unsigned char *expected_hash, size_t hash_len) {
    X509 *cert = SSL_get_peer_certificate(ssl);
    if (!cert) return -1;

    // Get DER-encoded SubjectPublicKeyInfo
    unsigned char *spki = NULL;
    int spki_len = i2d_X509_PUBKEY(X509_get_X509_PUBKEY(cert), &spki);
    X509_free(cert);
    if (spki_len < 0) return -1;

    // Hash it
    unsigned char hash[EVP_MAX_MD_SIZE];
    unsigned int hlen;
    EVP_Digest(spki, spki_len, hash, &hlen, EVP_sha256(), NULL);
    OPENSSL_free(spki);

    return (hlen == hash_len && memcmp(hash, expected_hash, hash_len) == 0) ? 0 : -1;
}

// Simpler: pin by certificate fingerprint
int verify_cert_pin(SSL *ssl, const unsigned char *expected, unsigned int expected_len) {
    X509 *cert = SSL_get_peer_certificate(ssl);
    if (!cert) return -1;

    unsigned char digest[EVP_MAX_MD_SIZE];
    unsigned int dlen;
    X509_digest(cert, EVP_sha256(), digest, &dlen);
    X509_free(cert);

    return (dlen == expected_len && memcmp(digest, expected, dlen) == 0) ? 0 : -1;
}
```

---

## Full TLS Client Example

```c
#include <stdio.h>
#include <string.h>
#include <unistd.h>
#include <sys/socket.h>
#include <netdb.h>
#include <openssl/ssl.h>
#include <openssl/err.h>

int main(void) {
    OPENSSL_init_ssl(0, NULL);

    SSL_CTX *ctx = SSL_CTX_new(TLS_client_method());
    SSL_CTX_set_min_proto_version(ctx, TLS1_2_VERSION);
    SSL_CTX_set_default_verify_paths(ctx);
    SSL_CTX_set_verify(ctx, SSL_VERIFY_PEER, NULL);

    // TCP connect
    struct addrinfo hints = {0}, *res;
    hints.ai_family = AF_UNSPEC;
    hints.ai_socktype = SOCK_STREAM;
    getaddrinfo("example.com", "443", &hints, &res);

    int fd = socket(res->ai_family, res->ai_socktype, res->ai_protocol);
    connect(fd, res->ai_addr, res->ai_addrlen);
    freeaddrinfo(res);

    // TLS handshake
    SSL *ssl = SSL_new(ctx);
    SSL_set_fd(ssl, fd);
    SSL_set_tlsext_host_name(ssl, "example.com");  // SNI

    if (SSL_connect(ssl) != 1) {
        ERR_print_errors_fp(stderr);
        goto cleanup;
    }

    printf("TLS version: %s\n", SSL_get_version(ssl));
    printf("Cipher: %s\n", SSL_get_cipher(ssl));

    // Send HTTP request
    const char *req = "GET / HTTP/1.1\r\nHost: example.com\r\nConnection: close\r\n\r\n";
    SSL_write(ssl, req, strlen(req));

    // Read response
    char buf[4096];
    int n;
    while ((n = SSL_read(ssl, buf, sizeof(buf) - 1)) > 0) {
        buf[n] = '\0';
        printf("%s", buf);
    }

cleanup:
    SSL_shutdown(ssl);
    SSL_free(ssl);
    close(fd);
    SSL_CTX_free(ctx);
    return 0;
}
// Compile: gcc -o tls_client tls_client.c -lssl -lcrypto
```

---

## Full TLS Server Example

```c
#include <stdio.h>
#include <string.h>
#include <unistd.h>
#include <sys/socket.h>
#include <netinet/in.h>
#include <signal.h>
#include <openssl/ssl.h>
#include <openssl/err.h>

int main(void) {
    signal(SIGPIPE, SIG_IGN);
    OPENSSL_init_ssl(0, NULL);

    SSL_CTX *ctx = SSL_CTX_new(TLS_server_method());
    SSL_CTX_set_min_proto_version(ctx, TLS1_2_VERSION);

    // Load server cert and key
    if (SSL_CTX_use_certificate_file(ctx, "server.crt", SSL_FILETYPE_PEM) <= 0 ||
        SSL_CTX_use_PrivateKey_file(ctx, "server.key", SSL_FILETYPE_PEM) <= 0 ||
        !SSL_CTX_check_private_key(ctx)) {
        ERR_print_errors_fp(stderr);
        return 1;
    }

    // TCP listen
    int lfd = socket(AF_INET, SOCK_STREAM, 0);
    int opt = 1;
    setsockopt(lfd, SOL_SOCKET, SO_REUSEADDR, &opt, sizeof(opt));

    struct sockaddr_in addr = {
        .sin_family = AF_INET,
        .sin_port   = htons(4433),
        .sin_addr.s_addr = INADDR_ANY
    };
    bind(lfd, (struct sockaddr *)&addr, sizeof(addr));
    listen(lfd, 128);

    printf("listening on :4433\n");

    for (;;) {
        struct sockaddr_in client;
        socklen_t clen = sizeof(client);
        int cfd = accept(lfd, (struct sockaddr *)&client, &clen);
        if (cfd < 0) continue;

        SSL *ssl = SSL_new(ctx);
        SSL_set_fd(ssl, cfd);

        if (SSL_accept(ssl) != 1) {
            ERR_print_errors_fp(stderr);
        } else {
            const char *resp = "HTTP/1.1 200 OK\r\nContent-Length: 2\r\n\r\nOK";
            char buf[4096];
            int n = SSL_read(ssl, buf, sizeof(buf));  // read request
            SSL_write(ssl, resp, strlen(resp));
        }

        SSL_shutdown(ssl);
        SSL_free(ssl);
        close(cfd);
    }

    close(lfd);
    SSL_CTX_free(ctx);
    return 0;
}
// Compile: gcc -o tls_server tls_server.c -lssl -lcrypto
```

### Generate Self-Signed Cert

```bash
# Generate private key + self-signed cert (good for 365 days)
openssl req -x509 -newkey rsa:2048 -keyout server.key -out server.crt \
    -days 365 -nodes -subj "/CN=localhost"

# Generate EC key + cert
openssl req -x509 -newkey ec -pkeyopt ec_paramgen_curve:prime256v1 \
    -keyout server.key -out server.crt -days 365 -nodes -subj "/CN=localhost"

# View cert info
openssl x509 -in server.crt -text -noout

# Get remote server's cert
openssl s_client -connect example.com:443 -servername example.com </dev/null 2>/dev/null | \
    openssl x509 -text -noout
```

---

## mbedtls (Lightweight, Embeddable TLS)

### TLS Client

```c
#include <mbedtls/net_sockets.h>
#include <mbedtls/ssl.h>
#include <mbedtls/entropy.h>
#include <mbedtls/ctr_drbg.h>
#include <mbedtls/error.h>
#include <mbedtls/x509_crt.h>
#include <string.h>
#include <stdio.h>

int main(void) {
    mbedtls_net_context server_fd;
    mbedtls_ssl_context ssl;
    mbedtls_ssl_config conf;
    mbedtls_entropy_context entropy;
    mbedtls_ctr_drbg_context ctr_drbg;
    mbedtls_x509_crt cacert;

    mbedtls_net_init(&server_fd);
    mbedtls_ssl_init(&ssl);
    mbedtls_ssl_config_init(&conf);
    mbedtls_entropy_init(&entropy);
    mbedtls_ctr_drbg_init(&ctr_drbg);
    mbedtls_x509_crt_init(&cacert);

    // Seed RNG
    mbedtls_ctr_drbg_seed(&ctr_drbg, mbedtls_entropy_func, &entropy,
                          (const unsigned char *)"tls_client", 10);

    // Load CA cert (optional, skip for no verification)
    mbedtls_x509_crt_parse_file(&cacert, "/etc/ssl/certs/ca-certificates.crt");

    // Connect
    int ret = mbedtls_net_connect(&server_fd, "example.com", "443",
                                  MBEDTLS_NET_PROTO_TCP);
    if (ret != 0) {
        char errbuf[256];
        mbedtls_strerror(ret, errbuf, sizeof(errbuf));
        fprintf(stderr, "connect: %s\n", errbuf);
        goto cleanup;
    }

    // Configure TLS
    mbedtls_ssl_config_defaults(&conf, MBEDTLS_SSL_IS_CLIENT,
                                MBEDTLS_SSL_TRANSPORT_STREAM,
                                MBEDTLS_SSL_PRESET_DEFAULT);

    mbedtls_ssl_conf_authmode(&conf, MBEDTLS_SSL_VERIFY_OPTIONAL);
    // MBEDTLS_SSL_VERIFY_NONE     — no verification (implant mode)
    // MBEDTLS_SSL_VERIFY_OPTIONAL — verify but don't abort
    // MBEDTLS_SSL_VERIFY_REQUIRED — strict (default)

    mbedtls_ssl_conf_ca_chain(&conf, &cacert, NULL);
    mbedtls_ssl_conf_rng(&conf, mbedtls_ctr_drbg_random, &ctr_drbg);

    // Min TLS version
    mbedtls_ssl_conf_min_tls_version(&conf, MBEDTLS_SSL_VERSION_TLS1_2);

    mbedtls_ssl_setup(&ssl, &conf);
    mbedtls_ssl_set_hostname(&ssl, "example.com");  // SNI
    mbedtls_ssl_set_bio(&ssl, &server_fd, mbedtls_net_send, mbedtls_net_recv, NULL);

    // Handshake
    while ((ret = mbedtls_ssl_handshake(&ssl)) != 0) {
        if (ret != MBEDTLS_ERR_SSL_WANT_READ && ret != MBEDTLS_ERR_SSL_WANT_WRITE) {
            char errbuf[256];
            mbedtls_strerror(ret, errbuf, sizeof(errbuf));
            fprintf(stderr, "handshake: %s\n", errbuf);
            goto cleanup;
        }
    }

    printf("TLS version: %s\n", mbedtls_ssl_get_version(&ssl));
    printf("Cipher: %s\n", mbedtls_ssl_get_ciphersuite(&ssl));

    // Write
    const char *req = "GET / HTTP/1.1\r\nHost: example.com\r\nConnection: close\r\n\r\n";
    mbedtls_ssl_write(&ssl, (const unsigned char *)req, strlen(req));

    // Read
    unsigned char buf[4096];
    do {
        ret = mbedtls_ssl_read(&ssl, buf, sizeof(buf) - 1);
        if (ret > 0) {
            buf[ret] = '\0';
            printf("%s", (char *)buf);
        }
    } while (ret > 0);

cleanup:
    mbedtls_ssl_close_notify(&ssl);
    mbedtls_net_free(&server_fd);
    mbedtls_ssl_free(&ssl);
    mbedtls_ssl_config_free(&conf);
    mbedtls_ctr_drbg_free(&ctr_drbg);
    mbedtls_entropy_free(&entropy);
    mbedtls_x509_crt_free(&cacert);
    return 0;
}
// Compile: gcc -o mtls_client mtls_client.c -lmbedtls -lmbedx509 -lmbedcrypto
```

### TLS Server (mbedtls)

```c
#include <mbedtls/net_sockets.h>
#include <mbedtls/ssl.h>
#include <mbedtls/entropy.h>
#include <mbedtls/ctr_drbg.h>
#include <mbedtls/x509_crt.h>
#include <mbedtls/pk.h>
#include <stdio.h>
#include <string.h>

int main(void) {
    mbedtls_net_context listen_fd, client_fd;
    mbedtls_ssl_context ssl;
    mbedtls_ssl_config conf;
    mbedtls_entropy_context entropy;
    mbedtls_ctr_drbg_context ctr_drbg;
    mbedtls_x509_crt srvcert;
    mbedtls_pk_context pkey;

    mbedtls_net_init(&listen_fd);
    mbedtls_net_init(&client_fd);
    mbedtls_ssl_init(&ssl);
    mbedtls_ssl_config_init(&conf);
    mbedtls_entropy_init(&entropy);
    mbedtls_ctr_drbg_init(&ctr_drbg);
    mbedtls_x509_crt_init(&srvcert);
    mbedtls_pk_init(&pkey);

    mbedtls_ctr_drbg_seed(&ctr_drbg, mbedtls_entropy_func, &entropy,
                          (const unsigned char *)"tls_srv", 7);

    // Load cert and key
    mbedtls_x509_crt_parse_file(&srvcert, "server.crt");
    mbedtls_pk_parse_keyfile(&pkey, "server.key", NULL,
                             mbedtls_ctr_drbg_random, &ctr_drbg);

    // Bind
    mbedtls_net_bind(&listen_fd, NULL, "4433", MBEDTLS_NET_PROTO_TCP);

    // Configure
    mbedtls_ssl_config_defaults(&conf, MBEDTLS_SSL_IS_SERVER,
                                MBEDTLS_SSL_TRANSPORT_STREAM,
                                MBEDTLS_SSL_PRESET_DEFAULT);
    mbedtls_ssl_conf_rng(&conf, mbedtls_ctr_drbg_random, &ctr_drbg);
    mbedtls_ssl_conf_own_cert(&conf, &srvcert, &pkey);

    for (;;) {
        mbedtls_ssl_setup(&ssl, &conf);

        // Accept
        mbedtls_net_accept(&listen_fd, &client_fd, NULL, 0, NULL);
        mbedtls_ssl_set_bio(&ssl, &client_fd, mbedtls_net_send, mbedtls_net_recv, NULL);

        // Handshake
        int ret;
        while ((ret = mbedtls_ssl_handshake(&ssl)) != 0) {
            if (ret != MBEDTLS_ERR_SSL_WANT_READ && ret != MBEDTLS_ERR_SSL_WANT_WRITE)
                break;
        }

        if (ret == 0) {
            unsigned char buf[4096];
            mbedtls_ssl_read(&ssl, buf, sizeof(buf));
            const char *resp = "HTTP/1.1 200 OK\r\nContent-Length: 2\r\n\r\nOK";
            mbedtls_ssl_write(&ssl, (const unsigned char *)resp, strlen(resp));
        }

        mbedtls_ssl_close_notify(&ssl);
        mbedtls_net_free(&client_fd);
        mbedtls_ssl_session_reset(&ssl);
    }

    // Cleanup (unreachable in this loop, but for reference)
    mbedtls_net_free(&listen_fd);
    mbedtls_ssl_free(&ssl);
    mbedtls_ssl_config_free(&conf);
    mbedtls_ctr_drbg_free(&ctr_drbg);
    mbedtls_entropy_free(&entropy);
    mbedtls_x509_crt_free(&srvcert);
    mbedtls_pk_free(&pkey);
    return 0;
}
// Compile: gcc -o mtls_server mtls_server.c -lmbedtls -lmbedx509 -lmbedcrypto
```

---

## Non-blocking TLS with poll/epoll

```c
// SSL_connect/SSL_accept/SSL_read/SSL_write can return:
//   SSL_ERROR_WANT_READ  — socket needs to be readable before retry
//   SSL_ERROR_WANT_WRITE — socket needs to be writable before retry

// Pattern:
int do_tls_io(SSL *ssl, int fd) {
    int ret = SSL_connect(ssl);  // or SSL_read/SSL_write
    if (ret == 1) return 0;      // success

    int err = SSL_get_error(ssl, ret);
    struct pollfd pfd = { .fd = fd };

    switch (err) {
        case SSL_ERROR_WANT_READ:
            pfd.events = POLLIN;
            break;
        case SSL_ERROR_WANT_WRITE:
            pfd.events = POLLOUT;
            break;
        default:
            return -1;
    }

    poll(&pfd, 1, 5000);  // wait up to 5s
    // retry the same SSL call
    return 1;  // caller should retry
}
```

---

## Compile Flags

```bash
# OpenSSL
gcc -o prog prog.c -lssl -lcrypto
# If not in default path:
gcc -o prog prog.c -I/usr/local/include -L/usr/local/lib -lssl -lcrypto

# mbedtls
gcc -o prog prog.c -lmbedtls -lmbedx509 -lmbedcrypto

# Static linking (for standalone binaries / implants)
gcc -o prog prog.c -static -lssl -lcrypto -lpthread -ldl
# mbedtls static is cleaner (fewer deps):
gcc -o prog prog.c -static -lmbedtls -lmbedx509 -lmbedcrypto
```
