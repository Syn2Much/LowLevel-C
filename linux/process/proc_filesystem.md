# /proc Filesystem — Linux Systems Programming Reference

## Overview

procfs is a virtual filesystem mounted at `/proc`. No disk I/O — the kernel generates content on read. Per-process entries at `/proc/[pid]/`, self-referencing at `/proc/self/` (symlink to `/proc/[getpid()]`). Thread-specific at `/proc/[pid]/task/[tid]/`.

---

## /proc/[pid]/maps — Memory Layout

Format per line:
```
address           perms offset  dev   inode   pathname
7f8a1c000000-7f8a1c021000 rw-p 00000000 00:00 0
7f8a1c200000-7f8a1c400000 r-xp 00001000 08:01 1048593 /usr/lib/libc.so.6
```

| Field | Meaning |
|-------|---------|
| `address` | `start-end` in hex |
| `perms` | `r`ead, `w`rite, e`x`ecute, `p`rivate/`s`hared |
| `offset` | Offset into the file (for file-backed mappings) |
| `dev` | Major:minor device number |
| `inode` | Inode of the file (0 for anonymous) |
| `pathname` | File path, `[heap]`, `[stack]`, `[vdso]`, `[vvar]`, `[vsyscall]`, or empty (anonymous) |

### Parser

```c
#include <stdio.h>
#include <string.h>

struct mem_region {
    unsigned long start;
    unsigned long end;
    int readable, writable, executable, shared;
    unsigned long offset;
    unsigned int dev_major, dev_minor;
    unsigned long inode;
    char path[256];
};

int read_maps(pid_t pid, struct mem_region *regions, int max) {
    char maps_path[64];
    snprintf(maps_path, sizeof(maps_path), "/proc/%d/maps", pid);
    FILE *f = fopen(maps_path, "r");
    if (!f) return -1;

    int count = 0;
    char line[512];
    while (fgets(line, sizeof(line), f) && count < max) {
        struct mem_region *r = &regions[count];
        char perms[5];
        r->path[0] = '\0';

        int n = sscanf(line, "%lx-%lx %4s %lx %x:%x %lu %255[^\n]",
                       &r->start, &r->end, perms, &r->offset,
                       &r->dev_major, &r->dev_minor, &r->inode, r->path);
        if (n < 7) continue;

        // Trim leading whitespace from path
        char *p = r->path;
        while (*p == ' ') p++;
        if (p != r->path) memmove(r->path, p, strlen(p) + 1);

        r->readable   = perms[0] == 'r';
        r->writable   = perms[1] == 'w';
        r->executable = perms[2] == 'x';
        r->shared     = perms[3] == 's';
        count++;
    }
    fclose(f);
    return count;
}

// Find base address of a loaded library
unsigned long find_lib_base(pid_t pid, const char *libname) {
    struct mem_region regions[512];
    int n = read_maps(pid, regions, 512);
    for (int i = 0; i < n; i++) {
        if (strstr(regions[i].path, libname) && regions[i].executable)
            return regions[i].start;
    }
    return 0;
}
```

---

## /proc/[pid]/mem — Direct Memory Access

Random-access read/write to the process's virtual address space. Like PTRACE_PEEKDATA/POKEDATA but efficient for bulk operations.

**Access requirements**: Must have ptrace access to the target (same rules as PTRACE_ATTACH), OR be the process itself reading its own memory. Prior to kernel 3.2, required active ptrace attachment. Since 3.2, just needs permission check (same UID, not set-dumpable=0, etc.).

```c
// Read from another process's memory
int read_proc_mem(pid_t pid, unsigned long addr, void *buf, size_t len) {
    char path[64];
    snprintf(path, sizeof(path), "/proc/%d/mem", pid);
    int fd = open(path, O_RDONLY);
    if (fd < 0) return -1;

    ssize_t n = pread(fd, buf, len, (off_t)addr);
    close(fd);
    return (n == (ssize_t)len) ? 0 : -1;
}

// Write to another process's memory (can write to read-only pages via /proc/pid/mem)
int write_proc_mem(pid_t pid, unsigned long addr, const void *buf, size_t len) {
    char path[64];
    snprintf(path, sizeof(path), "/proc/%d/mem", pid);
    int fd = open(path, O_WRONLY);
    if (fd < 0) return -1;

    ssize_t n = pwrite(fd, buf, len, (off_t)addr);
    close(fd);
    return (n == (ssize_t)len) ? 0 : -1;
}
```

