# Error Handling — Linux Systems C Reference

## errno

Thread-local variable set by syscalls and library functions on failure. Defined in `<errno.h>`.

```c
#include <errno.h>
#include <string.h>  // strerror
#include <stdio.h>   // perror

int fd = open("/nonexistent", O_RDONLY);
if (fd == -1) {
    int saved = errno;  // save immediately — next call may overwrite it
    fprintf(stderr, "open failed: %s (errno=%d)\n", strerror(saved), saved);
    // or:
    perror("open");  // prints "open: No such file or directory\n" to stderr
}
```

### Critical rules

1. **errno is only valid after a failed call**. Never check errno after a successful call — it may contain stale garbage.
2. **Save errno immediately**. Any subsequent function call (including `fprintf`, `malloc`, etc.) may modify it.
3. **errno is thread-local** since POSIX.1-2001 (glibc, musl). Safe to use in multithreaded code without locking.
4. **errno is never set to zero by any system call or library function**. You must check the return value first.

### strerror vs perror vs strerror_r

```c
// strerror — returns pointer to static string. NOT thread-safe in theory,
// but glibc uses thread-local storage so it's safe in practice.
const char *msg = strerror(errno);

// perror — prints "prefix: error message\n" to stderr
perror("socket");

// strerror_r — thread-safe, two variants exist:
// XSI-compliant (returns int):
char buf[256];
int ret = strerror_r(errno, buf, sizeof(buf));  // 0 on success

// GNU variant (returns char*) — enabled by _GNU_SOURCE:
char buf[256];
char *msg = strerror_r(errno, buf, sizeof(buf));  // may or may not use buf
// GOTCHA: the GNU version may return a pointer to a static string,
// not necessarily to buf. Always use the return value, not buf directly.
```

---

## Complete errno Value Reference

### File/Path Errors

