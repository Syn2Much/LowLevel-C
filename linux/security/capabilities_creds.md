# Linux Capabilities and Credentials — C Reference

## UIDs and GIDs

### Reading Current IDs

```c
#include <unistd.h>
#include <sys/types.h>

uid_t getuid(void);   // real UID — who you actually are
uid_t geteuid(void);  // effective UID — what the kernel checks for permission
gid_t getgid(void);   // real GID
gid_t getegid(void);  // effective GID
```

### Setting UIDs

```c
int setuid(uid_t uid);
// If euid == 0: sets real, effective, and saved UID to uid
// If euid != 0: sets effective UID to uid, only if uid == real UID or uid == saved UID
// Returns 0 on success, -1 on error

int seteuid(uid_t euid);
// Sets effective UID only
// Non-root: euid must be real UID or saved UID
// Root: can set to any value

int setreuid(uid_t ruid, uid_t euid);
// Sets real and effective UID
// Pass -1 to leave one unchanged
// If real UID is set (or effective UID is set to value != previous real UID),
// saved UID is set to new effective UID

int setresuid(uid_t ruid, uid_t euid, uid_t suid);
// Sets real, effective, and saved UID independently
// Pass -1 for any to leave unchanged
// Non-root: each value must be one of current {real, effective, saved}
// Root: arbitrary values
// Linux-specific (not POSIX)
```

### Getting All Three UIDs

```c
#define _GNU_SOURCE
#include <unistd.h>

int getresuid(uid_t *ruid, uid_t *euid, uid_t *suid);
int getresgid(gid_t *rgid, gid_t *egid, gid_t *sgid);
// Returns 0 on success
// Linux-specific
```

Example — dump all credential IDs:

```c
uid_t ruid, euid, suid;
gid_t rgid, egid, sgid;
getresuid(&ruid, &euid, &suid);
getresgid(&rgid, &egid, &sgid);
printf("uid: real=%d eff=%d saved=%d\n", ruid, euid, suid);
printf("gid: real=%d eff=%d saved=%d\n", rgid, egid, sgid);
```

### Setting GIDs

```c
int setgid(gid_t gid);
int setegid(gid_t egid);
int setregid(gid_t rgid, gid_t egid);
int setresgid(gid_t rgid, gid_t egid, gid_t sgid);
// Same semantics as UID equivalents
```

### Privilege Drop Pattern

```c
// Permanent drop — cannot regain privileges
void drop_privs(uid_t target_uid, gid_t target_gid) {
    if (setgroups(0, NULL) < 0) _exit(1);        // clear supplementary groups
    if (setresgid(target_gid, target_gid, target_gid) < 0) _exit(1);
    if (setresuid(target_uid, target_uid, target_uid) < 0) _exit(1);

    // Verify the drop stuck
    uid_t r, e, s;
    getresuid(&r, &e, &s);
    if (r != target_uid || e != target_uid || s != target_uid) _exit(1);
}

// Temporary drop — can re-escalate
void temp_drop(uid_t target_uid) {
    // Saves real root UID in saved-set-uid
    if (seteuid(target_uid) < 0) _exit(1);
}

void regain_privs(void) {
    if (seteuid(0) < 0) _exit(1);  // pulls from saved UID
}
```

---

## Supplementary Groups

```c
#include <grp.h>
#include <unistd.h>

int getgroups(int size, gid_t list[]);
// Returns number of supplementary group IDs
// If size == 0, returns the count without filling list
// list does NOT include the effective GID

int setgroups(size_t size, const gid_t *list);
// Requires CAP_SETGID
// size == 0 clears all supplementary groups

int initgroups(const char *user, gid_t group);
// Reads /etc/group, sets supplementary groups for user
// Also includes group as additional group
// Requires CAP_SETGID
```

Example — enumerate supplementary groups:

```c
int n = getgroups(0, NULL);
gid_t *groups = malloc(n * sizeof(gid_t));
getgroups(n, groups);
for (int i = 0; i < n; i++)
    printf("supplementary gid: %d\n", groups[i]);
free(groups);
```

---

## Linux Capabilities System

### Capability Sets

Every thread has five capability sets, each a bitmask:

