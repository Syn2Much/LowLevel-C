# Common WinAPI Patterns Reference

## Dynamic Function Resolution (GetProcAddress)

Resolve functions at runtime to avoid static imports (which show up in the IAT).

```c
#include <windows.h>

// 1. Define the function pointer typedef
typedef NTSTATUS (NTAPI *pNtQueryInformationProcess)(
    HANDLE ProcessHandle,
    ULONG  ProcessInformationClass,
    PVOID  ProcessInformation,
    ULONG  ProcessInformationLength,
    PULONG ReturnLength
);

// 2. Resolve at runtime
HMODULE h_ntdll = GetModuleHandleA("ntdll.dll");
if (!h_ntdll) {
    // ntdll.dll is always loaded — this should never fail
    return;
}

pNtQueryInformationProcess NtQueryInformationProcess =
    (pNtQueryInformationProcess)GetProcAddress(h_ntdll, "NtQueryInformationProcess");

if (!NtQueryInformationProcess) {
    // Function not found (wrong OS version, etc.)
    return;
}

// 3. Call it
NTSTATUS status = NtQueryInformationProcess(
    GetCurrentProcess(), ProcessDebugPort, &debug_port, sizeof(debug_port), NULL
);
```

**GetModuleHandleA vs LoadLibraryA**: `GetModuleHandle` returns a handle to an already-loaded module (no ref count increment). `LoadLibrary` loads the DLL if it's not loaded and increments the ref count — you must call `FreeLibrary` later. For ntdll.dll and kernel32.dll, always use `GetModuleHandle` — they're always loaded.

### Hashing Function Names

To avoid plaintext function name strings in the binary:

```c
// djb2 hash
DWORD hash_string(const char *str) {
    DWORD hash = 5381;
    int c;
    while ((c = *str++))
        hash = ((hash << 5) + hash) + c;
    return hash;
}

// Resolve by walking the export table (see PE section below)
// and comparing hashes instead of strcmp
```

---

## Runtime Linking to ntdll Functions

ntdll.dll is the lowest user-mode layer. Many undocumented/semi-documented functions live here.

```c
// Common ntdll types
typedef LONG NTSTATUS;
#define NT_SUCCESS(status) ((NTSTATUS)(status) >= 0)

// Resolve commonly used functions
typedef NTSTATUS (NTAPI *pNtAllocateVirtualMemory)(
    HANDLE    ProcessHandle,
    PVOID     *BaseAddress,
    ULONG_PTR ZeroBits,
    PSIZE_T   RegionSize,
    ULONG     AllocationType,
    ULONG     Protect
);

typedef NTSTATUS (NTAPI *pNtWriteVirtualMemory)(
    HANDLE  ProcessHandle,
    PVOID   BaseAddress,
    PVOID   Buffer,
    SIZE_T  NumberOfBytesToWrite,
    PSIZE_T NumberOfBytesWritten
);

typedef NTSTATUS (NTAPI *pNtCreateThreadEx)(
    PHANDLE     ThreadHandle,
    ACCESS_MASK DesiredAccess,
    PVOID       ObjectAttributes,
    HANDLE      ProcessHandle,
    PVOID       StartRoutine,
    PVOID       Argument,
    ULONG       CreateFlags,
    SIZE_T      ZeroBits,
    SIZE_T      StackSize,
    SIZE_T      MaximumStackSize,
    PVOID       AttributeList
);

typedef struct {
    pNtAllocateVirtualMemory NtAllocateVirtualMemory;
    pNtWriteVirtualMemory    NtWriteVirtualMemory;
    pNtCreateThreadEx        NtCreateThreadEx;
} ntdll_funcs_t;

BOOL resolve_ntdll(ntdll_funcs_t *funcs) {
    HMODULE h = GetModuleHandleA("ntdll.dll");
    if (!h) return FALSE;

    funcs->NtAllocateVirtualMemory =
        (pNtAllocateVirtualMemory)GetProcAddress(h, "NtAllocateVirtualMemory");
    funcs->NtWriteVirtualMemory =
        (pNtWriteVirtualMemory)GetProcAddress(h, "NtWriteVirtualMemory");
    funcs->NtCreateThreadEx =
        (pNtCreateThreadEx)GetProcAddress(h, "NtCreateThreadEx");

    return funcs->NtAllocateVirtualMemory &&
           funcs->NtWriteVirtualMemory &&
           funcs->NtCreateThreadEx;
}
```

---

## Sleep and Timing Patterns

### Sleep

```c
Sleep(1000);    // Sleep 1 second. Resolution is ~15.6ms by default.
Sleep(0);       // Yield timeslice to another thread of equal priority.
SleepEx(1000, TRUE);  // Alertable sleep — can be interrupted by APCs.
```

**Gotcha**: `Sleep(1)` does not sleep for 1ms. Default timer resolution is ~15.6ms. To get higher resolution:

```c
// Requires linking winmm.lib
#include <timeapi.h>
timeBeginPeriod(1);  // Set timer resolution to 1ms (system-wide, affects power)
Sleep(1);            // Now actually ~1ms
timeEndPeriod(1);    // Restore when done
```

Or use `NtSetTimerResolution` from ntdll for finer control.

