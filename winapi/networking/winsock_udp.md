# Winsock UDP Reference

Link with: `ws2_32.lib` / `#pragma comment(lib, "ws2_32.lib")`

Headers: `<winsock2.h>`, `<ws2tcpip.h>`

---

## UDP Socket Creation

```c
SOCKET s = socket(AF_INET, SOCK_DGRAM, IPPROTO_UDP);
if (s == INVALID_SOCKET) {
    printf("socket failed: %d\n", WSAGetLastError());
}
```

No `listen()`, no `accept()`, no `connect()` required (though `connect` is optional — see below).

---

## UDP Client — sendto / recvfrom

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

    SOCKET s = socket(AF_INET, SOCK_DGRAM, IPPROTO_UDP);
    if (s == INVALID_SOCKET) {
        WSACleanup();
        return 1;
    }

    struct sockaddr_in dest = {0};
    dest.sin_family = AF_INET;
    dest.sin_port   = htons(9090);
    inet_pton(AF_INET, "127.0.0.1", &dest.sin_addr);

    const char *msg = "Hello UDP";
    int sent = sendto(s, msg, (int)strlen(msg), 0,
                      (struct sockaddr *)&dest, sizeof(dest));
    if (sent == SOCKET_ERROR) {
        printf("sendto failed: %d\n", WSAGetLastError());
        closesocket(s);
        WSACleanup();
        return 1;
    }

    // Receive response (with timeout)
    DWORD timeout = 3000;
    setsockopt(s, SOL_SOCKET, SO_RCVTIMEO, (const char *)&timeout, sizeof(timeout));

    char buf[65535];
    struct sockaddr_in from = {0};
    int from_len = sizeof(from);
    int received = recvfrom(s, buf, sizeof(buf), 0,
                            (struct sockaddr *)&from, &from_len);
    if (received == SOCKET_ERROR) {
        int err = WSAGetLastError();
        if (err == WSAETIMEDOUT)
            printf("Timed out waiting for response\n");
        else if (err == WSAECONNRESET)
            printf("ICMP port unreachable — nobody listening\n");
        else
            printf("recvfrom failed: %d\n", err);
    } else {
        buf[received] = '\0';
        char addr_str[INET_ADDRSTRLEN];
        inet_ntop(AF_INET, &from.sin_addr, addr_str, sizeof(addr_str));
        printf("Received %d bytes from %s:%d: %s\n",
               received, addr_str, ntohs(from.sin_port), buf);
    }

    closesocket(s);
    WSACleanup();
    return 0;
}
```

**Gotcha:** On Windows, if you `sendto` a UDP socket to a port where nothing is listening, the remote host sends back an ICMP "port unreachable." Windows records this and the *next* `recvfrom` on that socket fails with `WSAECONNRESET` (10054). This is the "ICMP port unreachable" bug that bites everyone.

To disable this behavior:

```c
#define SIO_UDP_CONNRESET _WSAIOW(IOC_VENDOR, 12)
BOOL bNewBehavior = FALSE;
DWORD dwBytesReturned = 0;
WSAIoctl(s, SIO_UDP_CONNRESET, &bNewBehavior, sizeof(bNewBehavior),
         NULL, 0, &dwBytesReturned, NULL, NULL);
