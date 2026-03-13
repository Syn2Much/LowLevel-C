# WinAPI Process & Module Enumeration Reference

## Toolhelp32 — CreateToolhelp32Snapshot

The most common approach. Lives in `<tlhelp32.h>`.

### Process Enumeration

```c
#include <windows.h>
#include <tlhelp32.h>
#include <stdio.h>

void enum_processes(void) {
    HANDLE snap = CreateToolhelp32Snapshot(TH32CS_SNAPPROCESS, 0);
    if (snap == INVALID_HANDLE_VALUE) return;

    PROCESSENTRY32 pe = { .dwSize = sizeof(pe) };

    if (Process32First(snap, &pe)) {
        do {
            printf("PID: %5lu  PPID: %5lu  Threads: %2lu  %s\n",
                   pe.th32ProcessID,
                   pe.th32ParentProcessID,
                   pe.cntThreads,
                   pe.szExeFile);
        } while (Process32Next(snap, &pe));
    }

    CloseHandle(snap);
}
```

**CRITICAL**: `pe.dwSize` MUST be set before calling `Process32First`. If you forget, the call silently fails (returns FALSE, `GetLastError()` = `ERROR_BAD_LENGTH`).

### PROCESSENTRY32 Structure

```c
typedef struct tagPROCESSENTRY32 {
    DWORD   dwSize;              // MUST set to sizeof(PROCESSENTRY32)
    DWORD   cntUsage;            // Always 0 (deprecated)
    DWORD   th32ProcessID;       // PID
    ULONG_PTR th32DefaultHeapID; // Not useful
    DWORD   th32ModuleID;        // Always 0 (deprecated)
    DWORD   cntThreads;          // Thread count
    DWORD   th32ParentProcessID; // Parent PID
    LONG    pcPriClassBase;      // Base priority
    DWORD   dwFlags;             // Always 0 (deprecated)
    CHAR    szExeFile[MAX_PATH]; // Executable name (NOT full path)
} PROCESSENTRY32;
```

**Gotcha**: `szExeFile` is just the filename (e.g., "notepad.exe"), NOT the full path. Use `QueryFullProcessImageNameA` or module enumeration for the full path.

### Snapshot Flags

| Flag | Value | Description |
|------|-------|-------------|
| `TH32CS_SNAPPROCESS` | `0x00000002` | All processes |
| `TH32CS_SNAPTHREAD` | `0x00000004` | All threads |
| `TH32CS_SNAPMODULE` | `0x00000008` | Modules of specified process |
| `TH32CS_SNAPMODULE32` | `0x00000010` | 32-bit modules (from a 64-bit caller targeting a WOW64 process) |
| `TH32CS_SNAPHEAPLIST` | `0x00000001` | Heaps of specified process |
| `TH32CS_SNAPALL` | All above ORed | Everything |
| `TH32CS_INHERIT` | `0x80000000` | Make snapshot handle inheritable |

---

## Module Enumeration (Toolhelp)

List all DLLs loaded in a process.

```c
void enum_modules(DWORD pid) {
    HANDLE snap = CreateToolhelp32Snapshot(TH32CS_SNAPMODULE | TH32CS_SNAPMODULE32, pid);
    if (snap == INVALID_HANDLE_VALUE) {
        printf("Failed: %lu (try running elevated)\n", GetLastError());
        return;
    }

    MODULEENTRY32 me = { .dwSize = sizeof(me) };

    if (Module32First(snap, &me)) {
        do {
            printf("  Base: 0x%p  Size: %8lu  %s\n",
                   me.modBaseAddr,
                   me.modBaseSize,
                   me.szExePath);
        } while (Module32Next(snap, &me));
    }

    CloseHandle(snap);
}
```

### MODULEENTRY32 Structure

```c
typedef struct tagMODULEENTRY32 {
    DWORD   dwSize;           // MUST set
    DWORD   th32ModuleID;     // Deprecated
    DWORD   th32ProcessID;    // Owning process
    DWORD   GlbcntUsage;     // Global usage count (deprecated)
    DWORD   ProccntUsage;    // Per-process usage count (deprecated)
    BYTE   *modBaseAddr;     // Base address in the process
    DWORD   modBaseSize;     // Size of the module in bytes
    HMODULE hModule;         // Module handle
    char    szModule[MAX_MODULE_NAME32 + 1]; // Module name
    char    szExePath[MAX_PATH];             // Full path
} MODULEENTRY32;
```