Seeking to an unmapped address and reading returns EIO. This is how you detect valid vs invalid pages.

---

## /proc/[pid]/status — Process Status

Key fields (text format, one per line):

```
Name:   nginx
Umask:  0022
State:  S (sleeping)
Tgid:   1234            # thread group ID (= PID)
Ngid:   0               # NUMA group ID
Pid:    1234            # thread ID (= TID)
PPid:   1               # parent PID
TracerPid: 0            # PID of tracer (0 = not traced)
Uid:    33  33  33  33  # Real, Effective, Saved, FS UIDs
Gid:    33  33  33  33  # Real, Effective, Saved, FS GIDs
FDSize: 256             # fd table slots allocated
Groups: 33 100          # supplementary groups
NStgid: 1234            # PID in each PID namespace (hierarchical)
NSpid:  1234
NSpgid: 1234
NSsid:  1234
Threads:    4           # number of threads
SigQ:   0/63432         # queued/max signals
SigPnd: 0000000000000000    # pending signals for thread
ShdPnd: 0000000000000000    # pending signals for process
SigBlk: 0000000000000000    # blocked signals
SigIgn: 0000000000001000    # ignored signals
SigCgt: 0000000180014005    # caught signals
CapInh: 0000000000000000    # inheritable capabilities
CapPrm: 0000000000000000    # permitted capabilities
CapEff: 0000000000000000    # effective capabilities
CapBnd: 000001ffffffffff    # capability bounding set
CapAmb: 0000000000000000    # ambient capabilities
NoNewPrivs: 0
Seccomp:    0               # 0=disabled, 1=strict, 2=filter
Seccomp_filters:    0
Cpus_allowed:   ff
Cpus_allowed_list:  0-7
Mems_allowed:   1
voluntary_ctxt_switches:    150
nonvoluntary_ctxt_switches: 3
```

### Parsing TracerPid (anti-debug check)

```c
pid_t get_tracer_pid(pid_t pid) {
    char path[64], line[256];
    snprintf(path, sizeof(path), "/proc/%d/status", pid);
    FILE *f = fopen(path, "r");
    if (!f) return -1;
    while (fgets(line, sizeof(line), f)) {
        if (strncmp(line, "TracerPid:\t", 11) == 0) {
            fclose(f);
            return (pid_t)atoi(line + 11);
        }
    }
    fclose(f);
    return -1;
}
```

### Parsing capabilities

```c
// Decode hex capability mask
unsigned long long parse_cap(pid_t pid, const char *cap_name) {
    char path[64], line[256];
    snprintf(path, sizeof(path), "/proc/%d/status", pid);
    FILE *f = fopen(path, "r");
    if (!f) return 0;

    size_t namelen = strlen(cap_name);
    while (fgets(line, sizeof(line), f)) {
        if (strncmp(line, cap_name, namelen) == 0 && line[namelen] == ':') {
            fclose(f);
            return strtoull(line + namelen + 1, NULL, 16);
        }
    }
    fclose(f);
    return 0;
}
// Usage: parse_cap(pid, "CapEff")
// Bit 0 = CAP_CHOWN, bit 1 = CAP_DAC_OVERRIDE, ..., bit 21 = CAP_SYS_ADMIN, etc.
```

---

## /proc/[pid]/stat — Process Statistics

Single line, space-separated. The `comm` field (field 2) is in parentheses and can contain spaces/parens — parse carefully.

```
1234 (program name) S 1 1234 1234 0 -1 4194304 1234 0 0 0 10 5 0 0 20 0 4 0 12345 67890 1234 18446744073709551615 ...
```