### GetTickCount64

```c
ULONGLONG start = GetTickCount64();
// ... work ...
ULONGLONG elapsed_ms = GetTickCount64() - start;
```

Millisecond resolution (actually ~15.6ms granularity). Doesn't wrap (64-bit). Good enough for coarse timing.

`GetTickCount()` (32-bit) wraps every ~49.7 days. Always prefer `GetTickCount64`.

### QueryPerformanceCounter (QPC)

High-resolution timing. Microsecond or better precision.

```c
LARGE_INTEGER freq, start, end;
QueryPerformanceFrequency(&freq);  // Counts per second (call once, cache it)
QueryPerformanceCounter(&start);

// ... work ...

QueryPerformanceCounter(&end);
double elapsed_sec = (double)(end.QuadPart - start.QuadPart) / (double)freq.QuadPart;
double elapsed_us = elapsed_sec * 1000000.0;
printf("Elapsed: %.2f us\n", elapsed_us);
```

**Gotcha**: QPC is monotonic and TSC-based on modern Windows. It does not drift across cores (fixed since Vista). Safe to use cross-thread.

---

## Console Allocation for GUI Apps

GUI subsystem applications (`/SUBSYSTEM:WINDOWS`) don't have a console by default. Allocate one for debug output:

```c
#include <windows.h>
#include <stdio.h>

void attach_console(void) {
    if (!AllocConsole()) {
        // If we're already attached (e.g., launched from cmd), try attaching to parent
        AttachConsole(ATTACH_PARENT_PROCESS);
    }

    FILE *fp;
    freopen_s(&fp, "CONOUT$", "w", stdout);
    freopen_s(&fp, "CONOUT$", "w", stderr);
    freopen_s(&fp, "CONIN$", "r", stdin);

    // Optional: set console title
    SetConsoleTitleA("Debug Console");
}
```

---

## ANSI vs Unicode Wrapper Pattern (TCHAR)

Most WinAPI functions have A (ANSI) and W (Wide/Unicode) variants. `CreateFileA` vs `CreateFileW`. The `TCHAR` mechanism lets you write code that compiles as either:

```c
#include <tchar.h>

// _T() / TEXT() wraps string literals
// TCHAR resolves to char or wchar_t
// _tprintf resolves to printf or wprintf

int _tmain(int argc, TCHAR *argv[]) {
    TCHAR filename[] = _T("output.txt");
    HANDLE h = CreateFile(filename, GENERIC_WRITE, 0, NULL,
                          CREATE_ALWAYS, FILE_ATTRIBUTE_NORMAL, NULL);
    // CreateFile resolves to CreateFileA or CreateFileW based on UNICODE define
    if (h == INVALID_HANDLE_VALUE) {
        _tprintf(_T("Failed: %lu\n"), GetLastError());
        return 1;
    }
    CloseHandle(h);
    return 0;
}
```

**Pragmatic advice**: Just use the A (ANSI) functions directly unless you actually need Unicode path support. TCHAR adds complexity for diminishing returns in most security tooling. If you need Unicode, use the W functions explicitly.

---

## Buffer Query Pattern (Two-Call Pattern)

Many WinAPI functions follow: call with NULL buffer to get required size, allocate, call again.

```c
// Example: GetTokenInformation
HANDLE h_token;
OpenProcessToken(GetCurrentProcess(), TOKEN_QUERY, &h_token);

// First call: get required size
DWORD size = 0;
GetTokenInformation(h_token, TokenUser, NULL, 0, &size);
// Expected to fail with ERROR_INSUFFICIENT_BUFFER

if (GetLastError() != ERROR_INSUFFICIENT_BUFFER) {
    CloseHandle(h_token);
    return;
}

// Allocate
TOKEN_USER *token_user = (TOKEN_USER *)malloc(size);
if (!token_user) {
    CloseHandle(h_token);
    return;
}

// Second call: get actual data
if (!GetTokenInformation(h_token, TokenUser, token_user, size, &size)) {
    free(token_user);
    CloseHandle(h_token);
    return;
}

// Use token_user->User.Sid ...

free(token_user);
CloseHandle(h_token);
```

This pattern appears in: `GetTokenInformation`, `QueryServiceStatusEx`, `EnumProcesses`, `GetExtendedTcpTable`, `LookupAccountSidA`, `GetAdaptersInfo`, `RegQueryValueExA`, and dozens more.

---

## Handle Cleanup with goto Pattern

The `goto cleanup` pattern is idiomatic C for multi-resource cleanup:

```c
BOOL do_work(void) {
    BOOL result = FALSE;
    HANDLE h_file = INVALID_HANDLE_VALUE;
    HANDLE h_mapping = NULL;
    LPVOID view = NULL;

    h_file = CreateFileA("target.bin", GENERIC_READ, FILE_SHARE_READ,
                         NULL, OPEN_EXISTING, 0, NULL);
    if (h_file == INVALID_HANDLE_VALUE) goto cleanup;

    h_mapping = CreateFileMappingA(h_file, NULL, PAGE_READONLY, 0, 0, NULL);
    if (!h_mapping) goto cleanup;

    view = MapViewOfFile(h_mapping, FILE_MAP_READ, 0, 0, 0);
    if (!view) goto cleanup;

    // Work with the mapped view
    printf("First byte: 0x%02X\n", ((BYTE *)view)[0]);
    result = TRUE;

cleanup:
    if (view) UnmapViewOfFile(view);
    if (h_mapping) CloseHandle(h_mapping);
    if (h_file != INVALID_HANDLE_VALUE) CloseHandle(h_file);
    return result;
}
```

