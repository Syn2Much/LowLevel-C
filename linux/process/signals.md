# Signal Handling — Linux Systems Programming Reference

## Signal Table (x86_64 / ARM64)

| Signal | # | Default Action | Description |
|--------|---|---------------|-------------|
| `SIGHUP` | 1 | Terminate | Hangup / controlling terminal closed |
| `SIGINT` | 2 | Terminate | Interrupt (Ctrl+C) |
| `SIGQUIT` | 3 | Core dump | Quit (Ctrl+\\) |
| `SIGILL` | 4 | Core dump | Illegal instruction |
| `SIGTRAP` | 5 | Core dump | Trace/breakpoint trap |
| `SIGABRT` | 6 | Core dump | abort() |
| `SIGBUS` | 7 | Core dump | Bus error (misaligned access, mmap beyond file) |
| `SIGFPE` | 8 | Core dump | Arithmetic exception (div by zero, overflow) |
| `SIGKILL` | 9 | Terminate | **Cannot be caught, blocked, or ignored** |
| `SIGUSR1` | 10 | Terminate | User-defined 1 |
| `SIGSEGV` | 11 | Core dump | Segmentation fault |
| `SIGUSR2` | 12 | Terminate | User-defined 2 |
| `SIGPIPE` | 13 | Terminate | Write to pipe/socket with no reader |
| `SIGALRM` | 14 | Terminate | alarm() timer expired |
| `SIGTERM` | 15 | Terminate | Termination request |
| `SIGSTKFLT` | 16 | Terminate | Stack fault on coprocessor (unused) |
| `SIGCHLD` | 17 | Ignore | Child stopped or terminated |
| `SIGCONT` | 18 | Continue | Continue if stopped |
| `SIGSTOP` | 19 | Stop | **Cannot be caught, blocked, or ignored** |
| `SIGTSTP` | 20 | Stop | Terminal stop (Ctrl+Z) |
| `SIGTTIN` | 21 | Stop | Background process read from terminal |
| `SIGTTOU` | 22 | Stop | Background process write to terminal |
| `SIGURG` | 23 | Ignore | Urgent data on socket (OOB) |
| `SIGXCPU` | 24 | Core dump | CPU time limit exceeded |
| `SIGXFSZ` | 25 | Core dump | File size limit exceeded |
| `SIGVTALRM` | 26 | Terminate | Virtual timer expired |
| `SIGPROF` | 27 | Terminate | Profiling timer expired |
| `SIGWINCH` | 28 | Ignore | Terminal window resize |
| `SIGIO` / `SIGPOLL` | 29 | Terminate | I/O possible |
| `SIGPWR` | 30 | Terminate | Power failure |
| `SIGSYS` | 31 | Core dump | Bad syscall (seccomp filter) |
| `SIGRTMIN` to `SIGRTMAX` | 34-64 | Terminate | Real-time signals (see below) |

Signals 32 and 33 are used internally by NPTL threading (SIGCANCEL, SIGSETXID) — not available to user code.

---

## signal() vs sigaction()

```c
// signal() — legacy, avoid
typedef void (*sighandler_t)(int);
sighandler_t signal(int signum, sighandler_t handler);
```

Problems with `signal()`:
- On some systems (System V), handler resets to SIG_DFL after firing (SA_RESETHAND behavior)
- No control over which signals are blocked during handler execution
- No way to get sender info (si_pid, si_uid)
- Behavior varies across systems (BSD vs System V semantics)
- No SA_RESTART — interrupted syscalls may return EINTR inconsistently

**Always use sigaction().**

---

## sigaction()

```c
#include <signal.h>

struct sigaction {
    void     (*sa_handler)(int);                          // simple handler
    void     (*sa_sigaction)(int, siginfo_t *, void *);   // extended handler (SA_SIGINFO)
    sigset_t   sa_mask;     // signals blocked during handler execution
    int        sa_flags;    // behavior flags
    void     (*sa_restorer)(void); // internal, don't use
};

int sigaction(int signum, const struct sigaction *act, struct sigaction *oldact);
```

### Basic setup

```c
struct sigaction sa;
memset(&sa, 0, sizeof(sa));
sa.sa_handler = my_handler;
sigemptyset(&sa.sa_mask);
sa.sa_flags = SA_RESTART; // restart interrupted syscalls
sigaction(SIGTERM, &sa, NULL);
```

### With SA_SIGINFO for extended information

