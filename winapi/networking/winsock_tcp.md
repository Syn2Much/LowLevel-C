# Winsock TCP Reference

Link with: `ws2_32.lib` / `#pragma comment(lib, "ws2_32.lib")`

Headers: `<winsock2.h>`, `<ws2tcpip.h>`, `<windows.h>`

**Include order matters.** `winsock2.h` must come before `windows.h` or you get redefinition errors. Alternatively, `#define WIN32_LEAN_AND_MEAN` before including `windows.h`.

---

## WSAStartup / WSACleanup

Every process must call `WSAStartup` before any Winsock call. Call `WSACleanup` when done.

```c
#include <winsock2.h>
#include <ws2tcpip.h>
#pragma comment(lib, "ws2_32.lib")

WSADATA wsa;
int err = WSAStartup(MAKEWORD(2, 2), &wsa);
if (err != 0) {
    // err is the error code directly, NOT from WSAGetLastError
    printf("WSAStartup failed: %d\n", err);
    return 1;
}

// ... do work ...

WSACleanup();
```

- `MAKEWORD(2, 2)` requests Winsock 2.2. Always use this unless you have a reason not to.
- `WSAStartup` can be called multiple times; each needs a matching `WSACleanup`.
- After `WSACleanup`, all sockets are invalidated.

---

## socket()

```c
SOCKET s = socket(AF_INET, SOCK_STREAM, IPPROTO_TCP);
if (s == INVALID_SOCKET) {
    printf("socket() failed: %d\n", WSAGetLastError());
}
```

### Address families

| Constant    | Value | Meaning           |
|-------------|-------|-------------------|
| `AF_INET`   | 2     | IPv4              |
| `AF_INET6`  | 23    | IPv6              |
| `AF_UNSPEC`  | 0     | Let OS decide (used with `getaddrinfo`) |

### Socket types

| Constant       | Value | Meaning    |
|----------------|-------|------------|
| `SOCK_STREAM`  | 1     | TCP        |
| `SOCK_DGRAM`   | 2     | UDP        |
| `SOCK_RAW`     | 3     | Raw socket |

### Protocols

| Constant       | Value | Meaning |
|----------------|-------|---------|
| `IPPROTO_TCP`  | 6     | TCP     |
| `IPPROTO_UDP`  | 17    | UDP     |
| `IPPROTO_RAW`  | 255   | Raw IP  |

**Gotcha:** `SOCKET` is `UINT_PTR` on Windows, not `int`. Check against `INVALID_SOCKET`, not `-1` (even though `INVALID_SOCKET` is `(SOCKET)(~0)`). Close with `closesocket()`, not `close()`.

---

## Full TCP Client

```c
#define WIN32_LEAN_AND_MEAN
#include <windows.h>
#include <winsock2.h>
#include <ws2tcpip.h>
#include <stdio.h>
#pragma comment(lib, "ws2_32.lib")

int main(void) {
    WSADATA wsa;
    if (WSAStartup(MAKEWORD(2, 2), &wsa) != 0) return 1;

    struct addrinfo hints = {0};
    hints.ai_family   = AF_UNSPEC;    // IPv4 or IPv6
    hints.ai_socktype = SOCK_STREAM;
    hints.ai_protocol = IPPROTO_TCP;

    struct addrinfo *result = NULL;
    int err = getaddrinfo("example.com", "80", &hints, &result);
    if (err != 0) {
        printf("getaddrinfo failed: %d\n", err);
        WSACleanup();
        return 1;
    }

    SOCKET sock = INVALID_SOCKET;
    // Try each address until one connects
    for (struct addrinfo *ptr = result; ptr != NULL; ptr = ptr->ai_next) {
        sock = socket(ptr->ai_family, ptr->ai_socktype, ptr->ai_protocol);
        if (sock == INVALID_SOCKET) continue;

        if (connect(sock, ptr->ai_addr, (int)ptr->ai_addrlen) == SOCKET_ERROR) {
            closesocket(sock);
            sock = INVALID_SOCKET;
            continue;
        }
        break; // connected
    }
    freeaddrinfo(result);

    if (sock == INVALID_SOCKET) {
        printf("Unable to connect\n");
        WSACleanup();
        return 1;
    }

    // Send
    const char *req = "GET / HTTP/1.1\r\nHost: example.com\r\nConnection: close\r\n\r\n";
    int sent = send(sock, req, (int)strlen(req), 0);
    if (sent == SOCKET_ERROR) {
        printf("send failed: %d\n", WSAGetLastError());
        closesocket(sock);
        WSACleanup();
        return 1;
    }

    // Receive
    char buf[4096];
    int received;
    while ((received = recv(sock, buf, sizeof(buf) - 1, 0)) > 0) {
        buf[received] = '\0';
        printf("%s", buf);
    }
    if (received == SOCKET_ERROR) {
        printf("recv failed: %d\n", WSAGetLastError());
    }
    // received == 0 means connection closed gracefully

    closesocket(sock);
    WSACleanup();
    return 0;
}
```

