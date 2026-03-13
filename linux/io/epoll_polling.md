# Linux Event-Driven I/O — Systems Programming Reference

## epoll

The scalable I/O event notification mechanism for Linux. O(1) for monitoring thousands of file descriptors.

### Core API

```c
#include <sys/epoll.h>

int epoll_create1(int flags);  // flags: 0 or EPOLL_CLOEXEC
int epoll_ctl(int epfd, int op, int fd, struct epoll_event *event);
int epoll_wait(int epfd, struct epoll_event *events, int maxevents, int timeout);
int epoll_pwait(int epfd, struct epoll_event *events, int maxevents, int timeout, const sigset_t *sigmask);
int epoll_pwait2(int epfd, struct epoll_event *events, int maxevents, const struct timespec *timeout, const sigset_t *sigmask); // nanosecond timeout, Linux 5.11+
```

`epoll_create1(0)` — the old `epoll_create(size)` is deprecated (size is ignored). Always pass `EPOLL_CLOEXEC`.

### epoll_ctl Operations

| Op | Effect |
|----|--------|
| `EPOLL_CTL_ADD` | Register fd with epoll instance |
| `EPOLL_CTL_MOD` | Change events/data for registered fd |
| `EPOLL_CTL_DEL` | Remove fd from epoll instance. `event` can be NULL (Linux 2.6.9+) |

### struct epoll_event

```c
typedef union epoll_data {
    void    *ptr;
    int      fd;
    uint32_t u32;
    uint64_t u64;
} epoll_data_t;

struct epoll_event {
    uint32_t     events;  // bitmask of events
    epoll_data_t data;    // user data — returned as-is by epoll_wait
};
```

### Event Flags

| Flag | Meaning |
|------|---------|
| `EPOLLIN` | Ready for read (or peer closed for connection-oriented sockets) |
| `EPOLLOUT` | Ready for write |
| `EPOLLERR` | Error condition. Always monitored even if not set. |
| `EPOLLHUP` | Hang up. Always monitored. For pipes: all write ends closed. |
| `EPOLLRDHUP` | Peer closed connection or shut down writing half (stream sockets). Useful for detecting clean disconnect without a read() returning 0. |
| `EPOLLET` | Edge-triggered mode. Only notifies on state transitions, not while condition persists. |
| `EPOLLONESHOT` | One-shot mode. After one event, fd is disabled (still registered). Re-arm with EPOLL_CTL_MOD. Useful for multithreaded servers — prevents thundering herd. |
| `EPOLLEXCLUSIVE` | (Linux 4.5+) Only wake one epoll waiter per event. Prevents thundering herd on shared epoll fd. Mutually exclusive with EPOLLET. |
| `EPOLLWAKEUP` | Prevent system suspend while event is being processed (requires CAP_BLOCK_SUSPEND). |

### Level-Triggered vs Edge-Triggered

**Level-triggered (default):**
- epoll_wait returns whenever the condition is true (e.g., data available to read)
- If you don't read all available data, epoll_wait will fire again immediately
- Simple programming model — behaves like poll()
- Can be wasteful if you know you'll process everything

**Edge-triggered (EPOLLET):**
- epoll_wait returns only when the state changes (e.g., new data arrives)
- If you don't drain the buffer, you get NO further notification until more data arrives
- **Must read/write until EAGAIN** — otherwise you'll miss events and stall
- Must use O_NONBLOCK on the fd
- More efficient for high-throughput scenarios — fewer epoll_wait returns

```c
// Edge-triggered read pattern — drain until EAGAIN
while (1) {
    ssize_t n = read(fd, buf, sizeof(buf));
    if (n == -1) {
        if (errno == EAGAIN || errno == EWOULDBLOCK) break; // done for now
        perror("read");
        break;
    }
    if (n == 0) { /* peer closed */ break; }
    process(buf, n);
}
```

### Full epoll TCP Server