Initialize all handles to their "invalid" value at the top. Each cleanup checks before acting.

**Note**: `INVALID_HANDLE_VALUE` is `(HANDLE)-1`, not `NULL`. Some functions return `NULL` on failure (e.g., `CreateFileMapping`), others return `INVALID_HANDLE_VALUE` (e.g., `CreateFile`). Check the docs per function.

---

## RAII-like Cleanup with __try/__finally (SEH)

MSVC extension. The `__finally` block runs whether the `__try` block exits normally, via `return`, or via exception.

```c
BOOL process_file(const char *path) {
    HANDLE h_file = INVALID_HANDLE_VALUE;
    BYTE *buffer = NULL;
    BOOL success = FALSE;

    __try {
        h_file = CreateFileA(path, GENERIC_READ, FILE_SHARE_READ,
                             NULL, OPEN_EXISTING, 0, NULL);
        if (h_file == INVALID_HANDLE_VALUE) return FALSE;  // __finally still runs

        DWORD file_size = GetFileSize(h_file, NULL);
        buffer = (BYTE *)malloc(file_size);
        if (!buffer) return FALSE;

        DWORD bytes_read;
        if (!ReadFile(h_file, buffer, file_size, &bytes_read, NULL))
            return FALSE;

        // Process buffer...
        success = TRUE;
    }
    __finally {
        // Always executes
        free(buffer);  // free(NULL) is safe
        if (h_file != INVALID_HANDLE_VALUE) CloseHandle(h_file);
    }

    return success;
}
```

**Gotcha**: `__try/__finally` is MSVC-specific (SEH). Not portable. The `goto cleanup` pattern works everywhere. Pick one style per project and stick with it.

Cannot use `__try/__finally` in the same function as C++ objects with destructors, or with other C++ exception handling.

---

## Working with Wide Strings

### Basic Operations

```c
#include <wchar.h>

wchar_t wide_str[] = L"Hello, World";

size_t len = wcslen(wide_str);                   // Length in characters (not bytes)
wcscpy_s(dest, dest_size, wide_str);             // Safe copy
wcscat_s(dest, dest_size, L" appended");         // Safe concatenation
int cmp = wcscmp(wide_str, L"Hello, World");     // Compare (0 = equal)
int cmp = _wcsicmp(wide_str, L"hello, world");   // Case-insensitive compare
wchar_t *pos = wcsstr(wide_str, L"World");       // Substring search
```

### MultiByteToWideChar

ANSI/UTF-8 to UTF-16 conversion.

```c
// Convert UTF-8 string to wide string
const char *utf8_str = "Hello, \xe4\xb8\x96\xe7\x95\x8c";  // "Hello, 世界" in UTF-8

// First call: get required buffer size (in wchar_t count, including null terminator if you include it)
int wide_len = MultiByteToWideChar(CP_UTF8, 0, utf8_str, -1, NULL, 0);
// -1 for cbMultiByte means "string is null-terminated, include the null in the count"
if (wide_len == 0) {
    // GetLastError(): ERROR_INVALID_PARAMETER, ERROR_NO_UNICODE_TRANSLATION
    return;
}

wchar_t *wide_str = (wchar_t *)malloc(wide_len * sizeof(wchar_t));
if (!wide_str) return;

// Second call: do the conversion
int result = MultiByteToWideChar(CP_UTF8, 0, utf8_str, -1, wide_str, wide_len);
if (result == 0) {
    free(wide_str);
    return;
}

// wide_str is now a null-terminated UTF-16 string
wprintf(L"%s\n", wide_str);
free(wide_str);
```

### WideCharToMultiByte

UTF-16 to ANSI/UTF-8 conversion.

```c
const wchar_t *wide_str = L"Hello, 世界";

// First call: get required buffer size in bytes
int utf8_len = WideCharToMultiByte(CP_UTF8, 0, wide_str, -1, NULL, 0, NULL, NULL);
if (utf8_len == 0) return;

char *utf8_str = (char *)malloc(utf8_len);
if (!utf8_str) return;

// Second call: do the conversion
int result = WideCharToMultiByte(CP_UTF8, 0, wide_str, -1, utf8_str, utf8_len, NULL, NULL);
if (result == 0) {
    free(utf8_str);
    return;
}

printf("%s\n", utf8_str);
free(utf8_str);
```

### Common Code Pages

| Constant | Value | Meaning |
|----------|-------|---------|
| `CP_ACP` | 0 | System default ANSI code page |
| `CP_UTF8` | 65001 | UTF-8 |
| `CP_UTF7` | 65000 | UTF-7 (rare) |

### Gotchas

