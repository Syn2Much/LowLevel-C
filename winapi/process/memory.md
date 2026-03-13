# WinAPI Virtual Memory Operations Reference

## VirtualAlloc / VirtualFree

### VirtualAlloc

```c
LPVOID VirtualAlloc(
    LPVOID lpAddress,        // Desired address (NULL = system chooses)
    SIZE_T dwSize,           // Size in bytes (rounded up to page boundary)
    DWORD  flAllocationType, // MEM_COMMIT, MEM_RESERVE, etc.
    DWORD  flProtect         // PAGE_* protection
);
```

Returns the base address of the allocated region, or NULL on failure.

```c
// Reserve + commit in one call — most common usage
void *buf = VirtualAlloc(NULL, 4096, MEM_COMMIT | MEM_RESERVE, PAGE_READWRITE);
if (!buf) {
    printf("VirtualAlloc failed: %lu\n", GetLastError());
    return;
}

memcpy(buf, data, data_len);

// RWX allocation (for shellcode — triggers AV/EDR heuristics)
void *exec = VirtualAlloc(NULL, sc_len, MEM_COMMIT | MEM_RESERVE, PAGE_EXECUTE_READWRITE);
```

### Two-Stage Allocation (Reserve then Commit)

```c
// Reserve 1 MB of address space (no physical memory yet)
void *base = VirtualAlloc(NULL, 1024 * 1024, MEM_RESERVE, PAGE_NOACCESS);

// Commit first 4 KB (now backed by physical memory / pagefile)
void *page1 = VirtualAlloc(base, 4096, MEM_COMMIT, PAGE_READWRITE);

// Commit next 4 KB
void *page2 = VirtualAlloc((BYTE *)base + 4096, 4096, MEM_COMMIT, PAGE_READWRITE);
```

### VirtualFree

```c
BOOL VirtualFree(
    LPVOID lpAddress,       // Base address
    SIZE_T dwSize,          // Size (0 for MEM_RELEASE)
    DWORD  dwFreeType       // MEM_DECOMMIT or MEM_RELEASE
);
```

```c
// Release entire region (decommits + releases address space)
VirtualFree(buf, 0, MEM_RELEASE);

// Decommit specific pages (keep reservation)
VirtualFree(page1, 4096, MEM_DECOMMIT);
```

**CRITICAL**: When using `MEM_RELEASE`, `dwSize` MUST be 0 and `lpAddress` MUST be the exact base returned by `VirtualAlloc`. Passing a size or offset address silently fails or causes undefined behavior.

---

## Allocation Types (MEM_*)

| Constant | Value | Description |
|----------|-------|-------------|
| `MEM_COMMIT` | `0x00001000` | Allocates physical storage (memory or pagefile). Pages are zeroed. |
| `MEM_RESERVE` | `0x00002000` | Reserves address space without allocating physical storage. |
| `MEM_RESET` | `0x00080000` | Tells the system the data in the range is no longer needed. Pages may be decommitted lazily. Cannot combine with other flags. |
| `MEM_RESET_UNDO` | `0x01000000` | Reverses `MEM_RESET` if the pages haven't been discarded yet. |
| `MEM_LARGE_PAGES` | `0x20000000` | Uses large pages (2 MB on x64). Requires SeLockMemoryPrivilege and `MEM_RESERVE \| MEM_COMMIT`. |
| `MEM_PHYSICAL` | `0x00400000` | AWE (Address Windowing Extensions) physical pages. |
| `MEM_TOP_DOWN` | `0x00100000` | Allocate at highest available address. |
| `MEM_WRITE_WATCH` | `0x00200000` | Track which pages have been written. Use `GetWriteWatch` to query. |
| `MEM_DECOMMIT` | `0x00004000` | (VirtualFree only) Decommit but keep reservation. |
| `MEM_RELEASE` | `0x00008000` | (VirtualFree only) Release reservation and committed memory. |

### MEM_WRITE_WATCH Example