```c
#include <sys/epoll.h>
#include <sys/socket.h>
#include <netinet/in.h>
#include <fcntl.h>
#include <unistd.h>
#include <stdio.h>
#include <string.h>
#include <errno.h>

#define MAX_EVENTS 64

static int set_nonblocking(int fd) {
    int flags = fcntl(fd, F_GETFL, 0);
    return fcntl(fd, F_SETFL, flags | O_NONBLOCK);
}

int main(void) {
    int listen_fd = socket(AF_INET, SOCK_STREAM | SOCK_NONBLOCK | SOCK_CLOEXEC, 0);

    int opt = 1;
    setsockopt(listen_fd, SOL_SOCKET, SO_REUSEADDR, &opt, sizeof(opt));
    setsockopt(listen_fd, SOL_SOCKET, SO_REUSEPORT, &opt, sizeof(opt));

    struct sockaddr_in addr = {
        .sin_family = AF_INET,
        .sin_port = htons(8080),
        .sin_addr.s_addr = INADDR_ANY
    };
    bind(listen_fd, (struct sockaddr *)&addr, sizeof(addr));
    listen(listen_fd, SOMAXCONN);

    int epfd = epoll_create1(EPOLL_CLOEXEC);

    struct epoll_event ev = {
        .events = EPOLLIN,
        .data.fd = listen_fd
    };
    epoll_ctl(epfd, EPOLL_CTL_ADD, listen_fd, &ev);

    struct epoll_event events[MAX_EVENTS];
    char buf[4096];

    for (;;) {
        int nfds = epoll_wait(epfd, events, MAX_EVENTS, -1);
        if (nfds == -1) {
            if (errno == EINTR) continue;
            perror("epoll_wait");
            break;
        }

        for (int i = 0; i < nfds; i++) {
            if (events[i].data.fd == listen_fd) {
                // Accept all pending connections
                for (;;) {
                    int client = accept4(listen_fd, NULL, NULL, SOCK_NONBLOCK | SOCK_CLOEXEC);
                    if (client == -1) {
                        if (errno == EAGAIN || errno == EWOULDBLOCK) break;
                        perror("accept4");
                        break;
                    }
                    struct epoll_event cev = {
                        .events = EPOLLIN | EPOLLET | EPOLLRDHUP,
                        .data.fd = client
                    };
                    epoll_ctl(epfd, EPOLL_CTL_ADD, client, &cev);
                }
            } else {
                int fd = events[i].data.fd;

                if (events[i].events & (EPOLLHUP | EPOLLERR | EPOLLRDHUP)) {
                    epoll_ctl(epfd, EPOLL_CTL_DEL, fd, NULL);
                    close(fd);
                    continue;
                }

                if (events[i].events & EPOLLIN) {
                    // Edge-triggered: drain all data
                    while (1) {
                        ssize_t n = read(fd, buf, sizeof(buf));
                        if (n == -1) {
                            if (errno == EAGAIN) break;
                            epoll_ctl(epfd, EPOLL_CTL_DEL, fd, NULL);
                            close(fd);
                            break;
                        }
                        if (n == 0) {
                            epoll_ctl(epfd, EPOLL_CTL_DEL, fd, NULL);
                            close(fd);
                            break;
                        }
                        // Echo back (in production, buffer partial writes)
                        write(fd, buf, n);
                    }
                }
            }
        }
    }

    close(epfd);
    close(listen_fd);
    return 0;
}
```

---

## poll

```c
#include <poll.h>

int poll(struct pollfd *fds, nfds_t nfds, int timeout);
int ppoll(struct pollfd *fds, nfds_t nfds, const struct timespec *tmo_p, const sigset_t *sigmask);
```

`timeout`: milliseconds. -1 = block forever, 0 = return immediately.

### struct pollfd

```c
struct pollfd {
    int   fd;       // file descriptor (-1 to skip this entry)
    short events;   // requested events (input)
    short revents;  // returned events (output)
};
```

### Event Flags

| Flag | Can set in events? | Meaning |
|------|-------------------|---------|
| `POLLIN` | Yes | Ready to read (includes EOF) |
| `POLLOUT` | Yes | Ready to write |
| `POLLPRI` | Yes | Exceptional condition (OOB data, urgent) |
| `POLLERR` | No (output only) | Error condition |
| `POLLHUP` | No (output only) | Hang up |
| `POLLNVAL` | No (output only) | Invalid fd (not open) |
| `POLLRDHUP` | Yes | Peer closed or shutdown write (GNU extension, define `_GNU_SOURCE`) |