**Gotcha**: Enumerating modules of another process requires the snapshot to succeed. For 64-bit process from 64-bit caller, use `TH32CS_SNAPMODULE`. For WOW64 (32-bit) processes from a 64-bit caller, also OR in `TH32CS_SNAPMODULE32`. This will fail with `ERROR_ACCESS_DENIED` or `ERROR_PARTIAL_COPY` if the architecture doesn't match without the 32-bit flag.

**Gotcha**: The first module returned is always the process's main executable.

---

## Thread Enumeration (Toolhelp)

```c
void enum_threads(DWORD target_pid) {
    HANDLE snap = CreateToolhelp32Snapshot(TH32CS_SNAPTHREAD, 0);
    if (snap == INVALID_HANDLE_VALUE) return;

    THREADENTRY32 te = { .dwSize = sizeof(te) };

    if (Thread32First(snap, &te)) {
        do {
            if (te.th32OwnerProcessID == target_pid) {
                printf("  TID: %lu  Priority: %ld\n",
                       te.th32ThreadID, te.tpBasePri);
            }
        } while (Thread32Next(snap, &te));
    }

    CloseHandle(snap);
}
```

### THREADENTRY32 Structure

```c
typedef struct tagTHREADENTRY32 {
    DWORD dwSize;              // MUST set
    DWORD cntUsage;            // Deprecated
    DWORD th32ThreadID;        // Thread ID
    DWORD th32OwnerProcessID;  // Owning PID
    LONG  tpBasePri;           // Base priority
    LONG  tpDeltaPri;          // Delta priority (deprecated, always 0)
    DWORD dwFlags;             // Deprecated
} THREADENTRY32;
```

**Note**: The snapshot is system-wide — `TH32CS_SNAPTHREAD` ignores the PID parameter. You must filter by `th32OwnerProcessID` yourself.

---

## Heap Enumeration (Toolhelp)

```c
void enum_heaps(DWORD pid) {
    HANDLE snap = CreateToolhelp32Snapshot(TH32CS_SNAPHEAPLIST, pid);
    if (snap == INVALID_HANDLE_VALUE) return;

    HEAPLIST32 hl = { .dwSize = sizeof(hl) };

    if (Heap32ListFirst(snap, &hl)) {
        do {
            printf("  Heap ID: %lu  Flags: 0x%lx\n",
                   (DWORD)hl.th32HeapID, hl.dwFlags);

            // Enumerate blocks within this heap
            HEAPENTRY32 he = { .dwSize = sizeof(he) };
            if (Heap32First(&he, pid, hl.th32HeapID)) {
                do {
                    printf("    Block: 0x%p  Size: %zu  Flags: 0x%lx\n",
                           (void*)he.dwAddress, he.dwBlockSize, he.dwFlags);
                } while (Heap32Next(&he));
            }
        } while (Heap32ListNext(snap, &hl));
    }

    CloseHandle(snap);
}
```

### HEAPLIST32 Flags

| Flag | Value | Description |
|------|-------|-------------|
| `HF32_DEFAULT` | `0x00000001` | Default process heap |
| `HF32_SHARED` | `0x00000002` | Shared heap |

**Gotcha**: Heap enumeration is slow and can only be done on the current process reliably. For remote processes, it's unreliable or fails outright.

---

## PSAPI — EnumProcesses

Alternative to Toolhelp. Lives in `<psapi.h>`, link with `-lpsapi` (or use the Kernel32 versions on Win7+).

```c
#include <windows.h>
#include <psapi.h>
#include <stdio.h>

void enum_processes_psapi(void) {
    DWORD pids[4096];
    DWORD bytes_returned;

    if (!EnumProcesses(pids, sizeof(pids), &bytes_returned)) return;

    DWORD count = bytes_returned / sizeof(DWORD);

    for (DWORD i = 0; i < count; i++) {
        if (pids[i] == 0) continue;

        HANDLE h = OpenProcess(PROCESS_QUERY_LIMITED_INFORMATION, FALSE, pids[i]);
        if (!h) continue;

        char name[MAX_PATH];
        DWORD name_len = MAX_PATH;

        if (QueryFullProcessImageNameA(h, 0, name, &name_len)) {
            printf("PID: %5lu  %s\n", pids[i], name);
        }

        CloseHandle(h);
    }
}
```