| Set | Purpose |
|-----|---------|
| **Permitted (P)** | Upper bound of caps the thread can have. Can drop caps from here but never add (unless you have CAP_SETPCAP). |
| **Effective (E)** | Actually checked by kernel for permission. Must be subset of permitted. |
| **Inheritable (I)** | Caps preserved across execve (intersected with file inheritable set). |
| **Ambient (A)** | Caps automatically added to permitted and effective on execve of a non-SUID binary. Must be subset of both permitted and inheritable. |
| **Bounding (B)** | Limits which caps can ever enter permitted set via execve of a file-cap binary. Can only drop bits, never add. |

### Capability Transformation on execve

When a process calls `execve()`:

```
New Permitted   = (Old Inheritable & File Inheritable) | (File Permitted & Old Bounding) | Old Ambient
New Effective   = File Effective ? New Permitted : Old Ambient
New Inheritable = Old Inheritable
New Ambient     = (File is SUID/SGID or has file caps) ? 0 : Old Ambient
```

If `PR_SET_NO_NEW_PRIVS` is set, the new permitted set is further intersected with the old permitted set.

### All Linux Capabilities

| Capability | Value | What it grants |
|-----------|-------|----------------|
| `CAP_CHOWN` | 0 | Change file owner/group arbitrarily (bypass chown restrictions) |
| `CAP_DAC_OVERRIDE` | 1 | Bypass file read/write/execute permission checks. The big one for file access. |
| `CAP_DAC_READ_SEARCH` | 2 | Bypass read permission on files, bypass execute (search) permission on directories. Useful for reading any file without full DAC_OVERRIDE. |
| `CAP_FOWNER` | 3 | Bypass permission checks that normally require process fsuid == file uid. Covers chmod, utime, etc. |
| `CAP_FSETID` | 4 | Don't clear SUID/SGID bits on file modification. Allow setting SGID on file whose GID doesn't match. |
| `CAP_KILL` | 5 | Send signals to any process (bypass permission checks). Doesn't cover SIGCONT to same-session processes. |
| `CAP_SETGID` | 6 | Arbitrary manipulation of GIDs: setgid, setegid, setresgid, setgroups, supplementary groups. |
| `CAP_SETUID` | 7 | Arbitrary manipulation of UIDs: setuid, seteuid, setresuid, and forged UIDs in Unix socket credentials. |
| `CAP_SETPCAP` | 8 | Modify capability sets — add any cap from bounding set to inheritable set. Drop caps from bounding set. |
| `CAP_LINUX_IMMUTABLE` | 9 | Set FS_APPEND_FL and FS_IMMUTABLE_FL inode flags (chattr +a, +i). |
| `CAP_NET_BIND_SERVICE` | 10 | Bind to privileged ports (< 1024). |
| `CAP_NET_BROADCAST` | 11 | Allow socket broadcasts and listening to multicasts. Rarely checked in modern kernels. |
| `CAP_NET_ADMIN` | 12 | Network administration: interface config, routing tables, firewall rules (iptables/nftables), sniffing promiscuous mode, network namespace config, modify socket options. |
| `CAP_NET_RAW` | 13 | Raw sockets (SOCK_RAW), packet sockets (AF_PACKET). Required for ping, raw network access. |
| `CAP_IPC_LOCK` | 14 | mlock, mlockall, mmap with MAP_LOCKED. Lock memory pages to prevent swapping. Also SHM_HUGETLB. |
| `CAP_IPC_OWNER` | 15 | Bypass permission checks for SysV IPC operations. |
| `CAP_SYS_MODULE` | 16 | Load/unload kernel modules (init_module, delete_module). Kernel code execution. |
| `CAP_SYS_RAWIO` | 17 | Raw I/O: iopl, ioperm, /dev/mem, /dev/kmem access. Direct hardware access. |
| `CAP_SYS_CHROOT` | 18 | chroot(). Note: chroot is NOT a security boundary without additional measures. |
| `CAP_SYS_PTRACE` | 19 | ptrace any process. Read /proc/[pid]/mem of any process. Bypass /proc/sys/kernel/yama/ptrace_scope restrictions. Process injection. |
| `CAP_SYS_PACCT` | 20 | Configure process accounting (acct()). |
| `CAP_SYS_ADMIN` | 21 | Kitchen sink: mount/umount, swapon/swapoff, sethostname, setdomainname, quotactl, bpf(), perf_event_open, various ioctl, keyctl, many more. If a cap isn't defined for it, it's often SYS_ADMIN. |
| `CAP_SYS_BOOT` | 22 | reboot() and kexec_load(). |
| `CAP_SYS_NICE` | 23 | Set negative nice values, real-time scheduling policies, CPU affinity of any process, I/O scheduling class. |
| `CAP_SYS_RESOURCE` | 24 | Override resource limits: raise rlimits, override disk quota, ext2/3/4 reserved space, msg queue limits. |
| `CAP_SYS_TIME` | 25 | Set system clock (settimeofday, adjtimex). |
| `CAP_SYS_TTY_CONFIG` | 26 | vhangup(), privileged ioctl on virtual terminals. |
| `CAP_MKNOD` | 27 | Create special files with mknod(). Block/char devices. |
| `CAP_LEASE` | 28 | Set file leases (fcntl F_SETLEASE) on arbitrary files. |
| `CAP_AUDIT_WRITE` | 29 | Write to the kernel audit log. |
| `CAP_AUDIT_CONTROL` | 30 | Configure audit subsystem: rules, enable/disable, backlog limit. |
| `CAP_SETFCAP` | 31 | Set file capabilities (setxattr on security.capability). |
| `CAP_MAC_OVERRIDE` | 32 | Override MAC (SELinux/AppArmor/Smack) policy. |
| `CAP_MAC_ADMIN` | 33 | Administer MAC configuration/policy. |
| `CAP_SYSLOG` | 34 | syslog(2) — read kernel message buffer, control klogd, console_loglevel. |
| `CAP_WAKE_ALARM` | 35 | Set CLOCK_REALTIME_ALARM and CLOCK_BOOTTIME_ALARM timers. |
| `CAP_BLOCK_SUSPEND` | 36 | Prevent system suspend via epoll EPOLLWAKEUP. |
| `CAP_AUDIT_READ` | 37 | Read audit log via multicast netlink socket. |
| `CAP_PERFMON` | 38 | perf_event_open(), /sys/kernel/debug/tracing. Split from SYS_ADMIN in 5.8. |
| `CAP_BPF` | 39 | bpf() syscall for privileged BPF operations. Split from SYS_ADMIN in 5.8. |
| `CAP_CHECKPOINT_RESTORE` | 40 | CRIU checkpoint/restore operations. Split from SYS_ADMIN in 5.9. |