```c
struct pollfd fds[2];
fds[0].fd = sock1;
fds[0].events = POLLIN;
fds[1].fd = sock2;
fds[1].events = POLLIN | POLLOUT;

int ret = poll(fds, 2, 5000); // 5 second timeout
if (ret > 0) {
    if (fds[0].revents & POLLIN) { /* sock1 readable */ }
    if (fds[1].revents & POLLOUT) { /* sock2 writable */ }
    if (fds[1].revents & POLLERR) { /* sock2 error */ }
}
```

---

## select

```c
#include <sys/select.h>

int select(int nfds, fd_set *readfds, fd_set *writefds, fd_set *exceptfds, struct timeval *timeout);
int pselect(int nfds, fd_set *readfds, fd_set *writefds, fd_set *exceptfds, const struct timespec *timeout, const sigset_t *sigmask);
```

`nfds`: highest fd + 1. `timeout` is modified by select (not pselect) to reflect time remaining.

### fd_set Macros

```c
fd_set readfds;
FD_ZERO(&readfds);           // Clear the set
FD_SET(fd, &readfds);        // Add fd to set
FD_CLR(fd, &readfds);        // Remove fd from set
FD_ISSET(fd, &readfds);      // Test if fd is in set (use after select returns)
```

### FD_SETSIZE Limit

Default 1024 on Linux (can be overridden before including header, but fragile). This is a **compile-time limit on the fd value**, not the count. If you open fd 1025, FD_SET(1025, ...) is undefined behavior (buffer overflow). This is the main reason to avoid select in production.

```c
fd_set rfds;
FD_ZERO(&rfds);
FD_SET(sock_fd, &rfds);

struct timeval tv = { .tv_sec = 5, .tv_usec = 0 };
int ret = select(sock_fd + 1, &rfds, NULL, NULL, &tv);
if (ret > 0 && FD_ISSET(sock_fd, &rfds)) {
    // sock_fd is readable
}
```

---

## select vs poll vs epoll

| Aspect | select | poll | epoll |
|--------|--------|------|-------|
| Max fds | FD_SETSIZE (1024) | Unlimited (array size) | Unlimited |
| Performance | O(n) scan every call | O(n) scan every call | O(1) per ready fd |
| State | Must rebuild fd_set every call | Must rescan array | Kernel maintains state |
| Thread safety | fd_set not safe to share | Array not safe to share | epoll fd is safe, events per-thread |
| Edge-triggered | No | No | Yes (EPOLLET) |
| Portability | POSIX, Windows (sockets only) | POSIX | Linux only |
| Use when | Legacy code, <10 fds | Moderate fd count, portability | Production Linux servers, >100 fds |

For cross-platform code: use poll. For Linux performance: use epoll. Never use select in new code unless targeting a platform without poll.

---

## timerfd — Timers as File Descriptors

```c
#include <sys/timerfd.h>

int timerfd_create(int clockid, int flags);
int timerfd_settime(int fd, int flags, const struct itimerspec *new_value, struct itimerspec *old_value);
int timerfd_gettime(int fd, struct itimerspec *curr_value);
```

`clockid`: `CLOCK_REALTIME` (wall clock, affected by settimeofday), `CLOCK_MONOTONIC` (steady, preferred), `CLOCK_BOOTTIME` (includes suspend time).

`flags` for create: `TFD_NONBLOCK`, `TFD_CLOEXEC`.

`flags` for settime: 0 (relative) or `TFD_TIMER_ABSTIME` (absolute).

```c
int tfd = timerfd_create(CLOCK_MONOTONIC, TFD_NONBLOCK | TFD_CLOEXEC);

struct itimerspec ts = {
    .it_interval = { .tv_sec = 1, .tv_nsec = 0 }, // repeat every 1 second
    .it_value    = { .tv_sec = 1, .tv_nsec = 0 }  // first fire in 1 second
};
timerfd_settime(tfd, 0, &ts, NULL);

// One-shot timer (no repeat):
// .it_interval = { 0, 0 }, .it_value = { 5, 0 }  // fire once after 5 seconds

// Reading: returns uint64_t = number of expirations since last read
uint64_t expirations;
read(tfd, &expirations, sizeof(expirations));
// expirations > 1 means timer fired multiple times before you read (overrun)

// Disarm:
struct itimerspec zero = {0};
timerfd_settime(tfd, 0, &zero, NULL);
```

Add to epoll like any other fd:
```c
struct epoll_event ev = { .events = EPOLLIN, .data.fd = tfd };
epoll_ctl(epfd, EPOLL_CTL_ADD, tfd, &ev);
```