**Gotcha**: `EnumProcesses` gives you only PIDs — no names, no parent PIDs. You must `OpenProcess` each one to get details. Protected processes will fail to open.

**Gotcha**: The array might not be big enough. Check if `bytes_returned == sizeof(pids)` and resize if so.

---

## EnumProcessModules / GetModuleFileNameEx

```c
void enum_modules_psapi(DWORD pid) {
    HANDLE h = OpenProcess(PROCESS_QUERY_INFORMATION | PROCESS_VM_READ, FALSE, pid);
    if (!h) return;

    HMODULE mods[1024];
    DWORD bytes_needed;

    if (EnumProcessModules(h, mods, sizeof(mods), &bytes_needed)) {
        DWORD count = bytes_needed / sizeof(HMODULE);

        for (DWORD i = 0; i < count; i++) {
            char name[MAX_PATH];
            if (GetModuleFileNameExA(h, mods[i], name, MAX_PATH)) {
                MODULEINFO mi;
                GetModuleInformation(h, mods[i], &mi, sizeof(mi));
                printf("  Base: 0x%p  Size: %lu  %s\n",
                       mi.lpBaseOfDll, mi.SizeOfImage, name);
            }
        }
    }

    CloseHandle(h);
}
```

### EnumProcessModulesEx — Architecture Filter

```c
// LIST_MODULES_32BIT  — only 32-bit modules
// LIST_MODULES_64BIT  — only 64-bit modules
// LIST_MODULES_ALL    — both (default for EnumProcessModules)
// LIST_MODULES_DEFAULT — native architecture

EnumProcessModulesEx(h, mods, sizeof(mods), &bytes_needed, LIST_MODULES_ALL);
```

---

## NtQuerySystemInformation — SystemProcessInformation

Most detailed enumeration. Returns everything in one call: processes, threads, image names, memory stats. Undocumented but stable.

```c
#include <windows.h>
#include <winternl.h>
#include <stdio.h>

// The structures aren't fully defined in winternl.h — define what we need
typedef struct _SYSTEM_PROCESS_INFORMATION_FULL {
    ULONG NextEntryOffset;
    ULONG NumberOfThreads;
    LARGE_INTEGER WorkingSetPrivateSize;
    ULONG HardFaultCount;
    ULONG NumberOfThreadsHighWatermark;
    ULONGLONG CycleTime;
    LARGE_INTEGER CreateTime;
    LARGE_INTEGER UserTime;
    LARGE_INTEGER KernelTime;
    UNICODE_STRING ImageName;
    LONG BasePriority;
    HANDLE UniqueProcessId;
    HANDLE InheritedFromUniqueProcessId;
    ULONG HandleCount;
    ULONG SessionId;
    ULONG_PTR UniqueProcessKey;
    SIZE_T PeakVirtualSize;
    SIZE_T VirtualSize;
    ULONG PageFaultCount;
    SIZE_T PeakWorkingSetSize;
    SIZE_T WorkingSetSize;
    SIZE_T QuotaPeakPagedPoolUsage;
    SIZE_T QuotaPagedPoolUsage;
    SIZE_T QuotaPeakNonPagedPoolUsage;
    SIZE_T QuotaNonPagedPoolUsage;
    SIZE_T PagefileUsage;
    SIZE_T PeakPagefileUsage;
    SIZE_T PrivatePageCount;
    LARGE_INTEGER ReadOperationCount;
    LARGE_INTEGER WriteOperationCount;
    LARGE_INTEGER OtherOperationCount;
    LARGE_INTEGER ReadTransferCount;
    LARGE_INTEGER WriteTransferCount;
    LARGE_INTEGER OtherTransferCount;
    // SYSTEM_THREAD_INFORMATION Threads[1]; // Variable-length array follows
} SYSTEM_PROCESS_INFORMATION_FULL;

typedef NTSTATUS (NTAPI *pNtQuerySystemInformation)(
    ULONG SystemInformationClass,
    PVOID SystemInformation,
    ULONG SystemInformationLength,
    PULONG ReturnLength
);

#define SystemProcessInformation 5

void enum_ntquery(void) {
    pNtQuerySystemInformation NtQuerySystemInformation =
        (pNtQuerySystemInformation)GetProcAddress(
            GetModuleHandleA("ntdll.dll"), "NtQuerySystemInformation");

    ULONG buf_size = 1024 * 1024; // Start with 1 MB
    PVOID buffer = NULL;
    NTSTATUS status;

    do {
        buffer = realloc(buffer, buf_size);
        status = NtQuerySystemInformation(SystemProcessInformation,
                                          buffer, buf_size, &buf_size);
    } while (status == 0xC0000004); // STATUS_INFO_LENGTH_MISMATCH

    if (status != 0) {
        free(buffer);
        return;
    }

    SYSTEM_PROCESS_INFORMATION_FULL *proc = (SYSTEM_PROCESS_INFORMATION_FULL *)buffer;

    while (1) {
        wprintf(L"PID: %5llu  PPID: %5llu  Threads: %3lu  Handles: %4lu  WS: %8zu KB  %.*s\n",
                (ULONGLONG)(ULONG_PTR)proc->UniqueProcessId,
                (ULONGLONG)(ULONG_PTR)proc->InheritedFromUniqueProcessId,
                proc->NumberOfThreads,
                proc->HandleCount,
                proc->WorkingSetSize / 1024,
                proc->ImageName.Length / sizeof(WCHAR),
                proc->ImageName.Buffer ? proc->ImageName.Buffer : L"[System Idle]");

        if (proc->NextEntryOffset == 0) break;
        proc = (SYSTEM_PROCESS_INFORMATION_FULL *)((BYTE *)proc + proc->NextEntryOffset);
    }

    free(buffer);
}
```

