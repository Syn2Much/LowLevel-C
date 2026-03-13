# Process Creation — Linux Systems Programming Reference

## fork()

```c
#include <unistd.h>
pid_t fork(void);
```

Returns **twice**: parent gets child PID, child gets 0. Returns -1 on failure (EAGAIN if process limit hit, ENOMEM).

### Copy-on-Write (COW)

Pages are shared read-only after fork. A page fault triggers the actual copy only when either process writes. This makes fork cheap even for large address spaces — only the page tables are copied, not memory.

### Inherited by child

- Open file descriptors (shared file description — same offset)
- Signal dispositions
- UID, GID, EUID, EGID, supplementary groups
- Process group ID, session ID
- Controlling terminal
- Current working directory, root directory
- umask
- Environment variables
- Resource limits (rlimits)
- Memory mappings (COW)
- Memory locks (mlock)
- Semaphore adjustments (semadj)
- Nice value
- Capability sets

### NOT inherited

- PID (obviously)
- PPID (set to parent)
- Pending signals (cleared)
- File locks (not inherited)
- timers (timer_create timers not inherited)
- Asynchronous I/O operations and contexts
- Directory change notifications (dnotify)
- process_vm_readv/writev registrations
- Memory locks set via mlock are inherited, but POSIX says they're not guaranteed

### Pattern: fork + exec

```c
pid_t pid = fork();
if (pid == -1) {
    perror("fork");
    exit(1);
}
if (pid == 0) {
    // child
    execve("/bin/sh", (char *[]){"sh", "-c", "id", NULL}, environ);
    _exit(127); // only reached if exec fails
}
// parent
int status;
waitpid(pid, &status, 0);
```

**Use `_exit()` in child after failed exec**, not `exit()`. `exit()` flushes stdio buffers (duplicated from parent), runs atexit handlers. `_exit()` does neither.

---

## vfork()

```c
#include <unistd.h>
pid_t vfork(void);
```

Parent is **suspended** until child calls `_exit()` or `exec*()`. Child shares the parent's address space entirely (no COW, no page table copy).

### Restrictions

- Child **must not** return from the function calling vfork
- Child **must not** call any function except `_exit()` or `exec*()`
- Child **must not** modify any data (except the variable storing vfork return value)

### When useful

Embedded systems with no MMU (no COW possible). On modern Linux with MMU, `fork()` with COW or `posix_spawn()` are preferred. `vfork()` is slightly faster on systems with large page tables since no page table copy happens.

---

## exec Family

All replace the current process image. None return on success.

| Function | Path search | Arg format | Environment |
|----------|-------------|------------|-------------|
| `execve` | No (full path) | array | explicit `envp[]` |
| `execv` | No (full path) | array | inherits `environ` |
| `execvp` | Yes (`PATH`) | array | inherits `environ` |
| `execvpe` | Yes (`PATH`) | array | explicit `envp[]` |
| `execl` | No (full path) | variadic | inherits `environ` |
| `execlp` | Yes (`PATH`) | variadic | inherits `environ` |
| `execle` | No (full path) | variadic | explicit `envp[]` |

### execve — the actual syscall

```c
#include <unistd.h>
int execve(const char *pathname, char *const argv[], char *const envp[]);
```

Everything else is a libc wrapper around this. Use `execve` when you need full control (custom environment, no PATH search).

### execvp — most common for shell-like behavior

```c
execvp("ls", (char *[]){"ls", "-la", NULL});
```

Searches `PATH`. If the file is found but not executable and not a valid ELF/script, it tries `/bin/sh` with the file as argument.

### execvpe — PATH search + custom environment (GNU extension)

```c
#define _GNU_SOURCE
#include <unistd.h>
char *env[] = {"PATH=/usr/bin", "HOME=/tmp", NULL};
execvpe("id", (char *[]){"id", NULL}, env);
```

### fexecve — exec from file descriptor

```c
#define _GNU_SOURCE
#include <unistd.h>
int fd = open("/bin/ls", O_RDONLY);
fexecve(fd, argv, envp);
```

Useful for executing a binary you've already verified (TOCTOU mitigation) or executing from a memfd (see below).

### memfd + fexecve — fileless execution

```c
int fd = memfd_create("", MFD_CLOEXEC);
write(fd, elf_buf, elf_len);
fexecve(fd, argv, envp);
```

