# WinHTTP Reference

Link with: `winhttp.lib` / `#pragma comment(lib, "winhttp.lib")`

Header: `<winhttp.h>`, `<windows.h>`

All strings are **wide strings** (`LPCWSTR` / `wchar_t *`). Use `L"..."` literals.

---

## Architecture

WinHTTP has a layered object model:

```
Session (WinHttpOpen)
  └── Connection (WinHttpConnect)
        └── Request (WinHttpOpenRequest)
              ├── WinHttpAddRequestHeaders
              ├── WinHttpSendRequest
              ├── WinHttpReceiveResponse
              ├── WinHttpQueryHeaders
              ├── WinHttpQueryDataAvailable
              └── WinHttpReadData
```

Each handle must be closed with `WinHttpCloseHandle` in reverse order.

---

## WinHttpOpen

Creates a session handle. One per application is typical.

```c
HINTERNET hSession = WinHttpOpen(
    L"MyAgent/1.0",                    // User-Agent
    WINHTTP_ACCESS_TYPE_DEFAULT_PROXY, // Proxy setting
    WINHTTP_NO_PROXY_NAME,            // Proxy name (NULL)
    WINHTTP_NO_PROXY_BYPASS,          // Proxy bypass (NULL)
    0                                  // Flags (0 = synchronous)
);
if (!hSession) {
    printf("WinHttpOpen failed: %lu\n", GetLastError());
}
```

### Access type constants

| Constant | Meaning |
|----------|---------|
| `WINHTTP_ACCESS_TYPE_DEFAULT_PROXY` | Use system proxy settings (IE/system config) |
| `WINHTTP_ACCESS_TYPE_NO_PROXY` | Direct connection, no proxy |
| `WINHTTP_ACCESS_TYPE_NAMED_PROXY` | Use proxy specified in 3rd parameter |
| `WINHTTP_ACCESS_TYPE_AUTOMATIC_PROXY` | Auto-detect proxy (Win 8.1+) |

### Async mode

Pass `WINHTTP_FLAG_ASYNC` as the last parameter for asynchronous operation. See async section below.

---

## WinHttpConnect

Creates a connection handle to a target server. No network traffic yet.

```c
HINTERNET hConnect = WinHttpConnect(
    hSession,
    L"api.example.com",  // Server name (no scheme, no path)
    INTERNET_DEFAULT_HTTPS_PORT, // Port (443)
    0                    // Reserved
);
```

### Port constants

| Constant | Value |
|----------|-------|
| `INTERNET_DEFAULT_HTTP_PORT` | 80 |
| `INTERNET_DEFAULT_HTTPS_PORT` | 443 |
| `INTERNET_DEFAULT_PORT` | 0 (auto based on scheme) |

---

## WinHttpOpenRequest

Creates the request. Still no network traffic.

```c
HINTERNET hRequest = WinHttpOpenRequest(
    hConnect,
    L"GET",              // HTTP verb
    L"/api/v1/data",     // URL path + query string
    NULL,                // HTTP version (NULL = HTTP/1.1)
    WINHTTP_NO_REFERER,  // Referer (NULL)
    WINHTTP_DEFAULT_ACCEPT_TYPES, // Accept types (NULL = */*)
    WINHTTP_FLAG_SECURE  // Flags
);
```

### Flags

| Flag | Meaning |
|------|---------|
| `WINHTTP_FLAG_SECURE` | Use HTTPS (TLS). Required for port 443. |
| `WINHTTP_FLAG_ESCAPE_PERCENT` | Escape percent signs in URL |
| `WINHTTP_FLAG_REFRESH` | Bypass cache |

### Accept types

```c
// Accept specific types
LPCWSTR accept_types[] = { L"application/json", NULL }; // NULL-terminated array
HINTERNET hRequest = WinHttpOpenRequest(
    hConnect, L"GET", L"/api/data", NULL, NULL,
    accept_types, WINHTTP_FLAG_SECURE);
```

---

## WinHttpSendRequest

Sends the request. This is where the TCP connection (and TLS handshake for HTTPS) actually happens.