---

## eventfd — Lightweight Event Notification

```c
#include <sys/eventfd.h>

int eventfd(unsigned int initval, int flags);
```

Creates an fd containing a uint64_t counter. `write()` adds to the counter. `read()` returns and resets it.

Flags: `EFD_CLOEXEC`, `EFD_NONBLOCK`, `EFD_SEMAPHORE`.

| Mode | write() | read() |
|------|---------|--------|
| Default | Adds value to counter | Returns counter value, resets to 0 |
| `EFD_SEMAPHORE` | Adds value to counter | Returns 1, decrements counter by 1 |

Both block if counter would overflow (write, value > UINT64_MAX - current) or is 0 (read), unless O_NONBLOCK.

```c
int efd = eventfd(0, EFD_CLOEXEC | EFD_NONBLOCK);

// Signal from thread/process:
uint64_t val = 1;
write(efd, &val, sizeof(val));

// Wait for signal (in epoll loop):
uint64_t count;
read(efd, &count, sizeof(count));
printf("got %lu signals\n", count);
```

Common uses: thread pool wakeup, producer-consumer signaling, replacing pipe-based self-pipe trick.

---

## signalfd — Signals as File Descriptors

```c
#include <sys/signalfd.h>

int signalfd(int fd, const sigset_t *mask, int flags);
```

Delivers signals via an fd instead of signal handlers. Must block the signals with `sigprocmask` first (otherwise the default signal handler runs instead).

```c
sigset_t mask;
sigemptyset(&mask);
sigaddset(&mask, SIGINT);
sigaddset(&mask, SIGTERM);
sigaddset(&mask, SIGCHLD);

// Block these signals from normal delivery
sigprocmask(SIG_BLOCK, &mask, NULL);

int sfd = signalfd(-1, &mask, SFD_NONBLOCK | SFD_CLOEXEC);

// Read signals:
struct signalfd_siginfo ssi;
ssize_t n = read(sfd, &ssi, sizeof(ssi));
if (n == sizeof(ssi)) {
    switch (ssi.ssi_signo) {
        case SIGINT:  printf("SIGINT from pid %d\n", ssi.ssi_pid); break;
        case SIGTERM: printf("SIGTERM\n"); break;
        case SIGCHLD: printf("child %d exited with %d\n", ssi.ssi_pid, ssi.ssi_status); break;
    }
}
```

`struct signalfd_siginfo` fields: `ssi_signo`, `ssi_errno`, `ssi_code`, `ssi_pid`, `ssi_uid`, `ssi_fd`, `ssi_tid`, `ssi_status`, `ssi_int`, `ssi_ptr`, etc. (64 bytes total)

---

## Building an Event Loop

Combining epoll + timerfd + signalfd + eventfd into a single unified event loop.