```c
void *buf = VirtualAlloc(NULL, 64 * 4096,
    MEM_COMMIT | MEM_RESERVE | MEM_WRITE_WATCH, PAGE_READWRITE);

// Write to some pages
((char *)buf)[0] = 'A';
((char *)buf)[4096] = 'B';
((char *)buf)[8192] = 'C';

PVOID addresses[64];
ULONG_PTR count = 64;
ULONG granularity;

GetWriteWatch(0, buf, 64 * 4096, addresses, &count, &granularity);

for (ULONG_PTR i = 0; i < count; i++) {
    printf("Written page: %p\n", addresses[i]);
}

// Reset tracking
ResetWriteWatch(buf, 64 * 4096);
```

---

## Page Protection Constants (PAGE_*)

| Constant | Value | Description |
|----------|-------|-------------|
| `PAGE_NOACCESS` | `0x01` | No access. Any access causes access violation. |
| `PAGE_READONLY` | `0x02` | Read only. |
| `PAGE_READWRITE` | `0x04` | Read/write. |
| `PAGE_WRITECOPY` | `0x08` | Copy-on-write. Writes create a private copy. Used for DLL data sections. |
| `PAGE_EXECUTE` | `0x10` | Execute only. No read/write. |
| `PAGE_EXECUTE_READ` | `0x20` | Execute + read. |
| `PAGE_EXECUTE_READWRITE` | `0x40` | Execute + read + write. **Major red flag for EDR/AV.** |
| `PAGE_EXECUTE_WRITECOPY` | `0x80` | Execute + copy-on-write. |

### Modifier Flags (OR with above)

| Constant | Value | Description |
|----------|-------|-------------|
| `PAGE_GUARD` | `0x100` | Guard page. First access raises STATUS_GUARD_PAGE_VIOLATION, then protection drops to the base protection. One-shot. |
| `PAGE_NOCACHE` | `0x200` | Non-cacheable. For device I/O. |
| `PAGE_WRITECOMBINE` | `0x400` | Write-combine. For frame buffers. |

### Typical Patterns for Shellcode

```c
// Lazy way (detectable — RWX in one shot)
void *mem = VirtualAlloc(NULL, sc_len, MEM_COMMIT | MEM_RESERVE, PAGE_EXECUTE_READWRITE);
memcpy(mem, shellcode, sc_len);

// Better: alloc RW, write, change to RX
void *mem = VirtualAlloc(NULL, sc_len, MEM_COMMIT | MEM_RESERVE, PAGE_READWRITE);
memcpy(mem, shellcode, sc_len);
DWORD old_protect;
VirtualProtect(mem, sc_len, PAGE_EXECUTE_READ, &old_protect);
((void(*)(void))mem)();
```

---

## VirtualAllocEx / VirtualFreeEx — Remote Process

Same as VirtualAlloc/VirtualFree but operates on another process.

```c
LPVOID VirtualAllocEx(
    HANDLE hProcess,         // Target process handle
    LPVOID lpAddress,
    SIZE_T dwSize,
    DWORD  flAllocationType,
    DWORD  flProtect
);

BOOL VirtualFreeEx(
    HANDLE hProcess,
    LPVOID lpAddress,
    SIZE_T dwSize,
    DWORD  dwFreeType
);
```

Required access: `PROCESS_VM_OPERATION`.

```c
HANDLE h = OpenProcess(PROCESS_VM_OPERATION | PROCESS_VM_WRITE, FALSE, target_pid);

void *remote_buf = VirtualAllocEx(h, NULL, payload_len,
                                  MEM_COMMIT | MEM_RESERVE, PAGE_READWRITE);

// Write payload
WriteProcessMemory(h, remote_buf, payload, payload_len, NULL);

// Change to executable
DWORD old;
VirtualProtectEx(h, remote_buf, payload_len, PAGE_EXECUTE_READ, &old);

// Clean up later
VirtualFreeEx(h, remote_buf, 0, MEM_RELEASE);
CloseHandle(h);
```

---

## VirtualProtect / VirtualProtectEx

Change page protection on committed pages.

```c
BOOL VirtualProtect(
    LPVOID lpAddress,      // Address within the page(s) to change
    SIZE_T dwSize,         // Size (pages containing this range are affected)
    DWORD  flNewProtect,   // New PAGE_* protection
    PDWORD lpflOldProtect  // Receives old protection — CANNOT be NULL
);

BOOL VirtualProtectEx(
    HANDLE hProcess,       // Target process
    LPVOID lpAddress,
    SIZE_T dwSize,
    DWORD  flNewProtect,
    PDWORD lpflOldProtect
);
```