```c
// GET (no body)
BOOL result = WinHttpSendRequest(
    hRequest,
    WINHTTP_NO_ADDITIONAL_HEADERS, 0, // No extra headers
    WINHTTP_NO_REQUEST_DATA, 0,       // No body
    0,                                 // Total length
    0                                  // Context
);

// POST with body
const char *json = "{\"key\":\"value\"}";
DWORD json_len = (DWORD)strlen(json);

// Add Content-Type header first
WinHttpAddRequestHeaders(hRequest,
    L"Content-Type: application/json\r\n",
    -1L, WINHTTP_ADDREQ_FLAG_ADD);

result = WinHttpSendRequest(
    hRequest,
    WINHTTP_NO_ADDITIONAL_HEADERS, 0,
    (LPVOID)json, json_len,  // Body
    json_len,                  // Total content length
    0
);
```

### Large body / chunked upload

For large bodies, send in chunks:

```c
// Declare total length upfront
WinHttpSendRequest(hRequest, NULL, 0, NULL, 0, total_length, 0);

// Write body in chunks
DWORD written;
while (has_more_data) {
    WinHttpWriteData(hRequest, chunk, chunk_len, &written);
}
```

---

## WinHttpReceiveResponse

Waits for the server's response headers to arrive.

```c
if (!WinHttpReceiveResponse(hRequest, NULL)) {
    printf("ReceiveResponse failed: %lu\n", GetLastError());
}
```

After this call succeeds, you can query headers and read the body.

---

## Reading the Response Body

```c
DWORD dwSize = 0;
DWORD dwDownloaded = 0;
char *pszOutBuffer;

do {
    // Check how much data is available
    if (!WinHttpQueryDataAvailable(hRequest, &dwSize)) break;
    if (dwSize == 0) break; // end of data

    pszOutBuffer = (char *)malloc(dwSize + 1);
    if (!pszOutBuffer) break;

    if (!WinHttpReadData(hRequest, pszOutBuffer, dwSize, &dwDownloaded)) {
        free(pszOutBuffer);
        break;
    }

    pszOutBuffer[dwDownloaded] = '\0';
    printf("%s", pszOutBuffer);
    free(pszOutBuffer);
} while (dwSize > 0);
```

**Gotcha:** `WinHttpQueryDataAvailable` returns the amount of data available *right now*, not the total. You must loop until it returns 0. `WinHttpReadData` may return fewer bytes than requested.

### Read into a fixed buffer (simpler)

```c
char buf[8192];
DWORD bytes_read;
while (WinHttpReadData(hRequest, buf, sizeof(buf), &bytes_read) && bytes_read > 0) {
    // process buf[0..bytes_read-1]
    fwrite(buf, 1, bytes_read, stdout);
}
```

---

## Response Headers

### Status code

```c
DWORD status_code = 0;
DWORD size = sizeof(status_code);
WinHttpQueryHeaders(hRequest,
    WINHTTP_QUERY_STATUS_CODE | WINHTTP_QUERY_FLAG_NUMBER,
    WINHTTP_HEADER_NAME_BY_INDEX,
    &status_code, &size, WINHTTP_NO_HEADER_INDEX);
printf("Status: %lu\n", status_code);
```

### Status text

```c
DWORD size = 0;
WinHttpQueryHeaders(hRequest, WINHTTP_QUERY_STATUS_TEXT,
                    WINHTTP_HEADER_NAME_BY_INDEX, NULL, &size, NULL);
// size now has required buffer size in bytes
wchar_t *status_text = (wchar_t *)malloc(size);
WinHttpQueryHeaders(hRequest, WINHTTP_QUERY_STATUS_TEXT,
                    WINHTTP_HEADER_NAME_BY_INDEX, status_text, &size, NULL);
wprintf(L"Status text: %s\n", status_text);
free(status_text);
```

### Specific header by name

```c
DWORD size = 0;
WinHttpQueryHeaders(hRequest, WINHTTP_QUERY_CUSTOM,
                    L"Content-Type", NULL, &size, NULL);
// GetLastError() == ERROR_INSUFFICIENT_BUFFER
wchar_t *content_type = (wchar_t *)malloc(size);
WinHttpQueryHeaders(hRequest, WINHTTP_QUERY_CUSTOM,
                    L"Content-Type", content_type, &size, NULL);
wprintf(L"Content-Type: %s\n", content_type);
free(content_type);
```

### All response headers (raw)

