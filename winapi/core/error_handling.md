# WinAPI Error Handling Reference

Every error mechanism Windows uses, how to extract useful information from each, and patterns for production code.

---

## The Three Error Systems

| System | Type | Used By | Check With |
|---|---|---|---|
| Win32 Error | `DWORD` (unsigned 32-bit) | Most Win32 APIs | `GetLastError()` |
| NTSTATUS | `LONG` (signed 32-bit) | NT native APIs, drivers | `NT_SUCCESS()` macro |
| HRESULT | `LONG` (signed 32-bit) | COM, DirectX, WinRT | `SUCCEEDED()` / `FAILED()` |

They are NOT interchangeable. Converting between them requires specific functions/macros.

---

## Win32 Error Codes (GetLastError)

### Basics

```c
// Most Win32 functions signal failure via return value, then you query:
DWORD err = GetLastError();

// The error is per-thread, stored in the TEB (Thread Environment Block)
// It's overwritten by the NEXT API call, so grab it immediately

// Set it yourself (useful in DLLs that implement Win32-style error reporting):
SetLastError(ERROR_INVALID_PARAMETER);
```

### FormatMessage

```c
// ANSI version
char buf[512];
DWORD err = GetLastError();
DWORD len = FormatMessageA(
    FORMAT_MESSAGE_FROM_SYSTEM | FORMAT_MESSAGE_IGNORE_INSERTS,
    NULL,                 // source (NULL = system)
    err,                  // error code
    MAKELANGID(LANG_NEUTRAL, SUBLANG_DEFAULT),  // language
    buf,                  // output buffer
    sizeof(buf),          // buffer size in TCHARs
    NULL                  // va_list* (NULL when IGNORE_INSERTS)
);
if (len > 0) {
    // Remove trailing \r\n that FormatMessage appends
    while (len > 0 && (buf[len-1] == '\r' || buf[len-1] == '\n'))
        buf[--len] = '\0';
    printf("Error %lu: %s\n", err, buf);
}

// Wide version
WCHAR wbuf[512];
FormatMessageW(
    FORMAT_MESSAGE_FROM_SYSTEM | FORMAT_MESSAGE_IGNORE_INSERTS,
    NULL, err,
    MAKELANGID(LANG_NEUTRAL, SUBLANG_DEFAULT),
    wbuf, sizeof(wbuf)/sizeof(WCHAR), NULL);

// Let FormatMessage allocate the buffer:
LPSTR msgBuf = NULL;
FormatMessageA(
    FORMAT_MESSAGE_ALLOCATE_BUFFER | FORMAT_MESSAGE_FROM_SYSTEM | FORMAT_MESSAGE_IGNORE_INSERTS,
    NULL, err,
    MAKELANGID(LANG_NEUTRAL, SUBLANG_DEFAULT),
    (LPSTR)&msgBuf,    // note: cast LPSTR* to LPSTR -- this is intentional and weird
    0, NULL);
if (msgBuf) {
    printf("%s\n", msgBuf);
    LocalFree(msgBuf);  // MUST free with LocalFree, not free()
}

// Format NTSTATUS with FormatMessage (need HMODULE for ntdll):
HMODULE hNtdll = GetModuleHandleA("ntdll.dll");
FormatMessageA(
    FORMAT_MESSAGE_FROM_HMODULE | FORMAT_MESSAGE_FROM_SYSTEM | FORMAT_MESSAGE_IGNORE_INSERTS,
    hNtdll, ntStatus,
    MAKELANGID(LANG_NEUTRAL, SUBLANG_DEFAULT),
    buf, sizeof(buf), NULL);
```

### Reusable Error Printer

```c
void print_error(const char *context) {
    DWORD err = GetLastError();
    char buf[512];
    FormatMessageA(
        FORMAT_MESSAGE_FROM_SYSTEM | FORMAT_MESSAGE_IGNORE_INSERTS,
        NULL, err, MAKELANGID(LANG_NEUTRAL, SUBLANG_DEFAULT),
        buf, sizeof(buf), NULL);
    fprintf(stderr, "[!] %s failed: %lu (0x%08lX) - %s\n", context, err, err, buf);
}

// Usage:
HANDLE h = OpenProcess(PROCESS_ALL_ACCESS, FALSE, pid);
if (!h) {
    print_error("OpenProcess");
    return;
}
```

---

## Common Win32 Error Codes