**GOTCHA**: `lpflOldProtect` MUST NOT be NULL, even if you don't care about the old value. The call fails if it's NULL.

```c
DWORD old_protect;
if (!VirtualProtect(addr, size, PAGE_EXECUTE_READ, &old_protect)) {
    printf("VirtualProtect failed: %lu\n", GetLastError());
}
// old_protect now has the previous protection value
```

---

## VirtualQuery / VirtualQueryEx

Query information about a range of pages.

```c
SIZE_T VirtualQuery(
    LPCVOID                   lpAddress,
    PMEMORY_BASIC_INFORMATION lpBuffer,
    SIZE_T                    dwLength   // sizeof(MEMORY_BASIC_INFORMATION)
);

SIZE_T VirtualQueryEx(
    HANDLE                    hProcess,
    LPCVOID                   lpAddress,
    PMEMORY_BASIC_INFORMATION lpBuffer,
    SIZE_T                    dwLength
);
```

### MEMORY_BASIC_INFORMATION

```c
typedef struct _MEMORY_BASIC_INFORMATION {
    PVOID  BaseAddress;       // Base of the page region
    PVOID  AllocationBase;    // Base of the original VirtualAlloc allocation
    DWORD  AllocationProtect; // Initial protection when region was allocated
    WORD   PartitionId;       // NUMA partition (Win10+)
    SIZE_T RegionSize;        // Size of the region with same attributes
    DWORD  State;             // MEM_COMMIT, MEM_RESERVE, or MEM_FREE
    DWORD  Protect;           // Current PAGE_* protection
    DWORD  Type;              // MEM_IMAGE, MEM_MAPPED, or MEM_PRIVATE
} MEMORY_BASIC_INFORMATION;
```

### Memory Type Values

| Type | Value | Description |
|------|-------|-------------|
| `MEM_IMAGE` | `0x01000000` | Mapped from an image file (EXE/DLL) |
| `MEM_MAPPED` | `0x00040000` | Mapped from a file or section |
| `MEM_PRIVATE` | `0x00020000` | Private (VirtualAlloc) |

### Walk Entire Address Space

```c
void walk_memory(HANDLE hProcess) {
    MEMORY_BASIC_INFORMATION mbi;
    BYTE *addr = 0;

    while (VirtualQueryEx(hProcess, addr, &mbi, sizeof(mbi))) {
        if (mbi.State == MEM_COMMIT) {
            const char *type_str = "PRIVATE";
            if (mbi.Type == MEM_IMAGE) type_str = "IMAGE";
            else if (mbi.Type == MEM_MAPPED) type_str = "MAPPED";

            printf("0x%p  Size: %8zu KB  Protect: 0x%04lx  Type: %s\n",
                   mbi.BaseAddress,
                   mbi.RegionSize / 1024,
                   mbi.Protect,
                   type_str);
        }

        addr = (BYTE *)mbi.BaseAddress + mbi.RegionSize;
    }
}
```

### Find RWX Pages (Suspicious Memory Scan)

```c
void find_rwx(HANDLE hProcess) {
    MEMORY_BASIC_INFORMATION mbi;
    BYTE *addr = 0;

    while (VirtualQueryEx(hProcess, addr, &mbi, sizeof(mbi))) {
        if (mbi.State == MEM_COMMIT &&
            (mbi.Protect == PAGE_EXECUTE_READWRITE ||
             mbi.Protect == PAGE_EXECUTE_WRITECOPY)) {
            printf("RWX: 0x%p  Size: %zu  Type: 0x%lx\n",
                   mbi.BaseAddress, mbi.RegionSize, mbi.Type);
        }
        addr = (BYTE *)mbi.BaseAddress + mbi.RegionSize;
    }
}
```

---

## ReadProcessMemory / WriteProcessMemory

```c
BOOL ReadProcessMemory(
    HANDLE  hProcess,
    LPCVOID lpBaseAddress,        // Address in remote process
    LPVOID  lpBuffer,             // Local buffer to receive data
    SIZE_T  nSize,                // Bytes to read
    SIZE_T  *lpNumberOfBytesRead  // Actually read (can be NULL)
);

BOOL WriteProcessMemory(
    HANDLE  hProcess,
    LPVOID  lpBaseAddress,           // Address in remote process
    LPCVOID lpBuffer,                // Local data to write
    SIZE_T  nSize,                   // Bytes to write
    SIZE_T  *lpNumberOfBytesWritten  // Actually written (can be NULL)
);
```