```c
DWORD size = 0;
WinHttpQueryHeaders(hRequest, WINHTTP_QUERY_RAW_HEADERS_CRLF,
                    WINHTTP_HEADER_NAME_BY_INDEX, NULL, &size, NULL);
wchar_t *headers = (wchar_t *)malloc(size);
WinHttpQueryHeaders(hRequest, WINHTTP_QUERY_RAW_HEADERS_CRLF,
                    WINHTTP_HEADER_NAME_BY_INDEX, headers, &size, NULL);
wprintf(L"%s\n", headers);
free(headers);
```

### Common query constants

| Constant | Returns |
|----------|---------|
| `WINHTTP_QUERY_STATUS_CODE` | HTTP status code |
| `WINHTTP_QUERY_STATUS_TEXT` | Status text (e.g., "OK") |
| `WINHTTP_QUERY_CONTENT_LENGTH` | Content-Length value |
| `WINHTTP_QUERY_CONTENT_TYPE` | Content-Type value |
| `WINHTTP_QUERY_RAW_HEADERS_CRLF` | All headers as one string |
| `WINHTTP_QUERY_CUSTOM` | Query by header name (pass name as 3rd param) |

Add `WINHTTP_QUERY_FLAG_NUMBER` to get numeric value as `DWORD` instead of string.

---

## HTTPS and Certificate Validation

HTTPS works by adding `WINHTTP_FLAG_SECURE` to `WinHttpOpenRequest`.

### Ignoring certificate errors

For testing, self-signed certs, or security research:

```c
DWORD flags =
    SECURITY_FLAG_IGNORE_UNKNOWN_CA |
    SECURITY_FLAG_IGNORE_CERT_DATE_INVALID |
    SECURITY_FLAG_IGNORE_CERT_CN_INVALID |
    SECURITY_FLAG_IGNORE_CERT_WRONG_USAGE;

WinHttpSetOption(hRequest, WINHTTP_OPTION_SECURITY_FLAGS, &flags, sizeof(flags));
```

**Must be set after `WinHttpOpenRequest` and before `WinHttpSendRequest`.**

### Security flag constants

| Flag | Meaning |
|------|---------|
| `SECURITY_FLAG_IGNORE_UNKNOWN_CA` | Accept self-signed / untrusted CA |
| `SECURITY_FLAG_IGNORE_CERT_DATE_INVALID` | Accept expired certs |
| `SECURITY_FLAG_IGNORE_CERT_CN_INVALID` | Accept CN mismatch |
| `SECURITY_FLAG_IGNORE_CERT_WRONG_USAGE` | Accept wrong key usage |
| `SECURITY_FLAG_SECURE` | Connection is using SSL (query only) |
| `SECURITY_FLAG_STRENGTH_STRONG` | 128-bit encryption (query only) |

### Querying TLS info after connection

```c
DWORD flags;
DWORD size = sizeof(flags);
WinHttpQueryOption(hRequest, WINHTTP_OPTION_SECURITY_FLAGS, &flags, &size);
if (flags & SECURITY_FLAG_SECURE)
    printf("Connection is encrypted\n");
```

---

## Custom Headers

```c
// Add header
WinHttpAddRequestHeaders(hRequest,
    L"X-Custom-Header: some-value\r\n",
    -1L,  // Length (-1 = auto-calculate)
    WINHTTP_ADDREQ_FLAG_ADD);

// Add or replace
WinHttpAddRequestHeaders(hRequest,
    L"Authorization: Bearer eyJ...\r\n",
    -1L,
    WINHTTP_ADDREQ_FLAG_ADD | WINHTTP_ADDREQ_FLAG_REPLACE);

// Multiple headers at once
WinHttpAddRequestHeaders(hRequest,
    L"Accept: application/json\r\n"
    L"X-Request-ID: abc123\r\n",
    -1L,
    WINHTTP_ADDREQ_FLAG_ADD);
```

### Header flags

| Flag | Meaning |
|------|---------|
| `WINHTTP_ADDREQ_FLAG_ADD` | Add header if it doesn't exist |
| `WINHTTP_ADDREQ_FLAG_REPLACE` | Replace existing header |
| `WINHTTP_ADDREQ_FLAG_ADD_IF_NEW` | Add only if header doesn't exist |
| `WINHTTP_ADDREQ_FLAG_COALESCE` | Merge with existing header (comma-separated) |