| Field | Index | Description |
|-------|-------|-------------|
| pid | 1 | Process ID |
| comm | 2 | Filename (in parens) |
| state | 3 | R=running, S=sleeping, D=disk sleep, Z=zombie, T=stopped, t=tracing stop, X=dead |
| ppid | 4 | Parent PID |
| pgrp | 5 | Process group ID |
| session | 6 | Session ID |
| tty_nr | 7 | Controlling terminal |
| tpgid | 8 | Foreground process group of terminal |
| flags | 9 | Kernel flags |
| minflt | 10 | Minor page faults |
| cminflt | 11 | Minor faults of waited-for children |
| majflt | 12 | Major page faults |
| cmajflt | 13 | Major faults of waited-for children |
| utime | 14 | User mode ticks (divide by sysconf(_SC_CLK_TCK)) |
| stime | 15 | Kernel mode ticks |
| cutime | 16 | User ticks of waited-for children |
| cstime | 17 | Kernel ticks of waited-for children |
| priority | 18 | Priority |
| nice | 19 | Nice value (-20 to 19) |
| num_threads | 20 | Thread count |
| itrealvalue | 21 | (obsolete) |
| starttime | 22 | Start time in ticks since boot |
| vsize | 23 | Virtual memory size (bytes) |
| rss | 24 | Resident set size (pages) |
| rsslim | 25 | RSS soft limit |
| startcode | 26 | Text segment start |
| endcode | 27 | Text segment end |
| startstack | 28 | Stack start address |
| kstkesp | 29 | Current stack pointer |
| kstkeip | 30 | Current instruction pointer |
| signal | 31 | Pending signals bitmap |
| blocked | 32 | Blocked signals bitmap |
| sigignore | 33 | Ignored signals bitmap |
| sigcatch | 34 | Caught signals bitmap |
| wchan | 35 | Wait channel |
| nswap | 36 | (unused) |
| cnswap | 37 | (unused) |
| exit_signal | 38 | Signal sent to parent on exit |
| processor | 39 | Last CPU executed on |
| rt_priority | 40 | Real-time priority |
| policy | 41 | Scheduling policy |
| delayacct_blkio_ticks | 42 | Block I/O delays |
| guest_time | 43 | Guest CPU ticks |
| cguest_time | 44 | Guest ticks of children |

### Robust parser (handles parens in comm)

```c
struct proc_stat {
    pid_t pid;
    char comm[256];
    char state;
    pid_t ppid;
    pid_t pgrp;
    pid_t session;
    int tty_nr;
    unsigned long utime, stime;
    long num_threads;
    unsigned long long starttime;
    unsigned long vsize;
    long rss;
    unsigned long startcode, endcode, startstack, kstkesp, kstkeip;
};

int parse_proc_stat(pid_t target, struct proc_stat *ps) {
    char path[64], buf[1024];
    snprintf(path, sizeof(path), "/proc/%d/stat", target);
    int fd = open(path, O_RDONLY);
    if (fd < 0) return -1;
    ssize_t n = read(fd, buf, sizeof(buf) - 1);
    close(fd);
    if (n <= 0) return -1;
    buf[n] = '\0';

    // Find comm field: between first '(' and last ')'
    char *comm_start = strchr(buf, '(');
    char *comm_end = strrchr(buf, ')');
    if (!comm_start || !comm_end) return -1;

    comm_start++;
    size_t comm_len = comm_end - comm_start;
    if (comm_len >= sizeof(ps->comm)) comm_len = sizeof(ps->comm) - 1;
    memcpy(ps->comm, comm_start, comm_len);
    ps->comm[comm_len] = '\0';

    // Parse fields after the closing paren
    char *p = comm_end + 2; // skip ") "
    sscanf(p, "%c %d %d %d %d %*d %*u %*u %*u %*u %*u "
              "%lu %lu %*d %*d %*d %*d %ld %*d %llu %lu %ld %*u "
              "%lu %lu %lu %lu %lu",
           &ps->state, &ps->ppid, &ps->pgrp, &ps->session, &ps->tty_nr,
           &ps->utime, &ps->stime,
           &ps->num_threads, &ps->starttime, &ps->vsize, &ps->rss,
           &ps->startcode, &ps->endcode, &ps->startstack,
           &ps->kstkesp, &ps->kstkeip);

    // PID from the start
    ps->pid = atoi(buf);
    return 0;
}
```

---

## /proc/[pid]/cmdline — Command Line

Null-separated arguments. No trailing newline. Empty for zombie processes. Kernel threads have empty cmdline.

```c
int read_cmdline(pid_t pid, char *buf, size_t bufsize) {
    char path[64];
    snprintf(path, sizeof(path), "/proc/%d/cmdline", pid);
    int fd = open(path, O_RDONLY);
    if (fd < 0) return -1;

    ssize_t n = read(fd, buf, bufsize - 1);
    close(fd);
    if (n <= 0) return -1;
    buf[n] = '\0';

    // Replace nulls with spaces for display (keep last null)
    for (ssize_t i = 0; i < n - 1; i++) {
        if (buf[i] == '\0') buf[i] = ' ';
    }
    return 0;
}
```

**Note**: A process can overwrite its own cmdline by writing to the original argv memory. This is how many daemons rename themselves in `ps` output.

---

## /proc/[pid]/environ — Environment Variables

