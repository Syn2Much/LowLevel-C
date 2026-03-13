# WinAPI File I/O Reference

```
#include <windows.h>
```

---

## CreateFileA / CreateFileW

```c
HANDLE CreateFileA(
    LPCSTR                lpFileName,
    DWORD                 dwDesiredAccess,
    DWORD                 dwShareMode,
    LPSECURITY_ATTRIBUTES lpSecurityAttributes,
    DWORD                 dwCreationDisposition,
    DWORD                 dwFlagsAndAttributes,
    HANDLE                hTemplateFile
);
```

Returns `INVALID_HANDLE_VALUE` on failure (not `NULL` — this is a common bug).

### dwDesiredAccess — Access Flags

| Flag | Value | Notes |
|------|-------|-------|
| `GENERIC_READ` | `0x80000000` | Read access |
| `GENERIC_WRITE` | `0x40000000` | Write access |
| `GENERIC_EXECUTE` | `0x20000000` | Execute access |
| `GENERIC_ALL` | `0x10000000` | All access |
| `0` | `0x00000000` | Query attributes only, no file data access |

Fine-grained alternatives (from `FILE_*` rights):

| Flag | Value | Notes |
|------|-------|-------|
| `FILE_READ_DATA` | `0x0001` | Read file data |
| `FILE_WRITE_DATA` | `0x0002` | Write file data |
| `FILE_APPEND_DATA` | `0x0004` | Append (seek to end before write) |
| `FILE_READ_EA` | `0x0008` | Read extended attributes |
| `FILE_WRITE_EA` | `0x0010` | Write extended attributes |
| `FILE_EXECUTE` | `0x0020` | Execute (for native images) |
| `FILE_READ_ATTRIBUTES` | `0x0080` | Read file attributes |
| `FILE_WRITE_ATTRIBUTES` | `0x0100` | Write file attributes |
| `DELETE` | `0x00010000` | Delete the file |
| `READ_CONTROL` | `0x00020000` | Read security descriptor (not SACL) |
| `WRITE_DAC` | `0x00040000` | Modify DACL |
| `WRITE_OWNER` | `0x00080000` | Change owner SID |
| `SYNCHRONIZE` | `0x00100000` | Wait on the handle |

`GENERIC_READ` maps to `FILE_READ_DATA | FILE_READ_ATTRIBUTES | FILE_READ_EA | SYNCHRONIZE | READ_CONTROL`.

`GENERIC_WRITE` maps to `FILE_WRITE_DATA | FILE_WRITE_ATTRIBUTES | FILE_WRITE_EA | FILE_APPEND_DATA | SYNCHRONIZE | READ_CONTROL`.

### dwShareMode — Sharing Flags

| Flag | Value | Notes |
|------|-------|-------|
| `0` | `0` | Exclusive access. No other opens succeed. |
| `FILE_SHARE_READ` | `0x00000001` | Others can open for reading |
| `FILE_SHARE_WRITE` | `0x00000002` | Others can open for writing |
| `FILE_SHARE_DELETE` | `0x00000004` | Others can mark for deletion |

Combine with `|`. If you hold a handle without `FILE_SHARE_DELETE`, nobody can delete/rename the file — this is how ransomware and AV locks work.

### dwCreationDisposition

| Value | Constant | File Exists | File Doesn't Exist |
|-------|----------|-------------|---------------------|
| `1` | `CREATE_NEW` | Fail (`ERROR_FILE_EXISTS`) | Create |
| `2` | `CREATE_ALWAYS` | Truncate, succeed | Create |
| `3` | `OPEN_EXISTING` | Open, succeed | Fail (`ERROR_FILE_NOT_FOUND`) |
| `4` | `OPEN_ALWAYS` | Open, succeed | Create |
| `5` | `TRUNCATE_EXISTING` | Truncate, succeed | Fail |

**Gotcha**: `CREATE_ALWAYS` on an existing file succeeds but `GetLastError()` returns `ERROR_ALREADY_EXISTS` (183). This is informational, not an error.

### dwFlagsAndAttributes — Attribute Flags