---

## Proxy Configuration

### Named proxy

```c
HINTERNET hSession = WinHttpOpen(
    L"Agent/1.0",
    WINHTTP_ACCESS_TYPE_NAMED_PROXY,
    L"http://proxy.corp.local:8080",  // Proxy
    L"*.local;10.*",                   // Bypass list
    0);
```

### Set proxy per-session or per-request

```c
WINHTTP_PROXY_INFO proxy_info = {0};
proxy_info.dwAccessType    = WINHTTP_ACCESS_TYPE_NAMED_PROXY;
proxy_info.lpszProxy       = L"http://proxy.corp.local:8080";
proxy_info.lpszProxyBypass = L"*.local";

WinHttpSetOption(hSession, WINHTTP_OPTION_PROXY,
                 &proxy_info, sizeof(proxy_info));
// Or set on hRequest for per-request proxy
```

### Auto-detect proxy (WPAD)

```c
WINHTTP_AUTOPROXY_OPTIONS auto_opts = {0};
auto_opts.dwFlags = WINHTTP_AUTOPROXY_AUTO_DETECT;
auto_opts.dwAutoDetectFlags = WINHTTP_AUTO_DETECT_TYPE_DHCP | WINHTTP_AUTO_DETECT_TYPE_DNS_A;
auto_opts.fAutoLogonIfChallenged = TRUE;

WINHTTP_PROXY_INFO proxy_info = {0};
if (WinHttpGetProxyForUrl(hSession, L"https://target.com", &auto_opts, &proxy_info)) {
    WinHttpSetOption(hRequest, WINHTTP_OPTION_PROXY, &proxy_info, sizeof(proxy_info));
    if (proxy_info.lpszProxy) GlobalFree(proxy_info.lpszProxy);
    if (proxy_info.lpszProxyBypass) GlobalFree(proxy_info.lpszProxyBypass);
}
```

---

## Authentication

```c
// After receiving 401, set credentials and retry
DWORD status_code;
DWORD size = sizeof(status_code);
WinHttpQueryHeaders(hRequest,
    WINHTTP_QUERY_STATUS_CODE | WINHTTP_QUERY_FLAG_NUMBER,
    NULL, &status_code, &size, NULL);

if (status_code == 401) {
    WinHttpSetCredentials(hRequest,
        WINHTTP_AUTH_TARGET_SERVER,
        WINHTTP_AUTH_SCHEME_BASIC,  // or NEGOTIATE, NTLM, DIGEST
        L"username",
        L"password",
        NULL);

    // Re-send the request
    WinHttpSendRequest(hRequest, NULL, 0, NULL, 0, 0, 0);
    WinHttpReceiveResponse(hRequest, NULL);
}
```

### Auth schemes

| Constant | Meaning |
|----------|---------|
| `WINHTTP_AUTH_SCHEME_BASIC` | HTTP Basic (base64) |
| `WINHTTP_AUTH_SCHEME_NTLM` | NTLM |
| `WINHTTP_AUTH_SCHEME_NEGOTIATE` | Negotiate (Kerberos/NTLM) |
| `WINHTTP_AUTH_SCHEME_DIGEST` | Digest |

### Auth targets

| Constant | Meaning |
|----------|---------|
| `WINHTTP_AUTH_TARGET_SERVER` | Authenticate to the server |
| `WINHTTP_AUTH_TARGET_PROXY` | Authenticate to the proxy |

---

## Timeouts

```c
// All values in milliseconds
WinHttpSetTimeouts(
    hSession,    // or hRequest
    5000,        // DNS resolve timeout
    5000,        // Connect timeout
    10000,       // Send timeout
    10000        // Receive timeout
);
```

Default values: resolve = 0 (infinite), connect = 60s, send = 30s, receive = 30s.

You can also set individual timeouts:

```c
int timeout_ms = 5000;
WinHttpSetOption(hRequest, WINHTTP_OPTION_CONNECT_TIMEOUT,
                 &timeout_ms, sizeof(timeout_ms));
WinHttpSetOption(hRequest, WINHTTP_OPTION_RECEIVE_TIMEOUT,
                 &timeout_ms, sizeof(timeout_ms));
```

---