### Thread Info from NtQuerySystemInformation

Each process entry is followed by `NumberOfThreads` `SYSTEM_THREAD_INFORMATION` structures:

```c
typedef struct _SYSTEM_THREAD_INFORMATION {
    LARGE_INTEGER KernelTime;
    LARGE_INTEGER UserTime;
    LARGE_INTEGER CreateTime;
    ULONG WaitTime;
    PVOID StartAddress;
    CLIENT_ID ClientId;      // Contains UniqueProcess and UniqueThread
    LONG Priority;
    LONG BasePriority;
    ULONG ContextSwitches;
    ULONG ThreadState;
    ULONG WaitReason;
} SYSTEM_THREAD_INFORMATION;
```

Access thread array:

```c
SYSTEM_THREAD_INFORMATION *threads =
    (SYSTEM_THREAD_INFORMATION *)((BYTE *)proc + sizeof(*proc));
// or more accurately, right after the fixed-size part of the struct

for (ULONG i = 0; i < proc->NumberOfThreads; i++) {
    printf("  TID: %llu  State: %lu  StartAddr: 0x%p\n",
           (ULONGLONG)(ULONG_PTR)threads[i].ClientId.UniqueThread,
           threads[i].ThreadState,
           threads[i].StartAddress);
}
```

### Thread States

| Value | State |
|-------|-------|
| 0 | Initialized |
| 1 | Ready |
| 2 | Running |
| 3 | Standby |
| 4 | Terminated |
| 5 | Waiting |
| 6 | Transition |
| 7 | DeferredReady |

---

## GetProcessImageFileNameA

Returns the NT device path (e.g., `\Device\HarddiskVolume3\Windows\System32\notepad.exe`).

```c
#include <psapi.h>

char path[MAX_PATH];
HANDLE h = OpenProcess(PROCESS_QUERY_LIMITED_INFORMATION, FALSE, pid);
GetProcessImageFileNameA(h, path, MAX_PATH);
// path = "\Device\HarddiskVolume3\Windows\System32\notepad.exe"
CloseHandle(h);
```

Not directly usable as a Win32 path. You'd need to map `\Device\HarddiskVolumeN` to drive letters using `QueryDosDevice`.

---

## QueryFullProcessImageNameA

Returns a standard Win32 path. Preferred over `GetProcessImageFileName`.

```c
HANDLE h = OpenProcess(PROCESS_QUERY_LIMITED_INFORMATION, FALSE, pid);
char path[MAX_PATH];
DWORD path_len = MAX_PATH;
QueryFullProcessImageNameA(h, 0, path, &path_len);
// path = "C:\Windows\System32\notepad.exe"
CloseHandle(h);
```