```c
void handler(int sig, siginfo_t *info, void *ucontext) {
    // info->si_pid  — sender PID
    // info->si_uid  — sender UID
    // info->si_code — how signal was sent
    // ucontext      — can be cast to ucontext_t for register state
}

struct sigaction sa = {
    .sa_sigaction = handler,
    .sa_flags = SA_SIGINFO | SA_RESTART,
};
sigemptyset(&sa.sa_mask);
sigaction(SIGUSR1, &sa, NULL);
```

---

## SA_* Flags

| Flag | Effect |
|------|--------|
| `SA_RESTART` | Automatically restart interrupted syscalls (read, write, accept, etc.) instead of returning EINTR. Without this, you must handle EINTR everywhere. |
| `SA_SIGINFO` | Use `sa_sigaction` instead of `sa_handler`. Provides siginfo_t with sender details. |
| `SA_NOCLDSTOP` | For SIGCHLD only: don't deliver when child stops (SIGSTOP/SIGTSTP), only on termination. |
| `SA_NOCLDWAIT` | For SIGCHLD only: don't create zombies. Child exit status is discarded. waitpid returns ECHILD. |
| `SA_ONSTACK` | Execute handler on alternate signal stack (set up with sigaltstack). Essential for handling stack overflow (SIGSEGV). |
| `SA_RESETHAND` | Reset signal disposition to SIG_DFL after handler fires once (one-shot). Also known as SA_ONESHOT. |
| `SA_NODEFER` | Don't block the signal itself during handler execution. Normally, the triggering signal is auto-blocked while its handler runs. |
| `SA_EXPOSE_TAGBITS` | (arm64) Don't clear tag bits in si_addr for SIGSEGV/SIGBUS. |

---

## siginfo_t Fields

```c
siginfo_t {
    int      si_signo;   // signal number
    int      si_errno;   // errno value (usually 0)
    int      si_code;    // signal code — HOW signal was generated

    // Sending process info (for kill/sigqueue)
    pid_t    si_pid;     // sender PID
    uid_t    si_uid;     // sender real UID

    // For SIGCHLD
    int      si_status;  // exit status or signal number
    clock_t  si_utime;   // user CPU time consumed
    clock_t  si_stime;   // system CPU time consumed

    // For SIGILL, SIGFPE, SIGSEGV, SIGBUS, SIGTRAP
    void    *si_addr;    // faulting memory address

    // For SIGIO/SIGPOLL
    int      si_band;    // band event
    int      si_fd;      // file descriptor

    // For sigqueue
    union sigval si_value; // data from sigqueue
};
```

### si_code values

**Common across signals:**
| Code | Meaning |
|------|---------|
| `SI_USER` | kill(), raise(), or abort() |
| `SI_KERNEL` | Sent by kernel |
| `SI_QUEUE` | sigqueue() |
| `SI_TIMER` | POSIX timer expired |
| `SI_MESGQ` | POSIX message queue state change |
| `SI_ASYNCIO` | AIO completion |
| `SI_TKILL` | tkill() or tgkill() |

**For SIGSEGV:**
| Code | Meaning |
|------|---------|
| `SEGV_MAPERR` | Address not mapped (unmapped page) |
| `SEGV_ACCERR` | Permission denied (e.g., write to read-only) |
| `SEGV_BNDERR` | MPX bounds violation |
| `SEGV_PKUERR` | Protection key violation |

**For SIGBUS:**
| Code | Meaning |
|------|---------|
| `BUS_ADRALN` | Invalid address alignment |
| `BUS_ADRERR` | Nonexistent physical address |
| `BUS_OBJERR` | Object-specific hardware error |

**For SIGCHLD:**
| Code | Meaning |
|------|---------|
| `CLD_EXITED` | Child exited normally |
| `CLD_KILLED` | Child killed by signal |
| `CLD_DUMPED` | Child killed by signal + core dump |
| `CLD_STOPPED` | Child stopped |
| `CLD_CONTINUED` | Stopped child continued |
| `CLD_TRAPPED` | Traced child trapped |

**For SIGTRAP:**
| Code | Meaning |
|------|---------|
| `TRAP_BRKPT` | Breakpoint |
| `TRAP_TRACE` | Single-step trace |

---

## Signal Sets

```c
#include <signal.h>

int sigemptyset(sigset_t *set);             // clear all
int sigfillset(sigset_t *set);              // set all
int sigaddset(sigset_t *set, int signum);   // add one
int sigdelset(sigset_t *set, int signum);   // remove one
int sigismember(const sigset_t *set, int signum); // test membership (returns 0 or 1)
```