Binary never touches disk. Shows as `/proc/pid/exe -> /memfd: (deleted)`.

### What exec preserves

- PID, PPID, PGID, session ID, controlling terminal
- UID, GID (unless setuid/setgid bit on new executable)
- File descriptors **without** FD_CLOEXEC
- Signal dispositions set to SIG_DFL or SIG_IGN (caught signals reset to SIG_DFL)
- Pending signals
- Resource limits
- Nice value, umask, cwd, root directory

### What exec destroys

- Memory mappings
- Threads (all threads except the calling one are destroyed)
- Signal handlers (reset to defaults for caught signals)
- Memory locks
- File descriptors marked FD_CLOEXEC
- POSIX timers
- Thread attributes

---

## Environment Manipulation

```c
extern char **environ; // global environment array, NULL-terminated

char *getenv(const char *name);                    // returns value or NULL
int setenv(const char *name, const char *value, int overwrite); // 0 success, -1 fail
int putenv(char *string);                          // "KEY=VALUE" — string becomes part of env (don't free it)
int unsetenv(const char *name);                    // remove variable
int clearenv(void);                                // wipe entire environment (GNU extension)
```

`putenv` does not copy — the pointer you pass becomes part of environ. `setenv` copies both name and value.

### Building a clean environment for exec

```c
char *clean_env[] = {
    "PATH=/usr/bin:/bin",
    "HOME=/tmp",
    "TERM=xterm",
    NULL
};
execve("/bin/sh", (char *[]){"sh", NULL}, clean_env);
```

---

## wait / waitpid

```c
#include <sys/wait.h>

pid_t wait(int *wstatus);                              // wait for any child
pid_t waitpid(pid_t pid, int *wstatus, int options);   // wait for specific child
```

### waitpid pid argument

| Value | Meaning |
|-------|---------|
| `> 0` | Wait for child with this PID |
| `-1` | Wait for any child (like wait()) |
| `0` | Wait for any child in same process group |
| `< -1` | Wait for any child in process group `abs(pid)` |

### Options flags

| Flag | Effect |
|------|--------|
| `WNOHANG` | Return immediately if no child has exited (returns 0) |
| `WUNTRACED` | Also return for stopped children |
| `WCONTINUED` | Also return for continued children (SIGCONT) |

### Status macros

```c
int status;
waitpid(pid, &status, 0);

if (WIFEXITED(status)) {
    int code = WEXITSTATUS(status);   // exit code (0-255)
}
if (WIFSIGNALED(status)) {
    int sig = WTERMSIG(status);       // signal that killed it
    #ifdef WCOREDUMP
    int dumped = WCOREDUMP(status);   // core dump produced?
    #endif
}
if (WIFSTOPPED(status)) {
    int sig = WSTOPSIG(status);       // signal that stopped it
}
if (WIFCONTINUED(status)) {
    // child resumed by SIGCONT
}
```

### Zombie reaping

A child that exits before its parent calls wait becomes a zombie (state Z in /proc/pid/stat). The entry exists in the process table until the parent reads the exit status. If the parent ignores `SIGCHLD` with `SA_NOCLDWAIT` or sets SIGCHLD disposition to SIG_IGN, zombies are automatically reaped.

```c
// Automatic zombie reaping
struct sigaction sa = {
    .sa_handler = SIG_IGN,
    .sa_flags = SA_NOCLDWAIT
};
sigaction(SIGCHLD, &sa, NULL);
```

---

## waitid

```c
#include <sys/wait.h>
int waitid(idtype_t idtype, id_t id, siginfo_t *infop, int options);
```

More precise than waitpid. `idtype` is one of `P_PID`, `P_PGID`, `P_ALL`.

Options: `WEXITED`, `WSTOPPED`, `WCONTINUED`, `WNOHANG`, `WNOWAIT` (leave child waitable — peek without consuming).

`siginfo_t` fields populated:
- `si_pid` — child PID
- `si_uid` — child's real UID
- `si_signo` — always SIGCHLD
- `si_status` — exit code or signal number
- `si_code` — `CLD_EXITED`, `CLD_KILLED`, `CLD_DUMPED`, `CLD_STOPPED`, `CLD_CONTINUED`, `CLD_TRAPPED`

---