| Constant | Value | Hex | Common Cause |
|---|---|---|---|
| `ERROR_SUCCESS` | 0 | 0x0 | No error |
| `ERROR_INVALID_FUNCTION` | 1 | 0x1 | Wrong IOCTL, unsupported operation |
| `ERROR_FILE_NOT_FOUND` | 2 | 0x2 | Path doesn't exist |
| `ERROR_PATH_NOT_FOUND` | 3 | 0x3 | Directory in path doesn't exist |
| `ERROR_TOO_MANY_OPEN_FILES` | 4 | 0x4 | Handle leak |
| `ERROR_ACCESS_DENIED` | 5 | 0x5 | Insufficient privileges, file locked, DACL deny |
| `ERROR_INVALID_HANDLE` | 6 | 0x6 | Closed/invalid handle passed to API |
| `ERROR_NOT_ENOUGH_MEMORY` | 8 | 0x8 | Allocation failed (kernel pool or user heap) |
| `ERROR_INVALID_DATA` | 13 | 0xD | Malformed input data |
| `ERROR_OUTOFMEMORY` | 14 | 0xE | Another OOM variant |
| `ERROR_INVALID_DRIVE` | 15 | 0xF | Drive letter doesn't exist |
| `ERROR_NO_MORE_FILES` | 18 | 0x12 | FindNextFile reached end |
| `ERROR_NOT_READY` | 21 | 0x15 | Device not ready (removable media) |
| `ERROR_SHARING_VIOLATION` | 32 | 0x20 | File open by another process without sharing |
| `ERROR_LOCK_VIOLATION` | 33 | 0x21 | Locked region conflict |
| `ERROR_HANDLE_EOF` | 38 | 0x26 | ReadFile hit end of file |
| `ERROR_NOT_SUPPORTED` | 50 | 0x32 | API not supported on this OS version |
| `ERROR_INVALID_PARAMETER` | 87 | 0x57 | Bad argument (most common generic error) |
| `ERROR_BROKEN_PIPE` | 109 | 0x6D | Other end of pipe closed |
| `ERROR_INSUFFICIENT_BUFFER` | 122 | 0x7A | Buffer too small -- call again with returned size |
| `ERROR_ALREADY_EXISTS` | 183 | 0xB7 | CreateFile/CreateMutex: already exists (not always an error) |
| `ERROR_MORE_DATA` | 234 | 0xEA | Buffer too small, partial data returned |
| `ERROR_NO_MORE_ITEMS` | 259 | 0x103 | RegEnumValue/RegEnumKeyEx reached end |
| `ERROR_NOACCESS` | 998 | 0x3E6 | Invalid memory access during IPC/copy |
| `ERROR_INVALID_ADDRESS` | 487 | 0x1E7 | Bad address for VirtualAlloc/VirtualProtect |
| `ERROR_PRIVILEGE_NOT_HELD` | 1314 | 0x522 | Need SeDebugPrivilege, etc. |
| `ERROR_PARTIAL_COPY` | 299 | 0x12B | ReadProcessMemory incomplete (process died, guard page) |
| `ERROR_PIPE_BUSY` | 231 | 0xE7 | All pipe instances in use |
| `ERROR_PIPE_NOT_CONNECTED` | 233 | 0xE9 | Client disconnected |
| `ERROR_IO_PENDING` | 997 | 0x3E5 | Overlapped I/O started (not an error) |
| `ERROR_SERVICE_DOES_NOT_EXIST` | 1060 | 0x424 | Service name not found |
| `ERROR_SERVICE_ALREADY_RUNNING` | 1056 | 0x420 | StartService on running service |
| `ERROR_GEN_FAILURE` | 31 | 0x1F | Generic device failure |
| `ERROR_BAD_EXE_FORMAT` | 193 | 0xC1 | Not a valid Win32 executable (wrong arch, corrupt PE) |
| `ERROR_ELEVATION_REQUIRED` | 740 | 0x2E4 | Operation needs admin elevation |
| `ERROR_CANCELLED` | 1223 | 0x4C7 | User cancelled UAC prompt |
| `ERROR_TIMEOUT` | 1460 | 0x5B4 | Operation timed out |
| `WAIT_TIMEOUT` | 258 | 0x102 | WaitForSingleObject timed out |

### Winsock-Specific Errors

| Constant | Value | Common Cause |
|---|---|---|
| `WSAEACCES` | 10013 | Binding to privileged port without admin |
| `WSAEADDRINUSE` | 10048 | Port already bound (SO_REUSEADDR not set) |
| `WSAECONNREFUSED` | 10061 | Nothing listening on target port |
| `WSAECONNRESET` | 10054 | Remote end sent RST |
| `WSAETIMEDOUT` | 10060 | Connection attempt timed out |
| `WSAENETUNREACH` | 10051 | No route to host |
| `WSAEWOULDBLOCK` | 10035 | Non-blocking socket would block (expected, not error) |
| `WSAEINPROGRESS` | 10036 | Operation already in progress |
| `WSAENOTCONN` | 10057 | Socket not connected |
| `WSAESHUTDOWN` | 10058 | Socket shutdown for send/recv |
| `WSAECONNABORTED` | 10053 | Connection aborted by local host |
| `WSANOTINITIALISED` | 10093 | Forgot to call WSAStartup |
| `WSAHOST_NOT_FOUND` | 11001 | DNS lookup failed |

```c
// Winsock has its own error function (do NOT use GetLastError for winsock)
int err = WSAGetLastError();
// FormatMessage works with winsock error codes too

// WSAStartup is the one exception -- it returns the error directly
int result = WSAStartup(MAKEWORD(2, 2), &wsaData);
if (result != 0) {
    printf("WSAStartup failed: %d\n", result);
    // WSAGetLastError() is NOT valid here -- WSA isn't initialized yet
}
```

