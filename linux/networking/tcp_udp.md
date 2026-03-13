# TCP/UDP Socket Programming — Linux C Reference

## Socket Creation

```c
#include <sys/socket.h>
#include <netinet/in.h>
#include <netinet/tcp.h>
#include <arpa/inet.h>
#include <netdb.h>
#include <unistd.h>
#include <sys/un.h>
#include <poll.h>
#include <errno.h>
#include <fcntl.h>
#include <sys/uio.h>

// Domains
// AF_INET      — IPv4
// AF_INET6     — IPv6
// AF_UNIX      — local IPC (also AF_LOCAL)

// Types
// SOCK_STREAM    — TCP (reliable, ordered, connection-based)
// SOCK_DGRAM     — UDP (unreliable, unordered, connectionless)
// SOCK_SEQPACKET — like STREAM but preserves message boundaries (AF_UNIX only in practice)

// Flags (OR'd into type since Linux 2.6.27)
// SOCK_NONBLOCK  — set O_NONBLOCK on the new fd
// SOCK_CLOEXEC   — set FD_CLOEXEC (close on exec)

int fd = socket(AF_INET, SOCK_STREAM | SOCK_NONBLOCK | SOCK_CLOEXEC, 0);
```

---

## DNS Resolution — getaddrinfo

```c
struct addrinfo hints = {0};
struct addrinfo *res, *rp;

hints.ai_family   = AF_UNSPEC;    // AF_INET, AF_INET6, or AF_UNSPEC for both
hints.ai_socktype = SOCK_STREAM;  // SOCK_DGRAM for UDP
hints.ai_flags    = 0;
// AI_PASSIVE     — for bind() (wildcard address if node is NULL)
// AI_NUMERICHOST — don't resolve, node must be numeric
// AI_NUMERICSERV — service must be numeric
// AI_ADDRCONFIG  — only return families the system has addresses for
// AI_V4MAPPED    — if AF_INET6 and no AAAA, return v4-mapped v6

int err = getaddrinfo("example.com", "443", &hints, &res);
if (err != 0) {
    fprintf(stderr, "getaddrinfo: %s\n", gai_strerror(err));
    return -1;
}

// iterate results
for (rp = res; rp != NULL; rp = rp->ai_next) {
    // rp->ai_family, rp->ai_socktype, rp->ai_protocol, rp->ai_addr, rp->ai_addrlen
    // rp->ai_canonname (if AI_CANONNAME was set)
}

freeaddrinfo(res);
```

### Reverse lookup

```c
char host[NI_MAXHOST], serv[NI_MAXSERV];
// sa is a struct sockaddr* from accept/getpeername/etc
getnameinfo(sa, sa_len, host, sizeof(host), serv, sizeof(serv),
            NI_NUMERICHOST | NI_NUMERICSERV);
// Flags: NI_NUMERICHOST, NI_NUMERICSERV, NI_NAMEREQD, NI_DGRAM
```

---

## TCP Client — Full Example

```c
#include <sys/socket.h>
#include <netdb.h>
#include <unistd.h>
#include <string.h>
#include <stdio.h>

int tcp_connect(const char *host, const char *port) {
    struct addrinfo hints = {0}, *res, *rp;
    hints.ai_family   = AF_UNSPEC;
    hints.ai_socktype = SOCK_STREAM;

    int err = getaddrinfo(host, port, &hints, &res);
    if (err) {
        fprintf(stderr, "getaddrinfo: %s\n", gai_strerror(err));
        return -1;
    }

    int fd = -1;
    for (rp = res; rp; rp = rp->ai_next) {
        fd = socket(rp->ai_family, rp->ai_socktype | SOCK_CLOEXEC, rp->ai_protocol);
        if (fd < 0) continue;
        if (connect(fd, rp->ai_addr, rp->ai_addrlen) == 0) break;
        close(fd);
        fd = -1;
    }
    freeaddrinfo(res);
    return fd;
}

int main(void) {
    int fd = tcp_connect("example.com", "80");
    if (fd < 0) return 1;

    const char *req = "GET / HTTP/1.0\r\nHost: example.com\r\n\r\n";
    // send — returns bytes sent, may be partial
    ssize_t sent = send(fd, req, strlen(req), 0);
    // MSG_NOSIGNAL — don't generate SIGPIPE on broken connection
    // MSG_DONTWAIT — non-blocking for this call only

    char buf[4096];
    ssize_t n;
    while ((n = recv(fd, buf, sizeof(buf), 0)) > 0) {
        // recv returns 0 on orderly shutdown, -1 on error
        // MSG_PEEK     — peek without consuming
        // MSG_WAITALL  — block until full amount received (SOCK_STREAM)
        // MSG_DONTWAIT — non-blocking for this call only
        write(STDOUT_FILENO, buf, n);
    }

    shutdown(fd, SHUT_RDWR);  // SHUT_RD, SHUT_WR, SHUT_RDWR
    close(fd);
    return 0;
}
```