```

---

## UDP Server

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

    SOCKET s = socket(AF_INET, SOCK_DGRAM, IPPROTO_UDP);
    if (s == INVALID_SOCKET) {
        WSACleanup();
        return 1;
    }

    // Disable ICMP port unreachable errors
    #define SIO_UDP_CONNRESET _WSAIOW(IOC_VENDOR, 12)
    BOOL bNewBehavior = FALSE;
    DWORD dwBytesReturned = 0;
    WSAIoctl(s, SIO_UDP_CONNRESET, &bNewBehavior, sizeof(bNewBehavior),
             NULL, 0, &dwBytesReturned, NULL, NULL);

    struct sockaddr_in addr = {0};
    addr.sin_family      = AF_INET;
    addr.sin_addr.s_addr = INADDR_ANY;
    addr.sin_port        = htons(9090);

    if (bind(s, (struct sockaddr *)&addr, sizeof(addr)) == SOCKET_ERROR) {
        printf("bind failed: %d\n", WSAGetLastError());
        closesocket(s);
        WSACleanup();
        return 1;
    }

    printf("UDP server listening on port 9090\n");

    char buf[65535];
    while (1) {
        struct sockaddr_in client = {0};
        int client_len = sizeof(client);

        int n = recvfrom(s, buf, sizeof(buf), 0,
                         (struct sockaddr *)&client, &client_len);
        if (n == SOCKET_ERROR) {
            printf("recvfrom error: %d\n", WSAGetLastError());
            continue;
        }

        char addr_str[INET_ADDRSTRLEN];
        inet_ntop(AF_INET, &client.sin_addr, addr_str, sizeof(addr_str));
        printf("Received %d bytes from %s:%d\n", n, addr_str, ntohs(client.sin_port));

        // Echo back
        sendto(s, buf, n, 0, (struct sockaddr *)&client, client_len);
    }

    closesocket(s);
    WSACleanup();
    return 0;
}
```

---

## Broadcast

```c
// Enable broadcast on socket
int broadcast = 1;
setsockopt(s, SOL_SOCKET, SO_BROADCAST, (const char *)&broadcast, sizeof(broadcast));

// Send to limited broadcast
struct sockaddr_in dest = {0};
dest.sin_family      = AF_INET;
dest.sin_port        = htons(9090);
dest.sin_addr.s_addr = INADDR_BROADCAST; // 255.255.255.255

sendto(s, msg, msg_len, 0, (struct sockaddr *)&dest, sizeof(dest));

// Or send to subnet broadcast (e.g., 192.168.1.255 for /24)
inet_pton(AF_INET, "192.168.1.255", &dest.sin_addr);
sendto(s, msg, msg_len, 0, (struct sockaddr *)&dest, sizeof(dest));
```

**Gotcha:** `SO_BROADCAST` must be set before sending to a broadcast address, otherwise `sendto` fails with `WSAEACCES` (10013).

### Limited vs directed broadcast

| Address | Type | Behavior |
|---------|------|----------|
| `255.255.255.255` | Limited broadcast | Never forwarded by routers. Local network only. |
| `192.168.1.255` | Directed/subnet broadcast | Targets specific subnet. Routers may forward (rare). |

### Receiving broadcasts

Bind to `INADDR_ANY` and the specific port. The socket will receive broadcasts sent to that port on any local interface.

```c
struct sockaddr_in addr = {0};
addr.sin_family      = AF_INET;
addr.sin_addr.s_addr = INADDR_ANY;
addr.sin_port        = htons(9090);
bind(s, (struct sockaddr *)&addr, sizeof(addr));
// recvfrom will now get broadcast packets on port 9090
```

---

## Multicast

### Joining a multicast group

```c
#include <ws2tcpip.h>

// Multicast addresses: 224.0.0.0 to 239.255.255.255
// 224.0.0.x = local network control (TTL 1, not forwarded)
// 239.0.0.0/8 = administratively scoped (private use)

SOCKET s = socket(AF_INET, SOCK_DGRAM, IPPROTO_UDP);

// Bind to the multicast port
struct sockaddr_in addr = {0};
addr.sin_family      = AF_INET;
addr.sin_addr.s_addr = INADDR_ANY;
addr.sin_port        = htons(5000);
bind(s, (struct sockaddr *)&addr, sizeof(addr));

// Join multicast group
struct ip_mreq mreq;
inet_pton(AF_INET, "239.1.2.3", &mreq.imr_multiaddr);
mreq.imr_interface.s_addr = INADDR_ANY; // use default interface

if (setsockopt(s, IPPROTO_IP, IP_ADD_MEMBERSHIP,
               (const char *)&mreq, sizeof(mreq)) == SOCKET_ERROR) {
    printf("IP_ADD_MEMBERSHIP failed: %d\n", WSAGetLastError());
}

// Now recvfrom will receive multicast packets
char buf[65535];
struct sockaddr_in from;
int from_len = sizeof(from);
int n = recvfrom(s, buf, sizeof(buf), 0, (struct sockaddr *)&from, &from_len);
```