### Interesting Combinations for Security Tools

- **CAP_NET_RAW + CAP_NET_ADMIN** — full network access, sniffing, injection
- **CAP_SYS_PTRACE** — process injection, memory reading, debugging any process
- **CAP_SYS_MODULE** — kernel code execution via module loading
- **CAP_DAC_OVERRIDE + CAP_DAC_READ_SEARCH** — read/write any file
- **CAP_SETUID + CAP_SETGID** — become any user
- **CAP_SYS_ADMIN** — so broad it's nearly equivalent to root for many operations

---

## capget/capset Syscalls (Raw)

```c
#include <linux/capability.h>
#include <sys/syscall.h>
#include <unistd.h>

struct __user_cap_header_struct {
    __u32 version;           // _LINUX_CAPABILITY_VERSION_3 = 0x20080522
    int pid;                 // 0 = current process
};

struct __user_cap_data_struct {
    __u32 effective;
    __u32 permitted;
    __u32 inheritable;
};

// caps are 64-bit, split across two __user_cap_data_struct elements
// data[0] = caps 0-31, data[1] = caps 32-63
```

Example — read capabilities directly:

```c
struct __user_cap_header_struct hdr = {
    .version = _LINUX_CAPABILITY_VERSION_3,
    .pid = 0
};
struct __user_cap_data_struct data[2];

syscall(SYS_capget, &hdr, data);
printf("effective lo: %08x hi: %08x\n", data[0].effective, data[1].effective);
printf("permitted lo: %08x hi: %08x\n", data[0].permitted, data[1].permitted);
```

Example — set capabilities directly:

```c
struct __user_cap_header_struct hdr = {
    .version = _LINUX_CAPABILITY_VERSION_3,
    .pid = 0
};
struct __user_cap_data_struct data[2];

// Read current first
syscall(SYS_capget, &hdr, data);

// Add CAP_NET_RAW (13) to effective
data[0].effective |= (1 << CAP_NET_RAW);

syscall(SYS_capset, &hdr, data);
```

---

## libcap — High-Level API

Link with `-lcap`.

```c
#include <sys/capability.h>

// Get current process capabilities
cap_t cap_get_proc(void);

// Get capabilities of another process
cap_t cap_get_pid(pid_t pid);

// Modify a cap set
int cap_set_flag(cap_t cap_p, cap_flag_t flag, int ncap,
                 const cap_value_t *caps, cap_flag_value_t value);
// flag: CAP_EFFECTIVE, CAP_PERMITTED, CAP_INHERITABLE
// value: CAP_SET or CAP_CLEAR

// Apply modified caps to current process
int cap_set_proc(cap_t cap_p);

// Free cap_t object
int cap_free(void *obj_d);

// Convert to/from text
char *cap_to_text(cap_t caps, ssize_t *length_p);
cap_t cap_from_text(const char *buf_p);
```

Example — grant yourself CAP_NET_RAW:

```c
cap_t caps = cap_get_proc();
cap_value_t cap_list[] = { CAP_NET_RAW };

cap_set_flag(caps, CAP_EFFECTIVE, 1, cap_list, CAP_SET);
cap_set_flag(caps, CAP_PERMITTED, 1, cap_list, CAP_SET);

if (cap_set_proc(caps) < 0) {
    perror("cap_set_proc");
}
cap_free(caps);
```

Example — dump capabilities as text:

```c
cap_t caps = cap_get_proc();
char *text = cap_to_text(caps, NULL);
printf("caps: %s\n", text);   // e.g., "= cap_net_raw+ep"
cap_free(text);
cap_free(caps);
```

---

## File Capabilities

### Shell Commands

```bash
# Set file capabilities
sudo setcap cap_net_raw,cap_net_admin+ep /path/to/binary

# Read file capabilities
getcap /path/to/binary

# Remove file capabilities
sudo setcap -r /path/to/binary

# Find all binaries with file caps
getcap -r / 2>/dev/null
```

### Programmatic — libcap

```c
#include <sys/capability.h>

// Read file capabilities
cap_t cap_get_file(const char *path_p);

// Set file capabilities (requires CAP_SETFCAP)
int cap_set_file(const char *path_p, cap_t cap_p);
```

Example:

```c
cap_t filecaps = cap_from_text("cap_net_raw+ep");
if (cap_set_file("/usr/local/bin/mytool", filecaps) < 0) {
    perror("cap_set_file");
}
cap_free(filecaps);
```

### File Capability Format on Disk

Stored as `security.capability` extended attribute. Three versions:

- **v1** (deprecated): 32-bit caps
- **v2**: 64-bit caps, no rootid
- **v3**: 64-bit caps + rootid (for user namespace mapping)

---

## prctl Capability Operations

```c
#include <sys/prctl.h>

// Prevent any execve'd child from gaining privileges
// Once set, cannot be unset. Inherited by children.
// Affects SUID, file capabilities, etc.
prctl(PR_SET_NO_NEW_PRIVS, 1, 0, 0, 0);

// Drop a capability from the bounding set
// Requires CAP_SETPCAP in effective set
prctl(PR_CAPBSET_DROP, CAP_SYS_ADMIN, 0, 0, 0);

// Read whether a cap is in bounding set
int in_bounding = prctl(PR_CAPBSET_READ, CAP_NET_RAW, 0, 0, 0);
// Returns 1 if present, 0 if not, -1 on error

// Raise ambient capability (must be in both permitted and inheritable first)
prctl(PR_CAP_AMBIENT, PR_CAP_AMBIENT_RAISE, CAP_NET_RAW, 0, 0);

// Lower ambient capability
prctl(PR_CAP_AMBIENT, PR_CAP_AMBIENT_LOWER, CAP_NET_RAW, 0, 0);

// Check if ambient cap is set
prctl(PR_CAP_AMBIENT, PR_CAP_AMBIENT_IS_SET, CAP_NET_RAW, 0, 0);

// Clear all ambient capabilities
prctl(PR_CAP_AMBIENT, PR_CAP_AMBIENT_CLEAR_ALL, 0, 0, 0);
```