### Robust send (handle partial writes)

```c
ssize_t send_all(int fd, const void *buf, size_t len) {
    const uint8_t *p = buf;
    size_t remaining = len;
    while (remaining > 0) {
        ssize_t n = send(fd, p, remaining, MSG_NOSIGNAL);
        if (n < 0) {
            if (errno == EINTR) continue;
            return -1;
        }
        p += n;
        remaining -= n;
    }
    return (ssize_t)len;
}
```

---

## TCP Server — Full Example

```c
#include <sys/socket.h>
#include <netdb.h>
#include <unistd.h>
#include <string.h>
#include <stdio.h>
#include <signal.h>
#include <sys/wait.h>
#include <pthread.h>

int tcp_listen(const char *port, int backlog) {
    struct addrinfo hints = {0}, *res;
    hints.ai_family   = AF_INET6;     // dual-stack
    hints.ai_socktype = SOCK_STREAM;
    hints.ai_flags    = AI_PASSIVE;   // wildcard bind

    if (getaddrinfo(NULL, port, &hints, &res) != 0) return -1;

    int fd = socket(res->ai_family, res->ai_socktype | SOCK_CLOEXEC, res->ai_protocol);
    if (fd < 0) { freeaddrinfo(res); return -1; }

    int opt = 1;
    setsockopt(fd, SOL_SOCKET, SO_REUSEADDR, &opt, sizeof(opt));

    // Allow dual-stack (accept both v4 and v6)
    int v6only = 0;
    setsockopt(fd, IPPROTO_IPV6, IPV6_V6ONLY, &v6only, sizeof(v6only));

    if (bind(fd, res->ai_addr, res->ai_addrlen) < 0) {
        close(fd); freeaddrinfo(res); return -1;
    }
    freeaddrinfo(res);

    if (listen(fd, backlog) < 0) {
        close(fd); return -1;
    }
    return fd;
}

void handle_client(int cfd) {
    char buf[4096];
    ssize_t n;
    while ((n = recv(cfd, buf, sizeof(buf), 0)) > 0) {
        send(cfd, buf, n, MSG_NOSIGNAL);  // echo
    }
    close(cfd);
}

// Fork-per-client model
int main(void) {
    signal(SIGCHLD, SIG_IGN);  // auto-reap children

    int lfd = tcp_listen("9000", 128);
    if (lfd < 0) return 1;

    for (;;) {
        struct sockaddr_storage addr;
        socklen_t addrlen = sizeof(addr);

        // accept4 — atomically set NONBLOCK/CLOEXEC on accepted fd
        int cfd = accept4(lfd, (struct sockaddr *)&addr, &addrlen,
                          SOCK_CLOEXEC);
        if (cfd < 0) continue;

        pid_t pid = fork();
        if (pid == 0) {
            close(lfd);
            handle_client(cfd);
            _exit(0);
        }
        close(cfd);
    }
}

// Thread-per-client alternative
void *thread_handler(void *arg) {
    int cfd = *(int *)arg;
    free(arg);
    handle_client(cfd);
    return NULL;
}

// In accept loop:
// int *pcfd = malloc(sizeof(int));
// *pcfd = cfd;
// pthread_t tid;
// pthread_create(&tid, NULL, thread_handler, pcfd);
// pthread_detach(tid);
```

---

## UDP Client/Server