### Sending multicast

```c
SOCKET s = socket(AF_INET, SOCK_DGRAM, IPPROTO_UDP);

// Set TTL (1 = local network only, default)
int ttl = 1;
setsockopt(s, IPPROTO_IP, IP_MULTICAST_TTL, (const char *)&ttl, sizeof(ttl));

// Optionally set outgoing interface
struct in_addr iface;
iface.s_addr = INADDR_ANY; // default
setsockopt(s, IPPROTO_IP, IP_MULTICAST_IF, (const char *)&iface, sizeof(iface));

// Optionally enable loopback (receive your own multicast packets)
int loop = 1; // 1 = enabled (default)
setsockopt(s, IPPROTO_IP, IP_MULTICAST_LOOP, (const char *)&loop, sizeof(loop));

struct sockaddr_in dest = {0};
dest.sin_family = AF_INET;
dest.sin_port   = htons(5000);
inet_pton(AF_INET, "239.1.2.3", &dest.sin_addr);

sendto(s, data, data_len, 0, (struct sockaddr *)&dest, sizeof(dest));
```

### Leaving a multicast group

```c
setsockopt(s, IPPROTO_IP, IP_DROP_MEMBERSHIP, (const char *)&mreq, sizeof(mreq));
```

### Multicast socket options summary

| Option | Level | Type | Description |
|--------|-------|------|-------------|
| `IP_ADD_MEMBERSHIP` | `IPPROTO_IP` | `struct ip_mreq` | Join group |
| `IP_DROP_MEMBERSHIP` | `IPPROTO_IP` | `struct ip_mreq` | Leave group |
| `IP_MULTICAST_TTL` | `IPPROTO_IP` | `int` | TTL for outgoing packets |
| `IP_MULTICAST_IF` | `IPPROTO_IP` | `struct in_addr` | Outgoing interface |
| `IP_MULTICAST_LOOP` | `IPPROTO_IP` | `int` | Receive own multicast |

### Multicast with SO_REUSEADDR

Multiple sockets on the same machine can bind to the same multicast port if they all set `SO_REUSEADDR` before `bind()`:

```c
int reuse = 1;
setsockopt(s, SOL_SOCKET, SO_REUSEADDR, (const char *)&reuse, sizeof(reuse));
// then bind, then join group
```

### IPv6 multicast

```c
struct ipv6_mreq mreq6;
inet_pton(AF_INET6, "ff02::1", &mreq6.ipv6mr_multiaddr);
mreq6.ipv6mr_interface = 0; // default interface

setsockopt(s, IPPROTO_IPV6, IPV6_ADD_MEMBERSHIP,
           (const char *)&mreq6, sizeof(mreq6));
```

---

## Connected UDP Sockets

Calling `connect()` on a UDP socket doesn't establish a connection — it sets a default destination.

```c
SOCKET s = socket(AF_INET, SOCK_DGRAM, IPPROTO_UDP);

struct sockaddr_in dest = {0};
dest.sin_family = AF_INET;
dest.sin_port   = htons(9090);
inet_pton(AF_INET, "10.0.0.1", &dest.sin_addr);

connect(s, (struct sockaddr *)&dest, sizeof(dest));

// Now use send/recv instead of sendto/recvfrom
send(s, "hello", 5, 0);

char buf[1024];
int n = recv(s, buf, sizeof(buf), 0);
```

### Benefits of connected UDP

1. **Can use `send()`/`recv()`** instead of `sendto()`/`recvfrom()`.
2. **Filters incoming packets.** Only datagrams from the connected address are received. Others are discarded by the kernel.
3. **ICMP errors are delivered.** If the peer's port is unreachable, `recv` returns an error instead of silently losing the packet (on connected sockets).
4. **Slight performance gain.** The kernel caches the route lookup.

### Reconnecting or disconnecting

```c
// Change destination
struct sockaddr_in new_dest = {0};
new_dest.sin_family = AF_INET;
inet_pton(AF_INET, "10.0.0.2", &new_dest.sin_addr);
new_dest.sin_port = htons(8080);
connect(s, (struct sockaddr *)&new_dest, sizeof(new_dest));

// Disconnect (unset default destination)
struct sockaddr_in unspec = {0};
unspec.sin_family = AF_UNSPEC;
connect(s, (struct sockaddr *)&unspec, sizeof(unspec));
// Socket is now "unconnected" again, use sendto/recvfrom
```