### send() / recv() notes

- `send()` returns the number of bytes sent. It may be less than requested (partial send). Loop until all data is sent.
- `recv()` returns bytes received, `0` on graceful close, `SOCKET_ERROR` on error.
- Both take `int` for length on Windows, not `size_t`.
- Flags: `0` for normal, `MSG_PEEK` to peek, `MSG_OOB` for out-of-band.

```c
// Robust send loop
int send_all(SOCKET s, const char *buf, int len) {
    int total = 0;
    while (total < len) {
        int n = send(s, buf + total, len - total, 0);
        if (n == SOCKET_ERROR) return SOCKET_ERROR;
        total += n;
    }
    return total;
}
```

---

## Full TCP Server

```c
#define WIN32_LEAN_AND_MEAN
#include <windows.h>
#include <winsock2.h>
#include <ws2tcpip.h>
#include <stdio.h>
#pragma comment(lib, "ws2_32.lib")

int main(void) {
    WSADATA wsa;
    if (WSAStartup(MAKEWORD(2, 2), &wsa) != 0) return 1;

    struct addrinfo hints = {0};
    hints.ai_family   = AF_INET;
    hints.ai_socktype = SOCK_STREAM;
    hints.ai_protocol = IPPROTO_TCP;
    hints.ai_flags    = AI_PASSIVE; // bind to wildcard address

    struct addrinfo *result = NULL;
    if (getaddrinfo(NULL, "9090", &hints, &result) != 0) {
        WSACleanup();
        return 1;
    }

    SOCKET listen_sock = socket(result->ai_family, result->ai_socktype, result->ai_protocol);
    if (listen_sock == INVALID_SOCKET) {
        freeaddrinfo(result);
        WSACleanup();
        return 1;
    }

    // Allow address reuse
    int opt = 1;
    setsockopt(listen_sock, SOL_SOCKET, SO_REUSEADDR, (const char *)&opt, sizeof(opt));

    if (bind(listen_sock, result->ai_addr, (int)result->ai_addrlen) == SOCKET_ERROR) {
        printf("bind failed: %d\n", WSAGetLastError());
        freeaddrinfo(result);
        closesocket(listen_sock);
        WSACleanup();
        return 1;
    }
    freeaddrinfo(result);

    if (listen(listen_sock, SOMAXCONN) == SOCKET_ERROR) {
        printf("listen failed: %d\n", WSAGetLastError());
        closesocket(listen_sock);
        WSACleanup();
        return 1;
    }
    printf("Listening on port 9090...\n");

    // Accept loop (single client at a time)
    while (1) {
        struct sockaddr_storage client_addr;
        int addr_len = sizeof(client_addr);
        SOCKET client = accept(listen_sock, (struct sockaddr *)&client_addr, &addr_len);
        if (client == INVALID_SOCKET) {
            printf("accept failed: %d\n", WSAGetLastError());
            continue;
        }

        // Print client address
        char addr_str[INET6_ADDRSTRLEN];
        if (client_addr.ss_family == AF_INET) {
            struct sockaddr_in *s = (struct sockaddr_in *)&client_addr;
            inet_ntop(AF_INET, &s->sin_addr, addr_str, sizeof(addr_str));
            printf("Client connected: %s:%d\n", addr_str, ntohs(s->sin_port));
        }

        // Echo server
        char buf[1024];
        int n;
        while ((n = recv(client, buf, sizeof(buf), 0)) > 0) {
            send(client, buf, n, 0);
        }

        closesocket(client);
    }

    closesocket(listen_sock);
    WSACleanup();
    return 0;
}
```

---

## Socket Options