Always initialize with `sigemptyset` or `sigfillset` before modifying. Uninitialized sigset_t is undefined behavior.

---

## sigprocmask — Thread Signal Mask

```c
#include <signal.h>

int sigprocmask(int how, const sigset_t *set, sigset_t *oldset);
// In multithreaded code, use pthread_sigmask() instead (same interface)
```

| `how` | Effect |
|-------|--------|
| `SIG_BLOCK` | Add `set` signals to the current mask (blocked signals) |
| `SIG_UNBLOCK` | Remove `set` signals from the mask |
| `SIG_SETMASK` | Replace entire mask with `set` |

Blocked signals are pending — they're delivered when unblocked (standard signals merge, RT signals queue).

```c
// Block SIGINT
sigset_t mask, oldmask;
sigemptyset(&mask);
sigaddset(&mask, SIGINT);
sigprocmask(SIG_BLOCK, &mask, &oldmask);

// ... critical section ...

// Restore
sigprocmask(SIG_SETMASK, &oldmask, NULL);
```

### sigpending — check pending signals

```c
sigset_t pending;
sigpending(&pending);
if (sigismember(&pending, SIGINT))
    // SIGINT is pending (blocked but received)
```

---

## signalfd — Signals as File Descriptor Events

```c
#include <sys/signalfd.h>

int signalfd(int fd, const sigset_t *mask, int flags);
// fd = -1 to create new, or existing signalfd to modify
// flags: SFD_NONBLOCK, SFD_CLOEXEC
```

Read `struct signalfd_siginfo` from the fd to consume signals. Integrates with epoll/poll/select.

```c
sigset_t mask;
sigemptyset(&mask);
sigaddset(&mask, SIGINT);
sigaddset(&mask, SIGTERM);
sigaddset(&mask, SIGCHLD);

// Block the signals so they're not handled by default disposition
sigprocmask(SIG_BLOCK, &mask, NULL);

int sfd = signalfd(-1, &mask, SFD_NONBLOCK | SFD_CLOEXEC);

// Add to epoll
struct epoll_event ev = { .events = EPOLLIN, .data.fd = sfd };
epoll_ctl(epfd, EPOLL_CTL_ADD, sfd, &ev);

// In event loop, when sfd is readable:
struct signalfd_siginfo si;
ssize_t n = read(sfd, &si, sizeof(si));
if (n == sizeof(si)) {
    switch (si.ssi_signo) {
    case SIGINT:
    case SIGTERM:
        running = 0;
        break;
    case SIGCHLD:
        // reap children
        while (waitpid(-1, NULL, WNOHANG) > 0);
        break;
    }
}
```

**Key fields in `signalfd_siginfo`**: `ssi_signo`, `ssi_errno`, `ssi_code`, `ssi_pid`, `ssi_uid`, `ssi_fd`, `ssi_tid`, `ssi_band`, `ssi_overrun`, `ssi_trapno`, `ssi_status`, `ssi_int`, `ssi_ptr`, `ssi_utime`, `ssi_stime`, `ssi_addr`.

---

## sigwaitinfo / sigtimedwait

```c
#include <signal.h>

int sigwaitinfo(const sigset_t *set, siginfo_t *info);
int sigtimedwait(const sigset_t *set, siginfo_t *info,
                 const struct timespec *timeout);
```

Synchronously wait for a signal from `set`. The signals must be **blocked** (sigprocmask) first. Returns signal number on success. `sigtimedwait` returns -1 with errno=EAGAIN on timeout.

```c
sigset_t mask;
sigemptyset(&mask);
sigaddset(&mask, SIGUSR1);
sigprocmask(SIG_BLOCK, &mask, NULL);

siginfo_t info;
struct timespec timeout = { .tv_sec = 5, .tv_nsec = 0 };
int sig = sigtimedwait(&mask, &info, &timeout);
if (sig == SIGUSR1) {
    printf("received from pid %d\n", info.si_pid);
} else if (sig == -1 && errno == EAGAIN) {
    printf("timeout\n");
}
```

---

## Sending Signals

```c
#include <signal.h>

int kill(pid_t pid, int sig);      // send to process
int raise(int sig);                // send to self (current thread in MT)
int killpg(pid_t pgrp, int sig);  // send to process group
```

### kill() pid argument

| Value | Target |
|-------|--------|
| `> 0` | Process with that PID |
| `0` | Every process in caller's process group |
| `-1` | Every process caller has permission to signal (except PID 1) |
| `< -1` | Every process in process group `abs(pid)` |

