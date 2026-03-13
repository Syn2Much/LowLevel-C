# Types, Headers, and Compilation — Linux Systems C Reference

## POSIX Types

All from `<sys/types.h>` unless noted. Actual widths are arch-dependent — never assume.

| Type | Purpose | Typical x86_64 | Header (if not sys/types.h) |
|------|---------|----------------|----------------------------|
| `pid_t` | Process/thread IDs | `int` (32-bit signed) | |
| `uid_t` | User ID | `unsigned int` | |
| `gid_t` | Group ID | `unsigned int` | |
| `off_t` | File offsets/sizes | `long` (64-bit with `_FILE_OFFSET_BITS=64`) | |
| `ssize_t` | Signed size (return from read/write) | `long` | |
| `size_t` | Unsigned size (malloc, strlen, etc.) | `unsigned long` | `<stddef.h>` |
| `mode_t` | File permission bits | `unsigned int` | `<sys/stat.h>` |
| `dev_t` | Device numbers (major/minor) | `unsigned long` | |
| `ino_t` | Inode numbers | `unsigned long` | |
| `nlink_t` | Hard link count | `unsigned long` | |
| `time_t` | Seconds since epoch | `long` (64-bit on x86_64) | `<time.h>` |
| `clockid_t` | Clock identifier (CLOCK_REALTIME, etc.) | `int` | `<time.h>` |
| `socklen_t` | Socket address length | `unsigned int` | `<sys/socket.h>` |
| `sa_family_t` | Socket address family | `unsigned short` | `<sys/socket.h>` |
| `in_addr_t` | IPv4 address (network byte order) | `uint32_t` | `<netinet/in.h>` |
| `in_port_t` | Port number (network byte order) | `uint16_t` | `<netinet/in.h>` |

### Gotchas

- `off_t` is 32-bit on 32-bit systems unless you define `_FILE_OFFSET_BITS=64` or use `_GNU_SOURCE`. Always define it for large file support.
- `time_t` is 32-bit on older 32-bit glibc (Y2038 problem). Musl uses 64-bit `time_t` on all arches since 1.2.0.
- `size_t` vs `ssize_t`: `read()` returns `ssize_t` — max return value is `SSIZE_MAX`, not `SIZE_MAX`. A single read can't return more than `SSIZE_MAX` bytes even if buffer is larger.
- `pid_t` can be negative in return values (`fork()` returns -1 on error, `waitpid()` uses -1 for "any child").
- `dev_t` encoding differs between kernel and userspace. Use `makedev()`, `major()`, `minor()` macros from `<sys/sysmacros.h>` (not `<sys/types.h>` on modern glibc).

```c
#define _FILE_OFFSET_BITS 64  // before any includes
#include <sys/types.h>

// or just use _GNU_SOURCE which implies large file support
#define _GNU_SOURCE
```

---

## Fixed-Width Integer Types

From `<stdint.h>` (C99+). Use these for wire protocols, binary formats, and anything where width matters.

### Exact-width

```c
int8_t    /  uint8_t     //  8-bit, guaranteed
int16_t   /  uint16_t    // 16-bit, guaranteed
int32_t   /  uint32_t    // 32-bit, guaranteed
int64_t   /  uint64_t    // 64-bit, guaranteed
```

### Pointer-width

```c
intptr_t   // signed integer that can hold a void*
uintptr_t  // unsigned integer that can hold a void*
```

On x86_64: both are 64-bit. On 32-bit: both are 32-bit.

### Limits

```c
INT8_MIN   / INT8_MAX    // -128 / 127
UINT8_MAX                // 255
INT16_MIN  / INT16_MAX   // -32768 / 32767
UINT16_MAX               // 65535
INT32_MIN  / INT32_MAX   // -2147483648 / 2147483647
UINT32_MAX               // 4294967295
INT64_MIN  / INT64_MAX   // -9223372036854775808 / 9223372036854775807
UINT64_MAX               // 18446744073709551615
SIZE_MAX                 // max value of size_t
SSIZE_MAX                // max value of ssize_t
```

### Format specifiers (from `<inttypes.h>`)