### Required Access Rights

| Function | Required |
|----------|----------|
| `ReadProcessMemory` | `PROCESS_VM_READ` |
| `WriteProcessMemory` | `PROCESS_VM_WRITE | PROCESS_VM_OPERATION` |

### Full Example with Error Handling

```c
#include <windows.h>
#include <stdio.h>

int read_remote(DWORD pid, void *remote_addr, void *local_buf, size_t size) {
    HANDLE h = OpenProcess(PROCESS_VM_READ, FALSE, pid);
    if (!h) {
        printf("OpenProcess failed: %lu\n", GetLastError());
        return -1;
    }

    SIZE_T bytes_read;
    if (!ReadProcessMemory(h, remote_addr, local_buf, size, &bytes_read)) {
        DWORD err = GetLastError();
        CloseHandle(h);

        switch (err) {
        case ERROR_PARTIAL_COPY:
            printf("Partial read: %zu of %zu bytes (hit unmapped page)\n",
                   bytes_read, size);
            return (int)bytes_read;
        case ERROR_ACCESS_DENIED:
            printf("Access denied (try running elevated)\n");
            return -1;
        default:
            printf("ReadProcessMemory failed: %lu\n", err);
            return -1;
        }
    }

    CloseHandle(h);
    return (int)bytes_read;
}

int write_remote(DWORD pid, void *remote_addr, const void *data, size_t size) {
    HANDLE h = OpenProcess(PROCESS_VM_WRITE | PROCESS_VM_OPERATION, FALSE, pid);
    if (!h) return -1;

    SIZE_T bytes_written;
    BOOL ok = WriteProcessMemory(h, remote_addr, data, size, &bytes_written);

    if (!ok) {
        // Might need to change protection first
        DWORD old_protect;
        if (VirtualProtectEx(h, remote_addr, size, PAGE_READWRITE, &old_protect)) {
            ok = WriteProcessMemory(h, remote_addr, data, size, &bytes_written);
            VirtualProtectEx(h, remote_addr, size, old_protect, &old_protect);
        }
    }

    CloseHandle(h);
    return ok ? (int)bytes_written : -1;
}
```

**Gotcha**: `WriteProcessMemory` automatically adjusts page protection temporarily for the write. But this only works for `PAGE_EXECUTE_READ` and similar — not for `PAGE_NOACCESS` or `PAGE_GUARD`. In those cases, you must `VirtualProtectEx` yourself.

**Gotcha**: `ERROR_PARTIAL_COPY` (299) means the read crossed into an unmapped/inaccessible region. `lpNumberOfBytesRead` tells you how many bytes were successfully read before hitting the boundary.

---

## Heap Functions

Process-private heap management. Faster than VirtualAlloc for small allocations.

### HeapCreate

```c
HANDLE HeapCreate(
    DWORD  flOptions, // HEAP_GENERATE_EXCEPTIONS, HEAP_NO_SERIALIZE, 0
    SIZE_T dwInitialSize,  // Initial committed size (0 = one page)
    SIZE_T dwMaximumSize   // Max size (0 = growable)
);
```

```c
HANDLE heap = HeapCreate(0, 0, 0); // Growable heap, default options
```

### HeapAlloc / HeapReAlloc / HeapFree

```c
LPVOID HeapAlloc(HANDLE hHeap, DWORD dwFlags, SIZE_T dwBytes);
LPVOID HeapReAlloc(HANDLE hHeap, DWORD dwFlags, LPVOID lpMem, SIZE_T dwBytes);
BOOL   HeapFree(HANDLE hHeap, DWORD dwFlags, LPVOID lpMem);
```

Flags:

| Flag | Value | Description |
|------|-------|-------------|
| `HEAP_ZERO_MEMORY` | `0x00000008` | Zero-initialize the allocation |
| `HEAP_GENERATE_EXCEPTIONS` | `0x00000004` | Raise exception instead of returning NULL |
| `HEAP_NO_SERIALIZE` | `0x00000001` | No thread safety (faster, single-threaded only) |
| `HEAP_REALLOC_IN_PLACE_ONLY` | `0x00000010` | HeapReAlloc: fail if can't resize in place |