- `WideCharToMultiByte` with `CP_ACP`: the last two params (`lpDefaultChar`, `lpUsedDefaultChar`) specify what to do when a wide char can't be represented. For `CP_UTF8`, these **must** be `NULL` or the function fails.
- String length in `wchar_t` units != byte count. Always multiply by `sizeof(wchar_t)` for allocation.
- `-1` for the input length means "null-terminated, process the whole string including null." If you pass an explicit length, the output won't be null-terminated unless you counted the null.

---

## Privilege Escalation Check Pattern

### Check if Running as Administrator

```c
BOOL is_admin(void) {
    BOOL is_member = FALSE;
    SID_IDENTIFIER_AUTHORITY nt_authority = SECURITY_NT_AUTHORITY;
    PSID admin_group = NULL;

    if (!AllocateAndInitializeSid(&nt_authority, 2,
            SECURITY_BUILTIN_DOMAIN_RID, DOMAIN_ALIAS_RID_ADMINS,
            0, 0, 0, 0, 0, 0, &admin_group)) {
        return FALSE;
    }

    CheckTokenMembership(NULL, admin_group, &is_member);
    FreeSid(admin_group);
    return is_member;
}
```

### Check if Process is Elevated (UAC)

```c
BOOL is_elevated(void) {
    HANDLE h_token = NULL;
    TOKEN_ELEVATION elevation;
    DWORD size = sizeof(elevation);

    if (!OpenProcessToken(GetCurrentProcess(), TOKEN_QUERY, &h_token))
        return FALSE;

    BOOL result = GetTokenInformation(h_token, TokenElevation,
                                      &elevation, sizeof(elevation), &size);
    CloseHandle(h_token);

    return result && elevation.TokenIsElevated;
}
```

### Get Integrity Level

```c
typedef enum {
    INTEGRITY_UNKNOWN   = -1,
    INTEGRITY_UNTRUSTED = 0,     // 0x0000
    INTEGRITY_LOW       = 1,     // 0x1000
    INTEGRITY_MEDIUM    = 2,     // 0x2000
    INTEGRITY_HIGH      = 3,     // 0x3000
    INTEGRITY_SYSTEM    = 4      // 0x4000
} integrity_t;

integrity_t get_integrity_level(void) {
    HANDLE h_token = NULL;
    DWORD size = 0;
    integrity_t level = INTEGRITY_UNKNOWN;

    if (!OpenProcessToken(GetCurrentProcess(), TOKEN_QUERY, &h_token))
        return INTEGRITY_UNKNOWN;

    GetTokenInformation(h_token, TokenIntegrityLevel, NULL, 0, &size);
    if (GetLastError() != ERROR_INSUFFICIENT_BUFFER) {
        CloseHandle(h_token);
        return INTEGRITY_UNKNOWN;
    }

    TOKEN_MANDATORY_LABEL *tml = (TOKEN_MANDATORY_LABEL *)malloc(size);
    if (!tml) {
        CloseHandle(h_token);
        return INTEGRITY_UNKNOWN;
    }

    if (GetTokenInformation(h_token, TokenIntegrityLevel, tml, size, &size)) {
        DWORD rid = *GetSidSubAuthority(tml->Label.Sid,
                     *GetSidSubAuthorityCount(tml->Label.Sid) - 1);

        if (rid < SECURITY_MANDATORY_LOW_RID)           level = INTEGRITY_UNTRUSTED;
        else if (rid < SECURITY_MANDATORY_MEDIUM_RID)    level = INTEGRITY_LOW;
        else if (rid < SECURITY_MANDATORY_HIGH_RID)      level = INTEGRITY_MEDIUM;
        else if (rid < SECURITY_MANDATORY_SYSTEM_RID)    level = INTEGRITY_HIGH;
        else                                             level = INTEGRITY_SYSTEM;
    }

    free(tml);
    CloseHandle(h_token);
    return level;
}
```

---

## Self-Delete Pattern

Delete the running executable after it exits. The trick: you can't delete a running EXE directly, but you can rename it, then delete.

### Method 1: Rename + Delete (Windows 10 1903+)

```c
#include <windows.h>
#include <stdio.h>

// Uses FILE_RENAME_INFO with FileRenameInfo to rename the primary data stream,
// then delete the file.

typedef struct {
    union {
        BOOLEAN ReplaceIfExists;
        DWORD Flags;            // FILE_RENAME_FLAG_REPLACE_IF_EXISTS etc.
    } DUMMYUNIONNAME;
    HANDLE RootDirectory;
    DWORD FileNameLength;
    WCHAR FileName[1];
} MY_FILE_RENAME_INFO;

BOOL self_delete(void) {
    WCHAR path[MAX_PATH];
    GetModuleFileNameW(NULL, path, MAX_PATH);

    // Open the file
    HANDLE h_file = CreateFileW(path, DELETE, 0, NULL, OPEN_EXISTING,
                                FILE_ATTRIBUTE_NORMAL, NULL);
    if (h_file == INVALID_HANDLE_VALUE) return FALSE;

    // Rename the default data stream to something else
    // This "detaches" the filename from the data, allowing deletion
    const wchar_t new_stream[] = L":deadbeef";
    size_t rename_size = sizeof(FILE_RENAME_INFO) + sizeof(new_stream);
    FILE_RENAME_INFO *rename_info = (FILE_RENAME_INFO *)calloc(1, rename_size);
    if (!rename_info) {
        CloseHandle(h_file);
        return FALSE;
    }

    rename_info->FileNameLength = sizeof(new_stream) - sizeof(WCHAR);
    memcpy(rename_info->FileName, new_stream, sizeof(new_stream));

    BOOL ok = SetFileInformationByHandle(h_file, FileRenameInfo,
                                          rename_info, (DWORD)rename_size);
    free(rename_info);

    if (!ok) {
        CloseHandle(h_file);
        return FALSE;
    }

    // Now mark for delete-on-close
    CloseHandle(h_file);

    // Re-open after rename
    h_file = CreateFileW(path, DELETE, 0, NULL, OPEN_EXISTING,
                         FILE_ATTRIBUTE_NORMAL, NULL);
    if (h_file == INVALID_HANDLE_VALUE) return FALSE;

    FILE_DISPOSITION_INFO disp = { .DeleteFile = TRUE };
    ok = SetFileInformationByHandle(h_file, FileDispositionInfo,
                                     &disp, sizeof(disp));
    CloseHandle(h_file);
    return ok;
}
```