```c
#include <inttypes.h>

uint64_t val = 0xdeadbeef;
printf("%" PRIu64 "\n", val);   // decimal
printf("%" PRIx64 "\n", val);   // hex
printf("%" PRIX64 "\n", val);   // hex uppercase

int32_t sval = -42;
printf("%" PRId32 "\n", sval);

// pointer-width
printf("%" PRIxPTR "\n", (uintptr_t)some_ptr);
```

### Gotchas

- `char` signedness is implementation-defined. Use `uint8_t` for byte buffers, `int8_t` when you need signed.
- Printing `size_t`: use `%zu`. Printing `ssize_t`: use `%zd`. Printing `off_t`: use `%jd` with cast to `intmax_t`, or `%lld` with cast to `long long`.
- `intptr_t`/`uintptr_t` are optional per the standard but exist on all Linux targets.
- Byte order: fixed-width types are in host byte order. Use `htons`/`htonl`/`ntohs`/`ntohl` or manual shifts for network/wire formats.

```c
// portable byte swap
static inline uint16_t bswap16(uint16_t x) { return (x >> 8) | (x << 8); }
static inline uint32_t bswap32(uint32_t x) {
    return ((x >> 24) & 0xff) | ((x >> 8) & 0xff00) |
           ((x << 8) & 0xff0000) | ((x << 24) & 0xff000000u);
}
```

---

## Key Headers Reference

### Core System

| Header | Provides |
|--------|----------|
| `<unistd.h>` | `read`, `write`, `close`, `fork`, `exec*`, `pipe`, `dup2`, `getpid`, `getuid`, `chdir`, `chroot`, `sethostname`, `sysconf`, `access`, `lseek`, `ftruncate`, `unlink`, `rmdir`, `symlink`, `readlink`, `sleep`, `usleep`, STDIN_FILENO/STDOUT_FILENO/STDERR_FILENO |
| `<fcntl.h>` | `open`, `openat`, `fcntl`, O_RDONLY, O_WRONLY, O_RDWR, O_CREAT, O_TRUNC, O_APPEND, O_NONBLOCK, O_CLOEXEC, O_DIRECTORY, O_NOFOLLOW, O_TMPFILE, F_GETFL, F_SETFL, F_GETFD, F_SETFD, F_DUPFD_CLOEXEC, AT_FDCWD, AT_SYMLINK_NOFOLLOW |
| `<sys/types.h>` | POSIX type definitions (pid_t, uid_t, etc.) |
| `<sys/stat.h>` | `stat`, `fstat`, `lstat`, `fstatat`, `chmod`, `mkdir`, `mkfifo`, `mknod`, struct stat, S_ISREG, S_ISDIR, S_ISLNK, S_ISSOCK, S_ISFIFO, S_ISCHR, S_ISBLK, permission bits (S_IRUSR, S_IWUSR, S_IXUSR, etc.) |
| `<sys/wait.h>` | `wait`, `waitpid`, `waitid`, WIFEXITED, WEXITSTATUS, WIFSIGNALED, WTERMSIG, WIFSTOPPED, WSTOPSIG, WIFCONTINUED, WNOHANG, WUNTRACED, WCONTINUED |
| `<dirent.h>` | `opendir`, `readdir`, `closedir`, `rewinddir`, struct dirent (d_name, d_ino, d_type), DT_REG, DT_DIR, DT_LNK, DT_SOCK, DT_FIFO, DT_CHR, DT_BLK |
| `<errno.h>` | `errno` macro, E* constants |
| `<signal.h>` | `signal`, `sigaction`, `kill`, `raise`, `sigprocmask`, `sigpending`, `sigsuspend`, `sigwait`, `sigqueue`, struct sigaction, sigset_t, `sigemptyset`, `sigfillset`, `sigaddset`, `sigdelset`, SA_SIGINFO, SA_RESTART, SA_NOCLDSTOP, SA_NOCLDWAIT, SIG_DFL, SIG_IGN, all signal constants |
| `<termios.h>` | `tcgetattr`, `tcsetattr`, struct termios, ECHO, ICANON, TCSANOW — useful for raw terminal/PTY manipulation |

### Memory