---

## UDP Message Boundaries vs TCP Stream

**UDP preserves message boundaries. TCP does not.**

| Property | UDP | TCP |
|----------|-----|-----|
| Message boundaries | Preserved. One `sendto` = one `recvfrom` | No boundaries. Data is a byte stream. |
| Ordering | Not guaranteed | Guaranteed |
| Reliability | Not guaranteed (packets can be lost, duplicated) | Guaranteed (retransmissions) |
| `recv` behavior | Returns exactly one datagram | Returns 1 to N bytes from the stream |

```c
// UDP: if sender does sendto(s, "AAAA", 4, ...) then sendto(s, "BBBB", 4, ...)
// receiver gets: recvfrom -> "AAAA" (4 bytes), recvfrom -> "BBBB" (4 bytes)
// Never "AAAABBBB" in one recv

// TCP: if sender does send(s, "AAAA", 4, 0) then send(s, "BBBB", 4, 0)
// receiver might get: recv -> "AAAABBBB" (8 bytes) in one call
// or: recv -> "AAA" (3 bytes), recv -> "ABBBB" (5 bytes)
// or any other split
```

**Gotcha:** If your `recvfrom` buffer is smaller than the incoming datagram, the excess data is **discarded** and `recvfrom` returns `SOCKET_ERROR` with `WSAEMSGSIZE` (10040). The data you did receive is valid, but the rest of the datagram is gone.

```c
char small_buf[4];
int n = recvfrom(s, small_buf, sizeof(small_buf), 0, ...);
// If datagram was 100 bytes: n = SOCKET_ERROR, WSAGetLastError() = WSAEMSGSIZE
// small_buf contains first 4 bytes, remaining 96 bytes are lost
```

---

## Maximum Datagram Sizes and Fragmentation

| Layer | Limit | Notes |
|-------|-------|-------|
| IPv4 theoretical max | 65,535 bytes (total IP packet) | IP header is 20 bytes minimum |
| Max UDP payload (IPv4) | 65,507 bytes | 65,535 - 20 (IP) - 8 (UDP) |
| Max UDP payload (IPv6) | 65,527 bytes | 65,535 - 8 (UDP), no IP header overhead for jumbograms |
| Typical Ethernet MTU | 1,500 bytes | |
| Safe UDP payload (no frag) | ~1,472 bytes (IPv4) | 1500 - 20 (IP) - 8 (UDP) |
| Safe UDP payload (no frag) | ~1,452 bytes (IPv6) | 1500 - 40 (IPv6) - 8 (UDP) |

### Why fragmentation matters

- Datagrams > MTU are fragmented at the IP layer.
- If **any** fragment is lost, the **entire** datagram is lost.
- Many firewalls/middleboxes drop fragments.
- IPv6 does NOT fragment in transit — only the source can fragment. If the packet is too big, you get an ICMPv6 "Packet Too Big" error.

### Don't Fragment flag

```c
// IPv4: set DF bit
int val = 1;
setsockopt(s, IPPROTO_IP, IP_DONTFRAGMENT, (const char *)&val, sizeof(val));
// sendto will fail with WSAEMSGSIZE if datagram > path MTU
```

### Practical guidance

- For LAN applications: stay under 1472 bytes to avoid fragmentation.
- For internet-facing: stay under 1200 bytes for maximum compatibility (accounts for tunnels, VPNs, etc.).
- DNS uses 512 bytes as the classic limit; EDNS allows larger.

---

## recvfrom with MSG_PEEK

`MSG_PEEK` lets you look at the next datagram without removing it from the buffer.

```c
// Peek at the next datagram
char peek_buf[65535];
struct sockaddr_in from;
int from_len = sizeof(from);
int n = recvfrom(s, peek_buf, sizeof(peek_buf), MSG_PEEK,
                 (struct sockaddr *)&from, &from_len);
if (n > 0) {
    // peek_buf contains the datagram, but it's still in the queue
    printf("Peeked %d bytes from %s\n", n, inet_ntoa(from.sin_addr));

    // Actually consume it
    n = recvfrom(s, peek_buf, sizeof(peek_buf), 0,
                 (struct sockaddr *)&from, &from_len);
}
```