```c
// --- UDP Client ---
int udp_send(const char *host, const char *port, const void *data, size_t len) {
    struct addrinfo hints = {0}, *res;
    hints.ai_family   = AF_UNSPEC;
    hints.ai_socktype = SOCK_DGRAM;

    if (getaddrinfo(host, port, &hints, &res) != 0) return -1;

    int fd = socket(res->ai_family, res->ai_socktype | SOCK_CLOEXEC, res->ai_protocol);
    if (fd < 0) { freeaddrinfo(res); return -1; }

    ssize_t n = sendto(fd, data, len, 0, res->ai_addr, res->ai_addrlen);
    freeaddrinfo(res);

    // Optionally receive response
    char buf[4096];
    struct sockaddr_storage from;
    socklen_t fromlen = sizeof(from);
    n = recvfrom(fd, buf, sizeof(buf), 0, (struct sockaddr *)&from, &fromlen);

    close(fd);
    return (n >= 0) ? 0 : -1;
}

// --- UDP Server ---
int udp_server(const char *port) {
    struct addrinfo hints = {0}, *res;
    hints.ai_family   = AF_INET6;
    hints.ai_socktype = SOCK_DGRAM;
    hints.ai_flags    = AI_PASSIVE;

    if (getaddrinfo(NULL, port, &hints, &res) != 0) return -1;

    int fd = socket(res->ai_family, res->ai_socktype | SOCK_CLOEXEC, res->ai_protocol);
    int opt = 1;
    setsockopt(fd, SOL_SOCKET, SO_REUSEADDR, &opt, sizeof(opt));

    int v6only = 0;
    setsockopt(fd, IPPROTO_IPV6, IPV6_V6ONLY, &v6only, sizeof(v6only));

    bind(fd, res->ai_addr, res->ai_addrlen);
    freeaddrinfo(res);

    char buf[65536];
    struct sockaddr_storage from;
    socklen_t fromlen;

    for (;;) {
        fromlen = sizeof(from);
        ssize_t n = recvfrom(fd, buf, sizeof(buf), 0,
                             (struct sockaddr *)&from, &fromlen);
        if (n < 0) continue;

        // echo back
        sendto(fd, buf, n, 0, (struct sockaddr *)&from, fromlen);
    }
}
```

---

## Socket Options