| Header | Provides |
|--------|----------|
| `<sys/mman.h>` | `mmap`, `munmap`, `mprotect`, `mlock`, `munlock`, `mlockall`, `msync`, `madvise`, `shm_open`, `shm_unlink`, PROT_READ, PROT_WRITE, PROT_EXEC, PROT_NONE, MAP_PRIVATE, MAP_SHARED, MAP_ANONYMOUS, MAP_FIXED, MAP_HUGETLB, MAP_POPULATE, MAP_NORESERVE, MAP_GROWSDOWN, MAP_STACK |
| `<linux/memfd.h>` | `MFD_CLOEXEC`, `MFD_ALLOW_SEALING`, `MFD_HUGETLB` — flags for `memfd_create()`. The syscall wrapper itself is in glibc 2.27+ via `<sys/mman.h>` or use `syscall(SYS_memfd_create, ...)` |

### Networking

| Header | Provides |
|--------|----------|
| `<sys/socket.h>` | `socket`, `bind`, `listen`, `accept`, `connect`, `send`, `recv`, `sendto`, `recvfrom`, `sendmsg`, `recvmsg`, `setsockopt`, `getsockopt`, `shutdown`, `socketpair`, struct sockaddr, struct msghdr, struct cmsghdr, AF_INET, AF_INET6, AF_UNIX, AF_NETLINK, AF_PACKET, SOCK_STREAM, SOCK_DGRAM, SOCK_RAW, SOCK_NONBLOCK, SOCK_CLOEXEC, SOL_SOCKET, SO_REUSEADDR, SO_REUSEPORT, SO_KEEPALIVE, SO_RCVTIMEO, SO_SNDTIMEO, SO_BINDTODEVICE, SO_MARK, SO_ORIGINAL_DST |
| `<netinet/in.h>` | struct sockaddr_in, struct sockaddr_in6, struct in_addr, struct in6_addr, IPPROTO_TCP, IPPROTO_UDP, IPPROTO_ICMP, IPPROTO_RAW, INADDR_ANY, INADDR_LOOPBACK, INADDR_BROADCAST, IN6ADDR_ANY_INIT, IN6ADDR_LOOPBACK_INIT, htons, htonl, ntohs, ntohl |
| `<netinet/tcp.h>` | TCP_NODELAY, TCP_CORK, TCP_KEEPIDLE, TCP_KEEPINTVL, TCP_KEEPCNT, TCP_FASTOPEN, TCP_INFO, struct tcp_info |
| `<arpa/inet.h>` | `inet_pton`, `inet_ntop`, `inet_addr`, `inet_ntoa` |
| `<netdb.h>` | `getaddrinfo`, `freeaddrinfo`, `gai_strerror`, struct addrinfo, AI_PASSIVE, AI_NUMERICHOST, AI_NUMERICSERV |
| `<linux/if_ether.h>` | ETH_P_IP, ETH_P_ARP, ETH_P_ALL, ETH_ALEN, struct ethhdr |
| `<linux/ip.h>` | struct iphdr — raw IP header fields (ihl, version, tos, tot_len, id, frag_off, ttl, protocol, check, saddr, daddr) |
| `<linux/tcp.h>` | struct tcphdr — raw TCP header (source, dest, seq, ack_seq, flags: fin/syn/rst/psh/ack/urg, window, check, urg_ptr) |
| `<linux/udp.h>` | struct udphdr — raw UDP header (source, dest, len, check) |
| `<linux/netlink.h>` | struct nlmsghdr, struct sockaddr_nl, NETLINK_ROUTE, NETLINK_AUDIT, NETLINK_CONNECTOR, NLM_F_REQUEST, NLM_F_DUMP, NLM_F_ACK, NLMSG_DATA, NLMSG_NEXT, NLMSG_OK, NLMSG_ALIGN |
| `<linux/filter.h>` | struct sock_filter, struct sock_fprog, BPF_LD, BPF_JMP, BPF_RET, BPF_K — classic BPF for raw socket filters and seccomp |

### Process Control and Security

