# WinAPI Reference

## core/
- **types.md** — All WinAPI types, handles, strings, ANSI vs Unicode, NTSTATUS vs HRESULT
- **error_handling.md** — GetLastError, FormatMessage, SEH, VEH, error code tables
- **headers_linking.md** — Headers, include order, link flags, version macros, common linker errors

## process/
- **create_process.md** — CreateProcess family, flags, STARTUPINFOEX, pipe redirection, job objects
- **enumeration.md** — Toolhelp32, PSAPI, NtQuerySystemInformation, find-by-name
- **memory.md** — VirtualAlloc/Ex, ReadProcessMemory, page protections, sections, memory-mapped files
- **threads.md** — CreateThread, CreateRemoteThread, CONTEXT, TLS, APC, fibers, thread pools

## io/
- **files.md** — CreateFile, read/write, overlapped I/O, file mapping, directory traversal
- **pipes.md** — Named/anonymous pipes, multi-client server, impersonation, DACL setup
- **console.md** — Console alloc, colors, VT/ANSI escapes, ctrl handlers, raw input

## networking/
- **winsock_tcp.md** — TCP client/server, select, WSAPoll, overlapped, socket options
- **winsock_udp.md** — UDP client/server, broadcast, multicast, message boundaries
- **winhttp.md** — HTTP/HTTPS requests, async, cert bypass, proxy, auth
- **network_info.md** — Adapters, TCP/UDP tables, DNS queries, ARP, routing

## security/
- **tokens_privileges.md** — Token manipulation, all privileges, SIDs, integrity levels, impersonation
- **crypto.md** — BCrypt (AES, SHA, HMAC, RSA, ECDH), legacy CryptoAPI, DPAPI, base64

## system/
- **registry.md** — Read/write/enum/monitor, value types, WOW64, common paths
- **services.md** — SCM, create/start/stop, service program skeleton, failure actions
- **system_info.md** — OS version, hardware, drives, memory, timing, environment
- **windows_gui.md** — FindWindow, SendInput, hooks, messages, WM_COPYDATA IPC

## synchronization/
- **primitives.md** — Mutex, critical section, events, semaphores, SRWLock, condition vars, interlocked

## patterns/
- **common_patterns.md** — Dynamic resolution, anti-debug, PE walking, PEB access, self-delete, DllMain
