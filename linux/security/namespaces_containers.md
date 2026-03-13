# Linux Namespaces, Sandboxing, and Containers — C Reference

## Namespace Types

| Flag | Namespace | Isolates | Kernel Version |
|------|-----------|----------|----------------|
| `CLONE_NEWNS` | Mount | Filesystem mount points | 2.4.19 |
| `CLONE_NEWPID` | PID | Process IDs | 3.8 |
| `CLONE_NEWNET` | Network | Network stack (interfaces, routes, iptables, sockets) | 2.6.29 |
| `CLONE_NEWUTS` | UTS | Hostname, domain name | 2.6.19 |
| `CLONE_NEWIPC` | IPC | SysV IPC, POSIX message queues | 2.6.19 |
| `CLONE_NEWUSER` | User | UIDs/GIDs mapping | 3.8 |
| `CLONE_NEWCGROUP` | Cgroup | cgroup root directory | 4.6 |
| `CLONE_NEWTIME` | Time | CLOCK_MONOTONIC, CLOCK_BOOTTIME offsets | 5.6 |

---

## Mount Namespace (CLONE_NEWNS)

Isolates the set of filesystem mount points. After `unshare(CLONE_NEWNS)`, mounts/unmounts in the new namespace are invisible to the parent.

```c
unshare(CLONE_NEWNS);

// Make all mounts private so changes don't propagate
mount("none", "/", NULL, MS_REC | MS_PRIVATE, NULL);

// Now mount a tmpfs only visible in this namespace
mount("tmpfs", "/tmp", "tmpfs", 0, "size=64M");
```

Mount propagation types:
- **MS_SHARED** — mount events propagate bidirectionally between peers
- **MS_PRIVATE** — no propagation
- **MS_SLAVE** — propagation from master to slave only
- **MS_UNBINDABLE** — private + cannot be bind mounted

---

## PID Namespace (CLONE_NEWPID)

The first process in a new PID namespace is PID 1 (init). If PID 1 dies, all processes in the namespace are killed (SIGKILL).

```c
// Must use clone(), not unshare(), because PID namespace applies to children
// unshare(CLONE_NEWPID) creates a new PID ns for CHILDREN, not the calling process
pid_t pid = clone(child_fn, stack_top,
    CLONE_NEWPID | SIGCHLD, NULL);
```

Inside the PID namespace:
- `getpid()` returns the namespace-local PID
- `/proc` still shows the host's PIDs unless you remount it

```c
// Inside child: remount /proc for correct PID view
mount("proc", "/proc", "proc", 0, NULL);
```

---

## Network Namespace (CLONE_NEWNET)

New network namespace starts with only a loopback interface (down). No routes, no iptables rules.

```c
unshare(CLONE_NEWNET);

// lo is down by default, bring it up
// (typically done via netlink or `ip link set lo up`)
```

### veth Pairs — Connecting Namespaces

Create from the host, move one end into the namespace:

```bash
ip link add veth0 type veth peer name veth1
ip link set veth1 netns <pid>
ip addr add 10.0.0.1/24 dev veth0
ip link set veth0 up
# Inside namespace:
ip addr add 10.0.0.2/24 dev veth1
ip link set veth1 up
```

Programmatically: use netlink sockets (`AF_NETLINK`, `NETLINK_ROUTE`) with `RTM_NEWLINK` messages. It's verbose — consider using the `ip` command or libnl.

---

## UTS Namespace (CLONE_NEWUTS)

Isolates hostname and NIS domain name.

```c
unshare(CLONE_NEWUTS);
sethostname("sandbox", 7);
// Host's hostname is unaffected
```

---

## IPC Namespace (CLONE_NEWIPC)

Isolates SysV IPC objects (shared memory segments, semaphores, message queues) and POSIX message queues.

```c
unshare(CLONE_NEWIPC);
// SysV IPC objects from the parent are now invisible
```

---

## User Namespace (CLONE_NEWUSER)

The only namespace type that can be created by unprivileged users (no CAP_SYS_ADMIN required). Maps UIDs/GIDs inside the namespace to different UIDs/GIDs outside.

```c
unshare(CLONE_NEWUSER);
// Inside: you are initially nobody (65534) until UID mapping is written
```