Same format as cmdline: null-separated `KEY=VALUE` pairs. Readable only by same UID or CAP_SYS_PTRACE (governed by `/proc/[pid]/` permission checks and YAMA).

```c
int dump_environ(pid_t pid) {
    char path[64];
    snprintf(path, sizeof(path), "/proc/%d/environ", pid);
    int fd = open(path, O_RDONLY);
    if (fd < 0) return -1;

    char buf[65536];
    ssize_t total = 0, n;
    while ((n = read(fd, buf + total, sizeof(buf) - total - 1)) > 0)
        total += n;
    close(fd);
    buf[total] = '\0';

    // Iterate null-separated entries
    char *p = buf;
    while (p < buf + total) {
        printf("%s\n", p);
        p += strlen(p) + 1;
    }
    return 0;
}
```

---

## /proc/[pid]/exe — Executable Symlink

Symlink to the executable file. If the file was deleted, shows `(deleted)` suffix. Reading with readlink gives the absolute path.

```c
char exe[PATH_MAX];
char path[64];
snprintf(path, sizeof(path), "/proc/%d/exe", pid);
ssize_t n = readlink(path, exe, sizeof(exe) - 1);
if (n > 0) {
    exe[n] = '\0';
    // exe now contains the path, e.g., "/usr/bin/nginx" or "/usr/bin/nginx (deleted)"
}
```

You can open and read `/proc/self/exe` to read your own binary from disk — useful for self-replication or integrity checking.

```c
// Read own binary into memory
int fd = open("/proc/self/exe", O_RDONLY);
struct stat st;
fstat(fd, &st);
void *self = mmap(NULL, st.st_size, PROT_READ, MAP_PRIVATE, fd, 0);
close(fd);
```

---

## /proc/[pid]/fd/ — Open File Descriptors

Directory of symlinks: each entry is named by fd number, pointing to the open file.

```
0 -> /dev/null
1 -> /var/log/daemon.log
2 -> /var/log/daemon.log
3 -> socket:[12345]
4 -> pipe:[67890]
5 -> anon_inode:[eventpoll]
6 -> /memfd:secret (deleted)
```

Types visible in symlink targets:
- Regular files: absolute path
- Sockets: `socket:[inode]`
- Pipes: `pipe:[inode]`
- epoll/signalfd/timerfd/eventfd: `anon_inode:[type]`
- Deleted files: `path (deleted)`

```c
// Enumerate all open fds of a process
void list_fds(pid_t pid) {
    char dir_path[64];
    snprintf(dir_path, sizeof(dir_path), "/proc/%d/fd", pid);
    DIR *d = opendir(dir_path);
    if (!d) return;

    struct dirent *de;
    while ((de = readdir(d)) != NULL) {
        if (de->d_name[0] == '.') continue;
        char link_path[128], target[PATH_MAX];
        snprintf(link_path, sizeof(link_path), "%s/%s", dir_path, de->d_name);
        ssize_t n = readlink(link_path, target, sizeof(target) - 1);
        if (n > 0) {
            target[n] = '\0';
            printf("fd %s -> %s\n", de->d_name, target);
        }
    }
    closedir(d);
}
```

---

## /proc/[pid]/fdinfo/ — File Descriptor Details

One file per fd. Contains position, flags, and type-specific info.

```
pos:    0               # current file offset
flags:  02000002        # open flags (octal): O_RDWR|O_CLOEXEC
mnt_id: 27              # mount ID
```

For epoll fds, shows all watched fds. For signalfd, shows signal mask. For timerfd, shows timer settings. For inotify, shows watches.

---

## /proc/[pid]/cgroup — Cgroup Membership

Format: `hierarchy-ID:controller-list:cgroup-path`

cgroup v2 (unified hierarchy):
```
0::/user.slice/user-1000.slice/session-1.scope
```

cgroup v1:
```
12:memory:/user/1000.user/1.session
11:cpuset:/
3:cpu,cpuacct:/user/1000.user/1.session
```

---

## /proc/[pid]/ns/ — Namespace Symlinks

Each file is a symlink to the namespace inode. Same inode = same namespace.

```
cgroup -> cgroup:[4026531835]
ipc -> ipc:[4026531839]
mnt -> mnt:[4026531840]
net -> net:[4026531992]
pid -> pid:[4026531836]
pid_for_children -> pid:[4026531836]
time -> time:[4026531834]
time_for_children -> time:[4026531834]
user -> user:[4026531837]
uts -> uts:[4026531838]
```

### Enter another process's namespace