---

## NTSTATUS

### Structure

```
Bits 31-30: Severity
  00 = Success (0x0...)
  01 = Informational (0x4...)
  10 = Warning (0x8...)
  11 = Error (0xC...)
Bit 29: Customer flag
Bit 28: Reserved (N)
Bits 27-16: Facility
Bits 15-0: Code
```

### Macros

```c
// From <winternl.h> or define yourself:
#define NT_SUCCESS(Status)     (((NTSTATUS)(Status)) >= 0)
#define NT_INFORMATION(Status) ((((ULONG)(Status)) >> 30) == 1)
#define NT_WARNING(Status)     ((((ULONG)(Status)) >> 30) == 2)
#define NT_ERROR(Status)       ((((ULONG)(Status)) >> 30) == 3)
```

### Common NTSTATUS Values

| Constant | Value | Notes |
|---|---|---|
| `STATUS_SUCCESS` | 0x00000000 | |
| `STATUS_PENDING` | 0x00000103 | Async I/O in progress |
| `STATUS_BUFFER_OVERFLOW` | 0x80000005 | Warning, but partial data IS returned (common with NtQuery*) |
| `STATUS_NO_MORE_ENTRIES` | 0x8000001A | Enumeration complete |
| `STATUS_INFO_LENGTH_MISMATCH` | 0xC0000004 | Buffer too small -- reallocate and retry |
| `STATUS_ACCESS_VIOLATION` | 0xC0000005 | Null/bad pointer dereference |
| `STATUS_INVALID_HANDLE` | 0xC0000008 | |
| `STATUS_INVALID_PARAMETER` | 0xC000000D | |
| `STATUS_NO_MEMORY` | 0xC0000017 | |
| `STATUS_ACCESS_DENIED` | 0xC0000022 | |
| `STATUS_BUFFER_TOO_SMALL` | 0xC0000023 | Different from BUFFER_OVERFLOW -- no data returned |
| `STATUS_OBJECT_NAME_NOT_FOUND` | 0xC0000034 | |
| `STATUS_OBJECT_NAME_COLLISION` | 0xC0000035 | Already exists |
| `STATUS_OBJECT_PATH_NOT_FOUND` | 0xC000003A | |
| `STATUS_SHARING_VIOLATION` | 0xC0000043 | |
| `STATUS_INSUFFICIENT_RESOURCES` | 0xC000009A | |
| `STATUS_NOT_SUPPORTED` | 0xC00000BB | |
| `STATUS_PRIVILEGE_NOT_HELD` | 0xC0000061 | |
| `STATUS_PROCESS_IS_TERMINATING` | 0xC000010A | |
| `STATUS_DLL_NOT_FOUND` | 0xC0000135 | |
| `STATUS_ENTRYPOINT_NOT_FOUND` | 0xC0000139 | |
| `STATUS_NOT_FOUND` | 0xC0000225 | |

### NTSTATUS to Win32 Error

```c
// Documented way (requires ntdll):
typedef ULONG (WINAPI *RtlNtStatusToDosError_t)(NTSTATUS);
RtlNtStatusToDosError_t pRtlNtStatusToDosError =
    (RtlNtStatusToDosError_t)GetProcAddress(GetModuleHandleA("ntdll.dll"), "RtlNtStatusToDosError");

DWORD win32err = pRtlNtStatusToDosError(ntStatus);

// Or use the internal SetLastError mechanism:
// Many Nt* wrappers call RtlNtStatusToDosError and SetLastError internally
// So after calling a wrapper like CreateFile (which calls NtCreateFile),
// GetLastError() gives you the translated code
```

### NTSTATUS in NtQuery Pattern

```c
// Common pattern: query with NULL buffer to get size, then allocate
ULONG returnLength = 0;
NTSTATUS status = NtQuerySystemInformation(
    SystemProcessInformation,
    NULL, 0, &returnLength);

// status will be STATUS_INFO_LENGTH_MISMATCH -- this is expected
if (status == STATUS_INFO_LENGTH_MISMATCH) {
    // Add slack -- process list can grow between calls
    returnLength += 0x10000;
    PVOID buffer = malloc(returnLength);
    if (!buffer) { /* handle OOM */ }

    status = NtQuerySystemInformation(
        SystemProcessInformation,
        buffer, returnLength, &returnLength);

    if (NT_SUCCESS(status)) {
        // parse buffer
    }
    free(buffer);
}
```

---

## HRESULT

### Structure

```
Bit 31: Severity (0=success, 1=failure)
Bits 30-16: Facility (FACILITY_WIN32 = 7, FACILITY_ITF = 4, etc.)
Bits 15-0: Code
```

### Macros