```c
#include <sys/epoll.h>
#include <sys/timerfd.h>
#include <sys/signalfd.h>
#include <sys/eventfd.h>
#include <signal.h>
#include <unistd.h>
#include <stdio.h>
#include <errno.h>
#include <string.h>
#include <stdint.h>

enum fd_type { FD_LISTEN, FD_CLIENT, FD_TIMER, FD_SIGNAL, FD_EVENT };

typedef struct {
    enum fd_type type;
    int fd;
} fd_ctx_t;

static int epfd;

static void add_fd(int fd, uint32_t events, fd_ctx_t *ctx) {
    struct epoll_event ev = { .events = events, .data.ptr = ctx };
    epoll_ctl(epfd, EPOLL_CTL_ADD, fd, &ev);
}

int main(void) {
    epfd = epoll_create1(EPOLL_CLOEXEC);

    // --- Timer: tick every 5 seconds ---
    int tfd = timerfd_create(CLOCK_MONOTONIC, TFD_NONBLOCK | TFD_CLOEXEC);
    struct itimerspec ts = {
        .it_interval = { 5, 0 },
        .it_value = { 5, 0 }
    };
    timerfd_settime(tfd, 0, &ts, NULL);
    fd_ctx_t timer_ctx = { .type = FD_TIMER, .fd = tfd };
    add_fd(tfd, EPOLLIN, &timer_ctx);

    // --- Signal fd: catch SIGINT, SIGTERM ---
    sigset_t mask;
    sigemptyset(&mask);
    sigaddset(&mask, SIGINT);
    sigaddset(&mask, SIGTERM);
    sigprocmask(SIG_BLOCK, &mask, NULL);

    int sfd = signalfd(-1, &mask, SFD_NONBLOCK | SFD_CLOEXEC);
    fd_ctx_t sig_ctx = { .type = FD_SIGNAL, .fd = sfd };
    add_fd(sfd, EPOLLIN, &sig_ctx);

    // --- Eventfd: for cross-thread wakeup ---
    int efd = eventfd(0, EFD_NONBLOCK | EFD_CLOEXEC);
    fd_ctx_t event_ctx = { .type = FD_EVENT, .fd = efd };
    add_fd(efd, EPOLLIN, &event_ctx);

    // --- Main loop ---
    struct epoll_event events[32];
    int running = 1;

    while (running) {
        int n = epoll_wait(epfd, events, 32, -1);
        if (n == -1) {
            if (errno == EINTR) continue;
            break;
        }

        for (int i = 0; i < n; i++) {
            fd_ctx_t *ctx = events[i].data.ptr;

            switch (ctx->type) {
            case FD_TIMER: {
                uint64_t exp;
                read(ctx->fd, &exp, sizeof(exp));
                printf("timer tick (%lu expirations)\n", exp);
                break;
            }
            case FD_SIGNAL: {
                struct signalfd_siginfo ssi;
                while (read(ctx->fd, &ssi, sizeof(ssi)) == sizeof(ssi)) {
                    printf("signal %d\n", ssi.ssi_signo);
                    if (ssi.ssi_signo == SIGINT || ssi.ssi_signo == SIGTERM)
                        running = 0;
                }
                break;
            }
            case FD_EVENT: {
                uint64_t val;
                read(ctx->fd, &val, sizeof(val));
                printf("event notification: %lu\n", val);
                break;
            }
            case FD_LISTEN:
            case FD_CLIENT:
                // Handle network I/O (see epoll server example above)
                break;
            }
        }
    }

    close(efd);
    close(sfd);
    close(tfd);
    close(epfd);
    return 0;
}
```

---

## io_uring

Linux 5.1+. Asynchronous I/O via shared memory ring buffers between kernel and user space. Minimal syscall overhead — can submit and complete I/O without any syscalls (via shared memory polling).

### Architecture

```
User space                          Kernel
┌─────────────────────┐
│ Submission Queue (SQ)│ ──SQE──→  processes I/O requests
│ Completion Queue (CQ)│ ←──CQE──  returns results
└─────────────────────┘
```

**SQE** (Submission Queue Entry): describes an I/O operation (opcode, fd, buffer, offset, flags).
**CQE** (Completion Queue Entry): result of an operation (user_data, res, flags).

### Low-Level API (syscalls)

```c
#include <linux/io_uring.h>
#include <sys/syscall.h>

// Setup
struct io_uring_params params = {0};
int ring_fd = syscall(SYS_io_uring_setup, /* entries */ 256, &params);
// Then mmap the SQ and CQ rings using offsets from params

// Submit + wait
syscall(SYS_io_uring_enter, ring_fd, /* to_submit */ 1, /* min_complete */ 1,
        IORING_ENTER_GETEVENTS, NULL, 0);
```

### liburing (Recommended)

Using raw syscalls is painful. liburing wraps everything.

```c
#include <liburing.h>

struct io_uring ring;
io_uring_queue_init(256, &ring, 0); // 256 entries

// --- Async read ---
struct io_uring_sqe *sqe = io_uring_get_sqe(&ring);
io_uring_prep_read(sqe, fd, buf, buf_size, offset);
io_uring_sqe_set_data(sqe, my_context_ptr); // user data, returned in CQE

io_uring_submit(&ring); // submit to kernel

// Wait for completion
struct io_uring_cqe *cqe;
io_uring_wait_cqe(&ring, &cqe);
// cqe->res = return value (bytes read, or negative errno)
// cqe->user_data = what we set above
void *ctx = io_uring_cqe_get_data(cqe);
io_uring_cqe_seen(&ring, cqe); // mark as consumed

io_uring_queue_exit(&ring);
```

### Supported Operations

