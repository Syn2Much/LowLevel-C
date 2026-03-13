# Daemons and Init Systems — Linux Systems Programming Reference

## Classic Daemon Pattern

The traditional UNIX daemon recipe:

1. `fork()` — parent exits, child continues (detach from terminal)
2. `setsid()` — become session leader, detach from controlling terminal
3. `fork()` again — prevents reacquiring a controlling terminal
4. `chdir("/")` — don't hold any mount point busy
5. `umask(0)` — clear file creation mask (or set to something specific)
6. Close all inherited file descriptors
7. Redirect stdin/stdout/stderr to `/dev/null`
8. Write PID file

### Full Daemon Skeleton

```c
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <fcntl.h>
#include <signal.h>
#include <sys/stat.h>
#include <sys/resource.h>
#include <syslog.h>
#include <string.h>
#include <errno.h>

static volatile sig_atomic_t g_reload = 0;
static volatile sig_atomic_t g_running = 1;

static void sig_handler(int sig)
{
    switch (sig) {
    case SIGHUP:  g_reload = 1;  break;
    case SIGTERM:
    case SIGINT:  g_running = 0; break;
    }
}

static int write_pidfile(const char *path)
{
    int fd = open(path, O_WRONLY | O_CREAT | O_TRUNC, 0644);
    if (fd < 0) return -1;

    // advisory lock — detect already-running instance
    struct flock fl = {
        .l_type   = F_WRLCK,
        .l_whence = SEEK_SET,
        .l_start  = 0,
        .l_len    = 0,  // whole file
    };
    if (fcntl(fd, F_SETLK, &fl) < 0) {
        close(fd);
        return -1;  // another instance holds the lock
    }

    char buf[32];
    int len = snprintf(buf, sizeof(buf), "%d\n", getpid());
    if (write(fd, buf, len) != len) {
        close(fd);
        return -1;
    }

    // keep fd open — lock is released when fd closes (process exits)
    return fd;
}

static void daemonize(void)
{
    pid_t pid;

    // first fork
    pid = fork();
    if (pid < 0) _exit(EXIT_FAILURE);
    if (pid > 0) _exit(EXIT_SUCCESS);  // parent exits

    // new session
    if (setsid() < 0) _exit(EXIT_FAILURE);

    // ignore SIGHUP before second fork (session leader death)
    signal(SIGHUP, SIG_IGN);

    // second fork — prevent reacquiring controlling terminal
    pid = fork();
    if (pid < 0) _exit(EXIT_FAILURE);
    if (pid > 0) _exit(EXIT_SUCCESS);

    // set working directory
    chdir("/");

    // clear umask
    umask(0);

    // close ALL open file descriptors
    struct rlimit rl;
    getrlimit(RLIMIT_NOFILE, &rl);
    if (rl.rlim_max == RLIM_INFINITY) rl.rlim_max = 1024;
    for (rlim_t i = 0; i < rl.rlim_max; i++)
        close(i);

    // redirect stdio to /dev/null
    int devnull = open("/dev/null", O_RDWR);  // becomes fd 0 (stdin)
    dup2(devnull, STDOUT_FILENO);             // fd 1
    dup2(devnull, STDERR_FILENO);             // fd 2
}

int main(int argc, char *argv[])
{
    daemonize();

    // install signal handlers AFTER daemonize
    struct sigaction sa = { .sa_handler = sig_handler };
    sigemptyset(&sa.sa_mask);
    sigaction(SIGHUP,  &sa, NULL);
    sigaction(SIGTERM, &sa, NULL);
    sigaction(SIGINT,  &sa, NULL);

    int pidfd = write_pidfile("/var/run/mydaemon.pid");
    if (pidfd < 0) {
        syslog(LOG_ERR, "failed to write pidfile or another instance running");
        return EXIT_FAILURE;
    }

    openlog("mydaemon", LOG_PID | LOG_NDELAY, LOG_DAEMON);
    syslog(LOG_INFO, "started, pid=%d", getpid());

    // main loop
    while (g_running) {
        if (g_reload) {
            g_reload = 0;
            syslog(LOG_INFO, "reloading config (SIGHUP)");
            // reload_config();
        }

        // ... do work ...
        sleep(1);
    }

    syslog(LOG_INFO, "shutting down");
    closelog();
    unlink("/var/run/mydaemon.pid");
    close(pidfd);
    return EXIT_SUCCESS;
}
```

---

## Syslog