```c
// === SOL_SOCKET level ===

int opt = 1;
socklen_t optlen = sizeof(opt);

// SO_REUSEADDR — allow bind to address already in TIME_WAIT
setsockopt(fd, SOL_SOCKET, SO_REUSEADDR, &opt, sizeof(opt));

// SO_REUSEPORT — allow multiple sockets to bind same port (load balancing)
setsockopt(fd, SOL_SOCKET, SO_REUSEPORT, &opt, sizeof(opt));

// SO_KEEPALIVE — enable TCP keepalive probes
setsockopt(fd, SOL_SOCKET, SO_KEEPALIVE, &opt, sizeof(opt));

// SO_LINGER — control behavior on close()
struct linger lg = { .l_onoff = 1, .l_linger = 5 };  // 5 second linger
setsockopt(fd, SOL_SOCKET, SO_LINGER, &lg, sizeof(lg));
// l_onoff=1, l_linger=0 → RST on close (abort, skip TIME_WAIT)

// SO_RCVTIMEO / SO_SNDTIMEO — recv/send timeout
struct timeval tv = { .tv_sec = 5, .tv_usec = 0 };
setsockopt(fd, SOL_SOCKET, SO_RCVTIMEO, &tv, sizeof(tv));
setsockopt(fd, SOL_SOCKET, SO_SNDTIMEO, &tv, sizeof(tv));
// recv/send return -1 with errno=EAGAIN/EWOULDBLOCK on timeout

// SO_RCVBUF / SO_SNDBUF — kernel buffer sizes (doubled by kernel)
int bufsz = 1024 * 1024;
setsockopt(fd, SOL_SOCKET, SO_RCVBUF, &bufsz, sizeof(bufsz));
setsockopt(fd, SOL_SOCKET, SO_SNDBUF, &bufsz, sizeof(bufsz));

// SO_BROADCAST — allow sending to broadcast addresses (UDP)
setsockopt(fd, SOL_SOCKET, SO_BROADCAST, &opt, sizeof(opt));

// SO_BINDTODEVICE — bind socket to specific interface
const char *dev = "eth0";
setsockopt(fd, SOL_SOCKET, SO_BINDTODEVICE, dev, strlen(dev) + 1);

// SO_MARK — set fwmark (for iptables/nftables routing, requires CAP_NET_ADMIN)
int mark = 0x1234;
setsockopt(fd, SOL_SOCKET, SO_MARK, &mark, sizeof(mark));

// SO_PASSCRED — receive SCM_CREDENTIALS in ancillary data (AF_UNIX)
setsockopt(fd, SOL_SOCKET, SO_PASSCRED, &opt, sizeof(opt));

// === IPPROTO_TCP level ===

// TCP_NODELAY — disable Nagle's algorithm (send immediately)
setsockopt(fd, IPPROTO_TCP, TCP_NODELAY, &opt, sizeof(opt));

// TCP keepalive tuning (requires SO_KEEPALIVE enabled)
int idle = 60;    // seconds before first probe
int intvl = 10;   // seconds between probes
int cnt = 5;      // number of probes before dropping
setsockopt(fd, IPPROTO_TCP, TCP_KEEPIDLE, &idle, sizeof(idle));
setsockopt(fd, IPPROTO_TCP, TCP_KEEPINTVL, &intvl, sizeof(intvl));
setsockopt(fd, IPPROTO_TCP, TCP_KEEPCNT, &cnt, sizeof(cnt));

// TCP_CORK — accumulate data, send when uncorked or MSS reached (opposite of NODELAY)
setsockopt(fd, IPPROTO_TCP, TCP_CORK, &opt, sizeof(opt));

// TCP_FASTOPEN — TFO, send data in SYN (server side: queue length)
int qlen = 5;
setsockopt(fd, IPPROTO_TCP, TCP_FASTOPEN, &qlen, sizeof(qlen));
// Client side: use sendto() or MSG_FASTOPEN flag with sendmsg

// TCP_USER_TIMEOUT — ms before aborting unacked data (0 = system default)
unsigned int timeout_ms = 30000;
setsockopt(fd, IPPROTO_TCP, TCP_USER_TIMEOUT, &timeout_ms, sizeof(timeout_ms));

// TCP_QUICKACK — disable delayed ACKs (set to 1)
setsockopt(fd, IPPROTO_TCP, TCP_QUICKACK, &opt, sizeof(opt));

// === IPPROTO_IP level ===

// IP_TTL — set time-to-live
int ttl = 64;
setsockopt(fd, IPPROTO_IP, IP_TTL, &ttl, sizeof(ttl));

// IP_TOS — type of service / DSCP
int tos = 0x10;  // IPTOS_LOWDELAY
setsockopt(fd, IPPROTO_IP, IP_TOS, &tos, sizeof(tos));

// IP_HDRINCL — user supplies full IP header (raw sockets)
setsockopt(fd, IPPROTO_IP, IP_HDRINCL, &opt, sizeof(opt));

// IP_TRANSPARENT — allow binding to non-local addresses (proxy, requires CAP_NET_ADMIN)
setsockopt(fd, IPPROTO_IP, IP_TRANSPARENT, &opt, sizeof(opt));

// IP_FREEBIND — bind to address that doesn't exist yet
setsockopt(fd, IPPROTO_IP, IP_FREEBIND, &opt, sizeof(opt));

// === IPPROTO_IPV6 level ===

// IPV6_V6ONLY — restrict to IPv6 only (disable dual-stack)
int v6only = 1;  // 0 = dual-stack, 1 = v6 only
setsockopt(fd, IPPROTO_IPV6, IPV6_V6ONLY, &v6only, sizeof(v6only));

// Reading options
int val;
socklen_t len = sizeof(val);
getsockopt(fd, SOL_SOCKET, SO_ERROR, &val, &len);
```

---

## Non-blocking Connect Pattern

```c
#include <poll.h>
#include <errno.h>

int nonblock_connect(const char *host, const char *port, int timeout_ms) {
    struct addrinfo hints = {0}, *res;
    hints.ai_family   = AF_UNSPEC;
    hints.ai_socktype = SOCK_STREAM;

    if (getaddrinfo(host, port, &hints, &res) != 0) return -1;

    int fd = socket(res->ai_family, res->ai_socktype | SOCK_NONBLOCK | SOCK_CLOEXEC,
                    res->ai_protocol);
    if (fd < 0) { freeaddrinfo(res); return -1; }

    int ret = connect(fd, res->ai_addr, res->ai_addrlen);
    freeaddrinfo(res);

    if (ret == 0) return fd;  // connected immediately (localhost)

    if (errno != EINPROGRESS) {
        close(fd);
        return -1;
    }

    // Wait for connection to complete
    struct pollfd pfd = { .fd = fd, .events = POLLOUT };
    ret = poll(&pfd, 1, timeout_ms);

    if (ret <= 0) {
        close(fd);
        return -1;  // timeout or error
    }

    // Check if connect actually succeeded
    int err = 0;
    socklen_t errlen = sizeof(err);
    getsockopt(fd, SOL_SOCKET, SO_ERROR, &err, &errlen);

    if (err != 0) {
        close(fd);
        errno = err;
        return -1;  // connection refused, unreachable, etc.
    }

    return fd;  // connected, fd is still non-blocking
}
```