Second parameter flags:

| Flag | Value | Description |
|------|-------|-------------|
| 0 | Win32 format (`C:\...`) |
| `PROCESS_NAME_NATIVE` | `0x00000001` | NT device format (`\Device\...`) |

---

## Comparing Approaches

| Feature | Toolhelp32 | PSAPI | NtQuerySystemInformation |
|---------|-----------|-------|--------------------------|
| **Ease of use** | High | Medium | Low |
| **Information density** | Basic (PID, PPID, name, threads) | PIDs only (need OpenProcess for details) | Everything (memory stats, handles, times, threads) |
| **Thread enumeration** | Separate snapshot, no start address | N/A | Included with process info, has start address |
| **Module enumeration** | Yes (separate snapshot) | Yes (EnumProcessModules) | Via NtQuerySystemInformation class 11 |
| **Requires OpenProcess** | No (for basic info) | Yes (for everything beyond PID) | No |
| **Protected process access** | Shows basic info | Fails on OpenProcess | Shows full info |
| **Architecture** | Any | Any | Any |
| **Stability** | Documented, stable | Documented, stable | Undocumented, but stable since NT4 |
| **Performance** | One snapshot, fast iteration | N+1 calls (EnumProcesses + OpenProcess each) | Single syscall, fastest |
| **Parent PID** | Yes | No (without extra work) | Yes |
| **Session ID** | No | No | Yes |
| **Handle count** | No | No | Yes |
| **Working set** | No | Via GetProcessMemoryInfo | Yes |

**Recommendation**: Use Toolhelp for quick-and-dirty enumeration. Use NtQuerySystemInformation when you need detailed info without opening individual processes (e.g., when many are protected/restricted).

---

## Finding PID by Name Pattern

### Toolhelp approach

```c
#include <windows.h>
#include <tlhelp32.h>
#include <string.h>
#include <stdio.h>

// Case-insensitive substring match
DWORD find_pid(const char *name_pattern) {
    HANDLE snap = CreateToolhelp32Snapshot(TH32CS_SNAPPROCESS, 0);
    if (snap == INVALID_HANDLE_VALUE) return 0;

    PROCESSENTRY32 pe = { .dwSize = sizeof(pe) };
    DWORD result = 0;

    if (Process32First(snap, &pe)) {
        do {
            // Case-insensitive search
            char lower_exe[MAX_PATH];
            char lower_pattern[MAX_PATH];

            strncpy(lower_exe, pe.szExeFile, MAX_PATH);
            strncpy(lower_pattern, name_pattern, MAX_PATH);

            _strlwr(lower_exe);
            _strlwr(lower_pattern);

            if (strstr(lower_exe, lower_pattern)) {
                printf("Found: PID %lu — %s\n", pe.th32ProcessID, pe.szExeFile);
                result = pe.th32ProcessID;
                // Don't break — print all matches
            }
        } while (Process32Next(snap, &pe));
    }

    CloseHandle(snap);
    return result; // Returns last match
}

// Exact match (faster)
DWORD find_pid_exact(const char *exe_name) {
    HANDLE snap = CreateToolhelp32Snapshot(TH32CS_SNAPPROCESS, 0);
    if (snap == INVALID_HANDLE_VALUE) return 0;

    PROCESSENTRY32 pe = { .dwSize = sizeof(pe) };
    DWORD result = 0;

    if (Process32First(snap, &pe)) {
        do {
            if (_stricmp(pe.szExeFile, exe_name) == 0) {
                result = pe.th32ProcessID;
                break;
            }
        } while (Process32Next(snap, &pe));
    }

    CloseHandle(snap);
    return result;
}
```

### Return all matching PIDs

```c
size_t find_all_pids(const char *name_pattern, DWORD *out_pids, size_t max_pids) {
    HANDLE snap = CreateToolhelp32Snapshot(TH32CS_SNAPPROCESS, 0);
    if (snap == INVALID_HANDLE_VALUE) return 0;

    PROCESSENTRY32 pe = { .dwSize = sizeof(pe) };
    size_t count = 0;

    if (Process32First(snap, &pe)) {
        do {
            if (_stricmp(pe.szExeFile, name_pattern) == 0 && count < max_pids) {
                out_pids[count++] = pe.th32ProcessID;
            }
        } while (Process32Next(snap, &pe));
    }

    CloseHandle(snap);
    return count;
}
```