## Full GET Example

```c
#define WIN32_LEAN_AND_MEAN
#include <windows.h>
#include <winhttp.h>
#include <stdio.h>
#pragma comment(lib, "winhttp.lib")

int main(void) {
    HINTERNET hSession = WinHttpOpen(L"Agent/1.0",
        WINHTTP_ACCESS_TYPE_DEFAULT_PROXY, NULL, NULL, 0);
    if (!hSession) return 1;

    HINTERNET hConnect = WinHttpConnect(hSession,
        L"httpbin.org", INTERNET_DEFAULT_HTTPS_PORT, 0);
    if (!hConnect) { WinHttpCloseHandle(hSession); return 1; }

    HINTERNET hRequest = WinHttpOpenRequest(hConnect,
        L"GET", L"/get", NULL, NULL, NULL, WINHTTP_FLAG_SECURE);
    if (!hRequest) {
        WinHttpCloseHandle(hConnect);
        WinHttpCloseHandle(hSession);
        return 1;
    }

    if (!WinHttpSendRequest(hRequest, NULL, 0, NULL, 0, 0, 0) ||
        !WinHttpReceiveResponse(hRequest, NULL)) {
        printf("Request failed: %lu\n", GetLastError());
        goto cleanup;
    }

    // Status code
    DWORD status = 0;
    DWORD sz = sizeof(status);
    WinHttpQueryHeaders(hRequest,
        WINHTTP_QUERY_STATUS_CODE | WINHTTP_QUERY_FLAG_NUMBER,
        NULL, &status, &sz, NULL);
    printf("HTTP %lu\n", status);

    // Read body
    char buf[8192];
    DWORD bytes_read;
    while (WinHttpReadData(hRequest, buf, sizeof(buf) - 1, &bytes_read) && bytes_read > 0) {
        buf[bytes_read] = '\0';
        printf("%s", buf);
    }
    printf("\n");

cleanup:
    WinHttpCloseHandle(hRequest);
    WinHttpCloseHandle(hConnect);
    WinHttpCloseHandle(hSession);
    return 0;
}
```

---

## Full POST Example with JSON Body

```c
#define WIN32_LEAN_AND_MEAN
#include <windows.h>
#include <winhttp.h>
#include <stdio.h>
#include <string.h>
#pragma comment(lib, "winhttp.lib")

int main(void) {
    HINTERNET hSession = WinHttpOpen(L"Agent/1.0",
        WINHTTP_ACCESS_TYPE_DEFAULT_PROXY, NULL, NULL, 0);
    if (!hSession) return 1;

    HINTERNET hConnect = WinHttpConnect(hSession,
        L"httpbin.org", INTERNET_DEFAULT_HTTPS_PORT, 0);
    if (!hConnect) { WinHttpCloseHandle(hSession); return 1; }

    HINTERNET hRequest = WinHttpOpenRequest(hConnect,
        L"POST", L"/post", NULL, NULL, NULL, WINHTTP_FLAG_SECURE);
    if (!hRequest) {
        WinHttpCloseHandle(hConnect);
        WinHttpCloseHandle(hSession);
        return 1;
    }

    // Headers
    WinHttpAddRequestHeaders(hRequest,
        L"Content-Type: application/json\r\n",
        -1L, WINHTTP_ADDREQ_FLAG_ADD);

    // Body
    const char *body = "{\"username\":\"admin\",\"password\":\"hunter2\"}";
    DWORD body_len = (DWORD)strlen(body);

    if (!WinHttpSendRequest(hRequest,
            WINHTTP_NO_ADDITIONAL_HEADERS, 0,
            (LPVOID)body, body_len, body_len, 0) ||
        !WinHttpReceiveResponse(hRequest, NULL)) {
        printf("Request failed: %lu\n", GetLastError());
        goto cleanup;
    }

    // Status
    DWORD status = 0;
    DWORD sz = sizeof(status);
    WinHttpQueryHeaders(hRequest,
        WINHTTP_QUERY_STATUS_CODE | WINHTTP_QUERY_FLAG_NUMBER,
        NULL, &status, &sz, NULL);
    printf("HTTP %lu\n", status);

    // Body
    char buf[8192];
    DWORD bytes_read;
    while (WinHttpReadData(hRequest, buf, sizeof(buf) - 1, &bytes_read) && bytes_read > 0) {
        buf[bytes_read] = '\0';
        printf("%s", buf);
    }

cleanup:
    WinHttpCloseHandle(hRequest);
    WinHttpCloseHandle(hConnect);
    WinHttpCloseHandle(hSession);
    return 0;
}
```