---

## Ambient Capabilities

Allow non-root processes to retain capabilities across execve without SUID or file capabilities. Added in Linux 4.3.

Requirements for raising an ambient cap:
1. Cap must be in both **permitted** and **inheritable** sets
2. `PR_SET_NO_NEW_PRIVS` does not need to be set (but caps are still subject to it)
3. Ambient caps are cleared if the effective UID changes (SUID exec) or if file caps are present

Example — run a child with CAP_NET_RAW without SUID:

```c
#include <sys/prctl.h>
#include <sys/capability.h>
#include <unistd.h>

void exec_with_cap_net_raw(const char *path, char *const argv[]) {
    cap_t caps = cap_get_proc();
    cap_value_t cap_list[] = { CAP_NET_RAW };

    // Ensure cap is in permitted and inheritable
    cap_set_flag(caps, CAP_PERMITTED, 1, cap_list, CAP_SET);
    cap_set_flag(caps, CAP_INHERITABLE, 1, cap_list, CAP_SET);
    cap_set_proc(caps);
    cap_free(caps);

    // Raise the ambient cap
    prctl(PR_CAP_AMBIENT, PR_CAP_AMBIENT_RAISE, CAP_NET_RAW, 0, 0);

    // Now exec — child will have CAP_NET_RAW in permitted and effective
    execv(path, argv);
}
```

---

## Reading Capabilities from /proc

`/proc/[pid]/status` contains capability bitmasks as hex:

```
CapInh: 0000000000000000    # Inheritable
CapPrm: 000001ffffffffff    # Permitted
CapEff: 000001ffffffffff    # Effective
CapBnd: 000001ffffffffff    # Bounding
CapAmb: 0000000000000000    # Ambient
```

### Decoding the Hex Bitmask

Each bit position corresponds to a capability number. Bit 0 = CAP_CHOWN (0), bit 13 = CAP_NET_RAW (13), etc.

```c
#include <stdio.h>
#include <stdint.h>
#include <stdlib.h>

static const char *cap_names[] = {
    "CAP_CHOWN", "CAP_DAC_OVERRIDE", "CAP_DAC_READ_SEARCH",
    "CAP_FOWNER", "CAP_FSETID", "CAP_KILL", "CAP_SETGID",
    "CAP_SETUID", "CAP_SETPCAP", "CAP_LINUX_IMMUTABLE",
    "CAP_NET_BIND_SERVICE", "CAP_NET_BROADCAST", "CAP_NET_ADMIN",
    "CAP_NET_RAW", "CAP_IPC_LOCK", "CAP_IPC_OWNER",
    "CAP_SYS_MODULE", "CAP_SYS_RAWIO", "CAP_SYS_CHROOT",
    "CAP_SYS_PTRACE", "CAP_SYS_PACCT", "CAP_SYS_ADMIN",
    "CAP_SYS_BOOT", "CAP_SYS_NICE", "CAP_SYS_RESOURCE",
    "CAP_SYS_TIME", "CAP_SYS_TTY_CONFIG", "CAP_MKNOD",
    "CAP_LEASE", "CAP_AUDIT_WRITE", "CAP_AUDIT_CONTROL",
    "CAP_SETFCAP", "CAP_MAC_OVERRIDE", "CAP_MAC_ADMIN",
    "CAP_SYSLOG", "CAP_WAKE_ALARM", "CAP_BLOCK_SUSPEND",
    "CAP_AUDIT_READ", "CAP_PERFMON", "CAP_BPF",
    "CAP_CHECKPOINT_RESTORE"
};

void decode_cap_hex(const char *hex_str) {
    uint64_t caps = strtoull(hex_str, NULL, 16);
    for (int i = 0; i <= 40; i++) {
        if (caps & (1ULL << i)) {
            printf("  %s (%d)\n", cap_names[i], i);
        }
    }
}

// Parse from /proc/[pid]/status
void read_proc_caps(pid_t pid) {
    char path[64];
    snprintf(path, sizeof(path), "/proc/%d/status", pid);
    FILE *f = fopen(path, "r");
    if (!f) return;

    char line[256];
    while (fgets(line, sizeof(line), f)) {
        if (strncmp(line, "Cap", 3) == 0) {
            printf("%s", line);
        }
    }
    fclose(f);
}
```