```c
HANDLE heap = GetProcessHeap(); // Default process heap

void *p = HeapAlloc(heap, HEAP_ZERO_MEMORY, 1024);
p = HeapReAlloc(heap, HEAP_ZERO_MEMORY, p, 2048);
HeapFree(heap, 0, p);
```

### HeapDestroy

```c
HeapDestroy(heap); // Frees all allocations and the heap itself
// Do NOT destroy GetProcessHeap() — only heaps you created
```

### HeapSize / HeapValidate

```c
SIZE_T size = HeapSize(heap, 0, p); // Get allocation size
BOOL valid = HeapValidate(heap, 0, p); // Check heap integrity (slow)
```

---

## Memory-Mapped Files

### CreateFileMapping + MapViewOfFile

Map a file into memory, or create a pagefile-backed shared memory section.

```c
// Map an existing file
HANDLE hFile = CreateFileA("data.bin", GENERIC_READ | GENERIC_WRITE,
                           0, NULL, OPEN_EXISTING, 0, NULL);

HANDLE hMapping = CreateFileMappingA(
    hFile,
    NULL,              // Security attributes
    PAGE_READWRITE,    // Protection
    0,                 // Max size high DWORD (0 = file size)
    0,                 // Max size low DWORD (0 = file size)
    NULL               // Name (NULL = anonymous)
);

void *view = MapViewOfFile(
    hMapping,
    FILE_MAP_ALL_ACCESS, // Desired access
    0,                   // Offset high
    0,                   // Offset low
    0                    // Bytes to map (0 = entire file)
);

// Read/write through the pointer
printf("First byte: 0x%02x\n", ((BYTE *)view)[0]);
((BYTE *)view)[0] = 0xFF;

// Flush changes to disk
FlushViewOfFile(view, 0); // 0 = flush entire mapped range

UnmapViewOfFile(view);
CloseHandle(hMapping);
CloseHandle(hFile);
```

### Named Shared Memory (IPC)

```c
// Process A — create
HANDLE hMapping = CreateFileMappingA(
    INVALID_HANDLE_VALUE, // Pagefile-backed (no file)
    NULL,
    PAGE_READWRITE,
    0, 4096,
    "Local\\MySharedMem"  // Name
);

void *buf = MapViewOfFile(hMapping, FILE_MAP_ALL_ACCESS, 0, 0, 4096);
strcpy((char *)buf, "Hello from process A");

// Process B — open existing
HANDLE hMapping = OpenFileMappingA(FILE_MAP_ALL_ACCESS, FALSE, "Local\\MySharedMem");
void *buf = MapViewOfFile(hMapping, FILE_MAP_ALL_ACCESS, 0, 0, 4096);
printf("Received: %s\n", (char *)buf);
```

### MapViewOfFile Access Flags

| Flag | Description |
|------|-------------|
| `FILE_MAP_READ` | Read access |
| `FILE_MAP_WRITE` | Write access (implies read) |
| `FILE_MAP_ALL_ACCESS` | Full access |
| `FILE_MAP_COPY` | Copy-on-write |
| `FILE_MAP_EXECUTE` | Execute access |
| `FILE_MAP_LARGE_PAGES` | Map using large pages |

---

## Working Set Functions

```c
// Query working set size limits
SIZE_T min_ws, max_ws;
GetProcessWorkingSetSize(GetCurrentProcess(), &min_ws, &max_ws);

// Set working set size
SetProcessWorkingSetSize(GetCurrentProcess(),
    1024 * 1024,      // Min 1 MB
    64 * 1024 * 1024   // Max 64 MB
);

// Empty the working set (force pages out to pagefile)
SetProcessWorkingSetSize(GetCurrentProcess(), (SIZE_T)-1, (SIZE_T)-1);

// Lock pages in physical memory (prevent paging)
VirtualLock(addr, size);
VirtualUnlock(addr, size);
```

**Gotcha**: `VirtualLock` is limited by the process working set quota. Use `SetProcessWorkingSetSize` first to increase it.

---

## NtAllocateVirtualMemory / NtProtectVirtualMemory (ntdll)

Direct syscall wrappers. Bypass any user-mode hooks on `VirtualAlloc`/`VirtualProtect` (relevant for EDR evasion research).