```c
#include <syslog.h>

// open connection to system logger
void openlog(const char *ident, int option, int facility);
// ident — prepended to every message (usually program name)

// log a message
void syslog(int priority, const char *format, ...);

// close
void closelog(void);

// set log mask — filter out priorities
int setlogmask(int mask);
setlogmask(LOG_UPTO(LOG_INFO));  // log INFO and above
```

### openlog Options

| Flag | Effect |
|------|--------|
| `LOG_PID` | Include PID in each message |
| `LOG_CONS` | Write to console if syslog unavailable |
| `LOG_NDELAY` | Open connection immediately (not on first syslog call) |
| `LOG_PERROR` | Also print to stderr |
| `LOG_ODELAY` | Delay open until first syslog call (default) |

### Facilities

| Facility | Typical Use |
|----------|-------------|
| `LOG_DAEMON` | System daemons |
| `LOG_AUTH` | Authentication/security |
| `LOG_AUTHPRIV` | Private auth messages |
| `LOG_USER` | Generic user-level (default) |
| `LOG_LOCAL0`..`LOG_LOCAL7` | Custom/site-specific |
| `LOG_KERN` | Kernel messages |
| `LOG_CRON` | Cron subsystem |
| `LOG_MAIL` | Mail subsystem |

### Priorities (severity, high to low)

| Priority | Value | Meaning |
|----------|-------|---------|
| `LOG_EMERG` | 0 | System unusable |
| `LOG_ALERT` | 1 | Immediate action required |
| `LOG_CRIT` | 2 | Critical conditions |
| `LOG_ERR` | 3 | Error conditions |
| `LOG_WARNING` | 4 | Warning conditions |
| `LOG_NOTICE` | 5 | Normal but significant |
| `LOG_INFO` | 6 | Informational |
| `LOG_DEBUG` | 7 | Debug-level |

```c
syslog(LOG_ERR, "connection failed: %s", strerror(errno));
syslog(LOG_INFO | LOG_DAEMON, "listening on port %d", port);
```

---

## systemd Integration

### sd_notify — Process Readiness

Link with `-lsystemd`.

```c
#include <systemd/sd-daemon.h>

// notify systemd the service is ready
sd_notify(0, "READY=1");

// update status string (visible in systemctl status)
sd_notify(0, "STATUS=Processing requests...");

// notify watchdog (must do periodically for WatchdogSec)
sd_notify(0, "WATCHDOG=1");

// tell systemd we're reloading config
sd_notify(0, "RELOADING=1");
// ... reload ...
sd_notify(0, "READY=1");

// tell systemd we're stopping
sd_notify(0, "STOPPING=1");

// report main PID (for Type=forking)
sd_notifyf(0, "MAINPID=%lu", (unsigned long)child_pid);

// send multiple fields
sd_notify(0, "READY=1\nSTATUS=Listening on port 8080\nMAINPID=1234");
```

`sd_notify` first arg `unset_environment`: if nonzero, clears `$NOTIFY_SOCKET` so child processes don't accidentally notify.

### Socket Activation

systemd opens sockets for the service and passes them as fd 3, 4, 5, ...

```c
#include <systemd/sd-daemon.h>

int n = sd_listen_fds(0);  // 0 = don't unset env
// n = number of fds passed, starting at SD_LISTEN_FDS_START (3)

for (int i = 0; i < n; i++) {
    int fd = SD_LISTEN_FDS_START + i;

    if (sd_is_socket_inet(fd, AF_INET, SOCK_STREAM, 1, 8080)) {
        // this fd is the TCP socket on port 8080, already listening
        // just accept() on it
    }
    if (sd_is_socket_unix(fd, SOCK_STREAM, 1, "/run/myapp.sock", 0)) {
        // unix domain socket
    }
}
```

Checking helpers:

```c
int sd_is_fifo(int fd, const char *path);
int sd_is_socket(int fd, int family, int type, int listening);
int sd_is_socket_inet(int fd, int family, int type, int listening, uint16_t port);
int sd_is_socket_unix(int fd, int type, int listening, const char *path, size_t length);
```

### Journal Logging

```c
#include <systemd/sd-journal.h>

// simple — uses syslog priority levels
sd_journal_print(LOG_INFO, "started on port %d", port);

// structured — arbitrary key=value fields
sd_journal_send("MESSAGE=Connection from %s", ip,
                "PRIORITY=%d", LOG_INFO,
                "CLIENT_IP=%s", ip,
                "CLIENT_PORT=%d", port,
                NULL);
```