---

## Download File to Disk

```c
#define WIN32_LEAN_AND_MEAN
#include <windows.h>
#include <winhttp.h>
#include <stdio.h>
#pragma comment(lib, "winhttp.lib")

BOOL download_file(const wchar_t *host, const wchar_t *path, const char *output_path) {
    BOOL success = FALSE;

    HINTERNET hSession = WinHttpOpen(L"Downloader/1.0",
        WINHTTP_ACCESS_TYPE_DEFAULT_PROXY, NULL, NULL, 0);
    if (!hSession) return FALSE;

    HINTERNET hConnect = WinHttpConnect(hSession, host,
        INTERNET_DEFAULT_HTTPS_PORT, 0);
    if (!hConnect) goto close_session;

    HINTERNET hRequest = WinHttpOpenRequest(hConnect,
        L"GET", path, NULL, NULL, NULL, WINHTTP_FLAG_SECURE);
    if (!hRequest) goto close_connect;

    if (!WinHttpSendRequest(hRequest, NULL, 0, NULL, 0, 0, 0)) goto close_request;
    if (!WinHttpReceiveResponse(hRequest, NULL)) goto close_request;

    // Check status
    DWORD status = 0;
    DWORD sz = sizeof(status);
    WinHttpQueryHeaders(hRequest,
        WINHTTP_QUERY_STATUS_CODE | WINHTTP_QUERY_FLAG_NUMBER,
        NULL, &status, &sz, NULL);
    if (status != 200) {
        printf("HTTP %lu\n", status);
        goto close_request;
    }

    FILE *fp = fopen(output_path, "wb");
    if (!fp) goto close_request;

    char buf[65536];
    DWORD bytes_read;
    DWORD total = 0;
    while (WinHttpReadData(hRequest, buf, sizeof(buf), &bytes_read) && bytes_read > 0) {
        fwrite(buf, 1, bytes_read, fp);
        total += bytes_read;
    }
    fclose(fp);
    printf("Downloaded %lu bytes to %s\n", total, output_path);
    success = TRUE;

close_request:  WinHttpCloseHandle(hRequest);
close_connect:  WinHttpCloseHandle(hConnect);
close_session:  WinHttpCloseHandle(hSession);
    return success;
}

int main(void) {
    download_file(L"raw.githubusercontent.com",
                  L"/user/repo/main/file.bin",
                  "downloaded_file.bin");
    return 0;
}
```

---

## Async WinHTTP (Callback Pattern)