### Method 2: cmd.exe Deferred Delete (Classic)

```c
BOOL self_delete_cmd(void) {
    char path[MAX_PATH];
    GetModuleFileNameA(NULL, path, MAX_PATH);

    char cmd[MAX_PATH * 2];
    // /C = execute and exit, /Q = quiet
    // ping is used as a delay (each ping ~1 sec)
    snprintf(cmd, sizeof(cmd),
        "cmd.exe /C ping 127.0.0.1 -n 2 > nul & del /F /Q \"%s\"", path);

    STARTUPINFOA si = { .cb = sizeof(si) };
    PROCESS_INFORMATION pi = {0};

    BOOL ok = CreateProcessA(NULL, cmd, NULL, NULL, FALSE,
                             CREATE_NO_WINDOW, NULL, NULL, &si, &pi);
    if (ok) {
        CloseHandle(pi.hProcess);
        CloseHandle(pi.hThread);
    }
    return ok;
}
```

---

## Anti-Debug Checks

### IsDebuggerPresent

Checks the `BeingDebugged` flag in the PEB. Trivial to bypass (patch PEB or hook the function).

```c
if (IsDebuggerPresent()) {
    // Debugger attached
    ExitProcess(1);
}
```

### CheckRemoteDebuggerPresent

Uses `NtQueryInformationProcess` under the hood. Detects debuggers attached from another process.

```c
BOOL debugger_present = FALSE;
CheckRemoteDebuggerPresent(GetCurrentProcess(), &debugger_present);
if (debugger_present) {
    ExitProcess(1);
}
```

### NtQueryInformationProcess — ProcessDebugPort

Lower-level. Harder to hook because it's a syscall.

```c
typedef NTSTATUS (NTAPI *pNtQueryInformationProcess)(
    HANDLE, ULONG, PVOID, ULONG, PULONG
);

#define ProcessDebugPort 7

void check_debug_port(void) {
    pNtQueryInformationProcess NtQIP =
        (pNtQueryInformationProcess)GetProcAddress(
            GetModuleHandleA("ntdll.dll"), "NtQueryInformationProcess");
    if (!NtQIP) return;

    DWORD_PTR debug_port = 0;
    NTSTATUS status = NtQIP(GetCurrentProcess(), ProcessDebugPort,
                            &debug_port, sizeof(debug_port), NULL);

    if (status == 0 && debug_port != 0) {
        // Debugger detected
        ExitProcess(1);
    }
}
```

Other useful `ProcessInformationClass` values:
- `ProcessDebugObjectHandle` (30): Non-zero if debug object exists
- `ProcessDebugFlags` (31): 0 if being debugged (inverted logic)

### NtQueryInformationProcess — ProcessDebugObjectHandle

```c
#define ProcessDebugObjectHandle 30

HANDLE debug_object = NULL;
NTSTATUS status = NtQIP(GetCurrentProcess(), ProcessDebugObjectHandle,
                        &debug_object, sizeof(debug_object), NULL);
// If status == 0 (STATUS_SUCCESS), a debug object exists = debugger attached
if (status == 0) {
    ExitProcess(1);
}
```

---

## Timing-Based Anti-Debug

Debuggers slow execution. Measure time deltas around code blocks.

### GetTickCount64 Delta

```c
ULONGLONG t1 = GetTickCount64();

// Code that should run fast
volatile int x = 0;
for (int i = 0; i < 100; i++) x += i;

ULONGLONG t2 = GetTickCount64();

if ((t2 - t1) > 50) {
    // Took way too long — likely being stepped through
    ExitProcess(1);
}
```

### QueryPerformanceCounter Delta

Higher resolution, harder to fake.

```c
LARGE_INTEGER freq, t1, t2;
QueryPerformanceFrequency(&freq);
QueryPerformanceCounter(&t1);

// Dummy work
volatile int x = 0;
for (int i = 0; i < 1000; i++) x += i;

QueryPerformanceCounter(&t2);
double elapsed_ms = (double)(t2.QuadPart - t1.QuadPart) / (double)freq.QuadPart * 1000.0;

if (elapsed_ms > 10.0) {
    ExitProcess(1);
}
```

