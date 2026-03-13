# WinAPI Pipes Reference

```
#include <windows.h>
```

---

## Anonymous Pipes

### CreatePipe

```c
BOOL CreatePipe(
    PHANDLE               hReadPipe,
    PHANDLE               hWritePipe,
    LPSECURITY_ATTRIBUTES lpPipeAttributes,
    DWORD                 nSize              // suggested buffer size, 0 = default
);
```

Anonymous pipes are unidirectional, unnamed, and local to the machine. Primary use: redirecting stdin/stdout/stderr of child processes.

### Child Process I/O Redirection

```c
SECURITY_ATTRIBUTES sa = {
    .nLength = sizeof(SECURITY_ATTRIBUTES),
    .bInheritHandle = TRUE,  // child must inherit pipe handles
    .lpSecurityDescriptor = NULL
};

HANDLE hChildStdoutRead, hChildStdoutWrite;
HANDLE hChildStdinRead, hChildStdinWrite;

CreatePipe(&hChildStdoutRead, &hChildStdoutWrite, &sa, 0);
CreatePipe(&hChildStdinRead, &hChildStdinWrite, &sa, 0);

// Prevent parent's ends from being inherited
SetHandleInformation(hChildStdoutRead, HANDLE_FLAG_INHERIT, 0);
SetHandleInformation(hChildStdinWrite, HANDLE_FLAG_INHERIT, 0);

STARTUPINFOA si = { .cb = sizeof(si) };
si.hStdOutput = hChildStdoutWrite;
si.hStdError  = hChildStdoutWrite; // merge stderr into stdout
si.hStdInput  = hChildStdinRead;
si.dwFlags    = STARTF_USESTDHANDLES;

PROCESS_INFORMATION pi = {0};
CreateProcessA(
    NULL, "cmd.exe /c dir C:\\",
    NULL, NULL,
    TRUE,  // inherit handles
    0, NULL, NULL,
    &si, &pi
);

// Close child's ends in parent — critical, otherwise reads never return EOF
CloseHandle(hChildStdoutWrite);
CloseHandle(hChildStdinRead);

// Read child output
char buf[4096];
DWORD bytesRead;
while (ReadFile(hChildStdoutRead, buf, sizeof(buf) - 1, &bytesRead, NULL) && bytesRead > 0) {
    buf[bytesRead] = '\0';
    printf("%s", buf);
}

// Write to child stdin
const char *input = "some input\n";
DWORD written;
WriteFile(hChildStdinWrite, input, (DWORD)strlen(input), &written, NULL);

// Cleanup
CloseHandle(hChildStdoutRead);
CloseHandle(hChildStdinWrite);
CloseHandle(pi.hProcess);
CloseHandle(pi.hThread);
```