## posix_spawn / posix_spawnp

```c
#include <spawn.h>

int posix_spawn(pid_t *pid, const char *path,
                const posix_spawn_file_actions_t *file_actions,
                const posix_spawnattr_t *attrp,
                char *const argv[], char *const envp[]);

int posix_spawnp(pid_t *pid, const char *file, ...); // same but searches PATH
```

Returns 0 on success and sets `*pid`. Returns error number (not -1) on failure.

Lighter than fork+exec on some implementations (can use vfork or clone internally). Avoids address-space copy entirely.

### File actions — set up child's file descriptors before exec

```c
posix_spawn_file_actions_t fa;
posix_spawn_file_actions_init(&fa);

// Close fd 0, open /dev/null as fd 0
posix_spawn_file_actions_addclose(&fa, STDIN_FILENO);
posix_spawn_file_actions_addopen(&fa, STDIN_FILENO, "/dev/null", O_RDONLY, 0);

// Dup fd: make fd 1 a copy of fd 2 (redirect stdout to stderr)
posix_spawn_file_actions_adddup2(&fa, STDERR_FILENO, STDOUT_FILENO);

// Close an fd in the child
posix_spawn_file_actions_addclose(&fa, some_fd);

pid_t pid;
posix_spawn(&pid, "/usr/bin/some_binary", &fa, NULL, argv, envp);
posix_spawn_file_actions_destroy(&fa);
```

### Spawn attributes

```c
posix_spawnattr_t attr;
posix_spawnattr_init(&attr);

// Set flags for what attributes to apply
posix_spawnattr_setflags(&attr,
    POSIX_SPAWN_RESETIDS |       // reset euid/egid to real uid/gid
    POSIX_SPAWN_SETSIGDEF |      // reset specified signals to SIG_DFL
    POSIX_SPAWN_SETSIGMASK |     // set signal mask
    POSIX_SPAWN_SETPGROUP |      // set process group
    POSIX_SPAWN_SETSCHEDPARAM |  // set scheduling params
    POSIX_SPAWN_SETSCHEDULER     // set scheduler policy
);

// Reset SIGPIPE to default in child
sigset_t def;
sigemptyset(&def);
sigaddset(&def, SIGPIPE);
posix_spawnattr_setsigdefault(&attr, &def);

// Set signal mask for child
sigset_t mask;
sigemptyset(&mask);
posix_spawnattr_setsigmask(&attr, &mask);

// Put child in its own process group
posix_spawnattr_setpgroup(&attr, 0);

posix_spawn(&pid, path, &fa, &attr, argv, envp);
posix_spawnattr_destroy(&attr);
```

---

## clone()

```c
#define _GNU_SOURCE
#include <sched.h>

int clone(int (*fn)(void *), void *stack, int flags, void *arg, ...
          /* pid_t *parent_tid, void *tls, pid_t *child_tid */);
```

The Linux-specific process/thread creation syscall. `fork()` is `clone(SIGCHLD)`. `pthread_create` is clone with `CLONE_VM|CLONE_FS|CLONE_FILES|CLONE_SIGHAND|CLONE_THREAD|CLONE_SYSVSEM|CLONE_SETTLS|CLONE_PARENT_SETTID|CLONE_CHILD_CLEARTID`.

### Flags

| Flag | Effect |
|------|--------|
| `CLONE_VM` | Share virtual memory (threads). Without this, COW like fork. |
| `CLONE_FS` | Share filesystem info (cwd, root, umask) |
| `CLONE_FILES` | Share file descriptor table |
| `CLONE_SIGHAND` | Share signal handlers. Requires `CLONE_VM`. |
| `CLONE_THREAD` | Same thread group (same PID from getpid). Requires `CLONE_SIGHAND`. |
| `CLONE_SYSVSEM` | Share SysV semaphore undo values |
| `CLONE_SETTLS` | Set TLS (Thread Local Storage) from `tls` argument |
| `CLONE_PARENT_SETTID` | Write child TID to `parent_tid` in parent's memory |
| `CLONE_CHILD_SETTID` | Write child TID to `child_tid` in child's memory |
| `CLONE_CHILD_CLEARTID` | Clear `child_tid` and futex-wake it on child exit (used by pthread_join) |
| `CLONE_PARENT` | New process's parent is caller's parent, not caller |
| `CLONE_PTRACE` | If parent is being traced, child is also traced |
| `CLONE_UNTRACED` | Parent cannot force `CLONE_PTRACE` on this child |
| `CLONE_VFORK` | Parent suspended until child exits or execs |
| `CLONE_IO` | Share I/O context |