All Winsock `setsockopt`/`getsockopt` take `const char *` for the value pointer (not `const void *` like POSIX).

```c
int val = 1;
setsockopt(s, SOL_SOCKET, SO_REUSEADDR, (const char *)&val, sizeof(val));
```

### SOL_SOCKET level

| Option              | Type     | Description |
|---------------------|----------|-------------|
| `SO_REUSEADDR`      | `int`    | Allow binding to address already in use. **On Windows this is dangerous** — see SO_EXCLUSIVEADDRUSE section below. |
| `SO_KEEPALIVE`      | `int`    | Enable TCP keepalives. Default interval is 2 hours; use `SIO_KEEPALIVE_VALS` via `WSAIoctl` to customize. |
| `SO_RCVTIMEO`       | `DWORD`  | Receive timeout in **milliseconds**. |
| `SO_SNDTIMEO`       | `DWORD`  | Send timeout in **milliseconds**. |
| `SO_LINGER`         | `struct linger` | Control behavior on `closesocket`. |
| `SO_RCVBUF`         | `int`    | Receive buffer size. |
| `SO_SNDBUF`         | `int`    | Send buffer size. |
| `SO_EXCLUSIVEADDRUSE` | `int`  | Prevent other sockets from binding to same port. |

```c
// Receive timeout: 5 seconds
DWORD timeout = 5000;
setsockopt(s, SOL_SOCKET, SO_RCVTIMEO, (const char *)&timeout, sizeof(timeout));

// Linger: close immediately, discard unsent data
struct linger lin = { .l_onoff = 1, .l_linger = 0 };
setsockopt(s, SOL_SOCKET, SO_LINGER, (const char *)&lin, sizeof(lin));

// Linger: wait up to 10 seconds for data to be sent
struct linger lin2 = { .l_onoff = 1, .l_linger = 10 };
setsockopt(s, SOL_SOCKET, SO_LINGER, (const char *)&lin2, sizeof(lin2));
```

**Gotcha:** `SO_RCVTIMEO` / `SO_SNDTIMEO` on Windows take a `DWORD` (milliseconds), not a `struct timeval` like POSIX.

### IPPROTO_TCP level

| Option          | Type  | Description |
|-----------------|-------|-------------|
| `TCP_NODELAY`   | `int` | Disable Nagle's algorithm. Sends data immediately without waiting to coalesce small packets. |
| `TCP_KEEPIDLE`  | `int` | Seconds before first keepalive probe (Windows 10 1709+). |
| `TCP_KEEPINTVL` | `int` | Seconds between keepalive probes (Windows 10 1709+). |
| `TCP_KEEPCNT`   | `int` | Number of keepalive probes before dropping (Windows 10 1709+). |

```c
int nodelay = 1;
setsockopt(s, IPPROTO_TCP, TCP_NODELAY, (const char *)&nodelay, sizeof(nodelay));
```

### Keepalive tuning (pre-Win10 1709)

```c
#include <mstcpip.h>

struct tcp_keepalive ka = {0};
ka.onoff             = 1;
ka.keepalivetime     = 10000;  // 10 seconds before first probe
ka.keepaliveinterval = 1000;   // 1 second between probes
DWORD bytes_returned;
WSAIoctl(s, SIO_KEEPALIVE_VALS, &ka, sizeof(ka), NULL, 0, &bytes_returned, NULL, NULL);
```

---

## Non-blocking Mode

```c
u_long mode = 1; // 1 = non-blocking, 0 = blocking
if (ioctlsocket(s, FIONBIO, &mode) == SOCKET_ERROR) {
    printf("ioctlsocket failed: %d\n", WSAGetLastError());
}
```

In non-blocking mode:
- `connect()` returns `SOCKET_ERROR` with `WSAEWOULDBLOCK` immediately. Use `select()` to check when connection completes.
- `send()` / `recv()` return `SOCKET_ERROR` with `WSAEWOULDBLOCK` if the operation would block.
- `accept()` returns `INVALID_SOCKET` with `WSAEWOULDBLOCK` if no pending connections.

### Non-blocking connect pattern

