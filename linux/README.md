# Linux Systems Programming Reference

## core/
- **types_headers.md** — POSIX types, headers, feature macros, GCC flags, cross-compilation, static linking, stripping
- **error_handling.md** — errno values, EINTR retry loops, async-signal-safe functions, error macros
- **syscalls.md** — Direct syscalls, inline assembly (x86_64/x86/ARM/AArch64/MIPS), syscall numbers, vDSO

## process/
- **fork_exec.md** — fork, exec family, posix_spawn, clone/clone3, daemonization, prctl, process_vm_readv/writev
- **signals.md** — All signals, sigaction, sigprocmask, signalfd, real-time signals, self-pipe trick, sigaltstack
- **ptrace.md** — All ptrace requests, syscall tracing, code injection, breakpoints, anti-ptrace
- **proc_filesystem.md** — /proc layout, maps/mem/status/stat parsing, /proc/net, /proc/sys, hidden process detection

## memory/
- **mmap_memory.md** — mmap, mprotect, mlock, memfd_create, fileless exec, RWX shellcode, allocator internals

## io/
- **files_dirs.md** — open/read/write, stat, fcntl, file locking, sendfile/splice, inotify, fanotify, xattr, getdents64
- **epoll_polling.md** — epoll (LT vs ET), poll, select, timerfd, eventfd, signalfd, io_uring, event loops
- **terminals_pty.md** — termios, raw mode, PTY creation, reverse shell with PTY, serial port I/O

## networking/
- **tcp_udp.md** — TCP/UDP client/server, socket options, non-blocking connect, fd passing, Unix sockets
- **raw_sockets.md** — AF_PACKET, IP/TCP/UDP/ICMP headers, checksum, SYN crafting, packet sniffing, BPF, ARP
- **tls_ssl.md** — OpenSSL TLS client/server, mbedtls, cert pinning, verification bypass
- **netlink.md** — Netlink protocols, interface/address/route management, link monitoring
- **dns_resolve.md** — getaddrinfo, res_query, DNS wire format, raw resolver, DNS tunneling

## security/
- **capabilities_creds.md** — UIDs/GIDs, all 41 capabilities, capget/capset, libcap, ambient caps, credential passing
- **namespaces_containers.md** — All 8 namespace types, unshare/setns, minimal container, seccomp BPF, cgroups v2, Landlock
- **crypto_random.md** — getrandom, OpenSSL EVP (AES-GCM, HMAC, RSA, ECDH), libsodium, Monocypher

## system/
- **users_groups.md** — passwd/group/shadow APIs, PAM, utmp/wtmp manipulation
- **daemons_init.md** — Double-fork daemon, systemd integration, syslog, PID files, privilege dropping

## ipc/
- **ipc_mechanisms.md** — Pipes, FIFOs, POSIX/SysV shared memory, message queues, semaphores, Unix sockets, eventfd/signalfd/timerfd, fd passing, pidfd

## patterns/
- **implant_patterns.md** — Process masking, fileless exec, LD_PRELOAD/GOT hooking, ELF internals, anti-debug, anti-forensics, persistence, network evasion, shellcode exec, VM detection