### Namespace flags (container building blocks)

| Flag | Namespace | Effect |
|------|-----------|--------|
| `CLONE_NEWNS` | Mount | Own mount table |
| `CLONE_NEWPID` | PID | Own PID numbering (child is PID 1 in new ns) |
| `CLONE_NEWNET` | Network | Own network stack (interfaces, routes, iptables) |
| `CLONE_NEWUTS` | UTS | Own hostname/domainname |
| `CLONE_NEWIPC` | IPC | Own SysV IPC and POSIX message queues |
| `CLONE_NEWUSER` | User | Own UID/GID mapping (unprivileged) |
| `CLONE_NEWCGROUP` | Cgroup | Own cgroup root |
| `CLONE_NEWTIME` | Time | Own CLOCK_MONOTONIC/CLOCK_BOOTTIME offsets (5.6+) |

### clone example — creating a thread-like child with own PID namespace

```c
#define STACK_SIZE (1024 * 1024)

static int child_fn(void *arg) {
    printf("child PID: %d\n", getpid()); // PID 1 in new namespace
    execve("/bin/sh", (char*[]){"sh", NULL}, environ);
    _exit(1);
}

int main(void) {
    char *stack = mmap(NULL, STACK_SIZE, PROT_READ | PROT_WRITE,
                       MAP_PRIVATE | MAP_ANONYMOUS | MAP_STACK, -1, 0);
    if (stack == MAP_FAILED) return 1;

    pid_t pid = clone(child_fn, stack + STACK_SIZE,
                      CLONE_NEWPID | CLONE_NEWNS | SIGCHLD, NULL);
    if (pid == -1) {
        perror("clone");
        return 1;
    }

    waitpid(pid, NULL, 0);
    munmap(stack, STACK_SIZE);
    return 0;
}
```

---

## clone3()

```c
#include <linux/sched.h>
#include <sys/syscall.h>

struct clone_args {
    __aligned_u64 flags;        // clone flags
    __aligned_u64 pidfd;        // pointer to pidfd (CLONE_PIDFD)
    __aligned_u64 child_tid;    // pointer to child TID
    __aligned_u64 parent_tid;   // pointer to parent TID
    __aligned_u64 exit_signal;  // signal on child exit
    __aligned_u64 stack;        // stack base
    __aligned_u64 stack_size;   // stack size
    __aligned_u64 tls;          // TLS pointer
    __aligned_u64 set_tid;      // pointer to pid array (CLONE_SET_TID)
    __aligned_u64 set_tid_size; // size of set_tid array
    __aligned_u64 cgroup;       // cgroup fd (CLONE_INTO_CGROUP)
};

long clone3(struct clone_args *args, size_t size);
// No glibc wrapper — use syscall() directly
pid_t pid = syscall(SYS_clone3, &args, sizeof(args));
```

### CLONE_PIDFD (Linux 5.2+)

Returns a pidfd — a file descriptor referring to the child process. Race-free process management (no PID recycling bugs). Can use `pidfd_send_signal()`, `waitid(P_PIDFD, ...)`, poll/epoll on it.

```c
struct clone_args args = {
    .flags = CLONE_PIDFD,
    .pidfd = (uint64_t)&pidfd,
    .exit_signal = SIGCHLD,
};
pid_t pid = syscall(SYS_clone3, &args, sizeof(args));
// pidfd is now a valid fd referring to the child
```

---

## Process Groups and Sessions

```c
#include <unistd.h>

pid_t getpgrp(void);                    // get process group of caller
int setpgid(pid_t pid, pid_t pgid);     // set process group
pid_t setsid(void);                     // create new session, become leader
pid_t getsid(pid_t pid);                // get session ID
pid_t tcgetpgrp(int fd);               // get foreground process group of terminal
int tcsetpgrp(int fd, pid_t pgrp);     // set foreground process group
```

`setpgid(0, 0)` — put calling process in its own process group (PGID = PID).

`setsid()` — fails if caller is already a process group leader. Creates new session, caller becomes session leader, no controlling terminal.