```c
#include <sched.h>
#include <fcntl.h>

int enter_ns(pid_t pid, const char *nstype) {
    char path[64];
    snprintf(path, sizeof(path), "/proc/%d/ns/%s", pid, nstype);
    int fd = open(path, O_RDONLY);
    if (fd < 0) return -1;
    int ret = setns(fd, 0); // 0 = auto-detect namespace type
    close(fd);
    return ret;
}

// Enter all namespaces of target
enter_ns(pid, "mnt");
enter_ns(pid, "pid");
enter_ns(pid, "net");
enter_ns(pid, "uts");
enter_ns(pid, "ipc");
enter_ns(pid, "user");
```

### Compare namespaces

```c
// Check if two processes share a namespace
int same_ns(pid_t pid1, pid_t pid2, const char *ns) {
    char p1[64], p2[64];
    struct stat s1, s2;
    snprintf(p1, sizeof(p1), "/proc/%d/ns/%s", pid1, ns);
    snprintf(p2, sizeof(p2), "/proc/%d/ns/%s", pid2, ns);
    if (stat(p1, &s1) || stat(p2, &s2)) return -1;
    return s1.st_ino == s2.st_ino;
}
```

---

## /proc/[pid]/root — Filesystem Root

Symlink to the process's root directory. Different from `/` if the process is in a chroot or mount namespace.

```c
char root[PATH_MAX];
char path[64];
snprintf(path, sizeof(path), "/proc/%d/root", pid);
ssize_t n = readlink(path, root, sizeof(root) - 1);
if (n > 0) root[n] = '\0';
// Can also open as a directory and use openat() relative to it
```

---

## /proc/[pid]/task/ — Per-Thread Info

Directory listing of all thread IDs (TIDs) in the thread group. Each TID directory has the same structure as `/proc/[pid]/` (stat, status, maps, syscall, etc.) but thread-specific.

```c
int count_threads(pid_t pid) {
    char path[64];
    snprintf(path, sizeof(path), "/proc/%d/task", pid);
    DIR *d = opendir(path);
    if (!d) return -1;

    int count = 0;
    struct dirent *de;
    while ((de = readdir(d)) != NULL) {
        if (de->d_name[0] != '.') count++;
    }
    closedir(d);
    return count;
}
```

### /proc/[pid]/task/[tid]/syscall

Current syscall number and arguments (if in a syscall), plus stack pointer and instruction pointer:
```
202 0x7ffd5a5d3e70 0x100 0x0 0x0 0x0 0x0 0x7ffd5a5d3e60 0x7f1234567890
```
Format: `syscall_nr arg1 arg2 arg3 arg4 arg5 arg6 rsp rip`

`running` if not in a syscall. `-1` (0xffffffffffffffff) if no syscall info available.

---

## /proc/[pid]/mountinfo — Mount Information

Richer than `/proc/mounts`. Format per line:
```
36 35 98:0 /mnt1 /mnt2 rw,noatime master:1 - ext3 /dev/root rw,errors=continue
```

Fields: `mount_id parent_id major:minor root mount_point mount_options optional_fields - fs_type mount_source super_options`

---

## /proc/net/tcp, /proc/net/udp, /proc/net/tcp6, /proc/net/udp6

Network connection tables. Use these to enumerate connections without netstat/ss.

### /proc/net/tcp format

```
  sl  local_address rem_address   st tx_queue rx_queue tr tm->when retrnsmt   uid  timeout inode
   0: 0100007F:1F90 00000000:0000 0A 00000000:00000000 00:00000000 00000000     0        0 12345 1 0000000000000000 100 0 0 10 0
```

Addresses are hex (little-endian on little-endian systems). Port is hex (host byte order).

### Connection states (st field)

| Hex | State |
|-----|-------|
| 01 | ESTABLISHED |
| 02 | SYN_SENT |
| 03 | SYN_RECV |
| 04 | FIN_WAIT1 |
| 05 | FIN_WAIT2 |
| 06 | TIME_WAIT |
| 07 | CLOSE |
| 08 | CLOSE_WAIT |
| 09 | LAST_ACK |
| 0A | LISTEN |
| 0B | CLOSING |

### Parser