```c
typedef NTSTATUS (NTAPI *pNtAllocateVirtualMemory)(
    HANDLE    ProcessHandle,
    PVOID    *BaseAddress,
    ULONG_PTR ZeroBits,
    PSIZE_T   RegionSize,
    ULONG     AllocationType,
    ULONG     Protect
);

typedef NTSTATUS (NTAPI *pNtProtectVirtualMemory)(
    HANDLE  ProcessHandle,
    PVOID  *BaseAddress,
    PSIZE_T RegionSize,
    ULONG   NewProtect,
    PULONG  OldProtect
);

typedef NTSTATUS (NTAPI *pNtFreeVirtualMemory)(
    HANDLE  ProcessHandle,
    PVOID  *BaseAddress,
    PSIZE_T RegionSize,
    ULONG   FreeType
);
```

### Usage

```c
pNtAllocateVirtualMemory NtAllocateVirtualMemory =
    (pNtAllocateVirtualMemory)GetProcAddress(
        GetModuleHandleA("ntdll.dll"), "NtAllocateVirtualMemory");

PVOID base = NULL;
SIZE_T size = 4096;

NTSTATUS status = NtAllocateVirtualMemory(
    GetCurrentProcess(),  // or remote process handle
    &base,
    0,                    // ZeroBits
    &size,
    MEM_COMMIT | MEM_RESERVE,
    PAGE_READWRITE
);

if (status != 0) {
    printf("NtAllocateVirtualMemory failed: 0x%08lx\n", status);
}

// Change protection
ULONG old_protect;
PVOID protect_base = base;
SIZE_T protect_size = size;

pNtProtectVirtualMemory NtProtectVirtualMemory =
    (pNtProtectVirtualMemory)GetProcAddress(
        GetModuleHandleA("ntdll.dll"), "NtProtectVirtualMemory");

NtProtectVirtualMemory(
    GetCurrentProcess(),
    &protect_base,
    &protect_size,
    PAGE_EXECUTE_READ,
    &old_protect
);
```

**GOTCHA**: `NtAllocateVirtualMemory` takes **pointers to** `BaseAddress` and `RegionSize` — it may modify them (aligning to page boundaries). Don't pass the address of a variable you need to keep unchanged.

**GOTCHA**: `ZeroBits` parameter: 0 = anywhere in user address space. N > 0 = the top N bits of the address must be zero (restricts allocation to lower addresses). On 64-bit, values > 32 are treated specially.

---

## Section Objects (NtCreateSection / NtMapViewOfSection)

Lower-level than `CreateFileMapping`/`MapViewOfFile`. Used for module stomping, phantom DLL loading, etc.

```c
typedef NTSTATUS (NTAPI *pNtCreateSection)(
    PHANDLE            SectionHandle,
    ACCESS_MASK        DesiredAccess,
    POBJECT_ATTRIBUTES ObjectAttributes,  // NULL for anonymous
    PLARGE_INTEGER     MaximumSize,       // NULL = file size
    ULONG              SectionPageProtection,
    ULONG              AllocationAttributes, // SEC_COMMIT, SEC_IMAGE, etc.
    HANDLE             FileHandle         // NULL for pagefile-backed
);

typedef NTSTATUS (NTAPI *pNtMapViewOfSection)(
    HANDLE          SectionHandle,
    HANDLE          ProcessHandle,
    PVOID          *BaseAddress,
    ULONG_PTR       ZeroBits,
    SIZE_T          CommitSize,
    PLARGE_INTEGER  SectionOffset,
    PSIZE_T         ViewSize,
    DWORD           InheritDisposition, // 1=ViewShare, 2=ViewUnmap
    ULONG           AllocationType,
    ULONG           Win32Protect
);

typedef NTSTATUS (NTAPI *pNtUnmapViewOfSection)(
    HANDLE ProcessHandle,
    PVOID  BaseAddress
);
```

### Section Allocation Attributes

| Constant | Value | Description |
|----------|-------|-------------|
| `SEC_COMMIT` | `0x08000000` | Committed pagefile-backed section |
| `SEC_RESERVE` | `0x04000000` | Reserved section |
| `SEC_IMAGE` | `0x01000000` | Image file (PE). System applies relocations. |
| `SEC_IMAGE_NO_EXECUTE` | `0x11000000` | Image but no execute permission |
| `SEC_LARGE_PAGES` | `0x80000000` | Large pages |
| `SEC_NOCACHE` | `0x10000000` | Non-cacheable |
| `SEC_WRITECOMBINE` | `0x40000000` | Write-combine |