### Terminal relationship

- Session contains process groups
- One foreground process group receives terminal signals (SIGINT, SIGTSTP)
- Background process groups get SIGTTIN/SIGTTOU when trying to read/write terminal

---

## Daemon Creation

### Double-fork pattern

```c
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <fcntl.h>
#include <sys/stat.h>
#include <signal.h>

int daemonize(void) {
    // First fork — parent exits, child is not a process group leader
    pid_t pid = fork();
    if (pid < 0) return -1;
    if (pid > 0) _exit(0); // parent exits

    // Create new session — child becomes session leader
    if (setsid() < 0) return -1;

    // Ignore SIGHUP — session leader death sends SIGHUP to session
    signal(SIGHUP, SIG_IGN);

    // Second fork — guarantees daemon is NOT a session leader,
    // so it can never acquire a controlling terminal
    pid = fork();
    if (pid < 0) return -1;
    if (pid > 0) _exit(0); // first child exits

    // Now running as grandchild (the actual daemon)

    // Set file creation mask
    umask(0);

    // Change to root to avoid holding any mountpoint busy
    chdir("/");

    // Close all open file descriptors
    int maxfd = sysconf(_SC_OPEN_MAX);
    if (maxfd == -1) maxfd = 1024;
    for (int fd = 0; fd < maxfd; fd++)
        close(fd);

    // Redirect stdin/stdout/stderr to /dev/null
    int devnull = open("/dev/null", O_RDWR);
    if (devnull != 0) { dup2(devnull, 0); close(devnull); devnull = 0; }
    dup2(devnull, 1);
    dup2(devnull, 2);

    return 0;
}
```

### Why double-fork?

Single fork + setsid makes the child a session leader. A session leader can acquire a controlling terminal by opening a terminal device. The second fork creates a process that is NOT a session leader, preventing accidental terminal acquisition.

### Full daemon skeleton

```c
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <fcntl.h>
#include <signal.h>
#include <sys/stat.h>
#include <sys/file.h>
#include <syslog.h>
#include <string.h>
#include <errno.h>

#define PID_FILE "/var/run/mydaemon.pid"

static volatile sig_atomic_t running = 1;

static void handle_signal(int sig) {
    if (sig == SIGTERM || sig == SIGINT)
        running = 0;
}

static int write_pidfile(const char *path) {
    int fd = open(path, O_WRONLY | O_CREAT | O_TRUNC, 0644);
    if (fd < 0) return -1;

    // Advisory lock to prevent duplicate instances
    if (flock(fd, LOCK_EX | LOCK_NB) < 0) {
        close(fd);
        return -1; // another instance running
    }

    char buf[32];
    int len = snprintf(buf, sizeof(buf), "%d\n", getpid());
    write(fd, buf, len);
    // Keep fd open — lock persists until process exits
    return fd;
}

int main(void) {
    daemonize(); // from above

    // Set up signal handling
    struct sigaction sa = { .sa_handler = handle_signal };
    sigemptyset(&sa.sa_mask);
    sigaction(SIGTERM, &sa, NULL);
    sigaction(SIGINT, &sa, NULL);

    // Write PID file
    int pidfd = write_pidfile(PID_FILE);
    if (pidfd < 0) {
        syslog(LOG_ERR, "failed to create pidfile or already running");
        _exit(1);
    }

    openlog("mydaemon", LOG_PID, LOG_DAEMON);
    syslog(LOG_INFO, "started, pid=%d", getpid());

    // Main loop
    while (running) {
        // do work
        sleep(1);
    }

    syslog(LOG_INFO, "shutting down");
    unlink(PID_FILE);
    close(pidfd);
    closelog();
    return 0;
}
```

---

## prctl()

```c
#include <sys/prctl.h>
int prctl(int option, unsigned long arg2, unsigned long arg3,
          unsigned long arg4, unsigned long arg5);
```

### Key operations