---

## Scatter/Gather I/O — readv/writev

```c
#include <sys/uio.h>

// Write multiple buffers in one syscall (atomic for pipes/SOCK_DGRAM)
struct iovec iov[3];

char hdr[] = "HEADER";
char body[] = "payload data here";
char footer[] = "END";

iov[0].iov_base = hdr;    iov[0].iov_len = sizeof(hdr) - 1;
iov[1].iov_base = body;   iov[1].iov_len = sizeof(body) - 1;
iov[2].iov_base = footer; iov[2].iov_len = sizeof(footer) - 1;

ssize_t n = writev(fd, iov, 3);  // returns total bytes written

// Read into multiple buffers
char buf1[64], buf2[256];
struct iovec riov[2];
riov[0].iov_base = buf1; riov[0].iov_len = sizeof(buf1);
riov[1].iov_base = buf2; riov[1].iov_len = sizeof(buf2);

ssize_t r = readv(fd, riov, 2);  // fills buf1 first, then buf2
```

## sendmsg / recvmsg

```c
// Most powerful send/recv — supports ancillary data (SCM_RIGHTS, SCM_CREDENTIALS)
struct msghdr msg = {0};
struct iovec iov[1];
char buf[] = "data";

iov[0].iov_base = buf;
iov[0].iov_len = sizeof(buf) - 1;

msg.msg_iov     = iov;
msg.msg_iovlen  = 1;
msg.msg_name    = NULL;        // destination addr (for UDP/raw), NULL for connected sockets
msg.msg_namelen = 0;

// Ancillary data (control messages) — see fd passing below
msg.msg_control    = NULL;
msg.msg_controllen = 0;

ssize_t n = sendmsg(fd, &msg, MSG_NOSIGNAL);

// Receiving
struct msghdr rmsg = {0};
char rbuf[4096];
struct iovec riov = { .iov_base = rbuf, .iov_len = sizeof(rbuf) };
rmsg.msg_iov    = &riov;
rmsg.msg_iovlen = 1;

// Ancillary data buffer for receiving
char ctrl[CMSG_SPACE(sizeof(int) * 4)];
rmsg.msg_control    = ctrl;
rmsg.msg_controllen = sizeof(ctrl);

n = recvmsg(fd, &rmsg, 0);
// rmsg.msg_flags: MSG_TRUNC, MSG_CTRUNC, MSG_EOR
```

---

## File Descriptor Passing — SCM_RIGHTS (Unix Sockets)

```c
// Send an fd over a unix socket
void send_fd(int unix_sock, int fd_to_send) {
    struct msghdr msg = {0};
    struct iovec iov;
    char dummy = 'x';

    iov.iov_base = &dummy;
    iov.iov_len  = 1;
    msg.msg_iov    = &iov;
    msg.msg_iovlen = 1;

    // Ancillary data
    char ctrl[CMSG_SPACE(sizeof(int))];
    msg.msg_control    = ctrl;
    msg.msg_controllen = sizeof(ctrl);

    struct cmsghdr *cmsg = CMSG_FIRSTHDR(&msg);
    cmsg->cmsg_level = SOL_SOCKET;
    cmsg->cmsg_type  = SCM_RIGHTS;
    cmsg->cmsg_len   = CMSG_LEN(sizeof(int));
    memcpy(CMSG_DATA(cmsg), &fd_to_send, sizeof(int));

    sendmsg(unix_sock, &msg, 0);
}

// Receive an fd over a unix socket
int recv_fd(int unix_sock) {
    struct msghdr msg = {0};
    struct iovec iov;
    char dummy;

    iov.iov_base = &dummy;
    iov.iov_len  = 1;
    msg.msg_iov    = &iov;
    msg.msg_iovlen = 1;

    char ctrl[CMSG_SPACE(sizeof(int))];
    msg.msg_control    = ctrl;
    msg.msg_controllen = sizeof(ctrl);

    recvmsg(unix_sock, &msg, 0);

    struct cmsghdr *cmsg = CMSG_FIRSTHDR(&msg);
    if (cmsg && cmsg->cmsg_level == SOL_SOCKET && cmsg->cmsg_type == SCM_RIGHTS) {
        int fd;
        memcpy(&fd, CMSG_DATA(cmsg), sizeof(int));
        return fd;
    }
    return -1;
}
```