```c
#include <stdio.h>
#include <arpa/inet.h>

struct tcp_conn {
    uint32_t local_addr;
    uint16_t local_port;
    uint32_t remote_addr;
    uint16_t remote_port;
    int state;
    unsigned int uid;
    unsigned long inode;
};

int parse_tcp_connections(struct tcp_conn *conns, int max) {
    FILE *f = fopen("/proc/net/tcp", "r");
    if (!f) return -1;

    char line[512];
    fgets(line, sizeof(line), f); // skip header

    int count = 0;
    while (fgets(line, sizeof(line), f) && count < max) {
        struct tcp_conn *c = &conns[count];
        unsigned int local_addr, local_port;
        unsigned int remote_addr, remote_port;
        unsigned int state;

        sscanf(line, " %*d: %X:%X %X:%X %X %*X:%*X %*X:%*X %*X %u %*d %lu",
               &local_addr, &local_port,
               &remote_addr, &remote_port,
               &state, &c->uid, &c->inode);

        c->local_addr = local_addr;
        c->local_port = (uint16_t)local_port;
        c->remote_addr = remote_addr;
        c->remote_port = (uint16_t)remote_port;
        c->state = state;
        count++;
    }
    fclose(f);
    return count;
}

// Convert hex addr to string
void addr_to_str(uint32_t addr, uint16_t port, char *buf, size_t len) {
    struct in_addr in = { .s_addr = addr };
    snprintf(buf, len, "%s:%u", inet_ntoa(in), port);
}
```

### IPv6: /proc/net/tcp6

Same format but addresses are 32 hex chars (128-bit). Stored as four 32-bit words in network byte order:

```c
// Parse IPv6 address from /proc/net/tcp6
void parse_ipv6_addr(const char *hex, struct in6_addr *addr) {
    sscanf(hex, "%08X%08X%08X%08X",
           (unsigned int *)&addr->s6_addr32[0],
           (unsigned int *)&addr->s6_addr32[1],
           (unsigned int *)&addr->s6_addr32[2],
           (unsigned int *)&addr->s6_addr32[3]);
}
```

### Mapping inode to PID

The `inode` field matches socket inodes in `/proc/[pid]/fd/`. A socket fd symlink target looks like `socket:[12345]` — the number is the inode.

```c
// Find PID owning a socket inode (brute force scan)
pid_t find_socket_pid(unsigned long target_inode) {
    DIR *proc = opendir("/proc");
    struct dirent *de;
    while ((de = readdir(proc)) != NULL) {
        if (de->d_name[0] < '0' || de->d_name[0] > '9') continue;
        pid_t pid = atoi(de->d_name);

        char fd_dir[64];
        snprintf(fd_dir, sizeof(fd_dir), "/proc/%d/fd", pid);
        DIR *fds = opendir(fd_dir);
        if (!fds) continue;

        struct dirent *fd_de;
        while ((fd_de = readdir(fds)) != NULL) {
            char link_path[128], target[256];
            snprintf(link_path, sizeof(link_path), "%s/%s", fd_dir, fd_de->d_name);
            ssize_t n = readlink(link_path, target, sizeof(target) - 1);
            if (n <= 0) continue;
            target[n] = '\0';

            unsigned long inode;
            if (sscanf(target, "socket:[%lu]", &inode) == 1 && inode == target_inode) {
                closedir(fds);
                closedir(proc);
                return pid;
            }
        }
        closedir(fds);
    }
    closedir(proc);
    return -1;
}
```

---

## /proc/sys/ — Kernel Tunables

Writable files that control kernel behavior. Read/write with normal file I/O.

### Useful entries