| Operation | Effect |
|-----------|--------|
| `PR_SET_NAME` | Set thread name (up to 16 bytes including null). Visible in `/proc/pid/comm`, `ps`, `top`. |
| `PR_GET_NAME` | Read thread name into buffer. |
| `PR_SET_PDEATHSIG` | Signal to send to this process when its parent dies. 0 to clear. |
| `PR_SET_CHILD_SUBREAPER` | Mark this process as a subreaper: orphaned descendants are reparented here instead of init. Useful for process supervisors. |
| `PR_SET_NO_NEW_PRIVS` | Once set, exec won't honor setuid/setgid bits or file capabilities. Irreversible. Required before installing seccomp filters without CAP_SYS_ADMIN. |
| `PR_SET_DUMPABLE` | 0 = not dumpable (no core dumps, `/proc/pid/` restricted). 1 = dumpable. Automatically cleared on setuid exec. Affects ptrace-ability. |
| `PR_SET_SECCOMP` | Install seccomp filter. `SECCOMP_MODE_STRICT` (only read/write/exit/sigreturn) or `SECCOMP_MODE_FILTER` (BPF filter). |
| `PR_SET_PTRACER` | Set specific PID (or PR_SET_PTRACER_ANY) that can ptrace this process even with YAMA ptrace_scope=1. |
| `PR_SET_TIMERSLACK` | Set timer slack in nanoseconds (affects sleep accuracy vs power consumption). |
| `PR_SET_MM` | Modify process memory map parameters (requires CAP_SYS_RESOURCE). |
| `PR_SET_VMA` | Name anonymous VMAs (visible in /proc/pid/maps). Linux 5.17+. |
| `PR_CAP_AMBIENT` | Manipulate ambient capability set. |

### Renaming a process

```c
// Changes /proc/self/comm and what shows in thread listings
prctl(PR_SET_NAME, "worker-3", 0, 0, 0);
```

To change what shows in `ps aux` (argv[0]), overwrite argv[0] directly:

```c
// Must be careful not to overwrite beyond original argv space
strncpy(argv[0], "new-name", strlen(argv[0]));
```

### Parent death signal

```c
// If parent dies, send SIGKILL to this process
prctl(PR_SET_PDEATHSIG, SIGKILL, 0, 0, 0);

// Check if parent already died (race condition mitigation)
if (getppid() == 1) _exit(0); // already orphaned
```

---

## process_vm_readv / process_vm_writev

```c
#include <sys/uio.h>

ssize_t process_vm_readv(pid_t pid,
                         const struct iovec *local_iov,
                         unsigned long liovcnt,
                         const struct iovec *remote_iov,
                         unsigned long riovcnt,
                         unsigned long flags);

ssize_t process_vm_writev(pid_t pid,
                          const struct iovec *local_iov,
                          unsigned long liovcnt,
                          const struct iovec *remote_iov,
                          unsigned long riovcnt,
                          unsigned long flags);
```

Direct cross-process memory read/write. Faster than ptrace PEEKDATA/POKEDATA (single syscall for large ranges vs word-at-a-time). Requires same permissions as ptrace (CAP_SYS_PTRACE or same UID with YAMA scope permitting).

### Read remote process memory

```c
char buf[4096];
struct iovec local = { .iov_base = buf, .iov_len = sizeof(buf) };
struct iovec remote = { .iov_base = (void *)0x7f0000001000, .iov_len = sizeof(buf) };

ssize_t n = process_vm_readv(target_pid, &local, 1, &remote, 1, 0);
if (n < 0) perror("process_vm_readv");
```

### Write to remote process memory

```c
char payload[] = "\x48\x31\xc0\xc3"; // xor rax,rax; ret
struct iovec local = { .iov_base = payload, .iov_len = sizeof(payload) - 1 };
struct iovec remote = { .iov_base = (void *)target_addr, .iov_len = sizeof(payload) - 1 };

ssize_t n = process_vm_writev(target_pid, &local, 1, &remote, 1, 0);
```

### Scatter-gather with multiple iovecs

```c
// Read two discontiguous regions from target into contiguous local buffer
struct iovec remote[2] = {
    { .iov_base = (void *)0x400000, .iov_len = 64 },
    { .iov_base = (void *)0x601000, .iov_len = 128 },
};
char buf[192];
struct iovec local = { .iov_base = buf, .iov_len = 192 };
process_vm_readv(pid, &local, 1, remote, 2, 0);
// buf[0..63] = data from 0x400000, buf[64..191] = data from 0x601000
```

**Note**: `flags` is currently unused and must be 0. The remote address refers to the target's virtual address space. Pages must be mapped and readable/writable in the target.