`kill(pid, 0)` — signal 0 sends nothing but checks permissions. Use to test if process exists.

### Thread-specific signals

```c
#include <signal.h>
int tkill(int tid, int sig);                    // send to specific thread (deprecated)
int tgkill(int tgid, int tid, int sig);         // send to thread tid in thread group tgid
int pthread_kill(pthread_t thread, int sig);     // POSIX thread signal
```

`tgkill` is the correct way — `tkill` is vulnerable to PID recycling.

### pidfd_send_signal (Linux 5.1+)

```c
#include <signal.h>
int pidfd_send_signal(int pidfd, int sig, siginfo_t *info, unsigned int flags);
```

Race-free signal delivery. Obtain pidfd from `clone3(CLONE_PIDFD)`, `pidfd_open()`, or `/proc/[pid]` directory fd.

---

## Async-Signal-Safe Functions

Only these functions may be called inside signal handlers. Calling anything else is undefined behavior.

**POSIX-guaranteed async-signal-safe (partial list of most useful ones):**

`_exit`, `_Exit`, `abort`, `accept`, `access`, `alarm`, `bind`, `chdir`, `chmod`, `chown`, `close`, `connect`, `creat`, `dup`, `dup2`, `execl`, `execle`, `execv`, `execve`, `faccessat`, `fchmod`, `fchown`, `fcntl`, `fork`, `fstat`, `fsync`, `ftruncate`, `getegid`, `geteuid`, `getgid`, `getgroups`, `getpgrp`, `getpid`, `getppid`, `getuid`, `kill`, `link`, `listen`, `lseek`, `mkdir`, `mkfifo`, `open`, `openat`, `pause`, `pipe`, `poll`, `read`, `readlink`, `recv`, `recvfrom`, `recvmsg`, `rename`, `rmdir`, `select`, `sem_post`, `send`, `sendmsg`, `sendto`, `setgid`, `setpgid`, `setsid`, `setsockopt`, `setuid`, `shutdown`, `sigaction`, `sigaddset`, `sigdelset`, `sigemptyset`, `sigfillset`, `sigismember`, `signal`, `sigpause`, `sigpending`, `sigprocmask`, `sigqueue`, `sigset`, `sigsuspend`, `sleep`, `socket`, `socketpair`, `stat`, `symlink`, `sysconf`, `tcdrain`, `tcflow`, `tcflush`, `tcgetattr`, `tcgetpgrp`, `tcsendbreak`, `tcsetattr`, `tcsetpgrp`, `time`, `timer_getoverrun`, `timer_gettime`, `timer_settime`, `times`, `umask`, `uname`, `unlink`, `utime`, `wait`, `waitpid`, `write`

**NOT safe**: `printf`, `malloc`, `free`, `syslog`, any `<stdio.h>`, `strerror`, `gethostbyname`, anything that acquires locks.

### Safe pattern: set a flag

```c
static volatile sig_atomic_t got_signal = 0;

void handler(int sig) {
    got_signal = 1; // sig_atomic_t write is guaranteed atomic
}

// In main loop
while (running) {
    if (got_signal) {
        got_signal = 0;
        // handle signal here (full libc available)
    }
    // ...
}
```

---

## Real-Time Signals

Range: `SIGRTMIN` to `SIGRTMAX` (typically 34 to 64, giving ~30 RT signals).

Key differences from standard signals:
- **Queued**: multiple instances of the same RT signal are queued, not merged
- **Ordered**: delivered in signal-number order (lower number = higher priority)
- **Carry data**: sent with `sigqueue()`, data available in handler via `si_value`

```c
#include <signal.h>

union sigval {
    int   sival_int;
    void *sival_ptr;
};

int sigqueue(pid_t pid, int sig, const union sigval value);
```

### Sending with data

```c
union sigval val = { .sival_int = 42 };
sigqueue(target_pid, SIGRTMIN + 0, val);
```

### Receiving with SA_SIGINFO

```c
void rt_handler(int sig, siginfo_t *info, void *ctx) {
    int data = info->si_value.sival_int;
    pid_t sender = info->si_pid;
}

struct sigaction sa = {
    .sa_sigaction = rt_handler,
    .sa_flags = SA_SIGINFO | SA_RESTART,
};
sigemptyset(&sa.sa_mask);
sigaction(SIGRTMIN + 0, &sa, NULL);
```

### Queue limits

`/proc/sys/kernel/rtsig-max` — system-wide max queued RT signals.
Per-user limit: `RLIMIT_SIGPENDING` (check with `ulimit -i`).
When the queue is full, `sigqueue()` fails with EAGAIN.