| Header | Provides |
|--------|----------|
| `<sys/ptrace.h>` | `ptrace`, PTRACE_TRACEME, PTRACE_PEEKTEXT, PTRACE_PEEKDATA, PTRACE_PEEKUSER, PTRACE_POKETEXT, PTRACE_POKEDATA, PTRACE_CONT, PTRACE_SINGLESTEP, PTRACE_GETREGS, PTRACE_SETREGS, PTRACE_ATTACH, PTRACE_DETACH, PTRACE_SEIZE, PTRACE_SYSCALL, PTRACE_SETOPTIONS, PTRACE_O_TRACESYSGOOD, PTRACE_O_TRACEFORK, PTRACE_O_TRACECLONE, PTRACE_O_TRACEEXEC |
| `<sys/prctl.h>` | `prctl`, PR_SET_NAME, PR_GET_NAME, PR_SET_DUMPABLE, PR_SET_PDEATHSIG, PR_SET_NO_NEW_PRIVS, PR_SET_SECCOMP, PR_SET_PTRACER, PR_SET_CHILD_SUBREAPER, PR_SET_MM (modify /proc/self/exe link) |
| `<sys/syscall.h>` | SYS_* constants for `syscall()` — architecture-specific syscall numbers |
| `<sys/ioctl.h>` | `ioctl`, TIOCGWINSZ, TIOCSWINSZ, FIONREAD, FIONBIO, SIOCGIFADDR, SIOCGIFHWADDR, SIOCGIFFLAGS, SIOCSIFFLAGS |
| `<linux/seccomp.h>` | SECCOMP_MODE_STRICT, SECCOMP_MODE_FILTER, SECCOMP_RET_KILL_THREAD, SECCOMP_RET_KILL_PROCESS, SECCOMP_RET_TRAP, SECCOMP_RET_ERRNO, SECCOMP_RET_ALLOW, SECCOMP_RET_LOG, struct seccomp_data |
| `<linux/capability.h>` | CAP_NET_RAW, CAP_NET_ADMIN, CAP_SYS_ADMIN, CAP_SYS_PTRACE, CAP_DAC_OVERRIDE, CAP_DAC_READ_SEARCH, CAP_SETUID, CAP_SETGID, CAP_KILL, CAP_CHOWN |
| `<linux/sched.h>` | CLONE_VM, CLONE_FS, CLONE_FILES, CLONE_SIGHAND, CLONE_THREAD, CLONE_NEWNS, CLONE_NEWNET, CLONE_NEWPID, CLONE_NEWUTS, CLONE_NEWUSER, CLONE_NEWIPC |

### Dynamic Linking and ELF

| Header | Provides |
|--------|----------|
| `<dlfcn.h>` | `dlopen`, `dlsym`, `dlclose`, `dlerror`, RTLD_LAZY, RTLD_NOW, RTLD_GLOBAL, RTLD_LOCAL, RTLD_NOLOAD, RTLD_NODELETE, RTLD_NEXT, RTLD_DEFAULT |
| `<elf.h>` | Full ELF structures: Elf64_Ehdr, Elf64_Phdr, Elf64_Shdr, Elf64_Sym, Elf64_Rel, Elf64_Rela, Elf64_Dyn, Elf64_Nhdr. All ELF constants: ET_EXEC, ET_DYN, PT_LOAD, PT_DYNAMIC, PT_INTERP, PT_NOTE, PT_GNU_STACK, SHT_SYMTAB, SHT_STRTAB, SHT_PROGBITS, SHT_NOBITS, STB_LOCAL, STB_GLOBAL, STB_WEAK, DT_NEEDED, DT_STRTAB, DT_SYMTAB, DT_PLTGOT, DT_JMPREL, and 32-bit Elf32_* equivalents |
| `<link.h>` | `dl_iterate_phdr`, struct dl_phdr_info — iterate loaded shared objects at runtime. Useful for walking the link map, finding loaded libraries, locating GOT/PLT entries |

### Concurrency