```c
#define SUCCEEDED(hr) (((HRESULT)(hr)) >= 0)
#define FAILED(hr)    (((HRESULT)(hr)) < 0)

// Extract components:
#define HRESULT_SEVERITY(hr) (((hr) >> 31) & 0x1)
#define HRESULT_FACILITY(hr) (((hr) >> 16) & 0x1FFF)
#define HRESULT_CODE(hr)     ((hr) & 0xFFFF)

// Convert Win32 error to HRESULT:
#define HRESULT_FROM_WIN32(x) ((HRESULT)(x) <= 0 ? ((HRESULT)(x)) \
    : ((HRESULT) (((x) & 0x0000FFFF) | (FACILITY_WIN32 << 16) | 0x80000000)))

// Convert NTSTATUS to HRESULT (preserves the status code, sets facility):
#define HRESULT_FROM_NT(x) ((HRESULT) ((x) | FACILITY_NT_BIT))
// FACILITY_NT_BIT = 0x10000000
```

### Common HRESULT Values

| Constant | Value | Meaning |
|---|---|---|
| `S_OK` | 0x00000000 | Success |
| `S_FALSE` | 0x00000001 | Success but "no" / "nothing to do" |
| `E_FAIL` | 0x80004005 | Unspecified failure |
| `E_INVALIDARG` | 0x80070057 | Invalid argument |
| `E_OUTOFMEMORY` | 0x8007000E | Out of memory |
| `E_ACCESSDENIED` | 0x80070005 | Access denied |
| `E_NOINTERFACE` | 0x80004002 | COM QueryInterface failed |
| `E_NOTIMPL` | 0x80004001 | Not implemented |
| `E_POINTER` | 0x80004003 | Null pointer |
| `E_ABORT` | 0x80004004 | Operation aborted |
| `E_UNEXPECTED` | 0x8000FFFF | Unexpected failure |
| `E_HANDLE` | 0x80070006 | Invalid handle |
| `CO_E_NOTINITIALIZED` | 0x800401F0 | CoInitialize not called |
| `RPC_E_CHANGED_MODE` | 0x80010106 | CoInitializeEx called with different threading model |
| `CLASS_E_CLASSNOTAVAILABLE` | 0x80040111 | COM class not registered |
| `REGDB_E_CLASSNOTREG` | 0x80040154 | Class not registered |

**Gotcha:** `S_FALSE` (0x1) is a SUCCESS code. `SUCCEEDED(S_FALSE)` is TRUE. This trips people up constantly. It means "I succeeded, but the answer is no" or "nothing was done."

---

## WSAGetLastError

```c
// Winsock errors are separate from Win32 errors.
// Always use WSAGetLastError() after winsock calls, not GetLastError().
// (On modern Windows they're the same underlying TLS slot, but don't rely on that.)

int err = WSAGetLastError();

// FormatMessage handles winsock codes:
char buf[256];
FormatMessageA(
    FORMAT_MESSAGE_FROM_SYSTEM | FORMAT_MESSAGE_IGNORE_INSERTS,
    NULL, err, MAKELANGID(LANG_NEUTRAL, SUBLANG_DEFAULT),
    buf, sizeof(buf), NULL);

// WSASetLastError exists too:
WSASetLastError(0);
```

---

## Error Handling Patterns and Macros

### Goto Cleanup Pattern

The most common C pattern for WinAPI code with multiple resources:

```c
BOOL DoWork(DWORD pid) {
    BOOL success = FALSE;
    HANDLE hProcess = NULL;
    HANDLE hToken = NULL;
    LPVOID remoteMem = NULL;

    hProcess = OpenProcess(PROCESS_ALL_ACCESS, FALSE, pid);
    if (!hProcess) {
        print_error("OpenProcess");
        goto cleanup;
    }

    if (!OpenProcessToken(hProcess, TOKEN_ALL_ACCESS, &hToken)) {
        print_error("OpenProcessToken");
        goto cleanup;
    }

    remoteMem = VirtualAllocEx(hProcess, NULL, 4096, MEM_COMMIT | MEM_RESERVE, PAGE_READWRITE);
    if (!remoteMem) {
        print_error("VirtualAllocEx");
        goto cleanup;
    }

    // ... do work ...
    success = TRUE;

cleanup:
    if (remoteMem) VirtualFreeEx(hProcess, remoteMem, 0, MEM_RELEASE);
    if (hToken) CloseHandle(hToken);
    if (hProcess) CloseHandle(hProcess);
    return success;
}
```

### Useful Macros

```c
// Print and bail
#define WIN32_CHECK(call) do {                         \
    if (!(call)) {                                     \
        fprintf(stderr, "[!] %s failed: %lu\n",        \
                #call, GetLastError());                \
        goto cleanup;                                  \
    }                                                  \
} while(0)

// NTSTATUS check
#define NT_CHECK(status, call) do {                    \
    status = (call);                                   \
    if (!NT_SUCCESS(status)) {                         \
        fprintf(stderr, "[!] %s failed: 0x%08lX\n",    \
                #call, (ULONG)status);                 \
        goto cleanup;                                  \
    }                                                  \
} while(0)

// HRESULT check
#define HR_CHECK(hr, call) do {                        \
    hr = (call);                                       \
    if (FAILED(hr)) {                                  \
        fprintf(stderr, "[!] %s failed: 0x%08lX\n",    \
                #call, (ULONG)hr);                     \
        goto cleanup;                                  \
    }                                                  \
} while(0)

// Usage:
NTSTATUS status;
HANDLE hProcess = NULL;
NT_CHECK(status, NtOpenProcess(&hProcess, PROCESS_ALL_ACCESS, &oa, &cid));
// ... use hProcess ...
cleanup:
    if (hProcess) NtClose(hProcess);
```