### RDTSC (Inline Assembly — x86/x64)

```c
// MSVC intrinsic
#include <intrin.h>

unsigned __int64 t1 = __rdtsc();
// ... code ...
unsigned __int64 t2 = __rdtsc();

if ((t2 - t1) > 100000) {
    // Threshold depends on CPU speed and workload
    ExitProcess(1);
}
```

**Gotcha**: Hypervisors and some anti-cheat solutions can intercept RDTSC (VM exit on RDTSC).

---

## Parent Process Check

Verify who launched you. Useful for detecting if launched from a debugger vs explorer.exe.

```c
#include <windows.h>
#include <tlhelp32.h>

DWORD get_parent_pid(void) {
    DWORD pid = GetCurrentProcessId();
    DWORD ppid = 0;

    HANDLE h_snap = CreateToolhelp32Snapshot(TH32CS_SNAPPROCESS, 0);
    if (h_snap == INVALID_HANDLE_VALUE) return 0;

    PROCESSENTRY32 pe = { .dwSize = sizeof(pe) };

    if (Process32First(h_snap, &pe)) {
        do {
            if (pe.th32ProcessID == pid) {
                ppid = pe.th32ParentProcessID;
                break;
            }
        } while (Process32Next(h_snap, &pe));
    }

    CloseHandle(h_snap);
    return ppid;
}

BOOL is_parent_explorer(void) {
    DWORD ppid = get_parent_pid();
    if (ppid == 0) return FALSE;

    HANDLE h_parent = OpenProcess(PROCESS_QUERY_LIMITED_INFORMATION, FALSE, ppid);
    if (!h_parent) return FALSE;

    char path[MAX_PATH];
    DWORD size = MAX_PATH;
    BOOL ok = QueryFullProcessImageNameA(h_parent, 0, path, &size);
    CloseHandle(h_parent);

    if (!ok) return FALSE;

    // Case-insensitive check for explorer.exe
    char *filename = strrchr(path, '\\');
    if (!filename) return FALSE;
    filename++;

    return _stricmp(filename, "explorer.exe") == 0;
}
```

**Gotcha**: Parent PID can be spoofed via `PROC_THREAD_ATTRIBUTE_PARENT_PROCESS` in `CreateProcess`. Also, the parent process may have exited and the PID recycled.

---

## Loading Embedded Resources

Embed binary data in the PE and extract at runtime.

### Resource Script (.rc)

```rc
// resource.rc
#include "resource.h"

IDR_PAYLOAD RCDATA "payload.bin"
```

```c
// resource.h
#define IDR_PAYLOAD 101
```

### Loading at Runtime

```c
#include <windows.h>
#include "resource.h"

BOOL load_embedded_resource(int resource_id, BYTE **out_data, DWORD *out_size) {
    HRSRC h_res = FindResource(NULL, MAKEINTRESOURCE(resource_id), RT_RCDATA);
    if (!h_res) return FALSE;

    HGLOBAL h_loaded = LoadResource(NULL, h_res);
    if (!h_loaded) return FALSE;

    *out_data = (BYTE *)LockResource(h_loaded);  // No unlock needed
    *out_size = SizeofResource(NULL, h_res);

    return (*out_data != NULL && *out_size > 0);
}

// Usage
BYTE *payload = NULL;
DWORD payload_size = 0;
if (load_embedded_resource(IDR_PAYLOAD, &payload, &payload_size)) {
    // payload points directly into the mapped PE image
    // Do NOT free it — it's not a heap allocation
    // Copy it if you need to modify it:
    BYTE *copy = (BYTE *)malloc(payload_size);
    if (copy) {
        memcpy(copy, payload, payload_size);
        // ... work with copy ...
        free(copy);
    }
}
```