Link with `-lsystemd`.

### Writing .service Unit Files

```ini
[Unit]
Description=My Daemon
After=network-online.target
Wants=network-online.target

[Service]
Type=notify
# Type options:
#   simple  — default, process IS the service (no readiness notification)
#   forking — traditional daemon that forks, parent exits
#   notify  — sends sd_notify(READY=1) when ready
#   oneshot — runs and exits (for setup tasks)
#   dbus    — ready when it acquires a D-Bus name
#   idle    — like simple but delays until all jobs dispatched

ExecStart=/usr/local/bin/mydaemon
ExecReload=/bin/kill -HUP $MAINPID
ExecStop=/bin/kill -TERM $MAINPID

# security hardening
User=myuser
Group=mygroup
NoNewPrivileges=yes
ProtectSystem=strict
ProtectHome=yes
PrivateTmp=yes
ReadWritePaths=/var/lib/mydaemon

# resource limits
LimitNOFILE=65536
LimitNPROC=4096

# restart policy
Restart=on-failure
RestartSec=5

# watchdog — service must call sd_notify("WATCHDOG=1") within this interval
WatchdogSec=30

# PID file (for Type=forking only)
# PIDFile=/var/run/mydaemon.pid

# environment
Environment=MY_VAR=value
EnvironmentFile=/etc/default/mydaemon

# logging
StandardOutput=journal
StandardError=journal
SyslogIdentifier=mydaemon

[Install]
WantedBy=multi-user.target
```

### Socket Unit (for socket activation)

```ini
# mydaemon.socket
[Unit]
Description=My Daemon Socket

[Socket]
ListenStream=8080
# or: ListenStream=/run/mydaemon.sock
# or: ListenDatagram=5000
Accept=no
# Accept=yes spawns a new instance per connection (inetd-style)

[Install]
WantedBy=sockets.target
```

---

## PID Files

### Creating with flock (simpler alternative to fcntl)

```c
#include <sys/file.h>

int pidfile_fd = open("/var/run/mydaemon.pid", O_WRONLY | O_CREAT, 0644);
if (pidfile_fd < 0) _exit(1);

if (flock(pidfile_fd, LOCK_EX | LOCK_NB) < 0) {
    // EWOULDBLOCK — another instance is running
    fprintf(stderr, "already running\n");
    _exit(1);
}

ftruncate(pidfile_fd, 0);
dprintf(pidfile_fd, "%d\n", getpid());
// keep fd open for lifetime of process — lock auto-releases on close/exit
```

Race-free PID file check:

```c
int check_pidfile(const char *path)
{
    int fd = open(path, O_RDONLY);
    if (fd < 0) return 0;  // no pidfile, not running

    if (flock(fd, LOCK_EX | LOCK_NB) == 0) {
        // got the lock — previous instance is dead, stale pidfile
        flock(fd, LOCK_UN);
        close(fd);
        return 0;
    }
    // couldn't lock — another instance holds it
    close(fd);
    return 1;  // running
}
```

---

## inetd/xinetd Style

When launched by inetd or systemd with `Accept=yes`, the socket is passed as fd 0 and fd 1 (stdin/stdout). The program just reads/writes normally:

```c
#include <stdio.h>
#include <string.h>

int main(void)
{
    // socket is stdin/stdout
    char buf[1024];
    ssize_t n;
    while ((n = read(STDIN_FILENO, buf, sizeof(buf))) > 0) {
        // echo back
        write(STDOUT_FILENO, buf, n);
    }
    return 0;
}
```

For `Accept=no` with systemd socket activation, the listening socket is fd 3+ and you `accept()` yourself.

---

## Signal Handling for Daemons

### Standard Signal Conventions

| Signal | Default Action | Daemon Convention |
|--------|---------------|-------------------|
| `SIGHUP` | Terminate | Reload configuration |
| `SIGTERM` | Terminate | Graceful shutdown |
| `SIGINT` | Terminate | Graceful shutdown |
| `SIGUSR1` | Terminate | Application-defined (log rotation, dump state) |
| `SIGUSR2` | Terminate | Application-defined |
| `SIGCHLD` | Ignore | Reap child processes |
| `SIGPIPE` | Terminate | **Must ignore** — write to broken pipe kills daemon |

### Self-Pipe Trick

For mixing signals with event loops (select/poll/epoll):