### Retry Pattern (for ERROR_INSUFFICIENT_BUFFER)

```c
DWORD GetTokenInfoRetry(HANDLE hToken, TOKEN_INFORMATION_CLASS tic, PVOID *outBuf) {
    DWORD needed = 0;
    GetTokenInformation(hToken, tic, NULL, 0, &needed);
    if (GetLastError() != ERROR_INSUFFICIENT_BUFFER)
        return GetLastError();

    *outBuf = malloc(needed);
    if (!*outBuf) return ERROR_OUTOFMEMORY;

    if (!GetTokenInformation(hToken, tic, *outBuf, needed, &needed)) {
        free(*outBuf);
        *outBuf = NULL;
        return GetLastError();
    }
    return ERROR_SUCCESS;
}
```

---

## Structured Exception Handling (SEH)

### __try / __except / __finally

SEH is a compiler extension (MSVC, also supported by MinGW with some limitations). It is NOT C++ exceptions.

```c
__try {
    // Protected code
    int *p = NULL;
    *p = 42;  // access violation
}
__except(EXCEPTION_EXECUTE_HANDLER) {
    // Handler -- runs when exception matches the filter
    printf("Caught exception\n");
}
// Execution continues here after handler
```

### Exception Filter Values

The expression in `__except(...)` must evaluate to one of:

| Value | Constant | Effect |
|---|---|---|
| 1 | `EXCEPTION_EXECUTE_HANDLER` | Run the `__except` block |
| 0 | `EXCEPTION_CONTINUE_SEARCH` | Don't handle, pass to next handler up the chain |
| -1 | `EXCEPTION_CONTINUE_EXECUTION` | Resume at the faulting instruction (dangerous) |

### GetExceptionCode and GetExceptionInformation

```c
__try {
    *(int*)0 = 0;
}
__except(MyFilter(GetExceptionInformation())) {
    DWORD code = GetExceptionCode();
    printf("Exception code: 0x%08lX\n", code);
}

// Filter function with full access to exception details:
LONG MyFilter(EXCEPTION_POINTERS *ep) {
    DWORD code = ep->ExceptionRecord->ExceptionCode;
    PVOID addr = ep->ExceptionRecord->ExceptionAddress;

    printf("Exception 0x%08lX at %p\n", code, addr);

    if (code == EXCEPTION_ACCESS_VIOLATION) {
        // ExceptionInformation[0]: 0=read, 1=write, 8=DEP
        // ExceptionInformation[1]: target address
        ULONG_PTR rw = ep->ExceptionRecord->ExceptionInformation[0];
        ULONG_PTR target = ep->ExceptionRecord->ExceptionInformation[1];
        printf("  %s at address %p\n",
            rw == 0 ? "Read" : rw == 1 ? "Write" : "DEP",
            (void*)target);
        return EXCEPTION_EXECUTE_HANDLER;
    }

    return EXCEPTION_CONTINUE_SEARCH;  // let something else handle it
}
```

### Common Exception Codes

| Constant | Value | Meaning |
|---|---|---|
| `EXCEPTION_ACCESS_VIOLATION` | 0xC0000005 | Read/write/execute of bad address |
| `EXCEPTION_BREAKPOINT` | 0x80000003 | INT 3 / `__debugbreak()` |
| `EXCEPTION_SINGLE_STEP` | 0x80000004 | Trap flag set |
| `EXCEPTION_ARRAY_BOUNDS_EXCEEDED` | 0xC000008C | Bound instruction check failed |
| `EXCEPTION_DATATYPE_MISALIGNMENT` | 0x80000002 | Unaligned access on strict-alignment arch |
| `EXCEPTION_FLT_DIVIDE_BY_ZERO` | 0xC000008E | Floating-point divide by zero |
| `EXCEPTION_FLT_OVERFLOW` | 0xC0000091 | FP overflow |
| `EXCEPTION_GUARD_PAGE` | 0x80000001 | Guard page access (used by stack growth) |
| `EXCEPTION_ILLEGAL_INSTRUCTION` | 0xC000001D | Invalid opcode |
| `EXCEPTION_INT_DIVIDE_BY_ZERO` | 0xC0000094 | Integer divide by zero |
| `EXCEPTION_INT_OVERFLOW` | 0xC0000095 | Integer overflow (INTO instruction) |
| `EXCEPTION_INVALID_DISPOSITION` | 0xC0000026 | Handler returned invalid disposition |
| `EXCEPTION_IN_PAGE_ERROR` | 0xC0000006 | Page fault on memory-mapped file |
| `EXCEPTION_PRIV_INSTRUCTION` | 0xC0000096 | Privileged instruction in user mode |
| `EXCEPTION_STACK_OVERFLOW` | 0xC00000FD | Stack overflow |
| `EXCEPTION_NONCONTINUABLE_EXCEPTION` | 0xC0000025 | Tried to continue non-continuable exception |
| `STATUS_HEAP_CORRUPTION` | 0xC0000374 | Heap corruption detected |
| `STATUS_STACK_BUFFER_OVERRUN` | 0xC0000409 | /GS stack cookie check failed |