### Map a DLL as an Image Section

```c
pNtCreateSection NtCreateSection =
    (pNtCreateSection)GetProcAddress(GetModuleHandleA("ntdll.dll"), "NtCreateSection");
pNtMapViewOfSection NtMapViewOfSection =
    (pNtMapViewOfSection)GetProcAddress(GetModuleHandleA("ntdll.dll"), "NtMapViewOfSection");

// Open the DLL file
HANDLE hFile = CreateFileA("C:\\Windows\\System32\\ntdll.dll",
                           GENERIC_READ, FILE_SHARE_READ,
                           NULL, OPEN_EXISTING, 0, NULL);

// Create a section from the file
HANDLE hSection;
NtCreateSection(&hSection, SECTION_ALL_ACCESS, NULL, NULL,
                PAGE_READONLY, SEC_IMAGE, hFile);

// Map into current process
PVOID base = NULL;
SIZE_T view_size = 0;
NtMapViewOfSection(hSection, GetCurrentProcess(), &base, 0, 0,
                   NULL, &view_size, 1 /*ViewShare*/, 0, PAGE_READONLY);

printf("Mapped ntdll at: %p (size: %zu)\n", base, view_size);

// Use the clean mapping (no hooks applied by EDR)
// ...

// Cleanup
pNtUnmapViewOfSection NtUnmapViewOfSection =
    (pNtUnmapViewOfSection)GetProcAddress(GetModuleHandleA("ntdll.dll"), "NtUnmapViewOfSection");
NtUnmapViewOfSection(GetCurrentProcess(), base);
CloseHandle(hSection);
CloseHandle(hFile);
```

### Map Section into Remote Process

```c
HANDLE hTarget = OpenProcess(PROCESS_ALL_ACCESS, FALSE, target_pid);

PVOID remote_base = NULL;
SIZE_T remote_size = 0;

NtMapViewOfSection(hSection, hTarget, &remote_base, 0, 0,
                   NULL, &remote_size, 1 /*ViewShare*/, 0, PAGE_EXECUTE_READ);

printf("Mapped in remote process at: %p\n", remote_base);
CloseHandle(hTarget);
```

---

## PAGE_GUARD — Watchpoints

Guard pages trigger a one-shot `STATUS_GUARD_PAGE_VIOLATION` exception on first access, then the guard flag is removed.

```c
#include <windows.h>
#include <stdio.h>

LONG WINAPI guard_handler(EXCEPTION_POINTERS *ep) {
    if (ep->ExceptionRecord->ExceptionCode == STATUS_GUARD_PAGE_VIOLATION) {
        printf("Guard page hit at: %p\n",
               (void *)ep->ExceptionRecord->ExceptionInformation[1]);
        return EXCEPTION_CONTINUE_EXECUTION; // Guard is now removed, access proceeds
    }
    return EXCEPTION_CONTINUE_SEARCH;
}

int main(void) {
    SetUnhandledExceptionFilter(guard_handler);

    void *buf = VirtualAlloc(NULL, 4096, MEM_COMMIT | MEM_RESERVE, PAGE_READWRITE);

    DWORD old;
    VirtualProtect(buf, 4096, PAGE_READWRITE | PAGE_GUARD, &old);

    // This access triggers the guard page exception
    ((char *)buf)[0] = 'A';

    // Subsequent accesses work normally (guard was one-shot)
    ((char *)buf)[1] = 'B';

    // Re-arm the guard
    VirtualProtect(buf, 4096, PAGE_READWRITE | PAGE_GUARD, &old);

    VirtualFree(buf, 0, MEM_RELEASE);
    return 0;
}
```

**Use case**: Stack expansion (the system uses guard pages at the end of the committed stack), breakpoints on memory access, detecting when a page is first touched.

### Using VEH (Vectored Exception Handler) for Persistent Guard