```c
static int signal_pipe[2];

static void signal_to_pipe(int sig)
{
    int saved_errno = errno;
    unsigned char s = (unsigned char)sig;
    write(signal_pipe[1], &s, 1);  // write is async-signal-safe for small writes
    errno = saved_errno;
}

void setup_signal_pipe(void)
{
    pipe2(signal_pipe, O_NONBLOCK | O_CLOEXEC);

    struct sigaction sa = { .sa_handler = signal_to_pipe };
    sigemptyset(&sa.sa_mask);
    sa.sa_flags = SA_RESTART;
    sigaction(SIGHUP,  &sa, NULL);
    sigaction(SIGTERM, &sa, NULL);

    // add signal_pipe[0] to your epoll/poll set
    // when readable, read the signal number byte
}
```

Modern alternative: `signalfd` (see IPC reference).

---

## Privilege Dropping

After binding to a privileged port (< 1024) or opening privileged resources:

```c
#include <unistd.h>
#include <grp.h>
#include <pwd.h>

int drop_privileges(const char *username)
{
    struct passwd *pw = getpwnam(username);
    if (!pw) return -1;

    // bind privileged port BEFORE dropping...
    // int sock = socket(...); bind(sock, ...);

    // 1. supplementary groups — must do first while still root
    if (setgroups(0, NULL) < 0) return -1;
    // or: initgroups(pw->pw_name, pw->pw_gid);

    // 2. GID — must set before UID
    if (setresgid(pw->pw_gid, pw->pw_gid, pw->pw_gid) < 0) return -1;

    // 3. UID — last
    if (setresuid(pw->pw_uid, pw->pw_uid, pw->pw_uid) < 0) return -1;

    // 4. verify — paranoia check
    if (getuid()  != pw->pw_uid  || geteuid() != pw->pw_uid ||
        getgid()  != pw->pw_gid  || getegid() != pw->pw_gid) {
        _exit(EXIT_FAILURE);  // something went wrong, abort
    }

    // 5. try to regain root — should fail
    if (setuid(0) == 0) {
        _exit(EXIT_FAILURE);  // we could re-escalate, abort
    }

    return 0;
}
```

### Common Mistakes

- Setting UID before GID (lose permission to change GID)
- Forgetting supplementary groups (process keeps root's groups)
- Using `setuid()` instead of `setresuid()` (saved-set-uid not cleared, can re-escalate)
- Not verifying the drop succeeded
- Not testing that re-escalation fails

### Capability-Based Privilege Drop (modern)

```c
#include <sys/capability.h>
// link with -lcap

// keep only NET_BIND_SERVICE after setuid
cap_t caps = cap_init();
cap_value_t cap_list[] = { CAP_NET_BIND_SERVICE };
cap_set_flag(caps, CAP_PERMITTED, 1, cap_list, CAP_SET);
cap_set_flag(caps, CAP_EFFECTIVE, 1, cap_list, CAP_SET);

// PR_SET_KEEPCAPS — retain permitted caps across setuid
prctl(PR_SET_KEEPCAPS, 1);

setresuid(target_uid, target_uid, target_uid);

cap_set_proc(caps);
cap_free(caps);

prctl(PR_SET_KEEPCAPS, 0);  // clear flag
```

---

## chroot / pivot_root

### chroot (simple filesystem isolation)

```c
if (chroot("/var/lib/mydaemon") < 0) _exit(1);
if (chdir("/") < 0) _exit(1);  // MUST chdir after chroot

// now "/" is /var/lib/mydaemon
// drop root AFTER chroot — otherwise you can escape chroot
drop_privileges("nobody");
```

Escaping chroot (why you must drop root):

```c
// if still root inside chroot:
mkdir("escape", 0755);
chroot("escape");
// repeat chdir("..") enough times to reach real root
for (int i = 0; i < 256; i++) chdir("..");
chroot(".");
// now you're at the real /
```

### Namespace-based isolation (modern, requires CAP_SYS_ADMIN)

```c
#define _GNU_SOURCE
#include <sched.h>

// create new mount namespace
unshare(CLONE_NEWNS);

// make all mounts private (don't propagate)
mount("none", "/", NULL, MS_REC | MS_PRIVATE, NULL);

// bind-mount new root
mount("/var/lib/myroot", "/var/lib/myroot", NULL, MS_BIND | MS_REC, NULL);

// pivot_root — more secure than chroot
// requires: new_root and old_root must be mount points
syscall(SYS_pivot_root, "/var/lib/myroot", "/var/lib/myroot/old");
chdir("/");
umount2("/old", MNT_DETACH);
rmdir("/old");
```