After unshare, the process has full capabilities within the new user namespace, enabling creation of other namespace types without privilege.

### UID/GID Mapping

Written to `/proc/[pid]/uid_map` and `/proc/[pid]/gid_map`. Format: `inside_id outside_id count` (one mapping per line, max of ~340 lines on modern kernels, or 5 on older).

```c
// Map UID 0 inside -> UID 1000 outside
// Must be written by a process in the parent namespace, or the process itself
// (if it has CAP_SETUID in the parent user namespace)

// From inside (mapping yourself):
// Write "0 1000 1" to /proc/self/uid_map
int fd = open("/proc/self/uid_map", O_WRONLY);
write(fd, "0 1000 1\n", 9);
close(fd);
```

### /proc/[pid]/setgroups

Must write `"deny"` to `/proc/[pid]/setgroups` before writing `gid_map` if the process does not have CAP_SETGID in the parent namespace. This prevents an unprivileged user from dropping supplementary groups to escalate.

```c
int fd = open("/proc/self/setgroups", O_WRONLY);
write(fd, "deny", 4);
close(fd);

fd = open("/proc/self/gid_map", O_WRONLY);
write(fd, "0 1000 1\n", 9);
close(fd);
```

---

## Cgroup Namespace (CLONE_NEWCGROUP)

Virtualizes the cgroup hierarchy. Inside the namespace, `/proc/self/cgroup` shows paths relative to the cgroup at time of namespace creation.

```c
unshare(CLONE_NEWCGROUP);
// cgroupfs mount now shows the namespace root as "/"
```

---

## Time Namespace (CLONE_NEWTIME)

Provides per-namespace offsets for `CLOCK_MONOTONIC` and `CLOCK_BOOTTIME`. Does NOT affect `CLOCK_REALTIME`.

```c
unshare(CLONE_NEWTIME);
// Write offsets to /proc/self/timens_offsets BEFORE any child execve
// Format: "monotonic <secs> <nsecs>"
int fd = open("/proc/self/timens_offsets", O_WRONLY);
write(fd, "monotonic 3600 0\n", 17);  // offset monotonic by 1 hour
close(fd);
```

---

## Core Syscalls

### unshare()

Creates new namespaces for the calling process.

```c
#define _GNU_SOURCE
#include <sched.h>

int unshare(int flags);
// flags: OR of CLONE_NEW* flags
// Returns 0 on success, -1 on error

// Example: create mount + UTS namespace
unshare(CLONE_NEWNS | CLONE_NEWUTS);
```

Note: `CLONE_NEWPID` via unshare affects children, not the caller.

### setns()

Join an existing namespace via a file descriptor (from `/proc/[pid]/ns/*`).

```c
#include <sched.h>

int setns(int fd, int nstype);
// fd: file descriptor for /proc/[pid]/ns/{mnt,pid,net,uts,ipc,user,cgroup,time}
// nstype: 0 (any type) or specific CLONE_NEW* flag for validation
// Returns 0 on success

// Example: enter another process's network namespace
int fd = open("/proc/1234/ns/net", O_RDONLY);
setns(fd, CLONE_NEWNET);
close(fd);
```

For PID namespace: `setns(fd, CLONE_NEWPID)` affects children (caller stays in original PID ns). You need to fork() after setns to actually be in the new PID namespace.

### clone()

Creates a new process, optionally in new namespaces.

```c
#define _GNU_SOURCE
#include <sched.h>

int clone(int (*fn)(void *), void *stack, int flags, void *arg, ...);
// flags: SIGCHLD | CLONE_NEW* flags
// stack: top of stack for child (grows downward on most arches)

// Modern alternative (Linux 5.3+):
#include <linux/sched.h>
struct clone_args args = {
    .flags = CLONE_NEWNS | CLONE_NEWPID | CLONE_NEWNET,
    .exit_signal = SIGCHLD,
};
pid_t pid = syscall(SYS_clone3, &args, sizeof(args));
```

### /proc/[pid]/ns/ — Namespace File Descriptors