```c
u_long nb = 1;
ioctlsocket(s, FIONBIO, &nb);

int ret = connect(s, addr, addrlen);
if (ret == SOCKET_ERROR) {
    int err = WSAGetLastError();
    if (err != WSAEWOULDBLOCK) {
        // real error
    }
}

// Wait for connection with timeout
fd_set write_fds, error_fds;
FD_ZERO(&write_fds);
FD_ZERO(&error_fds);
FD_SET(s, &write_fds);
FD_SET(s, &error_fds);

struct timeval tv = { .tv_sec = 5, .tv_usec = 0 };
ret = select(0, NULL, &write_fds, &error_fds, &tv);
if (ret == 0) {
    // timeout
} else if (FD_ISSET(s, &error_fds)) {
    // connection failed
    int err;
    int errlen = sizeof(err);
    getsockopt(s, SOL_SOCKET, SO_ERROR, (char *)&err, &errlen);
} else if (FD_ISSET(s, &write_fds)) {
    // connected, switch back to blocking if needed
    nb = 0;
    ioctlsocket(s, FIONBIO, &nb);
}
```

---

## select()

```c
int select(
    int nfds,              // Ignored on Windows (pass 0)
    fd_set *readfds,       // Check for readable sockets
    fd_set *writefds,      // Check for writable sockets
    fd_set *exceptfds,     // Check for errors / OOB data
    const struct timeval *timeout  // NULL = block forever, {0,0} = poll
);
```

**Gotcha:** The first parameter `nfds` is completely ignored on Windows. POSIX uses it as highest fd + 1.

### fd_set operations

```c
fd_set fds;
FD_ZERO(&fds);           // Clear the set
FD_SET(sock, &fds);      // Add socket to set
FD_CLR(sock, &fds);      // Remove socket from set
FD_ISSET(sock, &fds);    // Check if socket is in set
```

**Gotcha:** Windows `fd_set` is an array of `SOCKET` handles (up to `FD_SETSIZE`, default 64). On POSIX it's a bitmask. You can increase `FD_SETSIZE` by defining it before including `winsock2.h`:

```c
#define FD_SETSIZE 1024
#include <winsock2.h>
```

### Return values

- `> 0`: Number of sockets ready across all sets.
- `0`: Timeout expired, no sockets ready.
- `SOCKET_ERROR`: Error, check `WSAGetLastError()`.

### What triggers readability

- Data available to `recv`.
- Connection closed (recv will return 0).
- Listening socket has pending connections (accept will succeed).
- Error pending (recv will return `SOCKET_ERROR`).

### What triggers writability

- Buffer space available for `send`.
- Non-blocking `connect` completed (successfully or not — check error set too).

---

## WSAPoll

Available since Windows Vista. Closer to POSIX `poll()`.

```c
#include <winsock2.h>

WSAPOLLFD fds[2];
fds[0].fd     = listen_sock;
fds[0].events = POLLRDNORM;  // readable
fds[0].revents = 0;

fds[1].fd     = client_sock;
fds[1].events = POLLRDNORM;
fds[1].revents = 0;

int ret = WSAPoll(fds, 2, 5000); // 5 second timeout, -1 for infinite

if (ret > 0) {
    if (fds[0].revents & POLLRDNORM) {
        // listen_sock ready to accept
    }
    if (fds[1].revents & POLLRDNORM) {
        // client_sock has data to read
    }
    if (fds[1].revents & (POLLERR | POLLHUP)) {
        // error or hangup
    }
}
```

### Event flags

| Flag         | Meaning |
|--------------|---------|
| `POLLRDNORM` | Normal data can be read |
| `POLLWRNORM` | Can write without blocking |
| `POLLERR`    | Error (revents only) |
| `POLLHUP`    | Hang up (revents only) |
| `POLLNVAL`   | Invalid socket (revents only) |
| `POLLPRI`    | Priority/OOB data |
| `POLLRDBAND` | Priority band data can be read |

**Gotcha:** There's a known bug in older Windows versions where `WSAPoll` doesn't properly report failed non-blocking connects. Use `select()` for non-blocking connect if targeting older systems.

---

## Graceful Shutdown

```c
// Signal we're done sending
shutdown(s, SD_SEND);

// Drain remaining data from peer
char buf[1024];
while (recv(s, buf, sizeof(buf), 0) > 0) {
    // discard or process
}

closesocket(s);
```

### shutdown() constants

| Constant   | Value | Meaning |
|------------|-------|---------|
| `SD_RECEIVE` | 0   | No more receives |
| `SD_SEND`    | 1   | No more sends (sends FIN) |
| `SD_BOTH`    | 2   | No more sends or receives |