| Opcode | Operation |
|--------|-----------|
| `IORING_OP_READV` / `IORING_OP_WRITEV` | Vectored read/write |
| `IORING_OP_READ` / `IORING_OP_WRITE` | Simple read/write |
| `IORING_OP_READ_FIXED` / `IORING_OP_WRITE_FIXED` | Pre-registered buffers |
| `IORING_OP_ACCEPT` | Async accept |
| `IORING_OP_CONNECT` | Async connect |
| `IORING_OP_SEND` / `IORING_OP_RECV` | Async send/recv |
| `IORING_OP_SENDMSG` / `IORING_OP_RECVMSG` | Async sendmsg/recvmsg |
| `IORING_OP_OPENAT` | Async open |
| `IORING_OP_CLOSE` | Async close |
| `IORING_OP_STATX` | Async stat |
| `IORING_OP_FSYNC` | Async fsync |
| `IORING_OP_POLL_ADD` / `IORING_OP_POLL_REMOVE` | Async poll |
| `IORING_OP_TIMEOUT` | Timer-based completion |
| `IORING_OP_LINK_TIMEOUT` | Timeout linked to another SQE |
| `IORING_OP_SPLICE` | Async splice |
| `IORING_OP_SHUTDOWN` | Async socket shutdown |
| `IORING_OP_SOCKET` | Async socket creation (5.19+) |

### io_uring TCP Accept Loop

```c
#include <liburing.h>
#include <netinet/in.h>
#include <string.h>

enum { OP_ACCEPT, OP_READ, OP_WRITE };

typedef struct {
    int op;
    int fd;
    char buf[4096];
    struct sockaddr_in addr;
    socklen_t addr_len;
} request_t;

void add_accept(struct io_uring *ring, int listen_fd, request_t *req) {
    req->op = OP_ACCEPT;
    req->addr_len = sizeof(req->addr);
    struct io_uring_sqe *sqe = io_uring_get_sqe(ring);
    io_uring_prep_accept(sqe, listen_fd, (struct sockaddr *)&req->addr, &req->addr_len, 0);
    io_uring_sqe_set_data(sqe, req);
}

void add_read(struct io_uring *ring, int fd, request_t *req) {
    req->op = OP_READ;
    req->fd = fd;
    struct io_uring_sqe *sqe = io_uring_get_sqe(ring);
    io_uring_prep_read(sqe, fd, req->buf, sizeof(req->buf), 0);
    io_uring_sqe_set_data(sqe, req);
}

void add_write(struct io_uring *ring, int fd, request_t *req, size_t len) {
    req->op = OP_WRITE;
    req->fd = fd;
    struct io_uring_sqe *sqe = io_uring_get_sqe(ring);
    io_uring_prep_write(sqe, fd, req->buf, len, 0);
    io_uring_sqe_set_data(sqe, req);
}

int main(void) {
    int listen_fd = socket(AF_INET, SOCK_STREAM, 0);
    int opt = 1;
    setsockopt(listen_fd, SOL_SOCKET, SO_REUSEADDR, &opt, sizeof(opt));

    struct sockaddr_in addr = { .sin_family = AF_INET, .sin_port = htons(8080), .sin_addr.s_addr = INADDR_ANY };
    bind(listen_fd, (struct sockaddr *)&addr, sizeof(addr));
    listen(listen_fd, 128);

    struct io_uring ring;
    io_uring_queue_init(256, &ring, 0);

    // Prime with accept request
    request_t *accept_req = calloc(1, sizeof(request_t));
    add_accept(&ring, listen_fd, accept_req);
    io_uring_submit(&ring);

    while (1) {
        struct io_uring_cqe *cqe;
        io_uring_wait_cqe(&ring, &cqe);

        request_t *req = io_uring_cqe_get_data(cqe);
        int res = cqe->res;
        io_uring_cqe_seen(&ring, cqe);

        switch (req->op) {
        case OP_ACCEPT:
            if (res >= 0) {
                request_t *read_req = calloc(1, sizeof(request_t));
                add_read(&ring, res, read_req);
            }
            add_accept(&ring, listen_fd, req); // re-arm accept
            break;

        case OP_READ:
            if (res > 0) {
                add_write(&ring, req->fd, req, res); // echo
            } else {
                close(req->fd);
                free(req);
            }
            break;

        case OP_WRITE:
            if (res > 0) {
                add_read(&ring, req->fd, req); // read more
            } else {
                close(req->fd);
                free(req);
            }
            break;
        }

        io_uring_submit(&ring);
    }

    io_uring_queue_exit(&ring);
    close(listen_fd);
    return 0;
}
```