```
/proc/[pid]/ns/cgroup
/proc/[pid]/ns/ipc
/proc/[pid]/ns/mnt
/proc/[pid]/ns/net
/proc/[pid]/ns/pid
/proc/[pid]/ns/pid_for_children
/proc/[pid]/ns/time
/proc/[pid]/ns/time_for_children
/proc/[pid]/ns/user
/proc/[pid]/ns/uts
```

Each is a symlink like `net:[4026531993]`. The inode number uniquely identifies the namespace instance. Two processes in the same namespace have the same inode.

```c
// Check if two processes share a namespace
struct stat s1, s2;
stat("/proc/1/ns/net", &s1);
stat("/proc/1234/ns/net", &s2);
if (s1.st_ino == s2.st_ino) {
    // Same network namespace
}
```

Bind-mounting a namespace file keeps the namespace alive even after all processes exit:

```bash
touch /run/netns/mynet
mount --bind /proc/1234/ns/net /run/netns/mynet
# Namespace persists; can setns() to it later
```

---

## pivot_root vs chroot

### chroot

```c
#include <unistd.h>

int chroot(const char *path);
// Changes the root directory for the calling process
// Requires CAP_SYS_CHROOT
// Does NOT change cwd — you must chdir first

chdir("/new/root");
chroot(".");
chdir("/");  // now inside the chroot
```

**chroot is not a security boundary.** Classic escapes:

```c
// Escape 1: if you have CAP_SYS_CHROOT, double chroot
mkdir("escape", 0755);
chroot("escape");          // now in nested chroot
chdir("../../../..");      // cwd is outside both chroots
chroot(".");               // root is now the real root

// Escape 2: open fd before chroot
int fd = open("/", O_RDONLY);
chroot("/jail");
fchdir(fd);                // cwd is now outside the chroot
chroot(".");               // escaped
```

### pivot_root

```c
#include <sys/syscall.h>
#include <unistd.h>

int pivot_root(const char *new_root, const char *put_old);
// Moves the current root filesystem to put_old
// Makes new_root the new root filesystem
// new_root must be a mount point (not the same as the current root mount)
// put_old must be at or under new_root
```

pivot_root is what containers actually use. Unlike chroot, it changes the mount point, making it much harder to escape.

---

## Building a Minimal Container

```c
#define _GNU_SOURCE
#include <sched.h>
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <sys/mount.h>
#include <sys/syscall.h>
#include <sys/wait.h>

#define STACK_SIZE (1024 * 1024)

static int child(void *arg) {
    const char *rootfs = (const char *)arg;

    // Make all mounts private
    mount("none", "/", NULL, MS_REC | MS_PRIVATE, NULL);

    // Bind mount the new rootfs onto itself (pivot_root requires a mount point)
    mount(rootfs, rootfs, NULL, MS_BIND | MS_REC, NULL);

    // Create put_old directory
    char put_old[256];
    snprintf(put_old, sizeof(put_old), "%s/.old_root", rootfs);
    mkdir(put_old, 0700);

    // pivot_root
    syscall(SYS_pivot_root, rootfs, put_old);
    chdir("/");

    // Unmount old root
    umount2("/.old_root", MNT_DETACH);
    rmdir("/.old_root");

    // Mount /proc
    mount("proc", "/proc", "proc", 0, NULL);

    // Set hostname
    sethostname("container", 9);

    // Exec init process
    char *const argv[] = { "/bin/sh", NULL };
    char *const envp[] = { "PATH=/bin:/usr/bin:/sbin:/usr/sbin", NULL };
    execve("/bin/sh", argv, envp);
    perror("execve");
    return 1;
}

int main(int argc, char *argv[]) {
    if (argc < 2) {
        fprintf(stderr, "usage: %s <rootfs>\n", argv[0]);
        return 1;
    }

    char *stack = malloc(STACK_SIZE);
    if (!stack) return 1;

    pid_t pid = clone(child, stack + STACK_SIZE,
        CLONE_NEWNS | CLONE_NEWPID | CLONE_NEWUTS |
        CLONE_NEWNET | CLONE_NEWIPC | CLONE_NEWUSER |
        SIGCHLD,
        argv[1]);

    if (pid < 0) {
        perror("clone");
        return 1;
    }

    // Write UID/GID mapping
    char map_path[64];
    snprintf(map_path, sizeof(map_path), "/proc/%d/setgroups", pid);
    int fd = open(map_path, O_WRONLY);
    write(fd, "deny", 4);
    close(fd);

    snprintf(map_path, sizeof(map_path), "/proc/%d/uid_map", pid);
    fd = open(map_path, O_WRONLY);
    dprintf(fd, "0 %d 1\n", getuid());
    close(fd);

    snprintf(map_path, sizeof(map_path), "/proc/%d/gid_map", pid);
    fd = open(map_path, O_WRONLY);
    dprintf(fd, "0 %d 1\n", getgid());
    close(fd);

    waitpid(pid, NULL, 0);
    free(stack);
    return 0;
}
```