| errno | Value (x86_64) | Meaning | Common trigger |
|-------|-------|---------|----------------|
| `ENOENT` | 2 | No such file or directory | `open`, `stat`, `unlink`, `execve` on missing path |
| `EEXIST` | 17 | File exists | `mkdir`, `open` with `O_CREAT|O_EXCL`, `link` |
| `EACCES` | 13 | Permission denied | `open`, `execve`, `mkdir` — check file mode + DAC |
| `EPERM` | 1 | Operation not permitted | Capability/privilege check failed (not file perms — that's EACCES) |
| `EISDIR` | 21 | Is a directory | `read`/`write` on a directory fd, `unlink` on directory |
| `ENOTDIR` | 20 | Not a directory | Path component is not a dir, `opendir` on file |
| `ENAMETOOLONG` | 36 | Filename too long | Path > PATH_MAX (4096) or component > NAME_MAX (255) |
| `ENOTEMPTY` | 39 | Directory not empty | `rmdir` on non-empty directory |
| `ELOOP` | 40 | Too many symbolic links | Symlink chain > SYMLOOP_MAX (usually 40) |
| `EXDEV` | 18 | Cross-device link | `rename` across filesystems, `link` across filesystems |
| `EROFS` | 30 | Read-only filesystem | Write operation on RO mount |
| `ENOSPC` | 28 | No space left on device | `write`, `fallocate`, `mkdir` |
| `ETXTBSY` | 26 | Text file busy | `open` with O_WRONLY on running executable |
| `EFBIG` | 27 | File too large | Write beyond fs file size limit |

### Process/System Errors

| errno | Value | Meaning | Common trigger |
|-------|-------|---------|----------------|
| `ESRCH` | 3 | No such process | `kill`, `ptrace`, `waitpid` — process/thread doesn't exist |
| `ECHILD` | 10 | No child processes | `wait`/`waitpid` with no waitable children |
| `EAGAIN` / `EWOULDBLOCK` | 11 | Resource temporarily unavailable | Non-blocking I/O, `fork` (process table full), `pthread_mutex_trylock` |
| `ENOMEM` | 12 | Out of memory | `malloc` (via mmap/brk), `mmap`, `fork`, `clone` |
| `EBUSY` | 16 | Device or resource busy | `umount`, `rmdir` on mount point, device in use |
| `ENOEXEC` | 8 | Exec format error | `execve` on non-ELF, wrong arch, bad interpreter |
| `E2BIG` | 7 | Argument list too long | `execve` with argv/envp > ARG_MAX (usually 2MB) |
| `ENOSYS` | 38 | Function not implemented | Syscall not supported by kernel |
| `EDEADLK` | 35 | Deadlock would occur | `pthread_mutex_lock` with ERRORCHECK type |
| `ERANGE` | 34 | Result too large / buffer too small | `strtol` overflow, `getcwd` with small buffer, `readlink` |

### File Descriptor Errors

| errno | Value | Meaning | Common trigger |
|-------|-------|---------|----------------|
| `EBADF` | 9 | Bad file descriptor | Operation on closed/invalid fd |
| `EMFILE` | 24 | Too many open files (per-process) | `open`, `socket`, `accept` — hit RLIMIT_NOFILE |
| `ENFILE` | 23 | Too many open files (system-wide) | Kernel file table exhausted |
| `ESPIPE` | 29 | Illegal seek | `lseek` on pipe, socket, or FIFO |
| `ENOTTY` | 25 | Inappropriate ioctl | `ioctl` on non-terminal fd, `tcsetattr` on non-tty |

### I/O Errors

| errno | Value | Meaning | Common trigger |
|-------|-------|---------|----------------|
| `EIO` | 5 | I/O error | Hardware failure, NFS stale handle, disk read error |
| `ENXIO` | 6 | No such device or address | Write to closed pipe (sometimes), invalid device special |
| `EINTR` | 4 | Interrupted system call | Signal delivered during blocking call — **must retry** |
| `EPIPE` | 32 | Broken pipe | `write` to pipe/socket with no reader — also raises SIGPIPE |
| `EFAULT` | 14 | Bad address | Pointer to unmapped memory passed to syscall |
| `EINVAL` | 22 | Invalid argument | Catch-all for bad parameters to any syscall |
| `ENODEV` | 19 | No such device | `open` on device that doesn't exist |

### Network Errors

| errno | Value | Meaning | Common trigger |
|-------|-------|---------|----------------|
| `ECONNREFUSED` | 111 | Connection refused | `connect` to port with no listener (got RST) |
| `ECONNRESET` | 104 | Connection reset by peer | Remote sent RST during established connection |
| `ETIMEDOUT` | 110 | Connection timed out | `connect` or I/O timeout — no response from remote |
| `EADDRINUSE` | 98 | Address already in use | `bind` on port already bound (use SO_REUSEADDR) |
| `EADDRNOTAVAIL` | 99 | Address not available | `bind` to IP not on local interface |
| `ENETUNREACH` | 101 | Network unreachable | No route to destination network |
| `EHOSTUNREACH` | 113 | Host unreachable | No route to specific host (ICMP unreachable) |
| `EINPROGRESS` | 115 | Operation in progress | Non-blocking `connect` started — poll/epoll for completion |
| `EALREADY` | 114 | Connection already in progress | Second `connect` on non-blocking socket still connecting |
| `EISCONN` | 106 | Socket is connected | `connect` on already-connected socket |
| `ENOTCONN` | 107 | Socket not connected | `send`/`recv` on unconnected socket |
| `ECONNABORTED` | 103 | Connection aborted | Incoming connection died before `accept` completed |
| `EMSGSIZE` | 90 | Message too long | UDP send > MTU without fragmentation enabled |
| `ENOBUFS` | 105 | No buffer space available | Kernel network buffer exhaustion |
| `EPROTOTYPE` | 91 | Protocol wrong type for socket | e.g. TCP operation on UDP socket |
| `ENOPROTOOPT` | 92 | Protocol not available | `setsockopt` with invalid option for protocol |
| `EAFNOSUPPORT` | 97 | Address family not supported | AF_INET6 on system without IPv6 |

---

## Return Value Conventions

### Syscall wrappers (libc)

| Pattern | Success | Failure | Examples |
|---------|---------|---------|----------|
| fd-returning | >= 0 | -1, errno set | `open`, `socket`, `accept`, `dup`, `epoll_create1` |
| ssize_t | >= 0 (bytes transferred) | -1, errno set | `read`, `write`, `send`, `recv`, `readlink` |
| int status | 0 | -1, errno set | `close`, `bind`, `listen`, `connect`, `chmod`, `kill`, `ioctl` |
| pointer | non-NULL | NULL, errno set | `mmap` (returns MAP_FAILED = `(void*)-1`), `malloc`, `fopen`, `opendir`, `dlopen` |
| pid_t | >= 0 | -1, errno set | `fork` (0 in child, pid in parent), `waitpid` |

### Special cases

```c
// mmap returns MAP_FAILED, not NULL
void *p = mmap(NULL, size, PROT_READ|PROT_WRITE, MAP_PRIVATE|MAP_ANONYMOUS, -1, 0);
if (p == MAP_FAILED) {  // NOT: if (p == NULL)
    perror("mmap");
}

// dlopen returns NULL on failure, but doesn't set errno
void *handle = dlopen("libfoo.so", RTLD_NOW);
if (!handle) {
    fprintf(stderr, "dlopen: %s\n", dlerror());  // use dlerror(), not strerror
}

// getaddrinfo returns non-zero EAI_* code on failure, doesn't use errno
int ret = getaddrinfo("example.com", "80", &hints, &result);
if (ret != 0) {
    fprintf(stderr, "getaddrinfo: %s\n", gai_strerror(ret));
}

// pthread functions return error code directly (not in errno)
int err = pthread_create(&tid, NULL, func, arg);
if (err != 0) {
    fprintf(stderr, "pthread_create: %s\n", strerror(err));
    // NOT: perror("pthread_create");  — errno is NOT set
}

// fread/fwrite return number of items, use ferror/feof to distinguish error from EOF
size_t n = fread(buf, 1, sizeof(buf), fp);
if (n < sizeof(buf)) {
    if (ferror(fp)) { /* I/O error */ }
    if (feof(fp))   { /* end of file */ }
}
```

---

## EINTR Retry Loops

Any blocking syscall can be interrupted by a signal, returning -1 with `errno == EINTR`. You almost always want to retry.

### Basic pattern

```c
ssize_t safe_read(int fd, void *buf, size_t count) {
    ssize_t n;
    do {
        n = read(fd, buf, count);
    } while (n == -1 && errno == EINTR);
    return n;
}
```

### Full read (handle partial reads too)

```c
ssize_t read_full(int fd, void *buf, size_t count) {
    size_t total = 0;
    uint8_t *p = buf;
    while (total < count) {
        ssize_t n = read(fd, p + total, count - total);
        if (n == -1) {
            if (errno == EINTR) continue;
            return -1;
        }
        if (n == 0) break;  // EOF
        total += (size_t)n;
    }
    return (ssize_t)total;
}
```

### Full write (handle partial writes)

```c
ssize_t write_full(int fd, const void *buf, size_t count) {
    size_t total = 0;
    const uint8_t *p = buf;
    while (total < count) {
        ssize_t n = write(fd, p + total, count - total);
        if (n == -1) {
            if (errno == EINTR) continue;
            return -1;
        }
        total += (size_t)n;
    }
    return (ssize_t)total;
}
```

### Non-blocking connect with EINPROGRESS

```c
int nb_connect(int sockfd, const struct sockaddr *addr, socklen_t addrlen, int timeout_ms) {
    // set non-blocking
    int flags = fcntl(sockfd, F_GETFL, 0);
    fcntl(sockfd, F_SETFL, flags | O_NONBLOCK);

    int ret = connect(sockfd, addr, addrlen);
    if (ret == 0) goto done;  // connected immediately (localhost)

    if (errno != EINPROGRESS) return -1;

    // wait for writability
    struct pollfd pfd = { .fd = sockfd, .events = POLLOUT };
    do {
        ret = poll(&pfd, 1, timeout_ms);
    } while (ret == -1 && errno == EINTR);

    if (ret <= 0) {
        if (ret == 0) errno = ETIMEDOUT;
        return -1;
    }

    // check for connect error
    int err;
    socklen_t len = sizeof(err);
    getsockopt(sockfd, SOL_SOCKET, SO_ERROR, &err, &len);
    if (err) { errno = err; return -1; }

done:
    fcntl(sockfd, F_SETFL, flags);  // restore blocking mode
    return 0;
}
```

### Syscalls that EINTR commonly affects

`read`, `write`, `send`, `recv`, `sendto`, `recvfrom`, `sendmsg`, `recvmsg`, `accept`, `connect`, `poll`, `epoll_wait`, `select`, `nanosleep`, `clock_nanosleep`, `wait`, `waitpid`, `waitid`, `semop`, `msgsnd`, `msgrcv`, `open` (on FIFOs), `flock`, `fcntl` (with F_SETLKW), `close` (on NFS — DO NOT retry close on EINTR, the fd is already closed).

**NEVER retry `close()` on EINTR.** The fd is always closed on Linux regardless of the return value. Retrying could close a fd that was reused by another thread.

---

## Async-Signal-Safe Functions

In a signal handler, you can ONLY call async-signal-safe functions. Calling anything else (malloc, printf, etc.) is undefined behavior.

### Complete list (POSIX.1-2008)

```
_Exit            _exit           abort           accept
access           alarm           bind            cfgetispeed
cfgetospeed      cfsetispeed     cfsetospeed     chdir
chmod            chown           clock_gettime   close
connect          creat           dup             dup2
execl            execle          execv           execve
faccessat        fchmod          fchmodat        fchown
fchownat         fcntl           fdatasync       fexecve
fork             fstat           fstatat         fsync
ftruncate        futimens        getegid         geteuid
getgid           getgroups       getpeername     getpgrp
getpid           getppid         getsockname     getsockopt
getuid           kill            link            linkat
listen           lseek           lstat           mkdir
mkdirat          mkfifo          mkfifoat        mknod
mknodat          open            openat          pause
pipe             poll            posix_trace_event
pselect          raise           read            readlink
readlinkat       recv            recvfrom        recvmsg
rename           renameat        rmdir           select
sem_post         send            sendmsg         sendto
setgid           setpgid         setsid          setsockopt
setuid           shutdown        sigaction       sigaddset
sigdelset        sigemptyset     sigfillset      sigismember
signal           sigpause        sigpending      sigprocmask
sigqueue         sigset          sigsuspend      sleep
sockatmark       socket          socketpair      stat
symlink          symlinkat       tcdrain         tcflow
tcflush          tcgetattr       tcgetpgrp       tcsendbreak
tcsetattr        tcsetpgrp       timer_getoverrun
timer_gettime    timer_settime   times           umask
uname            unlink          unlinkat        utime
utimensat        utimes          wait            waitpid
write
```

### Signal handler pattern

```c
// Global volatile sig_atomic_t for communication
static volatile sig_atomic_t got_sigterm = 0;
static volatile sig_atomic_t got_sigchld = 0;

static void handler(int sig) {
    // only set a flag — do real work in main loop
    switch (sig) {
        case SIGTERM: got_sigterm = 1; break;
        case SIGCHLD: got_sigchld = 1; break;
    }
    // write() is signal-safe if you need to log:
    // write(STDERR_FILENO, "caught signal\n", 14);
}

// install with SA_RESTART to auto-retry interrupted syscalls
struct sigaction sa = {
    .sa_handler = handler,
    .sa_flags = SA_RESTART,
};
sigemptyset(&sa.sa_mask);
sigaction(SIGTERM, &sa, NULL);
sigaction(SIGCHLD, &sa, NULL);
```

### The self-pipe trick

For safely waking `poll`/`epoll` from a signal handler:

```c
static int signal_pipe[2];

static void sig_handler(int sig) {
    (void)sig;
    char c = 1;
    write(signal_pipe[1], &c, 1);  // write() is async-signal-safe
}

void setup_signal_pipe(void) {
    pipe2(signal_pipe, O_NONBLOCK | O_CLOEXEC);
    // add signal_pipe[0] to your epoll/poll set
    // when it becomes readable, a signal was caught
}
```

Modern alternative: `signalfd()` — creates an fd that's readable when signals are pending. Avoids signal handlers entirely. Use with epoll.

```c
sigset_t mask;
sigemptyset(&mask);
sigaddset(&mask, SIGTERM);
sigaddset(&mask, SIGCHLD);
sigprocmask(SIG_BLOCK, &mask, NULL);  // block signals normally

int sfd = signalfd(-1, &mask, SFD_NONBLOCK | SFD_CLOEXEC);
// add sfd to epoll — when readable, read struct signalfd_siginfo
```

---

## Syscall Error Handling: syscall() vs libc

### libc wrappers

```c
// libc sets errno and returns -1
int fd = open("/tmp/test", O_RDONLY);
if (fd == -1) {
    perror("open");
}
```

### Raw syscall()

```c
#include <sys/syscall.h>
#include <unistd.h>

// syscall() still sets errno and returns -1 (libc wrapper around raw syscall)
long ret = syscall(SYS_openat, AT_FDCWD, "/tmp/test", O_RDONLY);
if (ret == -1) {
    perror("openat");
}
```

### Inline assembly (raw kernel return)

The kernel returns negative errno values directly in rax. No libc involvement.

```c
static long raw_syscall3(long nr, long a1, long a2, long a3) {
    long ret;
    __asm__ volatile (
        "syscall"
        : "=a"(ret)
        : "a"(nr), "D"(a1), "S"(a2), "d"(a3)
        : "rcx", "r11", "memory"
    );
    return ret;
}

// kernel returns -errno on failure, not -1
long fd = raw_syscall3(SYS_openat, AT_FDCWD, (long)"/tmp/test", O_RDONLY);
if (fd < 0) {
    // fd is -ENOENT, -EACCES, etc.
    fprintf(stderr, "openat failed: %s\n", strerror((int)(-fd)));
}
// error range: return values -4095 to -1 indicate errors
// (kernel guarantees valid pointers are never in this range)
```

---

## Error Handling Patterns and Macros

### Die-on-error (tools/utilities)

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <errno.h>

#define die(fmt, ...) do { \
    fprintf(stderr, fmt ": %s\n", ##__VA_ARGS__, strerror(errno)); \
    exit(EXIT_FAILURE); \
} while (0)

#define die_if(cond, fmt, ...) do { \
    if (cond) die(fmt, ##__VA_ARGS__); \
} while (0)

// usage
int fd = open(path, O_RDONLY);
die_if(fd == -1, "open(%s)", path);
```

### Goto cleanup pattern (resource management)

```c
int do_work(const char *path) {
    int ret = -1;
    int fd = -1;
    void *buf = NULL;

    fd = open(path, O_RDONLY);
    if (fd == -1) {
        perror("open");
        goto out;
    }

    buf = malloc(4096);
    if (!buf) {
        perror("malloc");
        goto out;
    }

    ssize_t n = read(fd, buf, 4096);
    if (n == -1) {
        perror("read");
        goto out;
    }

    ret = 0;  // success
out:
    free(buf);
    if (fd != -1) close(fd);
    return ret;
}
```

### Check macros (no abort, propagate errors)

```c
#define CHECK(expr) do { \
    if ((expr) == -1) { \
        perror(#expr); \
        return -1; \
    } \
} while (0)

#define CHECK_NULL(expr) do { \
    if ((expr) == NULL) { \
        perror(#expr); \
        return -1; \
    } \
} while (0)

int setup_listener(uint16_t port) {
    int fd;
    CHECK(fd = socket(AF_INET, SOCK_STREAM, 0));

    int opt = 1;
    CHECK(setsockopt(fd, SOL_SOCKET, SO_REUSEADDR, &opt, sizeof(opt)));

    struct sockaddr_in addr = {
        .sin_family = AF_INET,
        .sin_port = htons(port),
        .sin_addr.s_addr = INADDR_ANY,
    };
    CHECK(bind(fd, (struct sockaddr *)&addr, sizeof(addr)));
    CHECK(listen(fd, SOMAXCONN));

    return fd;
}
```

### Kernel-style error returns

Useful for internal APIs where you want to return error codes without using errno:

```c
// return negative errno on failure, >= 0 on success
int my_open(const char *path) {
    int fd = open(path, O_RDONLY);
    if (fd == -1) return -errno;
    return fd;
}

// caller
int fd = my_open("/etc/passwd");
if (fd < 0) {
    fprintf(stderr, "my_open: %s\n", strerror(-fd));
}
```

### Wrapper that retries on EINTR

```c
#define RETRY_EINTR(expr) ({ \
    typeof(expr) _ret; \
    do { _ret = (expr); } while (_ret == -1 && errno == EINTR); \
    _ret; \
})