---

## Required Access Rights for Process Handles

When calling `OpenProcess`, you need specific access rights depending on what you want to do:

| Access Right | Value | Used By |
|-------------|-------|---------|
| `PROCESS_ALL_ACCESS` | `0x001FFFFF` | Everything (overkill — use minimum needed) |
| `PROCESS_TERMINATE` | `0x0001` | TerminateProcess |
| `PROCESS_CREATE_THREAD` | `0x0002` | CreateRemoteThread |
| `PROCESS_SET_SESSIONID` | `0x0004` | Not commonly used |
| `PROCESS_VM_OPERATION` | `0x0008` | VirtualAllocEx, VirtualProtectEx |
| `PROCESS_VM_READ` | `0x0010` | ReadProcessMemory |
| `PROCESS_VM_WRITE` | `0x0020` | WriteProcessMemory |
| `PROCESS_DUP_HANDLE` | `0x0040` | DuplicateHandle |
| `PROCESS_CREATE_PROCESS` | `0x0080` | PPID spoofing |
| `PROCESS_SET_QUOTA` | `0x0100` | SetProcessWorkingSetSize |
| `PROCESS_SET_INFORMATION` | `0x0200` | SetPriorityClass, etc. |
| `PROCESS_QUERY_INFORMATION` | `0x0400` | OpenProcessToken, GetExitCodeProcess, etc. |
| `PROCESS_SUSPEND_RESUME` | `0x0800` | NtSuspendProcess, NtResumeProcess |
| `PROCESS_QUERY_LIMITED_INFORMATION` | `0x1000` | QueryFullProcessImageName, GetProcessId (lower privilege than QUERY_INFORMATION) |
| `SYNCHRONIZE` | `0x00100000` | WaitForSingleObject on the process handle |

**Tip**: Prefer `PROCESS_QUERY_LIMITED_INFORMATION` over `PROCESS_QUERY_INFORMATION` — it works even on elevated processes from a non-elevated context (for basic queries).

---

## Complete Example — Process + Module + Thread Dump

```c
#include <windows.h>
#include <tlhelp32.h>
#include <psapi.h>
#include <stdio.h>

void dump_process(DWORD pid) {
    printf("=== PID %lu ===\n", pid);

    // Full path
    HANDLE h = OpenProcess(PROCESS_QUERY_LIMITED_INFORMATION, FALSE, pid);
    if (h) {
        char path[MAX_PATH];
        DWORD path_len = MAX_PATH;
        if (QueryFullProcessImageNameA(h, 0, path, &path_len)) {
            printf("Path: %s\n", path);
        }
        CloseHandle(h);
    }

    // Modules
    printf("\nModules:\n");
    HANDLE msnap = CreateToolhelp32Snapshot(TH32CS_SNAPMODULE | TH32CS_SNAPMODULE32, pid);
    if (msnap != INVALID_HANDLE_VALUE) {
        MODULEENTRY32 me = { .dwSize = sizeof(me) };
        if (Module32First(msnap, &me)) {
            do {
                printf("  0x%p  %8lu  %s\n", me.modBaseAddr, me.modBaseSize, me.szModule);
            } while (Module32Next(msnap, &me));
        }
        CloseHandle(msnap);
    }

    // Threads
    printf("\nThreads:\n");
    HANDLE tsnap = CreateToolhelp32Snapshot(TH32CS_SNAPTHREAD, 0);
    if (tsnap != INVALID_HANDLE_VALUE) {
        THREADENTRY32 te = { .dwSize = sizeof(te) };
        if (Thread32First(tsnap, &te)) {
            do {
                if (te.th32OwnerProcessID == pid) {
                    printf("  TID: %lu  BasePri: %ld\n", te.th32ThreadID, te.tpBasePri);
                }
            } while (Thread32Next(tsnap, &te));
        }
        CloseHandle(tsnap);
    }
}

int main(int argc, char *argv[]) {
    if (argc < 2) {
        printf("Usage: %s <PID>\n", argv[0]);
        return 1;
    }
    dump_process(strtoul(argv[1], NULL, 10));
    return 0;
}
```