```c
#define WIN32_LEAN_AND_MEAN
#include <windows.h>
#include <winhttp.h>
#include <stdio.h>
#pragma comment(lib, "winhttp.lib")

// Context structure for tracking state
typedef struct {
    HINTERNET hRequest;
    char      buffer[8192];
    DWORD     total_read;
    HANDLE    hComplete; // event to signal when done
} HTTP_CONTEXT;

void CALLBACK http_callback(
    HINTERNET hInternet,
    DWORD_PTR dwContext,
    DWORD dwInternetStatus,
    LPVOID lpvStatusInformation,
    DWORD dwStatusInformationLength)
{
    HTTP_CONTEXT *ctx = (HTTP_CONTEXT *)dwContext;

    switch (dwInternetStatus) {
    case WINHTTP_CALLBACK_STATUS_SENDREQUEST_COMPLETE:
        WinHttpReceiveResponse(hInternet, NULL);
        break;

    case WINHTTP_CALLBACK_STATUS_HEADERS_AVAILABLE: {
        DWORD status = 0;
        DWORD sz = sizeof(status);
        WinHttpQueryHeaders(hInternet,
            WINHTTP_QUERY_STATUS_CODE | WINHTTP_QUERY_FLAG_NUMBER,
            NULL, &status, &sz, NULL);
        printf("Status: %lu\n", status);
        WinHttpReadData(hInternet, ctx->buffer, sizeof(ctx->buffer), NULL);
        break;
    }

    case WINHTTP_CALLBACK_STATUS_READ_COMPLETE:
        if (dwStatusInformationLength > 0) {
            ctx->total_read += dwStatusInformationLength;
            // Process ctx->buffer[0..dwStatusInformationLength-1]
            fwrite(ctx->buffer, 1, dwStatusInformationLength, stdout);
            // Read more
            WinHttpReadData(hInternet, ctx->buffer, sizeof(ctx->buffer), NULL);
        } else {
            // Done
            printf("\nTotal: %lu bytes\n", ctx->total_read);
            SetEvent(ctx->hComplete);
        }
        break;

    case WINHTTP_CALLBACK_STATUS_REQUEST_ERROR: {
        WINHTTP_ASYNC_RESULT *result = (WINHTTP_ASYNC_RESULT *)lpvStatusInformation;
        printf("Async error: API=%lu, error=%lu\n",
               (DWORD)result->dwResult, result->dwError);
        SetEvent(ctx->hComplete);
        break;
    }
    }
}

int main(void) {
    HINTERNET hSession = WinHttpOpen(L"AsyncAgent/1.0",
        WINHTTP_ACCESS_TYPE_DEFAULT_PROXY, NULL, NULL,
        WINHTTP_FLAG_ASYNC);
    if (!hSession) return 1;

    WinHttpSetStatusCallback(hSession, http_callback,
        WINHTTP_CALLBACK_FLAG_ALL_COMPLETIONS |
        WINHTTP_CALLBACK_FLAG_REQUEST_ERROR,
        0);

    HINTERNET hConnect = WinHttpConnect(hSession,
        L"httpbin.org", INTERNET_DEFAULT_HTTPS_PORT, 0);

    HINTERNET hRequest = WinHttpOpenRequest(hConnect,
        L"GET", L"/get", NULL, NULL, NULL, WINHTTP_FLAG_SECURE);

    HTTP_CONTEXT ctx = {0};
    ctx.hRequest  = hRequest;
    ctx.hComplete = CreateEvent(NULL, TRUE, FALSE, NULL);

    // Send (async — callback fires on completion)
    WinHttpSendRequest(hRequest, NULL, 0, NULL, 0, 0, (DWORD_PTR)&ctx);

    // Wait for completion
    WaitForSingleObject(ctx.hComplete, 30000);
    CloseHandle(ctx.hComplete);

    WinHttpCloseHandle(hRequest);
    WinHttpCloseHandle(hConnect);
    WinHttpCloseHandle(hSession);
    return 0;
}
```

### Async callback status codes

| Status | Meaning |
|--------|---------|
| `WINHTTP_CALLBACK_STATUS_SENDREQUEST_COMPLETE` | Request sent, call ReceiveResponse |
| `WINHTTP_CALLBACK_STATUS_HEADERS_AVAILABLE` | Response headers received |
| `WINHTTP_CALLBACK_STATUS_DATA_AVAILABLE` | QueryDataAvailable completed |
| `WINHTTP_CALLBACK_STATUS_READ_COMPLETE` | ReadData completed |
| `WINHTTP_CALLBACK_STATUS_WRITE_COMPLETE` | WriteData completed |
| `WINHTTP_CALLBACK_STATUS_REQUEST_ERROR` | Error occurred |
| `WINHTTP_CALLBACK_STATUS_SECURE_FAILURE` | TLS error |
| `WINHTTP_CALLBACK_STATUS_CONNECTED_TO_SERVER` | TCP connection established |
| `WINHTTP_CALLBACK_STATUS_RESOLVING_NAME` | DNS lookup starting |

**Gotcha:** In async mode, the `lpvStatusInformation` buffer for `WINHTTP_CALLBACK_STATUS_READ_COMPLETE` is the **same buffer you passed to `WinHttpReadData`**. The `dwStatusInformationLength` parameter is the number of bytes read. Don't free or reuse that buffer until the callback fires.

---

## WinHTTP vs WinINet