Software-raised exceptions:
| Source | Code | Notes |
|---|---|---|
| C++ exception (MSVC) | 0xE06D7363 | "msc" in ASCII. `ExceptionInformation` contains throw info. |
| CLR exception (.NET) | 0xE0434352 | "CCR". Managed exception. |
| `RaiseException` | User-defined | Bit 29 should be set for application codes |
| `OutputDebugString` | 0x40010006 | `DBG_PRINTEXCEPTION_C` |
| `OutputDebugStringW` | 0x4001000A | `DBG_PRINTEXCEPTION_WIDE_C` |

### __try / __finally (Guaranteed Cleanup)

```c
HANDLE hFile = CreateFileA("test.txt", GENERIC_READ, 0, NULL, OPEN_EXISTING, 0, NULL);
if (hFile == INVALID_HANDLE_VALUE) return;

__try {
    // work with hFile
    // if anything here throws or returns, __finally still runs
    if (someCondition) return;  // __finally STILL runs
}
__finally {
    CloseHandle(hFile);
    if (AbnormalTermination()) {
        printf("Left __try block abnormally\n");
    }
}
```

**`AbnormalTermination()`** returns TRUE if `__try` exited via exception or `goto`/`return`/`break`/`continue` out of the block. Returns FALSE if execution fell through normally.

### Nesting __try / Combining __except and __finally

```c
// You CANNOT have both __except and __finally on the same __try.
// Nest them instead:

__try {
    __try {
        *(int*)0 = 0;
    }
    __except(EXCEPTION_EXECUTE_HANDLER) {
        printf("Caught: 0x%08lX\n", GetExceptionCode());
    }
}
__finally {
    printf("Cleanup always runs\n");
}
```

### Raising Your Own Exceptions

```c
// Set bit 29 for application-defined codes
#define MY_EXCEPTION_CODE 0xE0000001

RaiseException(
    MY_EXCEPTION_CODE,  // exception code
    0,                  // flags (EXCEPTION_NONCONTINUABLE to prevent CONTINUE_EXECUTION)
    0,                  // number of arguments
    NULL                // arguments array (ULONG_PTR*)
);

// With arguments:
ULONG_PTR args[2] = { (ULONG_PTR)"context string", 42 };
RaiseException(MY_EXCEPTION_CODE, 0, 2, args);
```

### SEH Gotchas

1. **Cannot use SEH with C++ objects that have destructors in the same function** (MSVC). Use `/EHa` to enable SEH+C++ interop, but understand the implications.

2. **`EXCEPTION_CONTINUE_EXECUTION` is dangerous.** Unless you actually fix the condition that caused the fault (e.g., commit a page, map memory), you'll infinite-loop.

3. **Stack overflow handling** requires special care:
```c
__try {
    recursive_function();
}
__except(GetExceptionCode() == EXCEPTION_STACK_OVERFLOW ?
         EXCEPTION_EXECUTE_HANDLER : EXCEPTION_CONTINUE_SEARCH) {
    // Stack is nearly gone. You can't do much here.
    // Call _resetstkoflw() to restore the guard page, or just terminate.
    _resetstkoflw();
    printf("Stack overflow recovered\n");
}
```

4. **SEH frames on x64** don't use fs:[0] chain like x86. They use table-based unwinding (.pdata/.xdata sections). This matters for manual SEH installation in shellcode.

---

## Vectored Exception Handling (VEH)

VEH handlers run BEFORE frame-based SEH handlers. They're process-wide, not per-thread.

### Adding/Removing Handlers

```c
LONG CALLBACK VectoredHandler(EXCEPTION_POINTERS *ep) {
    DWORD code = ep->ExceptionRecord->ExceptionCode;
    PVOID addr = ep->ExceptionRecord->ExceptionAddress;

    printf("[VEH] Exception 0x%08lX at %p\n", code, addr);

    // Can inspect/modify context (registers):
    // ep->ContextRecord->Rip (x64) or ep->ContextRecord->Eip (x86)

    if (code == EXCEPTION_BREAKPOINT) {
        // Skip the INT3 instruction
#ifdef _WIN64
        ep->ContextRecord->Rip++;
#else
        ep->ContextRecord->Eip++;
#endif
        return EXCEPTION_CONTINUE_EXECUTION;
    }

    return EXCEPTION_CONTINUE_SEARCH;
}

// Register handler
// First param: 1 = insert at head of list (called first)
//              0 = insert at tail (called last among VEH handlers)
PVOID handle = AddVectoredExceptionHandler(1, VectoredHandler);

// Remove when done
RemoveVectoredExceptionHandler(handle);
```