**Gotcha**: You MUST close the write end of stdout pipe in the parent after `CreateProcess`. Otherwise `ReadFile` on the read end will block forever because the pipe still has an open writer (the parent's copy).

**Gotcha**: `SetHandleInformation` with `HANDLE_FLAG_INHERIT = 0` prevents the parent's ends from leaking into the child. Without this, the child inherits both ends and pipe EOF semantics break.

**Gotcha**: Anonymous pipes don't support overlapped I/O. If you need async, use named pipes.

---

## Named Pipes

### Pipe Path Format

```
\\.\pipe\PipeName
```

- Max name length: 256 characters
- Names are case-insensitive
- Can include subdirectory-like separators: `\\.\pipe\MyApp\Control`
- Remote: `\\ServerName\pipe\PipeName`

**Security note**: Any process can create a pipe with any name. A malicious process can squat on `\\.\pipe\YourApp\Command` before your server starts. Always use proper DACLs and verify the server's identity from the client side.

### CreateNamedPipeA — Server Side

```c
HANDLE CreateNamedPipeA(
    LPCSTR                lpName,
    DWORD                 dwOpenMode,
    DWORD                 dwPipeMode,
    DWORD                 nMaxInstances,       // max simultaneous instances, PIPE_UNLIMITED_INSTANCES
    DWORD                 nOutBufferSize,
    DWORD                 nInBufferSize,
    DWORD                 nDefaultTimeOut,      // ms, 0 = 50ms default. Used by WaitNamedPipe.
    LPSECURITY_ATTRIBUTES lpSecurityAttributes
);
```

Returns `INVALID_HANDLE_VALUE` on failure.

### dwOpenMode — Access Flags

| Flag | Value | Notes |
|------|-------|-------|
| `PIPE_ACCESS_INBOUND` | `0x00000001` | Client writes, server reads (client needs `GENERIC_WRITE`) |
| `PIPE_ACCESS_OUTBOUND` | `0x00000002` | Server writes, client reads (client needs `GENERIC_READ`) |
| `PIPE_ACCESS_DUPLEX` | `0x00000003` | Bidirectional |

Combine with (OR):

| Flag | Value | Notes |
|------|-------|-------|
| `FILE_FLAG_OVERLAPPED` | `0x40000000` | Async I/O on this pipe instance |
| `FILE_FLAG_WRITE_THROUGH` | `0x80000000` | No intermediate buffering across network |
| `FILE_FLAG_FIRST_PIPE_INSTANCE` | `0x00080000` | Fail if any instance of this pipe already exists. Prevents pipe squatting. |
| `WRITE_DAC` | `0x00040000` | Modify the pipe's DACL |
| `WRITE_OWNER` | `0x00080000` | Change the pipe's owner |
| `ACCESS_SYSTEM_SECURITY` | `0x01000000` | Read/write SACL (requires SE_SECURITY_NAME) |

### dwPipeMode — Type, Read Mode, Wait Mode

**Type** (how data is written):

| Flag | Value | Notes |
|------|-------|-------|
| `PIPE_TYPE_BYTE` | `0x00000000` | Stream of bytes. Default. |
| `PIPE_TYPE_MESSAGE` | `0x00000004` | Discrete messages with boundaries preserved. |

**Read mode** (how data is read):

| Flag | Value | Notes |
|------|-------|-------|
| `PIPE_READMODE_BYTE` | `0x00000000` | Read as byte stream. Default. |
| `PIPE_READMODE_MESSAGE` | `0x00000002` | Read as messages. Only valid with `PIPE_TYPE_MESSAGE`. |

**Wait mode**:

| Flag | Value | Notes |
|------|-------|-------|
| `PIPE_WAIT` | `0x00000000` | Blocking operations. Default. |
| `PIPE_NOWAIT` | `0x00000001` | Non-blocking. Returns immediately. Legacy — use overlapped instead. |

**Remote clients**:

| Flag | Value | Notes |
|------|-------|-------|
| `PIPE_ACCEPT_REMOTE_CLIENTS` | `0x00000000` | Allow remote connections. Default. |
| `PIPE_REJECT_REMOTE_CLIENTS` | `0x00000008` | Local connections only. |

Combine one from each group with `|`:

```c
PIPE_TYPE_MESSAGE | PIPE_READMODE_MESSAGE | PIPE_WAIT | PIPE_REJECT_REMOTE_CLIENTS
```

### nMaxInstances

| Value | Meaning |
|-------|---------|
| `1` to `254` | Fixed max instances |
| `PIPE_UNLIMITED_INSTANCES` (`255`) | Limited only by system resources |

### Basic Named Pipe Server

```c
#define PIPE_NAME "\\\\.\\pipe\\MySecPipe"
#define BUFSIZE 4096

HANDLE hPipe = CreateNamedPipeA(
    PIPE_NAME,
    PIPE_ACCESS_DUPLEX,
    PIPE_TYPE_MESSAGE | PIPE_READMODE_MESSAGE | PIPE_WAIT,
    1,          // max instances
    BUFSIZE,
    BUFSIZE,
    0,          // default timeout
    NULL
);
if (hPipe == INVALID_HANDLE_VALUE) {
    printf("CreateNamedPipe failed: %lu\n", GetLastError());
    return 1;
}

// Block until client connects
if (!ConnectNamedPipe(hPipe, NULL)) {
    if (GetLastError() != ERROR_PIPE_CONNECTED) {
        // ERROR_PIPE_CONNECTED means client connected between Create and Connect — not an error
        CloseHandle(hPipe);
        return 1;
    }
}

// Read from client
char buf[BUFSIZE];
DWORD bytesRead;
if (ReadFile(hPipe, buf, BUFSIZE, &bytesRead, NULL)) {
    buf[bytesRead] = '\0';
    printf("Received: %s\n", buf);
}

// Write response
const char *response = "ACK";
DWORD written;
WriteFile(hPipe, response, (DWORD)strlen(response), &written, NULL);

FlushFileBuffers(hPipe);
DisconnectNamedPipe(hPipe);
CloseHandle(hPipe);
```

---

### ConnectNamedPipe / DisconnectNamedPipe

```c
BOOL ConnectNamedPipe(HANDLE hNamedPipe, LPOVERLAPPED lpOverlapped);
BOOL DisconnectNamedPipe(HANDLE hNamedPipe);
```

`ConnectNamedPipe` blocks (or pends with overlapped) until a client connects.

**Gotcha**: If a client connects between `CreateNamedPipeA` and `ConnectNamedPipe`, `ConnectNamedPipe` returns `FALSE` with `GetLastError() == ERROR_PIPE_CONNECTED`. This is a success case — handle it.

`DisconnectNamedPipe` forcibly disconnects the client. Any unread data is discarded. After disconnecting, you can reuse the pipe instance with another `ConnectNamedPipe`.

---

### Named Pipe Client

Clients connect using regular `CreateFileA`:

```c
HANDLE hPipe = CreateFileA(
    "\\\\.\\pipe\\MySecPipe",
    GENERIC_READ | GENERIC_WRITE,
    0,                // no sharing
    NULL,
    OPEN_EXISTING,
    0,                // or FILE_FLAG_OVERLAPPED
    NULL
);
if (hPipe == INVALID_HANDLE_VALUE) {
    if (GetLastError() == ERROR_PIPE_BUSY) {
        // All instances are connected — wait
        if (!WaitNamedPipeA("\\\\.\\pipe\\MySecPipe", 5000)) {
            // timeout
        }
        // retry CreateFileA
    }
}

// Set message read mode (must match server's PIPE_TYPE_MESSAGE)
DWORD mode = PIPE_READMODE_MESSAGE;
SetNamedPipeHandleState(hPipe, &mode, NULL, NULL);

// Write request
const char *msg = "hello";
DWORD written;
WriteFile(hPipe, msg, (DWORD)strlen(msg), &written, NULL);

// Read response
char buf[4096];
DWORD bytesRead;
ReadFile(hPipe, buf, sizeof(buf), &bytesRead, NULL);
buf[bytesRead] = '\0';
printf("Response: %s\n", buf);

CloseHandle(hPipe);
```

### WaitNamedPipeA

```c
BOOL WaitNamedPipeA(LPCSTR lpNamedPipeName, DWORD nTimeOut);
```

| nTimeOut value | Meaning |
|----------------|---------|
| `NMPWAIT_USE_DEFAULT_WAIT` (`0`) | Use default from `CreateNamedPipeA` |
| `NMPWAIT_WAIT_FOREVER` (`0xFFFFFFFF`) | Wait indefinitely |
| `1` to `0xFFFFFFFE` | Milliseconds |

**Gotcha**: `WaitNamedPipeA` does NOT connect. It only waits until an instance is available. You must still call `CreateFileA` after it returns, and that call can still fail with `ERROR_PIPE_BUSY` if another client connected first.

---

### TransactNamedPipe

Combines write + read in one call. Only works with message-mode pipes.

```c
BOOL TransactNamedPipe(
    HANDLE       hNamedPipe,
    LPVOID       lpInBuffer,
    DWORD        nInBufferSize,
    LPVOID       lpOutBuffer,
    DWORD        nOutBufferSize,
    LPDWORD      lpBytesRead,
    LPOVERLAPPED lpOverlapped
);
```

```c
char request[] = "GET_STATUS";
char response[4096];
DWORD bytesRead;
TransactNamedPipe(hPipe, request, sizeof(request), response, sizeof(response), &bytesRead, NULL);
```

### PeekNamedPipe

Non-destructive read. Check if data is available without consuming it.

```c
BOOL PeekNamedPipe(
    HANDLE  hNamedPipe,
    LPVOID  lpBuffer,           // NULL to just check availability
    DWORD   nBufferSize,
    LPDWORD lpBytesRead,        // bytes copied to lpBuffer
    LPDWORD lpTotalBytesAvail,  // total bytes available
    LPDWORD lpBytesLeftThisMessage // remaining bytes in current message
);
```

```c
DWORD avail = 0;
PeekNamedPipe(hPipe, NULL, 0, NULL, &avail, NULL);
if (avail > 0) {
    // data ready to read
}
```

### SetNamedPipeHandleState

```c
BOOL SetNamedPipeHandleState(
    HANDLE  hNamedPipe,
    LPDWORD lpMode,             // NULL to not change
    LPDWORD lpMaxCollectionCount, // NULL to not change (bytes to collect before transmit)
    LPDWORD lpCollectDataTimeout  // NULL to not change (ms to wait before transmit)
);
```

```c
DWORD mode = PIPE_READMODE_MESSAGE | PIPE_NOWAIT;
SetNamedPipeHandleState(hPipe, &mode, NULL, NULL);
```

---

## Impersonation

When a client connects to a named pipe, the server can impersonate the client's security context. This is how privilege escalation via named pipes works (e.g., potato exploits).

```c
// Server side — after ConnectNamedPipe and reading data
if (ImpersonateNamedPipeClient(hPipe)) {
    // Now running as the client's identity
    // Open files, query tokens, etc. with client's privileges

    HANDLE hToken;
    OpenThreadToken(GetCurrentThread(), TOKEN_ALL_ACCESS, TRUE, &hToken);
    // hToken is the impersonated client's token

    // Done impersonating
    RevertToSelf();
}
```

**Security implications**: If a privileged process (SYSTEM, admin) connects to your pipe, you can impersonate it. This is the basis of many privilege escalation techniques:

1. Create a named pipe
2. Trick a SYSTEM-level service into connecting (e.g., via SSRF, SpoolSample, EfsPotato)
3. `ImpersonateNamedPipeClient` to get SYSTEM token
4. `DuplicateTokenEx` + `CreateProcessWithTokenW` to spawn a SYSTEM shell

### Impersonation Levels

The client can restrict what the server can do with `SECURITY_SQOS_PRESENT` and a quality-of-service flag when connecting:

```c
// Client connecting with restricted impersonation
HANDLE hPipe = CreateFileA(
    "\\\\.\\pipe\\SomePipe",
    GENERIC_READ | GENERIC_WRITE,
    0, NULL, OPEN_EXISTING,
    SECURITY_SQOS_PRESENT | SECURITY_IDENTIFICATION, // restrict to identification only
    NULL
);
```

| Level | Constant | Server Can... |
|-------|----------|---------------|
| Anonymous | `SECURITY_ANONYMOUS` | Nothing useful |
| Identification | `SECURITY_IDENTIFICATION` | Query client identity, check access. Cannot act as client. |
| Impersonation | `SECURITY_IMPERSONATION` | Act as client on local machine |
| Delegation | `SECURITY_DELEGATION` | Act as client on remote machines |

Default (no SQOS flags) = `SECURITY_IMPERSONATION`.

---

## Overlapped Pipe I/O

```c
HANDLE hPipe = CreateNamedPipeA(
    "\\\\.\\pipe\\AsyncPipe",
    PIPE_ACCESS_DUPLEX | FILE_FLAG_OVERLAPPED,
    PIPE_TYPE_MESSAGE | PIPE_READMODE_MESSAGE | PIPE_WAIT,
    PIPE_UNLIMITED_INSTANCES,
    4096, 4096, 0, NULL
);

// Async connect
OVERLAPPED ov = {0};
ov.hEvent = CreateEvent(NULL, TRUE, FALSE, NULL);
BOOL connected = ConnectNamedPipe(hPipe, &ov);
if (!connected) {
    DWORD err = GetLastError();
    if (err == ERROR_IO_PENDING) {
        // Wait with timeout
        DWORD result = WaitForSingleObject(ov.hEvent, 5000);
        if (result == WAIT_TIMEOUT) {
            CancelIo(hPipe);
            // no client connected in time
        }
    } else if (err == ERROR_PIPE_CONNECTED) {
        SetEvent(ov.hEvent); // signal immediately
    }
}

// Async read
OVERLAPPED readOv = {0};
readOv.hEvent = CreateEvent(NULL, TRUE, FALSE, NULL);
char buf[4096];
DWORD bytesRead;
if (!ReadFile(hPipe, buf, sizeof(buf), &bytesRead, &readOv)) {
    if (GetLastError() == ERROR_IO_PENDING) {
        GetOverlappedResult(hPipe, &readOv, &bytesRead, TRUE);
    }
}

CloseHandle(readOv.hEvent);
CloseHandle(ov.hEvent);
```

---

## Multi-Client Pipe Server

Each pipe instance serves one client. For multiple concurrent clients, create new instances in a loop.

### Threaded Model

```c
#define PIPE_NAME "\\\\.\\pipe\\MultiServer"
#define BUFSIZE 4096

DWORD WINAPI client_thread(LPVOID lpParam) {
    HANDLE hPipe = (HANDLE)lpParam;

    char buf[BUFSIZE];
    DWORD bytesRead, written;

    while (ReadFile(hPipe, buf, BUFSIZE, &bytesRead, NULL) && bytesRead > 0) {
        // Echo back
        WriteFile(hPipe, buf, bytesRead, &written, NULL);
    }

    FlushFileBuffers(hPipe);
    DisconnectNamedPipe(hPipe);
    CloseHandle(hPipe);
    return 0;
}

int main(void) {
    for (;;) {
        HANDLE hPipe = CreateNamedPipeA(
            PIPE_NAME,
            PIPE_ACCESS_DUPLEX,
            PIPE_TYPE_MESSAGE | PIPE_READMODE_MESSAGE | PIPE_WAIT,
            PIPE_UNLIMITED_INSTANCES,
            BUFSIZE, BUFSIZE, 0, NULL
        );
        if (hPipe == INVALID_HANDLE_VALUE) break;

        if (ConnectNamedPipe(hPipe, NULL) || GetLastError() == ERROR_PIPE_CONNECTED) {
            HANDLE hThread = CreateThread(NULL, 0, client_thread, hPipe, 0, NULL);
            if (hThread) CloseHandle(hThread); // don't need the thread handle
        } else {
            CloseHandle(hPipe);
        }
    }
    return 0;
}
```

### IOCP Model (high-performance)

```c
typedef struct {
    OVERLAPPED ov;
    HANDLE     hPipe;
    char       buf[4096];
    DWORD      bytesTransferred;
    enum { OP_CONNECT, OP_READ, OP_WRITE } opType;
} PIPE_CONTEXT;

// Create IOCP
HANDLE hIocp = CreateIoCompletionPort(INVALID_HANDLE_VALUE, NULL, 0, 0);

// Create first pipe instance and issue connect
PIPE_CONTEXT *ctx = calloc(1, sizeof(PIPE_CONTEXT));
ctx->hPipe = CreateNamedPipeA(PIPE_NAME,
    PIPE_ACCESS_DUPLEX | FILE_FLAG_OVERLAPPED,
    PIPE_TYPE_MESSAGE | PIPE_READMODE_MESSAGE | PIPE_WAIT,
    PIPE_UNLIMITED_INSTANCES, BUFSIZE, BUFSIZE, 0, NULL);
CreateIoCompletionPort(ctx->hPipe, hIocp, (ULONG_PTR)ctx, 0);
ctx->opType = OP_CONNECT;
ConnectNamedPipe(ctx->hPipe, &ctx->ov);

// Worker loop
DWORD bytes;
ULONG_PTR key;
LPOVERLAPPED pOv;
while (GetQueuedCompletionStatus(hIocp, &bytes, &key, &pOv, INFINITE)) {
    PIPE_CONTEXT *c = (PIPE_CONTEXT *)key;
    switch (c->opType) {
    case OP_CONNECT:
        // Client connected — create next pipe instance for the next client
        // ... (same pattern as above)
        // Issue read on this connection
        c->opType = OP_READ;
        ReadFile(c->hPipe, c->buf, sizeof(c->buf), NULL, &c->ov);
        break;
    case OP_READ:
        // Process c->buf, bytes transferred
        // Issue write
        c->opType = OP_WRITE;
        WriteFile(c->hPipe, c->buf, bytes, NULL, &c->ov);
        break;
    case OP_WRITE:
        // Write done, issue next read
        c->opType = OP_READ;
        ReadFile(c->hPipe, c->buf, sizeof(c->buf), NULL, &c->ov);
        break;
    }
}
```

---

## Pipe Security — DACL Setup

Default pipe security allows everyone to connect. For restricting access:

```c
#include <sddl.h> // for ConvertStringSecurityDescriptorToSecurityDescriptor
#include <aclapi.h>

// Method 1: SDDL string (compact)
// D: = DACL
// (A;;GRGW;;;WD) = Allow Generic Read + Generic Write to Everyone (World)
// (A;;GA;;;BA) = Allow Generic All to Built-in Administrators
// (A;;GA;;;SY) = Allow Generic All to SYSTEM
PSECURITY_DESCRIPTOR psd = NULL;
ConvertStringSecurityDescriptorToSecurityDescriptorA(
    "D:(A;;GRGW;;;WD)(A;;GA;;;BA)(A;;GA;;;SY)",
    SDDL_REVISION_1, &psd, NULL
);

SECURITY_ATTRIBUTES sa = {
    .nLength = sizeof(sa),
    .lpSecurityDescriptor = psd,
    .bInheritHandle = FALSE
};

HANDLE hPipe = CreateNamedPipeA(PIPE_NAME,
    PIPE_ACCESS_DUPLEX, PIPE_TYPE_MESSAGE | PIPE_READMODE_MESSAGE | PIPE_WAIT,
    PIPE_UNLIMITED_INSTANCES, 4096, 4096, 0, &sa);

LocalFree(psd);

// Method 2: Programmatic DACL
PSECURITY_DESCRIPTOR psd = (PSECURITY_DESCRIPTOR)LocalAlloc(LPTR, SECURITY_DESCRIPTOR_MIN_LENGTH);
InitializeSecurityDescriptor(psd, SECURITY_DESCRIPTOR_REVISION);

// Create ACL
EXPLICIT_ACCESS ea[2] = {0};

// Allow GENERIC_READ | GENERIC_WRITE to Everyone
ea[0].grfAccessPermissions = GENERIC_READ | GENERIC_WRITE;
ea[0].grfAccessMode = SET_ACCESS;
ea[0].grfInheritance = NO_INHERITANCE;
ea[0].Trustee.TrusteeForm = TRUSTEE_IS_SID;
ea[0].Trustee.TrusteeType = TRUSTEE_IS_WELL_KNOWN_GROUP;

SID_IDENTIFIER_AUTHORITY worldAuth = SECURITY_WORLD_SID_AUTHORITY;
PSID pEveryoneSid = NULL;
AllocateAndInitializeSid(&worldAuth, 1, SECURITY_WORLD_RID, 0, 0, 0, 0, 0, 0, 0, &pEveryoneSid);
ea[0].Trustee.ptstrName = (LPSTR)pEveryoneSid;

// Allow GENERIC_ALL to Administrators
ea[1].grfAccessPermissions = GENERIC_ALL;
ea[1].grfAccessMode = SET_ACCESS;
ea[1].grfInheritance = NO_INHERITANCE;
ea[1].Trustee.TrusteeForm = TRUSTEE_IS_SID;
ea[1].Trustee.TrusteeType = TRUSTEE_IS_WELL_KNOWN_GROUP;

SID_IDENTIFIER_AUTHORITY ntAuth = SECURITY_NT_AUTHORITY;
PSID pAdminSid = NULL;
AllocateAndInitializeSid(&ntAuth, 2, SECURITY_BUILTIN_DOMAIN_RID, DOMAIN_ALIAS_RID_ADMINS,
                         0, 0, 0, 0, 0, 0, &pAdminSid);
ea[1].Trustee.ptstrName = (LPSTR)pAdminSid;

PACL pAcl = NULL;
SetEntriesInAcl(2, ea, NULL, &pAcl);
SetSecurityDescriptorDacl(psd, TRUE, pAcl, FALSE);

SECURITY_ATTRIBUTES sa = { sizeof(sa), psd, FALSE };
// Use sa with CreateNamedPipeA...

// Cleanup
FreeSid(pEveryoneSid);
FreeSid(pAdminSid);
LocalFree(pAcl);
LocalFree(psd);
```

### SDDL Quick Reference for Pipes

| ACE String | Meaning |
|------------|---------|
| `A` | Access Allowed |
| `D` | Access Denied |
| `GA` | `GENERIC_ALL` |
| `GR` | `GENERIC_READ` |
| `GW` | `GENERIC_WRITE` |
| `GX` | `GENERIC_EXECUTE` |

| SID String | Identity |
|------------|----------|
| `WD` | Everyone (World) |
| `BA` | Built-in Administrators |
| `SY` | Local System |
| `BU` | Built-in Users |
| `AU` | Authenticated Users |
| `AN` | Anonymous |
| `CO` | Creator Owner |
| `IU` | Interactive Users |
| `SU` | Service Logon Users |
| `LS` | Local Service |
| `NS` | Network Service |

---

## Full Bidirectional Pipe Example

### Server

```c
#include <windows.h>
#include <stdio.h>

#define PIPE_NAME "\\\\.\\pipe\\BidirPipe"
#define BUFSIZE 4096

int main(void) {
    HANDLE hPipe = CreateNamedPipeA(
        PIPE_NAME,
        PIPE_ACCESS_DUPLEX,
        PIPE_TYPE_MESSAGE | PIPE_READMODE_MESSAGE | PIPE_WAIT | PIPE_REJECT_REMOTE_CLIENTS,
        1, BUFSIZE, BUFSIZE, 0, NULL
    );
    if (hPipe == INVALID_HANDLE_VALUE) {
        printf("CreateNamedPipe error: %lu\n", GetLastError());
        return 1;
    }

    printf("Waiting for client on %s...\n", PIPE_NAME);
    if (!ConnectNamedPipe(hPipe, NULL)) {
        if (GetLastError() != ERROR_PIPE_CONNECTED) {
            printf("ConnectNamedPipe error: %lu\n", GetLastError());
            CloseHandle(hPipe);
            return 1;
        }
    }
    printf("Client connected.\n");

    // Read-process-respond loop
    char buf[BUFSIZE];
    DWORD bytesRead, written;
    while (ReadFile(hPipe, buf, BUFSIZE - 1, &bytesRead, NULL)) {
        if (bytesRead == 0) break;
        buf[bytesRead] = '\0';
        printf("Client says: %s\n", buf);

        // Build response
        char response[BUFSIZE];
        int len = snprintf(response, BUFSIZE, "Server ACK: %s", buf);
        if (!WriteFile(hPipe, response, len, &written, NULL)) break;
    }

    printf("Client disconnected.\n");
    FlushFileBuffers(hPipe);
    DisconnectNamedPipe(hPipe);
    CloseHandle(hPipe);
    return 0;
}
```

### Client

```c
#include <windows.h>
#include <stdio.h>

#define PIPE_NAME "\\\\.\\pipe\\BidirPipe"
#define BUFSIZE 4096

int main(void) {
    HANDLE hPipe;
    for (;;) {
        hPipe = CreateFileA(PIPE_NAME, GENERIC_READ | GENERIC_WRITE,
                            0, NULL, OPEN_EXISTING, 0, NULL);
        if (hPipe != INVALID_HANDLE_VALUE) break;

        if (GetLastError() == ERROR_PIPE_BUSY) {
            if (!WaitNamedPipeA(PIPE_NAME, 5000)) {
                printf("Timeout waiting for pipe.\n");
                return 1;
            }
            continue;
        }
        printf("CreateFile error: %lu\n", GetLastError());
        return 1;
    }

    DWORD mode = PIPE_READMODE_MESSAGE;
    SetNamedPipeHandleState(hPipe, &mode, NULL, NULL);

    // Send messages
    const char *messages[] = { "ping", "status", "quit" };
    for (int i = 0; i < 3; i++) {
        DWORD written, bytesRead;
        WriteFile(hPipe, messages[i], (DWORD)strlen(messages[i]), &written, NULL);

        char buf[BUFSIZE];
        ReadFile(hPipe, buf, BUFSIZE - 1, &bytesRead, NULL);
        buf[bytesRead] = '\0';
        printf("Server says: %s\n", buf);
    }

    CloseHandle(hPipe);
    return 0;
}
```

---

## Common Error Codes

| Code | Constant | Meaning |
|------|----------|---------|
| 2 | `ERROR_FILE_NOT_FOUND` | Pipe doesn't exist (no server created it) |
| 109 | `ERROR_BROKEN_PIPE` | Other end closed the pipe |
| 231 | `ERROR_PIPE_BUSY` | All pipe instances are connected |
| 232 | `ERROR_NO_DATA` | Pipe being closed (no more data) |
| 233 | `ERROR_PIPE_NOT_CONNECTED` | No client connected |
| 535 | `ERROR_PIPE_CONNECTED` | Client already connected (not an error in most cases) |
| 536 | `ERROR_PIPE_LISTENING` | Pipe is waiting for a client |
| 234 | `ERROR_MORE_DATA` | Message too large for buffer. Read again to get the rest. |

---

## Gotchas and Tips

**Message mode partial reads**: When a message is larger than your buffer, `ReadFile` returns `FALSE` with `ERROR_MORE_DATA`. You must call `ReadFile` again to get the remainder. Always check for this in a loop:

```c
char msg[65536];
DWORD total = 0;
for (;;) {
    DWORD bytesRead;
    BOOL ok = ReadFile(hPipe, msg + total, sizeof(msg) - total, &bytesRead, NULL);
    total += bytesRead;
    if (ok) break;
    if (GetLastError() != ERROR_MORE_DATA) {
        // actual error
        break;
    }
}
```

**Pipe instance reuse**: After `DisconnectNamedPipe`, you can call `ConnectNamedPipe` again on the same handle. No need to close and recreate.

**Remote named pipes**: `CreateFileA("\\\\RemotePC\\pipe\\Name", ...)` works over SMB. This means named pipes are a network protocol. Traffic goes over TCP 445. Authentication is NTLM/Kerberos by default.

**GetNamedPipeClientProcessId / GetNamedPipeServerProcessId**: Available on Vista+. Useful for verifying who's on the other end.

```c
ULONG pid;
GetNamedPipeClientProcessId(hPipe, &pid);
```

**Pipe names are global**: Any user can enumerate pipes. Use `[System.IO.Directory]::GetFiles("\\.\pipe\")` in PowerShell or iterate `\\.\pipe\` programmatically. Don't put secrets in pipe names.