| Path | Purpose |
|------|---------|
| `/proc/sys/net/ipv4/ip_forward` | Enable IP forwarding (1/0) |
| `/proc/sys/net/ipv4/tcp_syncookies` | SYN cookie protection |
| `/proc/sys/net/ipv4/conf/all/rp_filter` | Reverse path filtering |
| `/proc/sys/net/ipv4/ip_local_port_range` | Ephemeral port range |
| `/proc/sys/net/core/somaxconn` | Max listen backlog |
| `/proc/sys/kernel/core_pattern` | Core dump filename pattern (can pipe to program: `\|/path/to/handler %p`) |
| `/proc/sys/kernel/randomize_va_space` | ASLR: 0=off, 1=partial, 2=full |
| `/proc/sys/kernel/yama/ptrace_scope` | ptrace restrictions (see ptrace.md) |
| `/proc/sys/kernel/modules_disabled` | Prevent module loading (one-way: once set to 1, can't unset) |
| `/proc/sys/kernel/kptr_restrict` | Kernel pointer visibility: 0=visible, 1=hidden from non-root, 2=hidden from all |
| `/proc/sys/kernel/dmesg_restrict` | Restrict dmesg to CAP_SYSLOG |
| `/proc/sys/kernel/perf_event_paranoid` | perf_event access level |
| `/proc/sys/fs/file-max` | System-wide max open files |
| `/proc/sys/fs/protected_hardlinks` | Prevent hardlink attacks |
| `/proc/sys/fs/protected_symlinks` | Prevent symlink attacks |
| `/proc/sys/vm/overcommit_memory` | Memory overcommit policy |
| `/proc/sys/vm/mmap_min_addr` | Minimum mmap address (NULL deref protection) |

```c
// Read a sysctl value
int read_sysctl_int(const char *name) {
    char path[256];
    snprintf(path, sizeof(path), "/proc/sys/%s", name);
    // Replace dots with slashes: "net.ipv4.ip_forward" -> "net/ipv4/ip_forward"
    for (char *p = path + 10; *p; p++) if (*p == '.') *p = '/';

    int fd = open(path, O_RDONLY);
    if (fd < 0) return -1;
    char buf[64];
    ssize_t n = read(fd, buf, sizeof(buf) - 1);
    close(fd);
    if (n <= 0) return -1;
    buf[n] = '\0';
    return atoi(buf);
}

// Write a sysctl value (requires appropriate privileges)
int write_sysctl(const char *name, const char *value) {
    char path[256];
    snprintf(path, sizeof(path), "/proc/sys/%s", name);
    for (char *p = path + 10; *p; p++) if (*p == '.') *p = '/';

    int fd = open(path, O_WRONLY);
    if (fd < 0) return -1;
    ssize_t n = write(fd, value, strlen(value));
    close(fd);
    return (n > 0) ? 0 : -1;
}
```

---

## /proc/modules — Loaded Kernel Modules

```
nf_tables 303104 2 - Live 0xffffffffc0a00000
nf_conntrack 188416 1 nf_tables, Live 0xffffffffc0800000
```

Format: `name size refcount dependencies state address`

```c
int is_module_loaded(const char *name) {
    FILE *f = fopen("/proc/modules", "r");
    if (!f) return -1;
    char line[512];
    size_t namelen = strlen(name);
    while (fgets(line, sizeof(line), f)) {
        if (strncmp(line, name, namelen) == 0 && line[namelen] == ' ') {
            fclose(f);
            return 1;
        }
    }
    fclose(f);
    return 0;
}
```

---

## /proc/kallsyms — Kernel Symbol Table

```
ffffffff81000000 T _text
ffffffff81000000 T startup_64
ffffffff81e00000 R __start_rodata
ffffffff82000000 D _sdata
```

Format: `address type name [module]`

Type codes follow `nm` conventions: T=text, D=data, R=rodata, B=bss, etc. Lowercase = local, uppercase = global.

When `kptr_restrict >= 1`, addresses show as 0 for non-root.

```c
unsigned long find_kernel_symbol(const char *sym_name) {
    FILE *f = fopen("/proc/kallsyms", "r");
    if (!f) return 0;
    char line[256];
    while (fgets(line, sizeof(line), f)) {
        unsigned long addr;
        char type;
        char name[128];
        if (sscanf(line, "%lx %c %127s", &addr, &type, name) == 3) {
            if (strcmp(name, sym_name) == 0) {
                fclose(f);
                return addr;
            }
        }
    }
    fclose(f);
    return 0;
}
```

---

## getdents64 — Syscall-Level Directory Reading

Avoids libc `opendir`/`readdir` overhead. Useful when you want raw directory entries without libc buffering, or when building minimal static binaries.

```c
#include <fcntl.h>
#include <unistd.h>
#include <sys/syscall.h>
#include <linux/types.h>

struct linux_dirent64 {
    __u64        d_ino;
    __s64        d_off;
    unsigned short d_reclen;
    unsigned char  d_type;
    char           d_name[];
};

int list_directory(const char *path) {
    int fd = open(path, O_RDONLY | O_DIRECTORY);
    if (fd < 0) return -1;

    char buf[4096];
    for (;;) {
        long nread = syscall(SYS_getdents64, fd, buf, sizeof(buf));
        if (nread == -1) { close(fd); return -1; }
        if (nread == 0) break; // end of directory

        for (long pos = 0; pos < nread; ) {
            struct linux_dirent64 *d = (struct linux_dirent64 *)(buf + pos);
            // d->d_type: DT_REG=8, DT_DIR=4, DT_LNK=10, DT_SOCK=12, etc.
            // d->d_name: filename (null-terminated)
            // d->d_ino: inode number
            pos += d->d_reclen;
        }
    }
    close(fd);
    return 0;
}
```

### Process enumeration without libc

```c
// List all PIDs using raw getdents64 on /proc
int enumerate_pids(pid_t *pids, int max) {
    int fd = open("/proc", O_RDONLY | O_DIRECTORY);
    if (fd < 0) return -1;

    char buf[8192];
    int count = 0;
    for (;;) {
        long nread = syscall(SYS_getdents64, fd, buf, sizeof(buf));
        if (nread <= 0) break;

        for (long pos = 0; pos < nread && count < max; ) {
            struct linux_dirent64 *d = (struct linux_dirent64 *)(buf + pos);
            if (d->d_type == 4 && d->d_name[0] >= '0' && d->d_name[0] <= '9') {
                pids[count++] = atoi(d->d_name);
            }
            pos += d->d_reclen;
        }
    }
    close(fd);
    return count;
}
```

---

## Useful Composite Patterns

### Process hollowing check (detect replaced executable)

```c
// Compare /proc/pid/exe with argv[0] from cmdline
int check_hollowed(pid_t pid) {
    char exe[PATH_MAX], cmdline[PATH_MAX];
    char path[64];

    snprintf(path, sizeof(path), "/proc/%d/exe", pid);
    ssize_t n = readlink(path, exe, sizeof(exe) - 1);
    if (n <= 0) return -1;
    exe[n] = '\0';

    snprintf(path, sizeof(path), "/proc/%d/cmdline", pid);
    int fd = open(path, O_RDONLY);
    if (fd < 0) return -1;
    n = read(fd, cmdline, sizeof(cmdline) - 1);
    close(fd);
    if (n <= 0) return -1;
    cmdline[n] = '\0'; // first arg (argv[0]) is already null-terminated

    // If exe and argv[0] don't match, process might be masquerading
    return strcmp(exe, cmdline) != 0;
}
```

### Full process snapshot

```c
struct process_info {
    pid_t pid, ppid;
    uid_t uid;
    char comm[256];
    char exe[PATH_MAX];
    char state;
    int num_threads;
    pid_t tracer;
    unsigned long long cap_eff;
};

int snapshot_process(pid_t pid, struct process_info *info) {
    info->pid = pid;

    // Read exe
    char path[64];
    snprintf(path, sizeof(path), "/proc/%d/exe", pid);
    ssize_t n = readlink(path, info->exe, sizeof(info->exe) - 1);
    info->exe[n > 0 ? n : 0] = '\0';

    // Read status for most fields
    snprintf(path, sizeof(path), "/proc/%d/status", pid);
    FILE *f = fopen(path, "r");
    if (!f) return -1;

    char line[256];
    while (fgets(line, sizeof(line), f)) {
        if (strncmp(line, "Name:\t", 6) == 0)
            sscanf(line + 6, "%255[^\n]", info->comm);
        else if (strncmp(line, "State:\t", 7) == 0)
            info->state = line[7];
        else if (strncmp(line, "PPid:\t", 6) == 0)
            info->ppid = atoi(line + 6);
        else if (strncmp(line, "Uid:\t", 5) == 0)
            sscanf(line + 5, "%u", &info->uid);
        else if (strncmp(line, "TracerPid:\t", 11) == 0)
            info->tracer = atoi(line + 11);
        else if (strncmp(line, "Threads:\t", 9) == 0)
            info->num_threads = atoi(line + 9);
        else if (strncmp(line, "CapEff:\t", 8) == 0)
            info->cap_eff = strtoull(line + 8, NULL, 16);
    }
    fclose(f);
    return 0;
}
```

### Hidden process detection (compare /proc listing with kill probing)

```c
// Processes hidden from /proc but still killable
void detect_hidden_processes(void) {
    // Get visible PIDs from /proc
    pid_t visible[65536];
    int nvisible = enumerate_pids(visible, 65536);

    // Sort for binary search
    // ... (qsort) ...

    // Probe all possible PIDs
    long max_pid = 0;
    FILE *f = fopen("/proc/sys/kernel/pid_max", "r");
    if (f) { fscanf(f, "%ld", &max_pid); fclose(f); }
    if (max_pid <= 0) max_pid = 32768;

    for (pid_t pid = 1; pid < max_pid; pid++) {
        if (kill(pid, 0) == 0 || errno == EPERM) {
            // Process exists — check if it's in our /proc listing
            // If not found in visible[], it's hidden from /proc
        }
    }
}
```