| Header | Provides |
|--------|----------|
| `<pthread.h>` | `pthread_create`, `pthread_join`, `pthread_detach`, `pthread_exit`, `pthread_self`, `pthread_cancel`, `pthread_mutex_init`, `pthread_mutex_lock`, `pthread_mutex_trylock`, `pthread_mutex_unlock`, `pthread_mutex_destroy`, `pthread_cond_init`, `pthread_cond_wait`, `pthread_cond_signal`, `pthread_cond_broadcast`, `pthread_rwlock_*`, `pthread_key_create`, `pthread_setspecific`, `pthread_getspecific`, `pthread_attr_setdetachstate`, `pthread_attr_setstacksize` |
| `<sys/epoll.h>` | `epoll_create1`, `epoll_ctl`, `epoll_wait`, struct epoll_event, EPOLLIN, EPOLLOUT, EPOLLERR, EPOLLHUP, EPOLLRDHUP, EPOLLET (edge-triggered), EPOLLONESHOT, EPOLL_CTL_ADD, EPOLL_CTL_MOD, EPOLL_CTL_DEL |

---

## Feature Test Macros

Define these **before any `#include`** or via `-D` compiler flag. They gate which APIs are visible in headers.

### `_GNU_SOURCE`

The big one. Enables everything — POSIX, BSD, GNU extensions. Implies `_POSIX_C_SOURCE`, `_BSD_SOURCE`, `_DEFAULT_SOURCE`, large file support.

```c
#define _GNU_SOURCE
#include <stdio.h>  // now you get GNU extensions
```

Unlocks: `pipe2`, `accept4`, `dup3`, `mkostemp`, `memfd_create`, `execvpe`, `getline`, `asprintf`, `vasprintf`, `strsignal`, `program_invocation_name`, `dladdr`, `RTLD_NEXT`, `SOCK_NONBLOCK`, `SOCK_CLOEXEC`, `O_TMPFILE`, `F_DUPFD_CLOEXEC`, `mremap`, `splice`, `tee`, `vmsplice`, `fallocate`, `readahead`, `copy_file_range`, `statx`, `renameat2`, `getrandom`, `process_vm_readv`, `process_vm_writev`, various `/proc` parsing helpers.

### `_POSIX_C_SOURCE`

```c
#define _POSIX_C_SOURCE 200809L  // POSIX.1-2008
```

Unlocks: `strnlen`, `strndup`, `fdopendir`, `openat`, `fstatat`, `mkdtemp`, `setenv`, `nanosleep`, `clock_gettime`, `posix_spawn`, `sigaction`, `pthread_*`.

### `_BSD_SOURCE` / `_DEFAULT_SOURCE`

`_BSD_SOURCE` is deprecated since glibc 2.20. Use `_DEFAULT_SOURCE` instead (or just use `_GNU_SOURCE`).

Unlocks: `daemon()`, `strlcpy`/`strlcat` (glibc 2.38+), various BSD-compat functions.

### Practical advice

Just use `_GNU_SOURCE` for implant/tool code. It exposes everything you need with zero hassle. Only narrow it down if you're writing portable library code.

```c
// at the very top of every source file, or in CFLAGS
#define _GNU_SOURCE
```

Or in the Makefile:
```makefile
CFLAGS += -D_GNU_SOURCE
```

---

## Compilation

### Essential GCC Flags

```bash
# Standard development build
gcc -Wall -Wextra -pedantic -std=c11 -D_GNU_SOURCE -o tool tool.c

# Warnings that catch real bugs
gcc -Wall -Wextra -Wshadow -Wformat=2 -Wformat-truncation \
    -Wconversion -Wsign-conversion -Wnull-dereference \
    -Wstack-protector -pedantic -std=c11 -o tool tool.c

# Release build
gcc -O2 -Wall -Wextra -std=c11 -D_GNU_SOURCE -DNDEBUG -o tool tool.c
```

### Common Link Libraries

```bash
-lpthread   # pthreads (or -pthread which also sets preprocessor flags)
-ldl        # dlopen/dlsym/dlclose
-lrt        # POSIX realtime: shm_open, clock_gettime (pre-glibc 2.17)
-lcap       # libcap for capability manipulation
-lm         # math library (sin, cos, etc.)
-lresolv    # DNS resolver functions
```

Gotcha: `-lpthread` vs `-pthread`. Prefer `-pthread` — it's a compiler flag that does the right thing on all platforms (sets `_REENTRANT`, links the library). `-lpthread` is just the linker flag and might miss preprocessor definitions.

### Position-Independent Code