### Uses for MSG_PEEK

1. **Determine datagram size** before allocating a buffer.
2. **Inspect header bytes** to decide how to handle the message without consuming it.
3. **Protocol demuxing** — peek at the first byte to determine protocol, then dispatch to the right handler.

### Peek to get datagram size

```c
// Get size without reading
int n = recvfrom(s, NULL, 0, MSG_PEEK, NULL, NULL);
// On Windows: n = SOCKET_ERROR, WSAGetLastError() = WSAEMSGSIZE
// But we still don't know the size...

// Better approach: use a large buffer with MSG_PEEK
char big_buf[65535];
n = recvfrom(s, big_buf, sizeof(big_buf), MSG_PEEK, NULL, NULL);
// n = actual datagram size
```

Alternatively, use `ioctlsocket` with `FIONREAD`:

```c
u_long bytes_available;
ioctlsocket(s, FIONREAD, &bytes_available);
// bytes_available = size of next pending datagram (UDP)
// For TCP, this is total buffered bytes (different semantics!)
```

---

## Quick Reference: sendto / recvfrom signatures

```c
int sendto(
    SOCKET         s,
    const char    *buf,
    int            len,
    int            flags,
    const struct sockaddr *to,     // destination address
    int            tolen           // sizeof(struct sockaddr_in)
);

int recvfrom(
    SOCKET         s,
    char          *buf,
    int            len,
    int            flags,
    struct sockaddr *from,         // filled with sender address
    int           *fromlen         // in/out: size of from buffer
);
```

Both return the number of bytes sent/received, or `SOCKET_ERROR` on failure.

**Gotcha:** `fromlen` is an in/out parameter for `recvfrom`. Initialize it to the size of the `from` structure before calling. If you pass `NULL` for `from`, also pass `NULL` for `fromlen`.

---

## UDP with select()

```c
fd_set read_fds;
FD_ZERO(&read_fds);
FD_SET(udp_sock, &read_fds);

struct timeval tv = { .tv_sec = 5, .tv_usec = 0 };
int ready = select(0, &read_fds, NULL, NULL, &tv);

if (ready > 0 && FD_ISSET(udp_sock, &read_fds)) {
    // Data available
    struct sockaddr_in from;
    int from_len = sizeof(from);
    char buf[65535];
    int n = recvfrom(udp_sock, buf, sizeof(buf), 0,
                     (struct sockaddr *)&from, &from_len);
}
```

---

## Common Patterns

### Simple request/response with retry

```c
#define MAX_RETRIES 3
#define TIMEOUT_MS 2000

DWORD timeout = TIMEOUT_MS;
setsockopt(s, SOL_SOCKET, SO_RCVTIMEO, (const char *)&timeout, sizeof(timeout));

for (int attempt = 0; attempt < MAX_RETRIES; attempt++) {
    sendto(s, request, request_len, 0, (struct sockaddr *)&server, sizeof(server));

    struct sockaddr_in from;
    int from_len = sizeof(from);
    char response[4096];
    int n = recvfrom(s, response, sizeof(response), 0,
                     (struct sockaddr *)&from, &from_len);
    if (n > 0) {
        // got response
        break;
    }
    if (WSAGetLastError() == WSAETIMEDOUT) {
        printf("Attempt %d timed out\n", attempt + 1);
        continue;
    }
    // Other error
    break;
}
```

### Multiple UDP sockets with WSAPoll

```c
WSAPOLLFD fds[2];
fds[0].fd     = sock_v4;
fds[0].events = POLLRDNORM;
fds[1].fd     = sock_v6;
fds[1].events = POLLRDNORM;

int ret = WSAPoll(fds, 2, 5000);
if (ret > 0) {
    for (int i = 0; i < 2; i++) {
        if (fds[i].revents & POLLRDNORM) {
            // fds[i].fd has data
        }
    }
}
```