```c
LONG CALLBACK veh_handler(EXCEPTION_POINTERS *ep) {
    if (ep->ExceptionRecord->ExceptionCode == STATUS_GUARD_PAGE_VIOLATION) {
        void *fault_addr = (void *)ep->ExceptionRecord->ExceptionInformation[1];

        printf("Access at: %p\n", fault_addr);

        // Re-arm guard after single-step (set TF in EFLAGS)
        ep->ContextRecord->EFlags |= 0x100; // Trap flag
        return EXCEPTION_CONTINUE_EXECUTION;
    }

    if (ep->ExceptionRecord->ExceptionCode == EXCEPTION_SINGLE_STEP) {
        // Re-arm the guard page
        DWORD old;
        VirtualProtect(watched_page, 4096, PAGE_READWRITE | PAGE_GUARD, &old);
        return EXCEPTION_CONTINUE_EXECUTION;
    }

    return EXCEPTION_CONTINUE_SEARCH;
}

// Register: AddVectoredExceptionHandler(1, veh_handler);
```

---

## Common NTSTATUS Codes

| Code | Name | Meaning |
|------|------|---------|
| `0x00000000` | `STATUS_SUCCESS` | Success |
| `0xC0000005` | `STATUS_ACCESS_VIOLATION` | Access violation |
| `0xC0000008` | `STATUS_INVALID_HANDLE` | Invalid handle |
| `0xC0000018` | `STATUS_CONFLICTING_ADDRESSES` | Address conflict |
| `0xC0000017` | `STATUS_NO_MEMORY` | Insufficient memory |
| `0xC0000004` | `STATUS_INFO_LENGTH_MISMATCH` | Buffer too small |
| `0xC0000022` | `STATUS_ACCESS_DENIED` | Access denied |
| `0xC000000D` | `STATUS_INVALID_PARAMETER` | Invalid parameter |
| `0x80000001` | `STATUS_GUARD_PAGE_VIOLATION` | Guard page accessed |

---

## Complete Example — Remote DLL Path Injection

Classic DLL injection via remote memory + LoadLibrary. Combines VirtualAllocEx, WriteProcessMemory, and thread creation.

```c
#include <windows.h>
#include <stdio.h>

int inject_dll(DWORD pid, const char *dll_path) {
    HANDLE h = OpenProcess(
        PROCESS_VM_OPERATION | PROCESS_VM_WRITE | PROCESS_CREATE_THREAD,
        FALSE, pid);
    if (!h) {
        printf("OpenProcess failed: %lu\n", GetLastError());
        return -1;
    }

    size_t path_len = strlen(dll_path) + 1;

    // Allocate memory in the remote process for the DLL path
    void *remote_buf = VirtualAllocEx(h, NULL, path_len,
                                      MEM_COMMIT | MEM_RESERVE, PAGE_READWRITE);
    if (!remote_buf) {
        printf("VirtualAllocEx failed: %lu\n", GetLastError());
        CloseHandle(h);
        return -1;
    }

    // Write the path string
    if (!WriteProcessMemory(h, remote_buf, dll_path, path_len, NULL)) {
        printf("WriteProcessMemory failed: %lu\n", GetLastError());
        VirtualFreeEx(h, remote_buf, 0, MEM_RELEASE);
        CloseHandle(h);
        return -1;
    }

    // Get LoadLibraryA address (same in all processes due to ASLR per-boot, not per-process)
    LPTHREAD_START_ROUTINE load_lib =
        (LPTHREAD_START_ROUTINE)GetProcAddress(GetModuleHandleA("kernel32.dll"), "LoadLibraryA");

    // Create remote thread calling LoadLibraryA(remote_buf)
    HANDLE hThread = CreateRemoteThread(h, NULL, 0, load_lib, remote_buf, 0, NULL);
    if (!hThread) {
        printf("CreateRemoteThread failed: %lu\n", GetLastError());
        VirtualFreeEx(h, remote_buf, 0, MEM_RELEASE);
        CloseHandle(h);
        return -1;
    }

    WaitForSingleObject(hThread, 5000);

    // Check if DLL loaded (thread exit code = HMODULE from LoadLibrary)
    DWORD exit_code;
    GetExitCodeThread(hThread, &exit_code);
    printf("LoadLibrary returned: 0x%lx\n", exit_code);

    VirtualFreeEx(h, remote_buf, 0, MEM_RELEASE);
    CloseHandle(hThread);
    CloseHandle(h);
    return exit_code ? 0 : -1;
}
```