**Why shutdown before close:** `closesocket()` with default linger settings might discard buffered outgoing data or send RST. Calling `shutdown(SD_SEND)` sends a FIN, signaling the peer that you're done. Draining the receive side ensures you process any data the peer sent before they saw your FIN.

---

## WSAGetLastError Codes

| Code | Constant | Meaning |
|------|----------|---------|
| 10004 | `WSAEINTR` | Blocking call was cancelled |
| 10013 | `WSAEACCES` | Permission denied (e.g., broadcast without SO_BROADCAST) |
| 10022 | `WSAEINVAL` | Invalid argument |
| 10035 | `WSAEWOULDBLOCK` | Operation would block (non-blocking socket) |
| 10036 | `WSAEINPROGRESS` | Operation in progress |
| 10037 | `WSAEALREADY` | Operation already in progress |
| 10038 | `WSAENOTSOCK` | Not a socket |
| 10048 | `WSAEADDRINUSE` | Address already in use |
| 10049 | `WSAEADDRNOTAVAIL` | Address not available |
| 10050 | `WSAENETDOWN` | Network is down |
| 10051 | `WSAENETUNREACH` | Network unreachable |
| 10052 | `WSAENETRESET` | Connection dropped on network reset |
| 10053 | `WSAECONNABORTED` | Connection aborted by local software |
| 10054 | `WSAECONNRESET` | Connection reset by remote peer (RST received) |
| 10055 | `WSAENOBUFS` | No buffer space available |
| 10056 | `WSAEISCONN` | Socket is already connected |
| 10057 | `WSAENOTCONN` | Socket is not connected |
| 10058 | `WSAESHUTDOWN` | Socket has been shut down |
| 10060 | `WSAETIMEDOUT` | Connection timed out |
| 10061 | `WSAECONNREFUSED` | Connection refused (no one listening) |
| 10064 | `WSAEHOSTDOWN` | Host is down |
| 10065 | `WSAEHOSTUNREACH` | Host unreachable |
| 10091 | `WSASYSNOTREADY` | Network subsystem not ready |
| 10093 | `WSANOTINITIALISED` | WSAStartup not yet called |
| 11001 | `WSAHOST_NOT_FOUND` | Host not found |
| 11002 | `WSATRY_AGAIN` | Non-authoritative host not found |

**Gotcha:** `WSAECONNRESET` (10054) on UDP means an ICMP port unreachable was received. On TCP it means the peer sent a RST. On a UDP socket, this can happen after `sendto` to a port that's not listening — Windows reports it on the next `recvfrom`.

---

## IPv6 Dual-Stack

Create an IPv6 socket and disable `IPV6_V6ONLY` to accept both IPv4 and IPv6 connections.

```c
SOCKET s = socket(AF_INET6, SOCK_STREAM, IPPROTO_TCP);

// Allow both IPv4 and IPv6
int v6only = 0;
setsockopt(s, IPPROTO_IPV6, IPV6_V6ONLY, (const char *)&v6only, sizeof(v6only));

struct sockaddr_in6 addr = {0};
addr.sin6_family = AF_INET6;
addr.sin6_port   = htons(9090);
addr.sin6_addr   = in6addr_any;  // :: (both v4 and v6)

bind(s, (struct sockaddr *)&addr, sizeof(addr));
listen(s, SOMAXCONN);
```

IPv4 clients will appear as IPv4-mapped IPv6 addresses: `::ffff:192.168.1.1`

**Gotcha:** On Windows, `IPV6_V6ONLY` defaults to `1` (unlike Linux where it defaults to `0` in many distros). You must explicitly set it to `0` for dual-stack.

---

## inet_pton / inet_ntop

```c
#include <ws2tcpip.h>

// String to binary
struct in_addr ipv4_addr;
if (inet_pton(AF_INET, "192.168.1.1", &ipv4_addr) != 1) {
    // 0 = invalid format, -1 = error
}

struct in6_addr ipv6_addr;
inet_pton(AF_INET6, "::1", &ipv6_addr);

// Binary to string
char str[INET6_ADDRSTRLEN];
inet_ntop(AF_INET, &ipv4_addr, str, sizeof(str));
printf("Address: %s\n", str);
```