```bash
# Shared library
gcc -fPIC -shared -o libhook.so hook.c

# PIE executable (default on modern distros)
gcc -fPIE -pie -o tool tool.c

# Disable PIE (for shellcode development, specific loader scenarios)
gcc -fno-pie -no-pie -o tool tool.c
```

- `-fPIC`: position-independent code for shared libraries. Uses GOT for global data access.
- `-fPIE`: position-independent code for executables. Slightly more efficient than `-fPIC` because the compiler knows it's the main executable.
- `-pie`: linker flag to produce a position-independent executable (ET_DYN with INTERP).
- Modern distros (Ubuntu 17.10+, Fedora 23+) default to `-fPIE -pie`. Override with `-fno-pie -no-pie`.

---

## Static Linking

### GCC with glibc

```bash
gcc -static -o tool tool.c
```

Gotchas:
- glibc static linking is fragile. NSS (`getaddrinfo`, `gethostbyname`) uses `dlopen` internally — a "static" binary still needs libnss .so files at runtime for DNS resolution.
- Workaround: hardcode IPs, use raw DNS over sockets, or use musl.
- `-static` with `-lpthread` works but pulls in a lot of glibc.

### musl-gcc (fully static, no runtime deps)

```bash
# Install: apt install musl-tools
musl-gcc -static -Os -o tool tool.c

# musl resolves DNS without dlopen — truly static binaries
```

musl advantages for implant dev:
- Truly static binaries with zero runtime deps
- Smaller than glibc (often 50-80% smaller binaries)
- Clean DNS resolution without NSS
- Runs on any Linux kernel >= 2.6.39
- No `LD_PRELOAD` or `LD_LIBRARY_PATH` side effects