// usage
ssize_t n = RETRY_EINTR(read(fd, buf, sizeof(buf)));
int client = RETRY_EINTR(accept(listenfd, NULL, NULL));
```

Note: `typeof` and statement expressions `({})` are GNU extensions — require `-std=gnu11` or `_GNU_SOURCE` with `-std=c11`. For strict C11, use the function-based patterns above.

---

## Debugging Error Handling

### strace

The single most useful tool for understanding syscall failures:

```bash
# trace all syscalls, show errno symbolically
strace -f ./tool

# trace only specific syscalls
strace -f -e trace=open,openat,connect,socket ./tool

# trace network-related
strace -f -e trace=network ./tool

# trace with timestamps
strace -f -r -T ./tool

# write trace to file
strace -f -o trace.log ./tool
```

### /proc/self/fd and /proc/self/maps

```c
// dump open file descriptors from within the process
void debug_fds(void) {
    char path[64];
    snprintf(path, sizeof(path), "/proc/%d/fd", getpid());
    DIR *d = opendir(path);
    if (!d) return;
    struct dirent *de;
    while ((de = readdir(d)) != NULL) {
        if (de->d_name[0] == '.') continue;
        char link[256], target[256];
        snprintf(link, sizeof(link), "%s/%s", path, de->d_name);
        ssize_t n = readlink(link, target, sizeof(target) - 1);
        if (n > 0) {
            target[n] = '\0';
            fprintf(stderr, "fd %s -> %s\n", de->d_name, target);
        }
    }
    closedir(d);
}
```