**Gotcha:** Don't use `inet_addr()` or `inet_ntoa()` — they're deprecated, not thread-safe, and can't handle IPv6.

---

## Multi-Client Server with select()

```c
#define WIN32_LEAN_AND_MEAN
#define FD_SETSIZE 256
#include <windows.h>
#include <winsock2.h>
#include <ws2tcpip.h>
#include <stdio.h>
#pragma comment(lib, "ws2_32.lib")

int main(void) {
    WSADATA wsa;
    if (WSAStartup(MAKEWORD(2, 2), &wsa) != 0) return 1;

    SOCKET listen_sock = socket(AF_INET, SOCK_STREAM, IPPROTO_TCP);
    if (listen_sock == INVALID_SOCKET) return 1;

    int opt = 1;
    setsockopt(listen_sock, SOL_SOCKET, SO_EXCLUSIVEADDRUSE, (const char *)&opt, sizeof(opt));

    struct sockaddr_in addr = {0};
    addr.sin_family      = AF_INET;
    addr.sin_addr.s_addr = INADDR_ANY;
    addr.sin_port        = htons(9090);

    if (bind(listen_sock, (struct sockaddr *)&addr, sizeof(addr)) == SOCKET_ERROR) return 1;
    if (listen(listen_sock, SOMAXCONN) == SOCKET_ERROR) return 1;

    printf("Listening on port 9090\n");

    SOCKET clients[FD_SETSIZE];
    int num_clients = 0;

    while (1) {
        fd_set read_fds;
        FD_ZERO(&read_fds);
        FD_SET(listen_sock, &read_fds);

        for (int i = 0; i < num_clients; i++) {
            FD_SET(clients[i], &read_fds);
        }

        struct timeval tv = { .tv_sec = 1, .tv_usec = 0 };
        int ready = select(0, &read_fds, NULL, NULL, &tv);
        if (ready == SOCKET_ERROR) {
            printf("select error: %d\n", WSAGetLastError());
            break;
        }
        if (ready == 0) continue; // timeout

        // Check for new connections
        if (FD_ISSET(listen_sock, &read_fds)) {
            SOCKET new_client = accept(listen_sock, NULL, NULL);
            if (new_client != INVALID_SOCKET) {
                if (num_clients < FD_SETSIZE - 1) {
                    clients[num_clients++] = new_client;
                    printf("Client connected (total: %d)\n", num_clients);
                } else {
                    closesocket(new_client);
                    printf("Max clients reached, rejected connection\n");
                }
            }
        }

        // Check existing clients for data
        for (int i = 0; i < num_clients; i++) {
            if (!FD_ISSET(clients[i], &read_fds)) continue;

            char buf[1024];
            int n = recv(clients[i], buf, sizeof(buf), 0);
            if (n <= 0) {
                // Disconnected or error
                closesocket(clients[i]);
                clients[i] = clients[--num_clients]; // swap-remove
                printf("Client disconnected (total: %d)\n", num_clients);
                i--; // re-check this index
            } else {
                // Echo back
                send(clients[i], buf, n, 0);
            }
        }
    }

    for (int i = 0; i < num_clients; i++) closesocket(clients[i]);
    closesocket(listen_sock);
    WSACleanup();
    return 0;
}
```

---

## Overlapped I/O (WSARecv / WSASend)

Overlapped I/O is Windows's async socket mechanism. Sockets must be created with `WSA_FLAG_OVERLAPPED` (default for `socket()`).

```c
// WSASend
WSABUF data_buf;
data_buf.buf = send_buffer;
data_buf.len = send_len;

DWORD bytes_sent;
WSAOVERLAPPED overlapped = {0};
overlapped.hEvent = WSACreateEvent();

int ret = WSASend(s, &data_buf, 1, &bytes_sent, 0, &overlapped, NULL);
if (ret == SOCKET_ERROR) {
    if (WSAGetLastError() == WSA_IO_PENDING) {
        // Operation pending, wait for it
        WSAWaitForMultipleEvents(1, &overlapped.hEvent, TRUE, WSA_INFINITE, FALSE);
        DWORD flags;
        WSAGetOverlappedResult(s, &overlapped, &bytes_sent, FALSE, &flags);
    }
}
WSACloseEvent(overlapped.hEvent);
```