Compile: `gcc -o uring_server uring_server.c -luring`

### io_uring Features

| Feature | Description |
|---------|-------------|
| **SQE linking** | Chain operations: `sqe->flags \|= IOSQE_IO_LINK` — next SQE runs only if this one succeeds |
| **Fixed files** | Pre-register fds with `io_uring_register_files` — avoids fd lookup on each operation |
| **Fixed buffers** | Pre-register buffers with `io_uring_register_buffers` — avoids page pinning per operation |
| **SQ polling** | `IORING_SETUP_SQPOLL` — kernel thread polls SQ, user space submits without syscall |
| **CQ polling** | User space polls CQ without syscall |
| **Multishot accept** | Single SQE produces multiple CQEs (one per accepted connection). Linux 5.19+ |
| **Provided buffers** | Kernel picks buffer from a pool — avoids pre-assigning buffers to reads |

### Security Notes

io_uring bypasses seccomp filters for the operations it performs (the actual I/O happens in kernel context, not via syscall from user space). Some container runtimes and security tools disable io_uring entirely. Check `/proc/sys/kernel/io_uring_disabled` (0=enabled, 1=disabled for unprivileged, 2=disabled for all).

---

## Non-Blocking I/O Patterns

### Setting O_NONBLOCK

```c
// On creation
int fd = socket(AF_INET, SOCK_STREAM | SOCK_NONBLOCK, 0);
int fd = open(path, O_RDONLY | O_NONBLOCK);

// After creation
int flags = fcntl(fd, F_GETFL, 0);
fcntl(fd, F_SETFL, flags | O_NONBLOCK);
```

### Non-Blocking Connect

```c
int sock = socket(AF_INET, SOCK_STREAM | SOCK_NONBLOCK | SOCK_CLOEXEC, 0);
int ret = connect(sock, (struct sockaddr *)&addr, sizeof(addr));
if (ret == -1 && errno == EINPROGRESS) {
    // Connection in progress — wait for writability
    struct epoll_event ev = { .events = EPOLLOUT, .data.fd = sock };
    epoll_ctl(epfd, EPOLL_CTL_ADD, sock, &ev);

    // When epoll signals EPOLLOUT:
    int err;
    socklen_t len = sizeof(err);
    getsockopt(sock, SOL_SOCKET, SO_ERROR, &err, &len);
    if (err == 0) {
        // Connected successfully
    } else {
        // Connection failed, err = errno value
    }
}
```

### Non-Blocking Accept Loop

```c
// Must set listen socket to non-blocking
// Use accept4 for atomic SOCK_NONBLOCK | SOCK_CLOEXEC on the accepted fd
while (1) {
    int client = accept4(listen_fd, NULL, NULL, SOCK_NONBLOCK | SOCK_CLOEXEC);
    if (client == -1) {
        if (errno == EAGAIN || errno == EWOULDBLOCK) break; // no more pending
        if (errno == EINTR) continue;
        break; // real error
    }
    // Register client with epoll
}
```

### Handling Partial Writes with Epoll

```c
typedef struct {
    int fd;
    char *buf;
    size_t len;
    size_t offset;
} write_ctx_t;

// Attempt write, buffer remainder
void try_write(write_ctx_t *ctx) {
    while (ctx->offset < ctx->len) {
        ssize_t n = write(ctx->fd, ctx->buf + ctx->offset, ctx->len - ctx->offset);
        if (n == -1) {
            if (errno == EAGAIN || errno == EWOULDBLOCK) {
                // Register for EPOLLOUT to retry later
                struct epoll_event ev = { .events = EPOLLIN | EPOLLOUT | EPOLLET, .data.ptr = ctx };
                epoll_ctl(epfd, EPOLL_CTL_MOD, ctx->fd, &ev);
                return;
            }
            // Real error — close connection
            return;
        }
        ctx->offset += n;
    }
    // Write complete — stop watching for EPOLLOUT
    struct epoll_event ev = { .events = EPOLLIN | EPOLLET, .data.ptr = ctx };
    epoll_ctl(epfd, EPOLL_CTL_MOD, ctx->fd, &ev);
}
```