| Feature | WinHTTP | WinINet |
|---------|---------|---------|
| **Designed for** | Services, background apps | Interactive apps (browsers) |
| **Cookie handling** | Manual | Automatic (shared with IE) |
| **Proxy auto-config** | Manual WPAD call | Automatic |
| **HTTPS** | Yes | Yes |
| **FTP** | No | Yes |
| **Cache** | No built-in cache | Shared IE cache |
| **Running as service** | Yes (designed for it) | Not recommended |
| **Thread safety** | Yes | Per-session only |
| **HTTP/2** | Win 10+ via option | No |
| **Redirects** | Auto (configurable) | Auto |
| **Credential handling** | Manual | Automatic (credential store) |
| **Header** | `<winhttp.h>` | `<wininet.h>` |
| **Lib** | `winhttp.lib` | `wininet.lib` |

**Use WinHTTP when:**
- Running as a Windows service
- You need clean, predictable behavior
- You don't want IE's cookie jar or cache
- Building security tools or C2 infrastructure

**Use WinINet when:**
- You want automatic cookie/cache management
- You want to blend in with normal browser traffic (uses IE's proxy/auth settings)
- You need FTP

---

## Common WinHTTP Error Codes

| Error | Value | Meaning |
|-------|-------|---------|
| `ERROR_WINHTTP_CANNOT_CONNECT` | 12029 | Cannot connect to server |
| `ERROR_WINHTTP_TIMEOUT` | 12002 | Operation timed out |
| `ERROR_WINHTTP_NAME_NOT_RESOLVED` | 12007 | DNS lookup failed |
| `ERROR_WINHTTP_SECURE_FAILURE` | 12175 | TLS error |
| `ERROR_WINHTTP_CONNECTION_ERROR` | 12030 | Connection dropped |
| `ERROR_WINHTTP_RESEND_REQUEST` | 12032 | Need to resend (after auth) |
| `ERROR_WINHTTP_CLIENT_AUTH_CERT_NEEDED` | 12044 | Server wants client cert |
| `ERROR_WINHTTP_HEADER_NOT_FOUND` | 12150 | Queried header doesn't exist |
| `ERROR_WINHTTP_INVALID_SERVER_RESPONSE` | 12152 | Malformed response |
| `ERROR_WINHTTP_REDIRECT_FAILED` | 12156 | Too many redirects or redirect error |

---

## Useful Options

```c
// Disable auto-redirects
DWORD disable_redir = WINHTTP_DISABLE_REDIRECTS;
WinHttpSetOption(hRequest, WINHTTP_OPTION_DISABLE_FEATURE,
                 &disable_redir, sizeof(disable_redir));

// Enable HTTP/2 (Windows 10+)
DWORD http2 = WINHTTP_PROTOCOL_FLAG_HTTP2;
WinHttpSetOption(hSession, WINHTTP_OPTION_ENABLE_HTTP_PROTOCOL,
                 &http2, sizeof(http2));

// Disable auto-decompression (to get raw gzip body)
DWORD no_decomp = WINHTTP_DECOMPRESSION_FLAG_ALL;
WinHttpSetOption(hRequest, WINHTTP_OPTION_DECOMPRESSION,
                 &no_decomp, sizeof(no_decomp));

// Max redirects
DWORD max_redirects = 5;
WinHttpSetOption(hRequest, WINHTTP_OPTION_MAX_HTTP_AUTOMATIC_REDIRECTS,
                 &max_redirects, sizeof(max_redirects));

// TLS 1.2 only
DWORD tls_protocols = WINHTTP_FLAG_SECURE_PROTOCOL_TLS1_2;
WinHttpSetOption(hSession, WINHTTP_OPTION_SECURE_PROTOCOLS,
                 &tls_protocols, sizeof(tls_protocols));
```

### TLS protocol flags

| Flag | Protocol |
|------|----------|
| `WINHTTP_FLAG_SECURE_PROTOCOL_SSL2` | SSL 2.0 (ancient, broken) |
| `WINHTTP_FLAG_SECURE_PROTOCOL_SSL3` | SSL 3.0 (broken) |
| `WINHTTP_FLAG_SECURE_PROTOCOL_TLS1` | TLS 1.0 |
| `WINHTTP_FLAG_SECURE_PROTOCOL_TLS1_1` | TLS 1.1 |
| `WINHTTP_FLAG_SECURE_PROTOCOL_TLS1_2` | TLS 1.2 |
| `WINHTTP_FLAG_SECURE_PROTOCOL_TLS1_3` | TLS 1.3 (Win 10 2004+) |