---

## seccomp — Syscall Filtering

### Strict Mode

Only allows `read`, `write`, `_exit`, and `sigreturn`. Anything else = SIGKILL.

```c
#include <sys/prctl.h>
#include <linux/seccomp.h>

prctl(PR_SET_SECCOMP, SECCOMP_MODE_STRICT);
// Only read(2), write(2), _exit(2), sigreturn(2) are allowed
// Any other syscall kills the process
```

### Filter Mode with BPF

```c
#include <linux/seccomp.h>
#include <linux/filter.h>
#include <linux/audit.h>
#include <stddef.h>
#include <sys/prctl.h>
#include <sys/syscall.h>
#include <unistd.h>
```

#### seccomp_data Structure

The BPF program operates on this structure:

```c
struct seccomp_data {
    int   nr;                    // syscall number
    __u32 arch;                  // AUDIT_ARCH_* value
    __u64 instruction_pointer;   // CPU instruction pointer at syscall
    __u64 args[6];               // syscall arguments
};
```

#### BPF Filter Instructions

```c
// BPF macros for building filters:
// BPF_STMT(code, k)  — statement: operation on accumulator
// BPF_JUMP(code, k, jt, jf) — conditional jump

// Common BPF operations:
// BPF_LD | BPF_W | BPF_ABS    — load word from seccomp_data at offset k
// BPF_JMP | BPF_JEQ | BPF_K   — jump if accumulator == k
// BPF_RET | BPF_K              — return action k
```

#### Return Values