**Key points**:
- `FindResource` locates the resource directory entry.
- `LoadResource` returns a handle (doesn't actually "load" anything — the PE is already mapped).
- `LockResource` returns a pointer to the data. Despite the name, no locking occurs.
- The returned pointer is valid for the lifetime of the module. Do **not** free it.
- `SizeofResource` returns the size in bytes.
- First param is `NULL` for the current module, or an `HMODULE` for a loaded DLL.

---

## DllMain Basics

Entry point for DLLs. Called by the loader.

```c
#include <windows.h>

BOOL APIENTRY DllMain(HMODULE h_module, DWORD reason, LPVOID reserved) {
    switch (reason) {
    case DLL_PROCESS_ATTACH:
        // DLL loaded into a process.
        // Called once per process, in the context of the loading thread.
        // DisableThreadLibraryCalls(h_module);  // Optimization: skip thread notifications
        break;

    case DLL_PROCESS_DETACH:
        // DLL unloaded from a process.
        // reserved != NULL means process is terminating (don't bother cleaning up heap).
        // reserved == NULL means FreeLibrary was called (clean up properly).
        if (reserved == NULL) {
            // Explicit unload — clean up
        }
        break;

    case DLL_THREAD_ATTACH:
        // A new thread is starting in the process.
        // NOT called for threads that existed before the DLL was loaded.
        break;

    case DLL_THREAD_DETACH:
        // A thread is exiting cleanly.
        // NOT called if a thread is terminated via TerminateThread.
        break;
    }
    return TRUE;  // FALSE from DLL_PROCESS_ATTACH = DLL load fails
}
```

### DllMain Restrictions (Loader Lock)

DllMain runs under the **loader lock**. This severely limits what you can do:

**DO NOT do inside DllMain**:
- Call `LoadLibrary` / `LoadLibraryEx` (deadlock risk)
- Call `GetProcAddress` on another DLL that might not be loaded yet
- Create threads and wait on them (the new thread's DllMain call will deadlock on the loader lock)
- Use COM (`CoInitialize`, etc.)
- Call `Registry` functions (they can trigger DLL loads internally)
- Use synchronization to communicate with other threads doing DLL operations

**SAFE inside DllMain**:
- Initialize simple variables, critical sections, SRWLocks
- `DisableThreadLibraryCalls`
- `TlsAlloc` / `TlsSetValue`
- Simple memory operations (`malloc`, `HeapAlloc`)
- Signal an event to wake a separate initialization thread

If you need complex initialization, set a flag in `DLL_PROCESS_ATTACH` and do the real init lazily on the first exported function call (or use `InitOnceExecuteOnce`).

---

## PE Basics

### Headers

```c
#include <windows.h>
#include <winnt.h>

// Get the base address of the current module
HMODULE h_module = GetModuleHandleA(NULL);  // NULL = current EXE
BYTE *base = (BYTE *)h_module;

// DOS Header — always at offset 0
IMAGE_DOS_HEADER *dos = (IMAGE_DOS_HEADER *)base;
// dos->e_magic == IMAGE_DOS_SIGNATURE (0x5A4D, "MZ")
// dos->e_lfanew = offset to NT headers

// NT Headers
IMAGE_NT_HEADERS *nt = (IMAGE_NT_HEADERS *)(base + dos->e_lfanew);
// nt->Signature == IMAGE_NT_SIGNATURE (0x00004550, "PE\0\0")
// nt->FileHeader = COFF header (machine type, number of sections, etc.)
// nt->OptionalHeader = PE optional header (entry point, image base, data directories)

// Useful fields
DWORD entry_point_rva = nt->OptionalHeader.AddressOfEntryPoint;
ULONGLONG image_base = nt->OptionalHeader.ImageBase;  // 64-bit for PE32+
DWORD num_sections = nt->FileHeader.NumberOfSections;
```

### Walking the Export Table

```c
// Find exports of a loaded module
void walk_exports(HMODULE h_mod) {
    BYTE *base = (BYTE *)h_mod;
    IMAGE_DOS_HEADER *dos = (IMAGE_DOS_HEADER *)base;
    IMAGE_NT_HEADERS *nt = (IMAGE_NT_HEADERS *)(base + dos->e_lfanew);

    // Export directory is data directory index 0
    IMAGE_DATA_DIRECTORY *export_dir =
        &nt->OptionalHeader.DataDirectory[IMAGE_DIRECTORY_ENTRY_EXPORT];

    if (export_dir->VirtualAddress == 0) return;  // No exports

    IMAGE_EXPORT_DIRECTORY *exports =
        (IMAGE_EXPORT_DIRECTORY *)(base + export_dir->VirtualAddress);

    DWORD *name_rvas    = (DWORD *)(base + exports->AddressOfNames);
    WORD  *ordinals     = (WORD  *)(base + exports->AddressOfNameOrdinals);
    DWORD *func_rvas    = (DWORD *)(base + exports->AddressOfFunctions);

    for (DWORD i = 0; i < exports->NumberOfNames; i++) {
        const char *name = (const char *)(base + name_rvas[i]);
        WORD ordinal = ordinals[i];
        DWORD func_rva = func_rvas[ordinal];

        // Check for forwarded export: RVA points within the export directory
        if (func_rva >= export_dir->VirtualAddress &&
            func_rva < export_dir->VirtualAddress + export_dir->Size) {
            const char *forward = (const char *)(base + func_rva);
            printf("[FWD] %s -> %s\n", name, forward);
        } else {
            FARPROC func = (FARPROC)(base + func_rva);
            printf("%s @ 0x%p (ordinal %u)\n", name, func, ordinal + exports->Base);
        }
    }
}
```

### Walking the Import Table

```c
void walk_imports(HMODULE h_mod) {
    BYTE *base = (BYTE *)h_mod;
    IMAGE_DOS_HEADER *dos = (IMAGE_DOS_HEADER *)base;
    IMAGE_NT_HEADERS *nt = (IMAGE_NT_HEADERS *)(base + dos->e_lfanew);

    IMAGE_DATA_DIRECTORY *import_dir =
        &nt->OptionalHeader.DataDirectory[IMAGE_DIRECTORY_ENTRY_IMPORT];

    if (import_dir->VirtualAddress == 0) return;

    IMAGE_IMPORT_DESCRIPTOR *import_desc =
        (IMAGE_IMPORT_DESCRIPTOR *)(base + import_dir->VirtualAddress);

    // Iterate DLLs (terminated by a zeroed-out entry)
    for (; import_desc->Name != 0; import_desc++) {
        const char *dll_name = (const char *)(base + import_desc->Name);
        printf("\n[%s]\n", dll_name);

        // OriginalFirstThunk = Import Name Table (names/ordinals)
        // FirstThunk = Import Address Table (resolved addresses after loading)
        IMAGE_THUNK_DATA *thunk =
            (IMAGE_THUNK_DATA *)(base + import_desc->OriginalFirstThunk);
        IMAGE_THUNK_DATA *iat =
            (IMAGE_THUNK_DATA *)(base + import_desc->FirstThunk);

        for (; thunk->u1.AddressOfData != 0; thunk++, iat++) {
            if (IMAGE_SNAP_BY_ORDINAL(thunk->u1.Ordinal)) {
                // Imported by ordinal
                printf("  [ORD] %llu\n",
                       (unsigned long long)IMAGE_ORDINAL(thunk->u1.Ordinal));
            } else {
                // Imported by name
                IMAGE_IMPORT_BY_NAME *import =
                    (IMAGE_IMPORT_BY_NAME *)(base + thunk->u1.AddressOfData);
                printf("  %s (hint: %u) -> IAT: 0x%p\n",
                       import->Name, import->Hint, (void *)iat->u1.Function);
            }
        }
    }
}
```

### Gotchas

- On x64, use `IMAGE_NT_HEADERS64` explicitly if you need to be precise, or `IMAGE_NT_HEADERS` which maps to the correct one based on compilation target.
- `IMAGE_SNAP_BY_ORDINAL` checks the high bit. For 64-bit: bit 63. For 32-bit: bit 31.
- Forwarded exports (e.g., `kernel32.HeapAlloc` -> `ntdll.RtlAllocateHeap`) have their RVA pointing within the export directory itself. The string at that RVA is `"DLL.FunctionName"`.
- Section headers start immediately after the optional header: `IMAGE_FIRST_SECTION(nt)`.

---

## Getting the PEB

The Process Environment Block contains loaded module lists, process parameters, heap info, and the `BeingDebugged` flag.

```c
#include <winternl.h>  // For TEB/PEB structures (partial)

// Method 1: NtCurrentTeb() — compiler intrinsic on MSVC
PEB *peb = NtCurrentTeb()->ProcessEnvironmentBlock;

// Method 2: Inline assembly (x64)
// GS:[0x60] = PEB pointer on x64
// FS:[0x30] = PEB pointer on x86

// Method 3: Read via intrinsic
#if defined(_M_X64) || defined(__x86_64__)
    PEB *peb = (PEB *)__readgsqword(0x60);
#elif defined(_M_IX86) || defined(__i386__)
    PEB *peb = (PEB *)__readfsdword(0x30);
#endif
```

### Useful PEB Fields

```c
PEB *peb = NtCurrentTeb()->ProcessEnvironmentBlock;

// Anti-debug
BOOLEAN being_debugged = peb->BeingDebugged;  // Same as IsDebuggerPresent

// NtGlobalFlag — another anti-debug indicator
// When debugged, typically has FLG_HEAP_ENABLE_TAIL_CHECK (0x10) |
// FLG_HEAP_ENABLE_FREE_CHECK (0x20) | FLG_HEAP_VALIDATE_PARAMETERS (0x40) = 0x70
DWORD nt_global_flag = *(DWORD *)((BYTE *)peb + 0xBC);  // offset on x64
// (0x68 on x86)
if (nt_global_flag & 0x70) {
    // Likely being debugged
}

// Loaded modules list (LDR)
PEB_LDR_DATA *ldr = peb->Ldr;
LIST_ENTRY *head = &ldr->InMemoryOrderModuleList;
LIST_ENTRY *entry = head->Flink;

while (entry != head) {
    LDR_DATA_TABLE_ENTRY *mod = CONTAINING_RECORD(
        entry, LDR_DATA_TABLE_ENTRY, InMemoryOrderLinks);

    wprintf(L"  %s @ 0x%p (size: 0x%lx)\n",
            mod->FullDllName.Buffer,
            mod->DllBase,
            mod->SizeOfImage);

    entry = entry->Flink;
}
```

**Gotcha**: The `PEB` and `TEB` structures in `winternl.h` are intentionally incomplete. For full definitions, use `ntdef.h` from the WDK, or define your own from documented offsets. Microsoft changes undocumented fields between OS versions — always verify offsets for your target.

---

## Quick Reference: Header Includes

| Function Group | Header | Link Library |
|----------------|--------|-------------|
| Most WinAPI | `<windows.h>` | kernel32.lib (auto-linked) |
| Toolhelp (snapshots) | `<tlhelp32.h>` | kernel32.lib |
| NT internals | `<winternl.h>` | ntdll.lib (or dynamic) |
| Security (SIDs, tokens) | `<sddl.h>`, `<securitybaseapi.h>` | advapi32.lib |
| Timer resolution | `<timeapi.h>` | winmm.lib |
| PE structures | `<winnt.h>` | (included via windows.h) |
| Intrin (RDTSC, etc.) | `<intrin.h>` | (compiler intrinsics) |
| Wide string funcs | `<wchar.h>` | (CRT) |
| TCHAR | `<tchar.h>` | (CRT) |