Quick shell decode:

```bash
# Decode CapEff from proc
capsh --decode=000001ffffffffff

# Or manually:
python3 -c "
caps = 0x000001ffffffffff
for i in range(41):
    if caps & (1 << i):
        print(f'  bit {i}')
"
```

---

## Credential Passing over Unix Sockets

### SO_PASSCRED and struct ucred

Allows receiving the credentials (PID, UID, GID) of the peer on a Unix domain socket. The kernel fills in the values, so they cannot be spoofed (unless the sender has CAP_SETUID/CAP_SETGID for UID/GID forging).

```c
#include <sys/socket.h>
#include <sys/un.h>

// struct ucred — kernel-verified peer credentials
struct ucred {
    pid_t pid;  // sender's PID
    uid_t uid;  // sender's effective UID
    gid_t gid;  // sender's effective GID
};
```

### Receiving Credentials

```c
// Enable credential receiving on the socket
int enable = 1;
setsockopt(sock_fd, SOL_SOCKET, SO_PASSCRED, &enable, sizeof(enable));

// Receive a message with credentials as ancillary data
struct msghdr msg = {0};
struct iovec iov;
char buf[256];
char cmsgbuf[CMSG_SPACE(sizeof(struct ucred))];

iov.iov_base = buf;
iov.iov_len = sizeof(buf);
msg.msg_iov = &iov;
msg.msg_iovlen = 1;
msg.msg_control = cmsgbuf;
msg.msg_controllen = sizeof(cmsgbuf);

ssize_t n = recvmsg(sock_fd, &msg, 0);

// Extract credentials from ancillary data
struct cmsghdr *cmsg = CMSG_FIRSTHDR(&msg);
if (cmsg && cmsg->cmsg_level == SOL_SOCKET &&
    cmsg->cmsg_type == SCM_CREDENTIALS) {
    struct ucred *cred = (struct ucred *)CMSG_DATA(cmsg);
    printf("pid=%d uid=%d gid=%d\n", cred->pid, cred->uid, cred->gid);
}
```

### Sending Credentials

```c
// Sender must also have SO_PASSCRED enabled (or send explicit SCM_CREDENTIALS)
struct ucred cred;
cred.pid = getpid();
cred.uid = getuid();
cred.gid = getgid();

struct msghdr msg = {0};
struct iovec iov;
char buf[] = "hello";
char cmsgbuf[CMSG_SPACE(sizeof(struct ucred))];

iov.iov_base = buf;
iov.iov_len = sizeof(buf);
msg.msg_iov = &iov;
msg.msg_iovlen = 1;
msg.msg_control = cmsgbuf;
msg.msg_controllen = sizeof(cmsgbuf);

struct cmsghdr *cmsg = CMSG_FIRSTHDR(&msg);
cmsg->cmsg_level = SOL_SOCKET;
cmsg->cmsg_type = SCM_CREDENTIALS;
cmsg->cmsg_len = CMSG_LEN(sizeof(struct ucred));
memcpy(CMSG_DATA(cmsg), &cred, sizeof(cred));

sendmsg(sock_fd, &msg, 0);
```

### SO_PEERCRED — Simpler Alternative for Stream Sockets

```c
// For connected stream sockets (SOCK_STREAM), get peer creds without ancillary data
struct ucred peer;
socklen_t len = sizeof(peer);
getsockopt(sock_fd, SOL_SOCKET, SO_PEERCRED, &peer, &len);
printf("peer: pid=%d uid=%d gid=%d\n", peer.pid, peer.uid, peer.gid);
// Returns credentials at time of connect(), not current values
```

### Security Implications

- `SO_PEERCRED` returns creds at connect time — if the process drops privs after connecting, you see the old creds
- `SCM_CREDENTIALS` returns creds at sendmsg time — more current
- Kernel verifies the PID, UID, GID in SCM_CREDENTIALS — a process can only send its own values unless it has CAP_SETUID/CAP_SETGID (for UID/GID) or CAP_SYS_ADMIN (for PID)
- Credential passing is essential for D-Bus, systemd socket activation, and privilege separation daemons