---

## Unix Domain Sockets

```c
#include <sys/un.h>

// --- Filesystem path socket ---
struct sockaddr_un addr = {0};
addr.sun_family = AF_UNIX;
strncpy(addr.sun_path, "/tmp/my.sock", sizeof(addr.sun_path) - 1);

int fd = socket(AF_UNIX, SOCK_STREAM | SOCK_CLOEXEC, 0);
unlink(addr.sun_path);  // remove stale socket file
bind(fd, (struct sockaddr *)&addr, sizeof(addr));
listen(fd, 5);

// Client
int cfd = socket(AF_UNIX, SOCK_STREAM | SOCK_CLOEXEC, 0);
connect(cfd, (struct sockaddr *)&addr, sizeof(addr));

// --- Abstract namespace (Linux-specific, no filesystem entry) ---
struct sockaddr_un abs_addr = {0};
abs_addr.sun_family = AF_UNIX;
abs_addr.sun_path[0] = '\0';  // abstract namespace marker
memcpy(abs_addr.sun_path + 1, "my_abstract", 11);

// addrlen must include the null byte + name length, NOT full sun_path
socklen_t addrlen = offsetof(struct sockaddr_un, sun_path) + 1 + 11;
bind(fd, (struct sockaddr *)&abs_addr, addrlen);

// --- SOCK_DGRAM unix socket ---
// Connectionless, each sendto/recvfrom is a discrete message
// Receiver must bind; sender uses sendto with receiver's address
// Useful for lightweight IPC (systemd journal, etc.)

// --- SOCK_SEQPACKET ---
// Like SOCK_STREAM but preserves message boundaries
// Each send() = one recv() on the other end (no framing needed)
int fd = socket(AF_UNIX, SOCK_SEQPACKET | SOCK_CLOEXEC, 0);
```

---

## Utility: getpeername / getsockname

```c
// Get the address of the remote end of a connected socket
struct sockaddr_storage peer;
socklen_t peerlen = sizeof(peer);
getpeername(fd, (struct sockaddr *)&peer, &peerlen);

// Get the local address a socket is bound to
struct sockaddr_storage local;
socklen_t locallen = sizeof(local);
getsockname(fd, (struct sockaddr *)&local, &locallen);

// Convert to string
char host[NI_MAXHOST], port[NI_MAXSERV];
getnameinfo((struct sockaddr *)&peer, peerlen,
            host, sizeof(host), port, sizeof(port),
            NI_NUMERICHOST | NI_NUMERICSERV);
printf("peer: %s:%s\n", host, port);
```

---

## IPv6 Address Structures

```c
// IPv4
struct sockaddr_in {
    sa_family_t    sin_family;  // AF_INET
    in_port_t      sin_port;    // network byte order (htons)
    struct in_addr sin_addr;    // s_addr, use inet_pton to fill
};

// IPv6
struct sockaddr_in6 {
    sa_family_t     sin6_family;   // AF_INET6
    in_port_t       sin6_port;     // network byte order
    uint32_t        sin6_flowinfo;
    struct in6_addr sin6_addr;     // 16 bytes
    uint32_t        sin6_scope_id; // link-local scope
};

// Generic (use for any family)
struct sockaddr_storage;  // large enough for any sockaddr

// Conversion
inet_pton(AF_INET, "127.0.0.1", &addr.sin_addr);
inet_pton(AF_INET6, "::1", &addr6.sin6_addr);

char str[INET6_ADDRSTRLEN];
inet_ntop(AF_INET6, &addr6.sin6_addr, str, sizeof(str));

// Byte order
htons(port)   // host to network short (16-bit)
htonl(addr)   // host to network long (32-bit)
ntohs(port)   // network to host short
ntohl(addr)   // network to host long
```

---

## Compile

```bash
gcc -o server server.c -lpthread   # if using threads
# No special libs needed for basic sockets
```