| Flag | Value | Notes |
|------|-------|-------|
| `FILE_ATTRIBUTE_NORMAL` | `0x00000080` | No other attributes set. Invalid if combined with other attribute flags. |
| `FILE_ATTRIBUTE_READONLY` | `0x00000001` | Write operations fail |
| `FILE_ATTRIBUTE_HIDDEN` | `0x00000002` | Hidden from directory listing |
| `FILE_ATTRIBUTE_SYSTEM` | `0x00000004` | OS system file |
| `FILE_ATTRIBUTE_DIRECTORY` | `0x00000010` | Is a directory (don't set this on CreateFile) |
| `FILE_ATTRIBUTE_ARCHIVE` | `0x00000020` | Marked for backup/archive |
| `FILE_ATTRIBUTE_TEMPORARY` | `0x00000100` | Hint to cache in memory, avoid flushing to disk |
| `FILE_ATTRIBUTE_ENCRYPTED` | `0x00004000` | Encrypted via EFS |
| `FILE_ATTRIBUTE_OFFLINE` | `0x00001000` | Data moved to offline storage |
| `FILE_ATTRIBUTE_NOT_CONTENT_INDEXED` | `0x00002000` | Excluded from Windows Search indexing |

### dwFlagsAndAttributes — Behavioral Flags

| Flag | Value | Notes |
|------|-------|-------|
| `FILE_FLAG_OVERLAPPED` | `0x40000000` | Async I/O. All reads/writes MUST use OVERLAPPED struct. |
| `FILE_FLAG_NO_BUFFERING` | `0x20000000` | Direct I/O. Buffer alignment must match sector size. Length must be sector-aligned. |
| `FILE_FLAG_RANDOM_ACCESS` | `0x10000000` | Hint: optimize caching for random access |
| `FILE_FLAG_SEQUENTIAL_SCAN` | `0x08000000` | Hint: optimize caching for sequential reads |
| `FILE_FLAG_WRITE_THROUGH` | `0x80000000` | Writes go directly to disk, skip write cache |
| `FILE_FLAG_DELETE_ON_CLOSE` | `0x04000000` | Delete file when all handles closed. Requires `DELETE` access. |
| `FILE_FLAG_BACKUP_SEMANTICS` | `0x02000000` | Required to open directories. Bypasses ACL checks if caller has SE_BACKUP_NAME/SE_RESTORE_NAME. |
| `FILE_FLAG_POSIX_SEMANTICS` | `0x01000000` | Case-sensitive filename (NTFS supports this) |
| `FILE_FLAG_OPEN_REPARSE_POINT` | `0x00200000` | Open the reparse point itself, not its target (symlinks, junctions) |
| `FILE_FLAG_OPEN_NO_RECALL` | `0x00100000` | Don't recall from offline storage |
| `FILE_FLAG_FIRST_PIPE_INSTANCE` | `0x00080000` | Fail if a pipe instance already exists |

**Gotcha**: `FILE_FLAG_NO_BUFFERING` alignment requirements — you must allocate buffers with `VirtualAlloc` or `_aligned_malloc` and read/write in sector-size multiples (usually 512 or 4096 bytes). `GetDiskFreeSpace` gives you the sector size.

### lpSecurityAttributes

```c
typedef struct _SECURITY_ATTRIBUTES {
    DWORD  nLength;
    LPVOID lpSecurityDescriptor; // NULL = default DACL from process token
    BOOL   bInheritHandle;       // child processes inherit this handle
} SECURITY_ATTRIBUTES;
```

Set `bInheritHandle = TRUE` when passing handles to child processes via `CreateProcess`.

### hTemplateFile

Handle to a template file to copy attributes from. Ignored when opening existing files. Usually `NULL`.

### Examples

```c
// Read existing file
HANDLE hFile = CreateFileA(
    "C:\\data\\target.bin",
    GENERIC_READ,
    FILE_SHARE_READ,
    NULL,
    OPEN_EXISTING,
    FILE_ATTRIBUTE_NORMAL,
    NULL
);
if (hFile == INVALID_HANDLE_VALUE) {
    // GetLastError() for details
}

// Create new file, fail if exists
HANDLE hFile = CreateFileA(
    "C:\\data\\output.bin",
    GENERIC_WRITE,
    0,  // exclusive
    NULL,
    CREATE_NEW,
    FILE_ATTRIBUTE_NORMAL,
    NULL
);

// Open for async I/O
HANDLE hFile = CreateFileA(
    "C:\\data\\large.bin",
    GENERIC_READ,
    FILE_SHARE_READ | FILE_SHARE_WRITE,
    NULL,
    OPEN_EXISTING,
    FILE_FLAG_OVERLAPPED | FILE_FLAG_SEQUENTIAL_SCAN,
    NULL
);

// Open directory handle (required for some operations)
HANDLE hDir = CreateFileA(
    "C:\\target_dir",
    GENERIC_READ,
    FILE_SHARE_READ | FILE_SHARE_WRITE | FILE_SHARE_DELETE,
    NULL,
    OPEN_EXISTING,
    FILE_FLAG_BACKUP_SEMANTICS,
    NULL
);

// Self-deleting temp file
HANDLE hTmp = CreateFileA(
    "C:\\temp\\scratch.tmp",
    GENERIC_READ | GENERIC_WRITE,
    0,
    NULL,
    CREATE_ALWAYS,
    FILE_ATTRIBUTE_TEMPORARY | FILE_FLAG_DELETE_ON_CLOSE,
    NULL
);

// Query attributes only (no data access)
HANDLE hMeta = CreateFileA(
    "C:\\some\\file.exe",
    0,  // no read/write
    FILE_SHARE_READ | FILE_SHARE_WRITE | FILE_SHARE_DELETE,
    NULL,
    OPEN_EXISTING,
    FILE_ATTRIBUTE_NORMAL,
    NULL
);
```

---

## ReadFile / WriteFile

### Synchronous

```c
BOOL ReadFile(
    HANDLE       hFile,
    LPVOID       lpBuffer,
    DWORD        nNumberOfBytesToRead,
    LPDWORD      lpNumberOfBytesRead,    // NULL if overlapped
    LPOVERLAPPED lpOverlapped            // NULL for sync
);

BOOL WriteFile(
    HANDLE       hFile,
    LPCVOID      lpBuffer,
    DWORD        nNumberOfBytesToWrite,
    LPDWORD      lpNumberOfBytesWritten, // NULL if overlapped
    LPOVERLAPPED lpOverlapped            // NULL for sync
);
```

```c
// Sync read
BYTE buf[4096];
DWORD bytesRead = 0;
if (!ReadFile(hFile, buf, sizeof(buf), &bytesRead, NULL)) {
    DWORD err = GetLastError();
    // handle error
}
// bytesRead == 0 means EOF

// Sync write
const char *data = "payload";
DWORD written = 0;
if (!WriteFile(hFile, data, (DWORD)strlen(data), &written, NULL)) {
    // handle error
}
```

**Gotcha**: `ReadFile` returning `TRUE` with `bytesRead == 0` means end-of-file for disk files. For pipes, it means the write end was closed.

**Gotcha**: A single `WriteFile` call is NOT guaranteed to write all bytes (rare for disk, common for pipes/sockets). Always check `lpNumberOfBytesWritten` and loop.

### Asynchronous (OVERLAPPED)

File must be opened with `FILE_FLAG_OVERLAPPED`.

```c
typedef struct _OVERLAPPED {
    ULONG_PTR Internal;     // status (OS-managed)
    ULONG_PTR InternalHigh; // bytes transferred (OS-managed)
    union {
        struct {
            DWORD Offset;     // low 32 bits of file offset
            DWORD OffsetHigh; // high 32 bits of file offset
        };
        PVOID Pointer;
    };
    HANDLE hEvent; // manual-reset event, or NULL
} OVERLAPPED;
```

```c
OVERLAPPED ov = {0};
ov.hEvent = CreateEvent(NULL, TRUE, FALSE, NULL); // manual reset
ov.Offset = 0;
ov.OffsetHigh = 0;

BYTE buf[65536];
BOOL ok = ReadFile(hFile, buf, sizeof(buf), NULL, &ov);
if (!ok) {
    DWORD err = GetLastError();
    if (err == ERROR_IO_PENDING) {
        // I/O in progress — wait for completion
        DWORD bytesRead = 0;
        if (GetOverlappedResult(hFile, &ov, &bytesRead, TRUE)) {
            // success, bytesRead has the count
        }
    } else {
        // actual error
    }
} else {
    // completed synchronously (can happen even with OVERLAPPED)
}
CloseHandle(ov.hEvent);
```

**Gotcha**: The `OVERLAPPED` struct and the buffer MUST remain valid until the I/O completes. Stack-allocated is fine only if you wait before the function returns. For fire-and-forget patterns, heap-allocate both.

**Gotcha**: Each concurrent overlapped operation needs its own `OVERLAPPED` struct. Reusing one while I/O is pending = undefined behavior.

**Gotcha**: For overlapped files, you MUST set `Offset`/`OffsetHigh` in the `OVERLAPPED` struct. The internal file pointer is not used.

### Completion Routines (APC)

```c
VOID CALLBACK ReadComplete(
    DWORD        dwErrorCode,
    DWORD        dwNumberOfBytesTransferred,
    LPOVERLAPPED lpOverlapped
) {
    // process completed read
    // dwErrorCode == 0 means success
}

// Issue async read with completion routine
ReadFileEx(hFile, buf, sizeof(buf), &ov, ReadComplete);

// Must enter alertable wait for APC to fire
SleepEx(INFINITE, TRUE);  // or WaitForSingleObjectEx, etc.
```

---

## SetFilePointer / SetFilePointerEx

### SetFilePointer (32-bit interface, legacy)

```c
DWORD SetFilePointer(
    HANDLE hFile,
    LONG   lDistanceToMove,      // low 32 bits
    PLONG  lpDistanceToMoveHigh, // high 32 bits (in/out), NULL for <4GB
    DWORD  dwMoveMethod
);
```

| dwMoveMethod | Value | From |
|-------------|-------|------|
| `FILE_BEGIN` | `0` | Start of file |
| `FILE_CURRENT` | `1` | Current position |
| `FILE_END` | `2` | End of file |

Returns `INVALID_SET_FILE_POINTER` (`0xFFFFFFFF`) on error — but this is also a valid low-DWORD for large files. Always check `GetLastError()` when `lpDistanceToMoveHigh` is not `NULL`.

### SetFilePointerEx (64-bit, preferred)

```c
BOOL SetFilePointerEx(
    HANDLE         hFile,
    LARGE_INTEGER  liDistanceToMove,
    PLARGE_INTEGER lpNewFilePointer, // out, can be NULL
    DWORD          dwMoveMethod
);
```

```c
// Seek to offset 0x100000 from beginning
LARGE_INTEGER offset;
offset.QuadPart = 0x100000;
LARGE_INTEGER newPos;
if (!SetFilePointerEx(hFile, offset, &newPos, FILE_BEGIN)) {
    // error
}

// Seek to end (get file size as side effect)
LARGE_INTEGER zero = {0};
LARGE_INTEGER fileSize;
SetFilePointerEx(hFile, zero, &fileSize, FILE_END);

// Seek relative to current position
LARGE_INTEGER delta;
delta.QuadPart = -1024; // backward
SetFilePointerEx(hFile, delta, NULL, FILE_CURRENT);
```

---

## GetFileSize / GetFileSizeEx

```c
// Legacy — awkward for >4GB files
DWORD GetFileSize(HANDLE hFile, LPDWORD lpFileSizeHigh);

// Preferred
BOOL GetFileSizeEx(HANDLE hFile, PLARGE_INTEGER lpFileSize);
```

```c
LARGE_INTEGER size;
if (GetFileSizeEx(hFile, &size)) {
    printf("File size: %lld bytes\n", size.QuadPart);
}
```

---

## File Locking

### LockFile / UnlockFile (blocking, exclusive only)

```c
BOOL LockFile(
    HANDLE hFile,
    DWORD  dwFileOffsetLow,
    DWORD  dwFileOffsetHigh,
    DWORD  nNumberOfBytesToLockLow,
    DWORD  nNumberOfBytesToLockHigh
);

BOOL UnlockFile(
    HANDLE hFile,
    DWORD  dwFileOffsetLow,
    DWORD  dwFileOffsetHigh,
    DWORD  nNumberOfBytesToUnlockLow,
    DWORD  nNumberOfBytesToUnlockHigh
);
```

### LockFileEx (non-blocking, shared/exclusive)

```c
BOOL LockFileEx(
    HANDLE       hFile,
    DWORD        dwFlags,
    DWORD        dwReserved,    // must be 0
    DWORD        nNumberOfBytesToLockLow,
    DWORD        nNumberOfBytesToLockHigh,
    LPOVERLAPPED lpOverlapped   // required, Offset/OffsetHigh = lock start
);
```

| dwFlags | Value | Notes |
|---------|-------|-------|
| `LOCKFILE_EXCLUSIVE_LOCK` | `0x00000002` | Exclusive (write) lock. Omit for shared (read) lock. |
| `LOCKFILE_FAIL_IMMEDIATELY` | `0x00000001` | Non-blocking. Fail instead of waiting. |

```c
// Non-blocking exclusive lock on first 4KB
OVERLAPPED ov = {0};
ov.Offset = 0;
ov.OffsetHigh = 0;
if (!LockFileEx(hFile,
                LOCKFILE_EXCLUSIVE_LOCK | LOCKFILE_FAIL_IMMEDIATELY,
                0, 4096, 0, &ov)) {
    if (GetLastError() == ERROR_LOCK_VIOLATION) {
        // region already locked by another process
    }
}

// Unlock
UnlockFileEx(hFile, 0, 4096, 0, &ov);
```

**Gotcha**: Lock regions must exactly match between lock and unlock. Locking bytes 0-100 and unlocking bytes 0-50 does NOT partially unlock.

**Gotcha**: Locks are per-process. A second `CreateFile` in the same process gets a different handle but the same lock namespace — you can deadlock yourself.

---

## GetFileAttributesA / SetFileAttributesA

```c
DWORD GetFileAttributesA(LPCSTR lpFileName);
// Returns INVALID_FILE_ATTRIBUTES (0xFFFFFFFF) on error

BOOL SetFileAttributesA(LPCSTR lpFileName, DWORD dwFileAttributes);
```

```c
DWORD attrs = GetFileAttributesA("C:\\target.exe");
if (attrs == INVALID_FILE_ATTRIBUTES) {
    // file doesn't exist or access denied
}

// Check if directory
if (attrs & FILE_ATTRIBUTE_DIRECTORY) { /* ... */ }

// Check if hidden
if (attrs & FILE_ATTRIBUTE_HIDDEN) { /* ... */ }

// Quick existence check (faster than CreateFile)
BOOL file_exists(const char *path) {
    return GetFileAttributesA(path) != INVALID_FILE_ATTRIBUTES;
}

// Hide a file
SetFileAttributesA("C:\\payload.dat",
    FILE_ATTRIBUTE_HIDDEN | FILE_ATTRIBUTE_SYSTEM);

// Remove hidden/system, set normal
SetFileAttributesA("C:\\payload.dat", FILE_ATTRIBUTE_NORMAL);
```

---

## GetFileInformationByHandle

```c
typedef struct _BY_HANDLE_FILE_INFORMATION {
    DWORD    dwFileAttributes;
    FILETIME ftCreationTime;
    FILETIME ftLastAccessTime;
    FILETIME ftLastWriteTime;
    DWORD    dwVolumeSerialNumber;
    DWORD    nFileSizeHigh;
    DWORD    nFileSizeLow;
    DWORD    nNumberOfLinks;       // hardlink count
    DWORD    nFileIndexHigh;       // unique file ID (high)
    DWORD    nFileIndexLow;        // unique file ID (low)
} BY_HANDLE_FILE_INFORMATION;

BOOL GetFileInformationByHandle(
    HANDLE                       hFile,
    LPBY_HANDLE_FILE_INFORMATION lpFileInformation
);
```

```c
BY_HANDLE_FILE_INFORMATION info;
if (GetFileInformationByHandle(hFile, &info)) {
    printf("Links: %lu\n", info.nNumberOfLinks);
    printf("File ID: %08lX%08lX\n", info.nFileIndexHigh, info.nFileIndexLow);
    printf("Volume: %08lX\n", info.dwVolumeSerialNumber);
}

// Compare two handles to check if they refer to the same file (like stat() inode comparison)
BOOL same_file(HANDLE h1, HANDLE h2) {
    BY_HANDLE_FILE_INFORMATION i1, i2;
    if (!GetFileInformationByHandle(h1, &i1)) return FALSE;
    if (!GetFileInformationByHandle(h2, &i2)) return FALSE;
    return i1.dwVolumeSerialNumber == i2.dwVolumeSerialNumber
        && i1.nFileIndexHigh == i2.nFileIndexHigh
        && i1.nFileIndexLow  == i2.nFileIndexLow;
}
```

---

## DeleteFileA / MoveFileA / CopyFileA

```c
BOOL DeleteFileA(LPCSTR lpFileName);
BOOL MoveFileA(LPCSTR lpExistingFileName, LPCSTR lpNewFileName);
BOOL CopyFileA(LPCSTR lpExistingFileName, LPCSTR lpNewFileName, BOOL bFailIfExists);
```

```c
DeleteFileA("C:\\temp\\artifact.bin");

MoveFileA("C:\\old\\path.exe", "C:\\new\\path.exe");

CopyFileA("C:\\source.dll", "C:\\dest.dll", FALSE); // overwrite if exists
```

### MoveFileExA — extended move

```c
BOOL MoveFileExA(LPCSTR lpExistingFileName, LPCSTR lpNewFileName, DWORD dwFlags);
```

| Flag | Value | Notes |
|------|-------|-------|
| `MOVEFILE_REPLACE_EXISTING` | `0x00000001` | Overwrite destination |
| `MOVEFILE_COPY_ALLOWED` | `0x00000002` | Allow cross-volume move (copy+delete) |
| `MOVEFILE_DELAY_UNTIL_REBOOT` | `0x00000004` | Move/delete on next boot. `lpNewFileName` can be `NULL` for delete. Requires admin. |
| `MOVEFILE_WRITE_THROUGH` | `0x00000008` | Don't return until file is flushed on destination |

```c
// Delete on reboot (useful for locked files)
MoveFileExA("C:\\locked_file.dll", NULL, MOVEFILE_DELAY_UNTIL_REBOOT);

// Cross-volume move with overwrite
MoveFileExA("D:\\src.bin", "E:\\dst.bin",
    MOVEFILE_REPLACE_EXISTING | MOVEFILE_COPY_ALLOWED);
```

**Gotcha**: `MoveFileA` fails across volumes. Use `MoveFileExA` with `MOVEFILE_COPY_ALLOWED`.

**Gotcha**: `DeleteFileA` on a file that's open by another process fails unless that process opened with `FILE_SHARE_DELETE`. The file is marked for deletion and disappears when the last handle closes.

---

## GetTempPath / GetTempFileName

```c
DWORD GetTempPathA(DWORD nBufferLength, LPSTR lpBuffer);
// Returns length (excluding null) or required size

UINT GetTempFileNameA(
    LPCSTR lpPathName,   // directory
    LPCSTR lpPrefixString, // 3-char prefix
    UINT   uUnique,        // 0 = auto-generate, nonzero = use this value
    LPSTR  lpTempFileName  // out buffer, at least MAX_PATH
);
```

```c
char tmpDir[MAX_PATH];
GetTempPathA(MAX_PATH, tmpDir);

char tmpFile[MAX_PATH];
GetTempFileNameA(tmpDir, "sec", 0, tmpFile);
// tmpFile is now something like "C:\Users\user\AppData\Local\Temp\sec1234.tmp"
// The file is CREATED (0 bytes) by this call when uUnique == 0
```

**Gotcha**: `GetTempFileNameA` with `uUnique == 0` actually creates the file. If you only want a name, pass a nonzero `uUnique` — but then you lose uniqueness guarantees.

---

## Directory Operations

### CreateDirectoryA / RemoveDirectoryA

```c
BOOL CreateDirectoryA(LPCSTR lpPathName, LPSECURITY_ATTRIBUTES lpSecurityAttributes);
BOOL RemoveDirectoryA(LPCSTR lpPathName); // must be empty
```

```c
CreateDirectoryA("C:\\staging", NULL);

// Recursive mkdir (no built-in — roll your own)
BOOL mkdirs(const char *path) {
    char tmp[MAX_PATH];
    strncpy(tmp, path, MAX_PATH - 1);
    tmp[MAX_PATH - 1] = '\0';
    for (char *p = tmp + 1; *p; p++) {
        if (*p == '\\' || *p == '/') {
            *p = '\0';
            CreateDirectoryA(tmp, NULL); // ignore errors (may already exist)
            *p = '\\';
        }
    }
    return CreateDirectoryA(tmp, NULL) || GetLastError() == ERROR_ALREADY_EXISTS;
}
```

---

## Directory Listing — FindFirstFileA / FindNextFileA / FindClose

```c
typedef struct _WIN32_FIND_DATAA {
    DWORD    dwFileAttributes;
    FILETIME ftCreationTime;
    FILETIME ftLastAccessTime;
    FILETIME ftLastWriteTime;
    DWORD    nFileSizeHigh;
    DWORD    nFileSizeLow;
    DWORD    dwReserved0;          // reparse tag if reparse point
    DWORD    dwReserved1;
    CHAR     cFileName[MAX_PATH];
    CHAR     cAlternateFileName[14]; // 8.3 short name
} WIN32_FIND_DATAA;

HANDLE FindFirstFileA(LPCSTR lpFileName, LPWIN32_FIND_DATAA lpFindFileData);
BOOL   FindNextFileA(HANDLE hFindFile, LPWIN32_FIND_DATAA lpFindFileData);
BOOL   FindClose(HANDLE hFindFile);
```

```c
WIN32_FIND_DATAA fd;
HANDLE hFind = FindFirstFileA("C:\\target\\*", &fd);
if (hFind == INVALID_HANDLE_VALUE) {
    // empty or access denied
    return;
}
do {
    if (fd.cFileName[0] == '.' &&
        (fd.cFileName[1] == '\0' ||
         (fd.cFileName[1] == '.' && fd.cFileName[2] == '\0'))) {
        continue; // skip . and ..
    }

    if (fd.dwFileAttributes & FILE_ATTRIBUTE_DIRECTORY) {
        printf("[DIR]  %s\n", fd.cFileName);
    } else {
        ULONGLONG size = ((ULONGLONG)fd.nFileSizeHigh << 32) | fd.nFileSizeLow;
        printf("[FILE] %s (%llu bytes)\n", fd.cFileName, size);
    }
} while (FindNextFileA(hFind, &fd));
FindClose(hFind);
```

**Gotcha**: The search pattern `"C:\\dir\\*"` lists everything. `"C:\\dir\\*.exe"` filters by extension. The `*` is required — passing just a directory path fails.

**Gotcha**: `FindFirstFileA` returns `INVALID_HANDLE_VALUE` (not `NULL`) on failure.

### Recursive Directory Traversal

```c
void walk_directory(const char *dir, void (*callback)(const char *path, const WIN32_FIND_DATAA *fd)) {
    char pattern[MAX_PATH];
    snprintf(pattern, MAX_PATH, "%s\\*", dir);

    WIN32_FIND_DATAA fd;
    HANDLE hFind = FindFirstFileA(pattern, &fd);
    if (hFind == INVALID_HANDLE_VALUE) return;

    do {
        // skip . and ..
        if (fd.cFileName[0] == '.' &&
            (fd.cFileName[1] == '\0' ||
             (fd.cFileName[1] == '.' && fd.cFileName[2] == '\0')))
            continue;

        char fullpath[MAX_PATH];
        snprintf(fullpath, MAX_PATH, "%s\\%s", dir, fd.cFileName);

        callback(fullpath, &fd);

        if (fd.dwFileAttributes & FILE_ATTRIBUTE_DIRECTORY) {
            walk_directory(fullpath, callback);
        }
    } while (FindNextFileA(hFind, &fd));

    FindClose(hFind);
}

// Usage
void on_file(const char *path, const WIN32_FIND_DATAA *fd) {
    if (!(fd->dwFileAttributes & FILE_ATTRIBUTE_DIRECTORY)) {
        printf("%s\n", path);
    }
}

walk_directory("C:\\Users", on_file);
```

**Gotcha**: `MAX_PATH` (260) limit. For longer paths, use `\\?\` prefix with the W (wide) functions: `FindFirstFileW(L"\\\\?\\C:\\very\\long\\path\\*", &fd)`.

**Gotcha**: Following reparse points (junctions, symlinks) in recursive traversal can cause infinite loops. Check `fd.dwFileAttributes & FILE_ATTRIBUTE_REPARSE_POINT` and skip or handle.

---

## File Mapping (mmap equivalent)

### CreateFileMappingA

```c
HANDLE CreateFileMappingA(
    HANDLE                hFile,           // file handle, or INVALID_HANDLE_VALUE for pagefile-backed
    LPSECURITY_ATTRIBUTES lpAttributes,
    DWORD                 flProtect,
    DWORD                 dwMaximumSizeHigh,
    DWORD                 dwMaximumSizeLow,
    LPCSTR                lpName           // NULL for anonymous, or global/local name
);
```

| flProtect | Value | Notes |
|-----------|-------|-------|
| `PAGE_READONLY` | `0x02` | Read only. File must be opened with `GENERIC_READ`. |
| `PAGE_READWRITE` | `0x04` | Read/write. File must be opened with `GENERIC_READ | GENERIC_WRITE`. |
| `PAGE_WRITECOPY` | `0x08` | Copy-on-write. Changes are private, not written to file. |
| `PAGE_EXECUTE_READ` | `0x20` | Read + execute. |
| `PAGE_EXECUTE_READWRITE` | `0x40` | Read + write + execute. Useful for shellcode loading. |

Section attributes (OR with flProtect):

| Flag | Value | Notes |
|------|-------|-------|
| `SEC_COMMIT` | `0x08000000` | Default. Allocate pages from pagefile. |
| `SEC_RESERVE` | `0x04000000` | Reserve without committing. |
| `SEC_IMAGE` | `0x01000000` | Map as PE image (loader applies relocations). |
| `SEC_LARGE_PAGES` | `0x80000000` | Use large pages. Requires SeLockMemoryPrivilege. |
| `SEC_NOCACHE` | `0x10000000` | Non-cached. |

### MapViewOfFile

```c
LPVOID MapViewOfFile(
    HANDLE hFileMappingObject,
    DWORD  dwDesiredAccess,
    DWORD  dwFileOffsetHigh,
    DWORD  dwFileOffsetLow,
    SIZE_T dwNumberOfBytesToMap  // 0 = map entire file
);
```

| dwDesiredAccess | Value | Notes |
|-----------------|-------|-------|
| `FILE_MAP_READ` | `0x0004` | Read access |
| `FILE_MAP_WRITE` | `0x0002` | Write access |
| `FILE_MAP_COPY` | `0x0001` | Copy-on-write |
| `FILE_MAP_EXECUTE` | `0x0020` | Execute access |
| `FILE_MAP_ALL_ACCESS` | `0x000F001F` | Full access |

### Full Example — Map File for Reading

```c
HANDLE hFile = CreateFileA("C:\\target.bin", GENERIC_READ, FILE_SHARE_READ,
                           NULL, OPEN_EXISTING, FILE_ATTRIBUTE_NORMAL, NULL);
if (hFile == INVALID_HANDLE_VALUE) return;

LARGE_INTEGER fileSize;
GetFileSizeEx(hFile, &fileSize);

HANDLE hMapping = CreateFileMappingA(hFile, NULL, PAGE_READONLY, 0, 0, NULL);
if (!hMapping) { CloseHandle(hFile); return; }

LPVOID view = MapViewOfFile(hMapping, FILE_MAP_READ, 0, 0, 0);
if (!view) { CloseHandle(hMapping); CloseHandle(hFile); return; }

// view now points to the file contents in memory
// Read it like a regular pointer:
BYTE *data = (BYTE *)view;
for (LONGLONG i = 0; i < fileSize.QuadPart; i++) {
    // process data[i]
}

UnmapViewOfFile(view);
CloseHandle(hMapping);
CloseHandle(hFile);
```

### Shared Memory Between Processes (pagefile-backed)

```c
// Process A — create
HANDLE hMap = CreateFileMappingA(INVALID_HANDLE_VALUE, NULL, PAGE_READWRITE,
                                 0, 4096, "Local\\MySharedMem");
LPVOID p = MapViewOfFile(hMap, FILE_MAP_ALL_ACCESS, 0, 0, 4096);
strcpy((char *)p, "hello from process A");

// Process B — open existing
HANDLE hMap = OpenFileMappingA(FILE_MAP_ALL_ACCESS, FALSE, "Local\\MySharedMem");
LPVOID p = MapViewOfFile(hMap, FILE_MAP_ALL_ACCESS, 0, 0, 4096);
printf("%s\n", (char *)p); // "hello from process A"
```

Name prefixes:
- `Local\\` — visible in current session
- `Global\\` — visible across all sessions (including services). Requires `SeCreateGlobalPrivilege` from non-admin contexts.

### RWX Mapping for Shellcode

```c
HANDLE hMap = CreateFileMappingA(INVALID_HANDLE_VALUE, NULL,
                                 PAGE_EXECUTE_READWRITE, 0, shellcode_len, NULL);
LPVOID exec = MapViewOfFile(hMap, FILE_MAP_ALL_ACCESS | FILE_MAP_EXECUTE, 0, 0, 0);
memcpy(exec, shellcode, shellcode_len);
((void(*)())exec)(); // execute
UnmapViewOfFile(exec);
CloseHandle(hMap);
```

**Gotcha**: `MapViewOfFile` offset must be aligned to the system allocation granularity (usually 64KB). Get it from `GetSystemInfo(&si); si.dwAllocationGranularity`.

**Gotcha**: The file mapping object keeps the file open even if you close the file handle. The file isn't fully released until all views are unmapped AND the mapping handle is closed.

**Gotcha**: `FlushViewOfFile` forces dirty pages to disk. Without it, writes may be buffered.

---

## I/O Completion Ports (IOCP)

For high-performance async I/O with many concurrent operations.

```c
// Create IOCP
HANDLE hIocp = CreateIoCompletionPort(INVALID_HANDLE_VALUE, NULL, 0, 0);
// last param 0 = number of concurrent threads = number of processors

// Associate a file handle
CreateIoCompletionPort(hFile, hIocp, (ULONG_PTR)myContextPtr, 0);

// Issue overlapped reads/writes on hFile as normal...

// Worker thread — dequeue completions
DWORD bytesTransferred;
ULONG_PTR completionKey;
LPOVERLAPPED pOv;
while (GetQueuedCompletionStatus(hIocp, &bytesTransferred, &completionKey, &pOv, INFINITE)) {
    // completionKey is whatever you passed as the third arg to CreateIoCompletionPort
    // pOv points to the OVERLAPPED you submitted
    // Use CONTAINING_RECORD or store context adjacent to OVERLAPPED
}
```

**Gotcha**: If `GetQueuedCompletionStatus` returns `FALSE` and `pOv` is not `NULL`, the I/O failed — check `GetLastError()`. If `pOv` is `NULL`, the wait itself failed.

---

## GetFullPathNameA / GetLongPathNameA

```c
DWORD GetFullPathNameA(
    LPCSTR lpFileName,
    DWORD  nBufferLength,
    LPSTR  lpBuffer,
    LPSTR  *lpFilePart    // out — points to filename within lpBuffer, can be NULL
);

DWORD GetLongPathNameA(LPCSTR lpszShortPath, LPSTR lpszLongPath, DWORD cchBuffer);
```

```c
char fullpath[MAX_PATH];
char *filepart = NULL;
GetFullPathNameA("..\\..\\target.exe", MAX_PATH, fullpath, &filepart);
// fullpath = "C:\Users\me\target.exe"
// filepart = "target.exe" (points into fullpath)

// Expand 8.3 short names to long names
char longpath[MAX_PATH];
GetLongPathNameA("C:\\PROGRA~1\\", longpath, MAX_PATH);
// longpath = "C:\Program Files\"
```

**Gotcha**: `GetFullPathNameA` does NOT check if the file exists. It just resolves `.` and `..` relative to the current working directory. Use `GetFileAttributesA` to verify existence.

---

## Common Error Codes

| Code | Constant | Meaning |
|------|----------|---------|
| 2 | `ERROR_FILE_NOT_FOUND` | File doesn't exist |
| 3 | `ERROR_PATH_NOT_FOUND` | Directory doesn't exist |
| 5 | `ERROR_ACCESS_DENIED` | ACL denied, or file is read-only/in-use |
| 6 | `ERROR_INVALID_HANDLE` | Bad handle value |
| 32 | `ERROR_SHARING_VIOLATION` | File open by another process without compatible sharing |
| 33 | `ERROR_LOCK_VIOLATION` | Byte-range lock conflict |
| 80 | `ERROR_FILE_EXISTS` | File already exists (CREATE_NEW) |
| 87 | `ERROR_INVALID_PARAMETER` | Bad argument |
| 110 | `ERROR_OPEN_FAILED` | Generic open failure |
| 183 | `ERROR_ALREADY_EXISTS` | File already existed (CREATE_ALWAYS informational) |
| 997 | `ERROR_IO_PENDING` | Overlapped I/O started, not an error |

---

## Patterns and Tips

**Always close handles**: Every `CreateFile`, `CreateFileMapping`, `FindFirstFile` needs a corresponding `CloseHandle` or `FindClose`. Leaked handles accumulate per-process.

**FILETIME to human-readable**:
```c
FILETIME ft;
SYSTEMTIME st;
FileTimeToLocalFileTime(&ft, &ft);
FileTimeToSystemTime(&ft, &st);
printf("%04d-%02d-%02d %02d:%02d:%02d\n",
    st.wYear, st.wMonth, st.wDay, st.wHour, st.wMinute, st.wSecond);
```

**FILETIME to Unix timestamp**:
```c
// FILETIME = 100ns intervals since 1601-01-01
// Unix epoch = 1970-01-01 = 116444736000000000 in FILETIME units
ULONGLONG ft_val = ((ULONGLONG)ft.dwHighDateTime << 32) | ft.dwLowDateTime;
time_t unix_time = (time_t)((ft_val - 116444736000000000ULL) / 10000000ULL);
```

**FlushFileBuffers**: Forces write-through to disk. Call after critical writes.

```c
FlushFileBuffers(hFile);
```

**SetEndOfFile**: Truncate or extend file at current file pointer position.

```c
LARGE_INTEGER pos;
pos.QuadPart = desired_size;
SetFilePointerEx(hFile, pos, NULL, FILE_BEGIN);
SetEndOfFile(hFile);
```