### Vectored Continue Handlers

Called after an exception is handled (disposition is EXCEPTION_CONTINUE_EXECUTION), but before execution resumes:

```c
PVOID handle = AddVectoredContinueHandler(1, ContinueHandler);
// ...
RemoveVectoredContinueHandler(handle);
```

### Exception Dispatch Order

1. Debugger first chance (`WaitForDebugEvent` with `EXCEPTION_DEBUG_EVENT`)
2. **Vectored Exception Handlers** (in order of registration, head-first)
3. SEH handlers (frame-based, innermost `__except` first, walking up)
4. Debugger last chance
5. `UnhandledExceptionFilter` / `SetUnhandledExceptionFilter` handler
6. Process termination (`EXCEPTION_CONTINUE_SEARCH` from all handlers)

### VEH Security Uses

```c
// Anti-debug: detect hardware breakpoints
LONG CALLBACK HwbpChecker(EXCEPTION_POINTERS *ep) {
    CONTEXT *ctx = ep->ContextRecord;
    if (ctx->Dr0 || ctx->Dr1 || ctx->Dr2 || ctx->Dr3) {
        // Hardware breakpoints set -- debugger detected
        ExitProcess(1);
    }
    return EXCEPTION_CONTINUE_SEARCH;
}

// Page guard hooking: set PAGE_GUARD, catch EXCEPTION_GUARD_PAGE in VEH
// to intercept access to specific memory regions

// INT 2D anti-debug: kernel debugger check
// Raises EXCEPTION_BREAKPOINT but skips 1 byte if no kernel debugger
```

---

## SetUnhandledExceptionFilter

Last resort handler before process terminates. Used for crash reporting.

```c
LONG WINAPI MyCrashHandler(EXCEPTION_POINTERS *ep) {
    DWORD code = ep->ExceptionRecord->ExceptionCode;
    PVOID addr = ep->ExceptionRecord->ExceptionAddress;

    fprintf(stderr, "=== UNHANDLED EXCEPTION ===\n");
    fprintf(stderr, "Code: 0x%08lX\n", code);
    fprintf(stderr, "Address: %p\n", addr);

#ifdef _WIN64
    CONTEXT *ctx = ep->ContextRecord;
    fprintf(stderr, "RIP: 0x%016llX\n", ctx->Rip);
    fprintf(stderr, "RSP: 0x%016llX\n", ctx->Rsp);
    fprintf(stderr, "RAX: 0x%016llX\n", ctx->Rax);
    fprintf(stderr, "RCX: 0x%016llX\n", ctx->Rcx);
    fprintf(stderr, "RDX: 0x%016llX\n", ctx->Rdx);
    fprintf(stderr, "R8:  0x%016llX\n", ctx->R8);
    fprintf(stderr, "R9:  0x%016llX\n", ctx->R9);
#else
    CONTEXT *ctx = ep->ContextRecord;
    fprintf(stderr, "EIP: 0x%08lX\n", ctx->Eip);
    fprintf(stderr, "ESP: 0x%08lX\n", ctx->Esp);
    fprintf(stderr, "EAX: 0x%08lX\n", ctx->Eax);
#endif

    // Write minidump
    WriteCrashDump(ep);

    return EXCEPTION_EXECUTE_HANDLER;  // terminate process
    // or EXCEPTION_CONTINUE_SEARCH to let Windows Error Reporting handle it
}

// Install
LPTOP_LEVEL_EXCEPTION_FILTER prev = SetUnhandledExceptionFilter(MyCrashHandler);

// Gotcha: some DLLs (CRT, .NET) replace this. Check if your handler is still set.
// Anti-tamper: hook SetUnhandledExceptionFilter to prevent replacement.
```

### Writing a Minidump

```c
#include <dbghelp.h>
// Link: -ldbghelp or #pragma comment(lib, "dbghelp")

BOOL WriteCrashDump(EXCEPTION_POINTERS *ep) {
    HANDLE hFile = CreateFileA("crash.dmp", GENERIC_WRITE, 0, NULL,
                               CREATE_ALWAYS, FILE_ATTRIBUTE_NORMAL, NULL);
    if (hFile == INVALID_HANDLE_VALUE) return FALSE;

    MINIDUMP_EXCEPTION_INFORMATION mei;
    mei.ThreadId = GetCurrentThreadId();
    mei.ExceptionPointers = ep;
    mei.ClientPointers = FALSE;

    BOOL ok = MiniDumpWriteDump(
        GetCurrentProcess(),
        GetCurrentProcessId(),
        hFile,
        MiniDumpWithFullMemory,  // or MiniDumpNormal for smaller dumps
        ep ? &mei : NULL,
        NULL, NULL);

    CloseHandle(hFile);
    return ok;
}
```

---

## Decoding Crash Addresses

### Identifying the Module