| Return Value | Effect |
|-------------|--------|
| `SECCOMP_RET_KILL_PROCESS` | Kill the entire process (not just the thread) |
| `SECCOMP_RET_KILL_THREAD` | Kill the calling thread (SIGSYS) |
| `SECCOMP_RET_TRAP` | Send SIGSYS to the thread, can be caught |
| `SECCOMP_RET_ERRNO` | Return errno to caller (OR'd with errno value, e.g., `SECCOMP_RET_ERRNO | EPERM`) |
| `SECCOMP_RET_TRACE` | Notify attached ptrace tracer |
| `SECCOMP_RET_LOG` | Allow but log to audit log |
| `SECCOMP_RET_ALLOW` | Allow the syscall |

Priority (lowest value wins when multiple filters loaded): KILL_PROCESS < KILL_THREAD < TRAP < ERRNO < TRACE < LOG < ALLOW.

#### Full Example: Whitelist-Only Syscall Filter

```c
#include <linux/seccomp.h>
#include <linux/filter.h>
#include <linux/audit.h>
#include <sys/prctl.h>
#include <sys/syscall.h>
#include <stddef.h>
#include <stdio.h>
#include <unistd.h>
#include <errno.h>

#if defined(__x86_64__)
#define AUDIT_ARCH_CURRENT AUDIT_ARCH_X86_64
#elif defined(__aarch64__)
#define AUDIT_ARCH_CURRENT AUDIT_ARCH_AARCH64
#endif

static void install_seccomp_filter(void) {
    struct sock_filter filter[] = {
        // Load architecture
        BPF_STMT(BPF_LD | BPF_W | BPF_ABS,
                 offsetof(struct seccomp_data, arch)),
        // Verify architecture (reject wrong arch to prevent syscall confusion)
        BPF_JUMP(BPF_JMP | BPF_JEQ | BPF_K, AUDIT_ARCH_CURRENT, 1, 0),
        BPF_STMT(BPF_RET | BPF_K, SECCOMP_RET_KILL_PROCESS),

        // Load syscall number
        BPF_STMT(BPF_LD | BPF_W | BPF_ABS,
                 offsetof(struct seccomp_data, nr)),

        // Whitelist: read, write, exit, exit_group, brk, mmap, close, fstat
        BPF_JUMP(BPF_JMP | BPF_JEQ | BPF_K, SYS_read,       6, 0),
        BPF_JUMP(BPF_JMP | BPF_JEQ | BPF_K, SYS_write,      5, 0),
        BPF_JUMP(BPF_JMP | BPF_JEQ | BPF_K, SYS_exit,       4, 0),
        BPF_JUMP(BPF_JMP | BPF_JEQ | BPF_K, SYS_exit_group, 3, 0),
        BPF_JUMP(BPF_JMP | BPF_JEQ | BPF_K, SYS_brk,        2, 0),
        BPF_JUMP(BPF_JMP | BPF_JEQ | BPF_K, SYS_close,      1, 0),

        // Default: kill
        BPF_STMT(BPF_RET | BPF_K, SECCOMP_RET_KILL_PROCESS),

        // Allow
        BPF_STMT(BPF_RET | BPF_K, SECCOMP_RET_ALLOW),
    };

    struct sock_fprog prog = {
        .len = sizeof(filter) / sizeof(filter[0]),
        .filter = filter,
    };

    // Required before installing seccomp filter (unless CAP_SYS_ADMIN)
    prctl(PR_SET_NO_NEW_PRIVS, 1, 0, 0, 0);

    if (syscall(SYS_seccomp, SECCOMP_SET_MODE_FILTER, 0, &prog) < 0) {
        perror("seccomp");
        _exit(1);
    }
}

int main(void) {
    install_seccomp_filter();

    // These work:
    write(STDOUT_FILENO, "sandboxed\n", 10);

    // This would kill the process:
    // open("/etc/passwd", O_RDONLY);  // SYS_open not whitelisted

    return 0;
}
```

#### Argument Filtering Example

```c
// Block write() to stdout (fd 1), allow to stderr (fd 2)
struct sock_filter filter[] = {
    BPF_STMT(BPF_LD | BPF_W | BPF_ABS, offsetof(struct seccomp_data, nr)),
    BPF_JUMP(BPF_JMP | BPF_JEQ | BPF_K, SYS_write, 0, 3),

    // Load first argument (fd)
    BPF_STMT(BPF_LD | BPF_W | BPF_ABS, offsetof(struct seccomp_data, args[0])),
    BPF_JUMP(BPF_JMP | BPF_JEQ | BPF_K, STDOUT_FILENO, 0, 1),
    BPF_STMT(BPF_RET | BPF_K, SECCOMP_RET_ERRNO | EPERM),  // block

    BPF_STMT(BPF_RET | BPF_K, SECCOMP_RET_ALLOW),
};
```

### libseccomp — Higher-Level API

Link with `-lseccomp`.

```c
#include <seccomp.h>

// Initialize with default action (kill, allow, errno, etc.)
scmp_filter_ctx ctx = seccomp_init(SCMP_ACT_KILL_PROCESS);
// Or: SCMP_ACT_ALLOW for blacklist mode
// Or: SCMP_ACT_ERRNO(EPERM) to return EPERM for blocked calls

// Add rules
seccomp_rule_add(ctx, SCMP_ACT_ALLOW, SCMP_SYS(read), 0);
seccomp_rule_add(ctx, SCMP_ACT_ALLOW, SCMP_SYS(write), 0);
seccomp_rule_add(ctx, SCMP_ACT_ALLOW, SCMP_SYS(exit), 0);
seccomp_rule_add(ctx, SCMP_ACT_ALLOW, SCMP_SYS(exit_group), 0);
seccomp_rule_add(ctx, SCMP_ACT_ALLOW, SCMP_SYS(brk), 0);
seccomp_rule_add(ctx, SCMP_ACT_ALLOW, SCMP_SYS(close), 0);

// With argument filtering:
// Allow write() only to fd 2 (stderr)
seccomp_rule_add(ctx, SCMP_ACT_ALLOW, SCMP_SYS(write), 1,
                 SCMP_A0(SCMP_CMP_EQ, STDERR_FILENO));

// Load the filter
prctl(PR_SET_NO_NEW_PRIVS, 1, 0, 0, 0);
seccomp_load(ctx);

// Free context (filter remains active)
seccomp_release(ctx);
```

Comparison operators for argument filtering:
- `SCMP_CMP_EQ` — equal
- `SCMP_CMP_NE` — not equal
- `SCMP_CMP_LT` — less than
- `SCMP_CMP_LE` — less than or equal
- `SCMP_CMP_GT` — greater than
- `SCMP_CMP_GE` — greater than or equal
- `SCMP_CMP_MASKED_EQ` — `(arg & mask) == value`

---

## cgroups v2

### Filesystem Layout

```
/sys/fs/cgroup/                    # root cgroup
/sys/fs/cgroup/cgroup.controllers  # available controllers
/sys/fs/cgroup/cgroup.subtree_control  # enabled controllers for children
/sys/fs/cgroup/mygroup/            # child cgroup
```

### Controllers

| Controller | Controls |
|-----------|----------|
| `cpu` | CPU bandwidth (cpu.max), weight (cpu.weight) |
| `memory` | Memory limit (memory.max), swap (memory.swap.max), current usage (memory.current) |
| `io` | Block I/O bandwidth (io.max), weight (io.weight) |
| `pids` | Max number of processes (pids.max) |
| `cpuset` | CPU and memory node affinity |
| `rdma` | RDMA resources |

### Creating and Configuring a cgroup

```c
#include <stdio.h>
#include <fcntl.h>
#include <unistd.h>
#include <sys/stat.h>

void setup_cgroup(pid_t pid) {
    // Enable controllers for children
    int fd = open("/sys/fs/cgroup/cgroup.subtree_control", O_WRONLY);
    write(fd, "+memory +pids +cpu", 18);
    close(fd);

    // Create child cgroup
    mkdir("/sys/fs/cgroup/sandbox", 0755);

    // Set memory limit (100MB)
    fd = open("/sys/fs/cgroup/sandbox/memory.max", O_WRONLY);
    write(fd, "104857600", 9);
    close(fd);

    // Set max processes
    fd = open("/sys/fs/cgroup/sandbox/pids.max", O_WRONLY);
    write(fd, "64", 2);
    close(fd);

    // Set CPU limit (50% of one core)
    // Format: "quota period" in microseconds
    fd = open("/sys/fs/cgroup/sandbox/cpu.max", O_WRONLY);
    write(fd, "50000 100000", 12);
    close(fd);

    // Move process into the cgroup
    fd = open("/sys/fs/cgroup/sandbox/cgroup.procs", O_WRONLY);
    dprintf(fd, "%d", pid);
    close(fd);
}
```

### Reading cgroup Status

```c
// Current memory usage
// Read /sys/fs/cgroup/sandbox/memory.current

// Number of processes
// Read /sys/fs/cgroup/sandbox/pids.current

// OOM events
// Read /sys/fs/cgroup/sandbox/memory.events
// Contains: low, high, max, oom, oom_kill, oom_group_kill counts
```

---

## Chroot Escapes — Classic Techniques

### Escape via Second chroot (requires CAP_SYS_CHROOT)

```c
// Inside a chroot jail, if you have CAP_SYS_CHROOT:
mkdir("x", 0755);
chroot("x");
// cwd is now outside the new chroot (still inside old one's filesystem)
// Walk up with relative paths
for (int i = 0; i < 100; i++)
    chdir("..");
chroot(".");
// Now at real root
execl("/bin/sh", "sh", NULL);
```

### Escape via Open File Descriptor

```c
// If you had an fd open to a directory outside the chroot before entering:
int fd = open("/", O_RDONLY | O_DIRECTORY);  // before chroot
// ... chroot happens ...
fchdir(fd);
for (int i = 0; i < 100; i++)
    chdir("..");
chroot(".");
```

### Escape via /proc

```c
// If /proc is mounted inside the chroot:
chdir("/proc/1/root");   // PID 1 is outside the chroot
// Or access /proc/1/cwd, /proc/1/fd/*, etc.
```

### Escape via mount

```c
// If you have CAP_SYS_ADMIN:
mkdir("/tmp/escape", 0755);
mount("/dev/sda1", "/tmp/escape", "ext4", 0, NULL);
chroot("/tmp/escape");
```

---

## Landlock LSM — Unprivileged File Access Control

Available since Linux 5.13. Allows unprivileged processes to restrict their own filesystem access.

```c
#include <linux/landlock.h>
#include <sys/syscall.h>
#include <sys/prctl.h>

// Step 1: Create a ruleset with handled access types
struct landlock_ruleset_attr ruleset_attr = {
    .handled_access_fs =
        LANDLOCK_ACCESS_FS_READ_FILE |
        LANDLOCK_ACCESS_FS_WRITE_FILE |
        LANDLOCK_ACCESS_FS_EXECUTE |
        LANDLOCK_ACCESS_FS_READ_DIR |
        LANDLOCK_ACCESS_FS_MAKE_REG,
};

int ruleset_fd = syscall(SYS_landlock_create_ruleset,
    &ruleset_attr, sizeof(ruleset_attr), 0);

// Step 2: Add rules — allow read-only access to /usr
struct landlock_path_beneath_attr path_beneath = {
    .allowed_access = LANDLOCK_ACCESS_FS_READ_FILE |
                      LANDLOCK_ACCESS_FS_READ_DIR |
                      LANDLOCK_ACCESS_FS_EXECUTE,
    .parent_fd = open("/usr", O_PATH | O_CLOEXEC),
};
syscall(SYS_landlock_add_rule, ruleset_fd,
    LANDLOCK_RULE_PATH_BENEATH, &path_beneath, 0);
close(path_beneath.parent_fd);

// Allow read-write to /tmp
struct landlock_path_beneath_attr tmp_rule = {
    .allowed_access = LANDLOCK_ACCESS_FS_READ_FILE |
                      LANDLOCK_ACCESS_FS_WRITE_FILE |
                      LANDLOCK_ACCESS_FS_READ_DIR |
                      LANDLOCK_ACCESS_FS_MAKE_REG,
    .parent_fd = open("/tmp", O_PATH | O_CLOEXEC),
};
syscall(SYS_landlock_add_rule, ruleset_fd,
    LANDLOCK_RULE_PATH_BENEATH, &tmp_rule, 0);
close(tmp_rule.parent_fd);

// Step 3: Enforce
prctl(PR_SET_NO_NEW_PRIVS, 1, 0, 0, 0);
syscall(SYS_landlock_restrict_self, ruleset_fd, 0);
close(ruleset_fd);

// Now: can read /usr/*, read-write /tmp/*, everything else denied
// open("/etc/passwd", O_RDONLY) -> EACCES
```

Landlock access rights:

| Access Right | Meaning |
|-------------|---------|
| `LANDLOCK_ACCESS_FS_EXECUTE` | Execute a file |
| `LANDLOCK_ACCESS_FS_WRITE_FILE` | Write to a file |
| `LANDLOCK_ACCESS_FS_READ_FILE` | Read a file |
| `LANDLOCK_ACCESS_FS_READ_DIR` | Read directory contents |
| `LANDLOCK_ACCESS_FS_REMOVE_DIR` | Remove empty directory |
| `LANDLOCK_ACCESS_FS_REMOVE_FILE` | Remove file |
| `LANDLOCK_ACCESS_FS_MAKE_CHAR` | Create character device |
| `LANDLOCK_ACCESS_FS_MAKE_DIR` | Create directory |
| `LANDLOCK_ACCESS_FS_MAKE_REG` | Create regular file |
| `LANDLOCK_ACCESS_FS_MAKE_SOCK` | Create Unix socket |
| `LANDLOCK_ACCESS_FS_MAKE_FIFO` | Create named pipe |
| `LANDLOCK_ACCESS_FS_MAKE_BLOCK` | Create block device |
| `LANDLOCK_ACCESS_FS_MAKE_SYM` | Create symlink |
| `LANDLOCK_ACCESS_FS_REFER` | Rename/link across directories (ABI v2) |
| `LANDLOCK_ACCESS_FS_TRUNCATE` | Truncate files (ABI v3) |