```c
// WSARecv
WSABUF recv_buf;
recv_buf.buf = buffer;
recv_buf.len = buffer_size;

DWORD bytes_received, flags = 0;
WSAOVERLAPPED overlapped = {0};
overlapped.hEvent = WSACreateEvent();

int ret = WSARecv(s, &recv_buf, 1, &bytes_received, &flags, &overlapped, NULL);
if (ret == SOCKET_ERROR) {
    if (WSAGetLastError() == WSA_IO_PENDING) {
        WSAWaitForMultipleEvents(1, &overlapped.hEvent, TRUE, 5000, FALSE);
        WSAGetOverlappedResult(s, &overlapped, &bytes_received, FALSE, &flags);
    }
}
WSACloseEvent(overlapped.hEvent);
```

### Completion routines (alternative to events)

```c
void CALLBACK recv_complete(DWORD dwError, DWORD cbTransferred,
                            LPWSAOVERLAPPED lpOverlapped, DWORD dwFlags) {
    if (dwError == 0 && cbTransferred > 0) {
        // Process received data
    }
}

WSAOVERLAPPED overlapped = {0};
DWORD flags = 0;
WSARecv(s, &recv_buf, 1, NULL, &flags, &overlapped, recv_complete);

// Must enter alertable wait for callback to fire
SleepEx(INFINITE, TRUE);
```

**For high-concurrency servers:** Use I/O Completion Ports (IOCP) with `CreateIoCompletionPort` + `GetQueuedCompletionStatus`. That's the Windows equivalent of epoll/kqueue and the only sane choice for 1000+ concurrent connections.

---

## SO_EXCLUSIVEADDRUSE vs SO_REUSEADDR

This is a critical Windows-specific distinction:

### SO_REUSEADDR on Windows (DANGEROUS)

On POSIX, `SO_REUSEADDR` allows binding to a port in `TIME_WAIT`. On Windows, it allows **any** process to bind to the same port, even if another socket is actively listening. This means:
- A malicious process can hijack your port.
- The OS decides which socket gets incoming connections (often the most recently bound one).

### SO_EXCLUSIVEADDRUSE (USE THIS)

```c
int exclusive = 1;
setsockopt(s, SOL_SOCKET, SO_EXCLUSIVEADDRUSE, (const char *)&exclusive, sizeof(exclusive));
```

This prevents any other socket from binding to the same address/port, even with `SO_REUSEADDR`. **Always use this for server sockets unless you have a specific reason not to.**

### What about TIME_WAIT?

With `SO_EXCLUSIVEADDRUSE`, you can't bind to a port in `TIME_WAIT` state. Options:
1. Wait for `TIME_WAIT` to expire (typically 2 minutes on Windows).
2. Use a different port.
3. Set `SO_LINGER` with `l_linger = 0` to send RST instead of FIN (skips `TIME_WAIT` but is not graceful).

| Scenario | `SO_REUSEADDR` | `SO_EXCLUSIVEADDRUSE` | No option |
|----------|----------------|----------------------|-----------|
| Bind to port in `TIME_WAIT` | Yes | No | No |
| Another process can steal port | Yes | No | Yes (with `SO_REUSEADDR`) |
| Recommended for servers | No | **Yes** | Depends |

---

## Quick Recipes

### Get local address of connected socket

```c
struct sockaddr_storage local;
int len = sizeof(local);
getsockname(s, (struct sockaddr *)&local, &len);
```

### Get peer address

```c
struct sockaddr_storage peer;
int len = sizeof(peer);
getpeername(s, (struct sockaddr *)&peer, &len);
```

### Check if connection is alive

There is no reliable way to check without doing I/O. `recv` with `MSG_PEEK` or a zero-byte `send` are common approaches but not foolproof. TCP keepalives or application-level heartbeats are the real answer.

### FormatMessage for Winsock errors

```c
void print_wsa_error(int err) {
    char *msg = NULL;
    FormatMessageA(
        FORMAT_MESSAGE_ALLOCATE_BUFFER | FORMAT_MESSAGE_FROM_SYSTEM | FORMAT_MESSAGE_IGNORE_INSERTS,
        NULL, err, MAKELANGID(LANG_NEUTRAL, SUBLANG_DEFAULT),
        (LPSTR)&msg, 0, NULL);
    if (msg) {
        printf("Error %d: %s", err, msg);
        LocalFree(msg);
    }
}
```