---

## Self-Pipe Trick

For integrating signal handling with select/poll/epoll event loops without signalfd.

```c
static int signal_pipe[2]; // global

void sig_handler(int sig) {
    int saved_errno = errno;
    unsigned char s = sig;
    write(signal_pipe[1], &s, 1); // write is async-signal-safe
    errno = saved_errno;
}

int setup_signal_pipe(void) {
    if (pipe2(signal_pipe, O_NONBLOCK | O_CLOEXEC) < 0)
        return -1;

    struct sigaction sa = {
        .sa_handler = sig_handler,
        .sa_flags = SA_RESTART,
    };
    sigemptyset(&sa.sa_mask);
    sigaction(SIGTERM, &sa, NULL);
    sigaction(SIGINT, &sa, NULL);
    sigaction(SIGCHLD, &sa, NULL);

    // Add signal_pipe[0] to epoll/poll read set
    return signal_pipe[0];
}

// In event loop when signal_pipe[0] is readable:
unsigned char sig;
while (read(signal_pipe[0], &sig, 1) > 0) {
    switch (sig) {
    case SIGCHLD: /* reap */ break;
    case SIGTERM: /* shutdown */ break;
    }
}
```

pipe2 `O_NONBLOCK` is critical — handler must never block on write. The pipe buffer (64KB default) effectively limits queuing.

---

## Alternate Signal Stack

Handles stack overflow — SIGSEGV during stack overflow can't use the regular stack.

```c
#include <signal.h>

stack_t ss;
ss.ss_sp = malloc(SIGSTKSZ);   // or mmap
ss.ss_size = SIGSTKSZ;         // typically 8192, use MINSIGSTKSZ for minimum
ss.ss_flags = 0;

if (sigaltstack(&ss, NULL) < 0)
    perror("sigaltstack");

// Now register handler with SA_ONSTACK
struct sigaction sa = {
    .sa_sigaction = segv_handler,
    .sa_flags = SA_SIGINFO | SA_ONSTACK,
};
sigemptyset(&sa.sa_mask);
sigaction(SIGSEGV, &sa, NULL);
```

To disable: `ss.ss_flags = SS_DISABLE; sigaltstack(&ss, NULL);`

Query current: `sigaltstack(NULL, &old_ss);` then check `old_ss.ss_flags & SS_ONSTACK`.

---

## sigsuspend — Atomic Unblock + Wait

```c
int sigsuspend(const sigset_t *mask);
```

Atomically replaces signal mask with `mask` and suspends until a signal is delivered. Always returns -1 with errno=EINTR. Used to avoid race between unblocking and pause.

```c
// Wait for SIGUSR1, with SIGUSR1 blocked until we're ready
sigset_t mask, oldmask;
sigemptyset(&mask);
sigaddset(&mask, SIGUSR1);
sigprocmask(SIG_BLOCK, &mask, &oldmask);

// ... do setup ...

// Now atomically unblock SIGUSR1 and wait
sigset_t wait_mask = oldmask;
sigdelset(&wait_mask, SIGUSR1); // ensure SIGUSR1 is unblocked in wait_mask
sigsuspend(&wait_mask);
// SIGUSR1 handler runs, then sigsuspend returns

// Restore original mask
sigprocmask(SIG_SETMASK, &oldmask, NULL);
```

---

## Common Patterns

### Ignore SIGPIPE (network daemons)

```c
signal(SIGPIPE, SIG_IGN);
// Now write() to broken pipe/socket returns -1 with EPIPE instead of killing the process
```

### Graceful shutdown

```c
static volatile sig_atomic_t running = 1;

void term_handler(int sig) { running = 0; }

// In main:
struct sigaction sa = { .sa_handler = term_handler, .sa_flags = 0 };
sigemptyset(&sa.sa_mask);
sigaction(SIGTERM, &sa, NULL);
sigaction(SIGINT, &sa, NULL);

while (running) {
    // event loop with epoll_wait, etc.
    // epoll_wait returns -1/EINTR on signal delivery
}
```

### Block all signals in worker threads

```c
// Call before creating worker threads — they inherit the mask
sigset_t all;
sigfillset(&all);
pthread_sigmask(SIG_SETMASK, &all, &saved);

pthread_create(&worker, NULL, worker_fn, NULL);

// Restore in main thread (which handles signals)
pthread_sigmask(SIG_SETMASK, &saved, NULL);
```