musl gotchas:
- No `_GNU_SOURCE` extensions (some are implemented, many aren't)
- Thread-local storage is different — test threaded code
- `malloc` performance differs from glibc's (no per-thread arenas)
- Some glibc-specific APIs (`error()`, `program_invocation_name`) don't exist

---

## Cross-Compilation

### Toolchain Packages

```bash
# Debian/Ubuntu
apt install gcc-arm-linux-gnueabihf     # ARM 32-bit hard-float
apt install gcc-aarch64-linux-gnu        # ARM 64-bit (AArch64)
apt install gcc-mips-linux-gnu           # MIPS 32-bit big-endian
apt install gcc-mipsel-linux-gnu         # MIPS 32-bit little-endian
apt install gcc-mips64-linux-gnuabi64    # MIPS 64-bit
apt install gcc-i686-linux-gnu           # x86 32-bit from x86_64 host
apt install gcc-riscv64-linux-gnu        # RISC-V 64-bit
apt install gcc-powerpc64le-linux-gnu    # POWER 64-bit LE
```

### Usage

```bash
# ARM 32-bit (Raspberry Pi, routers, IoT)
arm-linux-gnueabihf-gcc -static -Os -o tool-arm tool.c

# ARM 64-bit (modern ARM servers, phones)
aarch64-linux-gnu-gcc -static -Os -o tool-aarch64 tool.c

# MIPS big-endian (older routers, embedded — Broadcom, Atheros)
mips-linux-gnu-gcc -static -Os -o tool-mips tool.c

# MIPS little-endian (some MediaTek routers)
mipsel-linux-gnu-gcc -static -Os -o tool-mipsel tool.c

# x86 32-bit from x86_64 host
gcc -m32 -static -o tool-x86 tool.c
# or
i686-linux-gnu-gcc -static -o tool-x86 tool.c
```

### Cross-compile with musl (best for implants)

```bash
# Using musl cross-compilers from musl.cc
# Download from https://musl.cc/
# e.g., aarch64-linux-musl-cross.tgz

export PATH=$PATH:/opt/musl-cross/aarch64-linux-musl-cross/bin
aarch64-linux-musl-gcc -static -Os -o tool-aarch64 tool.c
```

### Architecture notes

| Target | Endianness | Word size | Syscall ABI | Common devices |
|--------|-----------|-----------|-------------|----------------|
| x86_64 | Little | 64 | `syscall` instruction | Servers, desktops |
| x86 (i686) | Little | 32 | `int 0x80` | Legacy systems |
| ARM (armhf) | Little | 32 | `svc #0`, r7 | RPi, IoT, routers |
| AArch64 | Little | 64 | `svc #0`, x8 | Modern ARM servers |
| MIPS | Big | 32 | `syscall`, v0 | Routers (Broadcom) |
| MIPSEL | Little | 32 | `syscall`, v0 | Routers (MediaTek) |

---

## Strip and Minimize Binary Size

```bash
# Strip all symbols
strip -s tool

# Strip during link
gcc -s -o tool tool.c

# Optimize for size
gcc -Os -o tool tool.c

# Remove unused functions/data (big win for static builds)
gcc -Os -ffunction-sections -fdata-sections -Wl,--gc-sections -o tool tool.c

# Combined minimal build
gcc -Os -s -ffunction-sections -fdata-sections -Wl,--gc-sections \
    -fno-asynchronous-unwind-tables -fno-unwind-tables \
    -Wl,-z,norelro -Wl,--hash-style=gnu \
    -D_GNU_SOURCE -static -o tool tool.c

# After build, further reduce with sstrip (from ELFkickers)
# Removes section headers (not needed for execution)
sstrip tool
```

### Size comparison (typical "hello world" static x86_64)

| Configuration | Approx size |
|---------------|------------|
| glibc dynamic | ~16 KB |
| glibc static | ~800 KB |
| glibc static + strip + gc-sections | ~700 KB |
| musl static | ~26 KB |
| musl static + strip + gc-sections | ~14 KB |
| musl static + strip + sstrip | ~10 KB |

### Flags explained

| Flag | Effect |
|------|--------|
| `-Os` | Optimize for size (not speed) |
| `-s` | Strip symbols at link time |
| `-ffunction-sections` | Put each function in its own ELF section |
| `-fdata-sections` | Put each data object in its own ELF section |
| `-Wl,--gc-sections` | Linker garbage-collects unreferenced sections |
| `-fno-asynchronous-unwind-tables` | Remove .eh_frame (saves ~10-30% on small binaries) |
| `-fno-unwind-tables` | Remove .eh_frame_hdr |
| `-Wl,-z,norelro` | Disable RELRO (saves a few KB, removes a hardening feature) |
| `-Wl,--hash-style=gnu` | Use GNU hash only (not both SysV + GNU) |
| `-fno-stack-protector` | Remove stack canary checks (saves size, removes hardening) |
| `-Wl,--build-id=none` | Remove .note.gnu.build-id section |

### Security hardening flags (when you want them)

```bash
gcc -fstack-protector-strong -D_FORTIFY_SOURCE=2 \
    -Wl,-z,relro -Wl,-z,now -fPIE -pie \
    -o tool tool.c
```

---

## Common Compilation Recipes

### Raw socket sniffer
```bash
gcc -Wall -Wextra -std=c11 -D_GNU_SOURCE -o sniffer sniffer.c
# needs CAP_NET_RAW or root
```

### Shared library for LD_PRELOAD hooking
```bash
gcc -Wall -Wextra -std=c11 -D_GNU_SOURCE -shared -fPIC -o hook.so hook.c -ldl
# usage: LD_PRELOAD=./hook.so target_binary
```

### ptrace-based tracer
```bash
gcc -Wall -Wextra -std=c11 -D_GNU_SOURCE -o tracer tracer.c
```

### Minimal static implant (cross-platform)
```bash
# x86_64
musl-gcc -static -Os -s -ffunction-sections -fdata-sections \
    -Wl,--gc-sections -fno-asynchronous-unwind-tables -o implant-x64 implant.c

# ARM
arm-linux-musleabihf-gcc -static -Os -s -ffunction-sections -fdata-sections \
    -Wl,--gc-sections -fno-asynchronous-unwind-tables -o implant-arm implant.c

# MIPS
mips-linux-musl-gcc -static -Os -s -ffunction-sections -fdata-sections \
    -Wl,--gc-sections -fno-asynchronous-unwind-tables -o implant-mips implant.c
```

### Thread-safe network service
```bash
gcc -Wall -Wextra -std=c11 -D_GNU_SOURCE -pthread -o server server.c
```

### In-memory execution tool (memfd + fexecve)
```bash
gcc -Wall -Wextra -std=c11 -D_GNU_SOURCE -o memexec memexec.c
```