```c
// Given a crash address, find which module it belongs to:
HMODULE hMod = NULL;
GetModuleHandleExA(
    GET_MODULE_HANDLE_EX_FLAG_FROM_ADDRESS | GET_MODULE_HANDLE_EX_FLAG_UNCHANGED_REFCOUNT,
    (LPCSTR)crashAddress,
    &hMod);

if (hMod) {
    char modPath[MAX_PATH];
    GetModuleFileNameA(hMod, modPath, MAX_PATH);
    ULONG_PTR offset = (ULONG_PTR)crashAddress - (ULONG_PTR)hMod;
    printf("Crash in %s + 0x%IX\n", modPath, offset);
}
```

### Walking the Stack

```c
#include <dbghelp.h>

void PrintStackTrace(CONTEXT *ctx) {
    HANDLE hProcess = GetCurrentProcess();
    HANDLE hThread = GetCurrentThread();

    SymInitialize(hProcess, NULL, TRUE);

    STACKFRAME64 frame = { 0 };
#ifdef _WIN64
    frame.AddrPC.Offset = ctx->Rip;
    frame.AddrFrame.Offset = ctx->Rbp;
    frame.AddrStack.Offset = ctx->Rsp;
    DWORD machineType = IMAGE_FILE_MACHINE_AMD64;
#else
    frame.AddrPC.Offset = ctx->Eip;
    frame.AddrFrame.Offset = ctx->Ebp;
    frame.AddrStack.Offset = ctx->Esp;
    DWORD machineType = IMAGE_FILE_MACHINE_I386;
#endif
    frame.AddrPC.Mode = AddrModeFlat;
    frame.AddrFrame.Mode = AddrModeFlat;
    frame.AddrStack.Mode = AddrModeFlat;

    for (int i = 0; i < 64; i++) {
        if (!StackWalk64(machineType, hProcess, hThread, &frame,
                         ctx, NULL, SymFunctionTableAccess64,
                         SymGetModuleBase64, NULL))
            break;

        if (frame.AddrPC.Offset == 0) break;

        // Resolve symbol name
        char symbolBuf[sizeof(SYMBOL_INFO) + MAX_SYM_NAME];
        SYMBOL_INFO *sym = (SYMBOL_INFO*)symbolBuf;
        sym->SizeOfStruct = sizeof(SYMBOL_INFO);
        sym->MaxNameLen = MAX_SYM_NAME;

        DWORD64 displacement = 0;
        if (SymFromAddr(hProcess, frame.AddrPC.Offset, &displacement, sym)) {
            printf("  %s+0x%llX\n", sym->Name, displacement);
        } else {
            printf("  0x%016llX\n", frame.AddrPC.Offset);
        }
    }

    SymCleanup(hProcess);
}
```

### RVA to File Offset

For correlating crash addresses with static analysis (IDA, Ghidra):

```c
// RVA = crashAddress - moduleBaseAddress
// The RVA can be looked up directly in IDA/Ghidra (they use RVA by default)

// To convert RVA to file offset (for hex editors):
// Walk PE section headers and find which section contains the RVA
// FileOffset = RVA - SectionVirtualAddress + SectionRawDataPointer
```

---

## Error Handling Quick Reference

| API Pattern | Return on Success | Return on Failure | Error Source |
|---|---|---|---|
| `CreateFile` | Valid `HANDLE` | `INVALID_HANDLE_VALUE` | `GetLastError()` |
| `OpenProcess` | Valid `HANDLE` | `NULL` | `GetLastError()` |
| `ReadFile` | `TRUE` | `FALSE` | `GetLastError()` |
| `VirtualAlloc` | Non-NULL pointer | `NULL` | `GetLastError()` |
| `RegOpenKeyEx` | `ERROR_SUCCESS` | Error code directly | Return value IS the error |
| `NtQuerySystemInformation` | `STATUS_SUCCESS` | `NTSTATUS` | Return value IS the error |
| `CoCreateInstance` | `S_OK` | `HRESULT` | Return value IS the error |
| `socket()` | Valid `SOCKET` | `INVALID_SOCKET` | `WSAGetLastError()` |
| `connect()` | 0 | `SOCKET_ERROR` (-1) | `WSAGetLastError()` |
| `send()/recv()` | Byte count | `SOCKET_ERROR` | `WSAGetLastError()` |
| `recv()` | 0 = graceful close | `SOCKET_ERROR` | `WSAGetLastError()` |
| `malloc` | Non-NULL | `NULL` | `errno` |
| `HeapAlloc` | Non-NULL | `NULL` | `GetLastError()` (if `HEAP_GENERATE_EXCEPTIONS` not set) |

### Registry Functions Return Error Directly

```c
// Registry functions DON'T use GetLastError -- they return the error code
LONG result = RegOpenKeyExA(HKEY_LOCAL_MACHINE, "SOFTWARE\\Foo", 0, KEY_READ, &hKey);
if (result != ERROR_SUCCESS) {
    // result IS the error code, not GetLastError()
    printf("RegOpenKeyEx failed: %ld\n", result);
}
```
