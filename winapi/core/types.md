# WinAPI Types Reference

Quick-reference for every common WinAPI type, its underlying C type, width, and the gotchas that bite.

---

## Integer Types

| WinAPI Type | Underlying C Type | Size | Signed | Header |
|---|---|---|---|---|
| `BYTE` | `unsigned char` | 8-bit | No | `<windef.h>` |
| `WORD` | `unsigned short` | 16-bit | No | `<windef.h>` |
| `DWORD` | `unsigned long` | 32-bit | No | `<windef.h>` |
| `QWORD` | `unsigned __int64` | 64-bit | No | Not standard -- use `ULONGLONG` |
| `LONG` | `long` | 32-bit | Yes | `<winnt.h>` |
| `ULONG` | `unsigned long` | 32-bit | No | `<winnt.h>` |
| `LONGLONG` | `__int64` / `long long` | 64-bit | Yes | `<winnt.h>` |
| `ULONGLONG` | `unsigned __int64` | 64-bit | No | `<winnt.h>` |
| `INT` | `int` | 32-bit | Yes | `<windef.h>` |
| `UINT` | `unsigned int` | 32-bit | No | `<windef.h>` |
| `SHORT` | `short` | 16-bit | Yes | `<winnt.h>` |
| `USHORT` | `unsigned short` | 16-bit | No | `<winnt.h>` |
| `CHAR` | `char` | 8-bit | Yes | `<winnt.h>` |
| `UCHAR` | `unsigned char` | 8-bit | No | `<winnt.h>` |
| `FLOAT` | `float` | 32-bit | Yes | `<windef.h>` |

### LARGE_INTEGER / ULARGE_INTEGER

```c
// Union -- access as 64-bit or as two 32-bit halves
typedef union _LARGE_INTEGER {
    struct {
        DWORD LowPart;   // watch the order -- LowPart first on little-endian
        LONG  HighPart;
    };
    struct {
        DWORD LowPart;
        LONG  HighPart;
    } u;                  // named member for C compilers that don't support anonymous structs
    LONGLONG QuadPart;    // full 64-bit access
} LARGE_INTEGER;

typedef union _ULARGE_INTEGER {
    struct {
        DWORD LowPart;
        DWORD HighPart;
    };
    struct {
        DWORD LowPart;
        DWORD HighPart;
    } u;
    ULONGLONG QuadPart;
} ULARGE_INTEGER;
```

**Usage pattern:**
```c
LARGE_INTEGER freq, start, end;
QueryPerformanceFrequency(&freq);
QueryPerformanceCounter(&start);
// ... work ...
QueryPerformanceCounter(&end);
double elapsed = (double)(end.QuadPart - start.QuadPart) / freq.QuadPart;
```

**Gotcha:** `FILETIME` cannot be cast directly to `LARGE_INTEGER*` (alignment). Copy through `ULARGE_INTEGER`:
```c
FILETIME ft;
GetSystemTimeAsFileTime(&ft);
ULARGE_INTEGER uli;
uli.LowPart = ft.dwLowDateTime;
uli.HighPart = ft.dwHighDateTime;
ULONGLONG timestamp = uli.QuadPart; // 100-ns intervals since 1601-01-01
```

---

## Pointer-Width Types (Change Size with Architecture)

These are the types that differ between x86 (32-bit) and x64 (64-bit) builds. Critical for anything involving pointer arithmetic, buffer sizes, or interprocess data.

| WinAPI Type | x86 Size | x64 Size | Underlying |
|---|---|---|---|
| `SIZE_T` | 32-bit | 64-bit | `ULONG_PTR` |
| `SSIZE_T` | 32-bit | 64-bit | `LONG_PTR` |
| `ULONG_PTR` | 32-bit | 64-bit | `unsigned long` / `unsigned __int64` |
| `LONG_PTR` | 32-bit | 64-bit | `long` / `__int64` |
| `DWORD_PTR` | 32-bit | 64-bit | `ULONG_PTR` |
| `INT_PTR` | 32-bit | 64-bit | `int` / `__int64` |
| `UINT_PTR` | 32-bit | 64-bit | `unsigned int` / `unsigned __int64` |
| `WPARAM` | 32-bit | 64-bit | `UINT_PTR` |
| `LPARAM` | 32-bit | 64-bit | `LONG_PTR` |
| `LRESULT` | 32-bit | 64-bit | `LONG_PTR` |

**Gotcha:** `DWORD` is always 32-bit, even on x64. `DWORD_PTR` is pointer-width. Don't confuse them.

```c
// WRONG: truncates on x64
DWORD addr = (DWORD)GetProcAddress(hMod, "Foo");

// RIGHT: pointer-width cast
ULONG_PTR addr = (ULONG_PTR)GetProcAddress(hMod, "Foo");
// or just use the proper function pointer type
```

**Printf format specifiers:**
```c
SIZE_T sz = VirtualQuery(...);
printf("Size: %zu\n", sz);          // C99+ (some MSVC versions choke)
printf("Size: %Iu\n", sz);          // MSVC-specific, always works
printf("Ptr: %p\n", (void*)ptr);    // pointers
printf("DWORD_PTR: %" PRIuPTR "\n", val); // <inttypes.h>, portable
```

---

## Handle Types

All handles are pointer-sized opaque values. They are NOT interchangeable even though they're all `void*` underneath.

| Type | What It Handles | Invalid Value | Header |
|---|---|---|---|
| `HANDLE` | Generic (files, events, mutexes, threads, processes, tokens, pipes, mailslots, heaps, file mappings, snapshots, jobs) | `NULL` or `INVALID_HANDLE_VALUE` (-1) | `<winnt.h>` |
| `HMODULE` | Loaded DLL/EXE base address | `NULL` | `<windef.h>` |
| `HINSTANCE` | Same as `HMODULE` (identical typedef) | `NULL` | `<windef.h>` |
| `HWND` | Window | `NULL` | `<windef.h>` |
| `HKEY` | Registry key | `NULL` | `<winreg.h>` |
| `HDC` | Device context (GDI drawing) | `NULL` | `<windef.h>` |
| `HBITMAP` | GDI bitmap | `NULL` | `<windef.h>` |
| `HBRUSH` | GDI brush | `NULL` | `<windef.h>` |
| `HFONT` | GDI font | `NULL` | `<windef.h>` |
| `HICON` | Icon | `NULL` | `<windef.h>` |
| `HMENU` | Menu | `NULL` | `<windef.h>` |
| `HINTERNET` | WinINet/WinHTTP session/connection/request | `NULL` | `<wininet.h>` / `<winhttp.h>` |
| `SOCKET` | Winsock socket (actually `UINT_PTR`) | `INVALID_SOCKET` (~0) | `<winsock2.h>` |
| `SC_HANDLE` | Service Control Manager / service | `NULL` | `<winsvc.h>` |
| `HCRYPTPROV` | CryptoAPI provider (legacy) | `0` | `<wincrypt.h>` |
| `BCRYPT_ALG_HANDLE` | BCrypt algorithm provider | `NULL` | `<bcrypt.h>` |
| `BCRYPT_KEY_HANDLE` | BCrypt key | `NULL` | `<bcrypt.h>` |
| `BCRYPT_HASH_HANDLE` | BCrypt hash object | `NULL` | `<bcrypt.h>` |

### HANDLE Gotchas

**`NULL` vs `INVALID_HANDLE_VALUE`:** This is one of the worst inconsistencies in the API.

```c
// CreateFile returns INVALID_HANDLE_VALUE on failure (not NULL)
HANDLE hFile = CreateFileA("test.txt", GENERIC_READ, 0, NULL, OPEN_EXISTING, 0, NULL);
if (hFile == INVALID_HANDLE_VALUE) { /* error */ }

// CreateMutex returns NULL on failure (not INVALID_HANDLE_VALUE)
HANDLE hMutex = CreateMutexA(NULL, FALSE, "MyMutex");
if (hMutex == NULL) { /* error */ }

// OpenProcess returns NULL on failure
HANDLE hProc = OpenProcess(PROCESS_ALL_ACCESS, FALSE, pid);
if (hProc == NULL) { /* error */ }
```

**Functions that return `INVALID_HANDLE_VALUE` on failure:**
- `CreateFile`
- `CreateNamedPipe`
- `CreateToolhelp32Snapshot` (usually -- docs are ambiguous, check both)
- `FindFirstFile`

**Everything else returns `NULL` on failure** (OpenProcess, CreateThread, CreateEvent, CreateMutex, CreateFileMapping, etc.).

**Handle closure:**
```c
// Most handles
CloseHandle(h);

// Specific types need their own close function
RegCloseKey(hKey);
closesocket(sock);
FindClose(hFind);
CloseServiceHandle(hSvc);
BCryptCloseAlgorithmProvider(hAlg, 0);
BCryptDestroyKey(hKey);
BCryptDestroyHash(hHash);
InternetCloseHandle(hInet);
DeleteDC(hDC);       // for CreateDC
ReleaseDC(hwnd, hDC); // for GetDC
DeleteObject(hBmp);   // GDI objects (HBITMAP, HBRUSH, HFONT, HPEN)
DestroyIcon(hIcon);
DestroyMenu(hMenu);
CryptReleaseContext(hProv, 0);
```

### SOCKET Specifics

```c
// SOCKET is UINT_PTR, not HANDLE. Different invalid value.
SOCKET s = socket(AF_INET, SOCK_STREAM, IPPROTO_TCP);
if (s == INVALID_SOCKET) { /* WSAGetLastError() */ }

// Can use in some HANDLE-expecting functions (e.g., WaitForSingleObject on Vista+)
// But don't pass to CloseHandle -- use closesocket()
```

### Pseudo-Handles

```c
// These don't need to be closed. They're constants, not real handles.
HANDLE hProc = GetCurrentProcess();   // returns (HANDLE)-1
HANDLE hThread = GetCurrentThread();  // returns (HANDLE)-2

// To get a real handle (for duplication, passing to another process):
HANDLE hReal;
DuplicateHandle(GetCurrentProcess(), GetCurrentThread(),
                GetCurrentProcess(), &hReal, 0, FALSE, DUPLICATE_SAME_ACCESS);
// NOW you must CloseHandle(hReal)
```

---

## String Types

### Core String Typedefs

| Type | Underlying | Meaning |
|---|---|---|
| `CHAR` | `char` | 8-bit ANSI character |
| `WCHAR` | `wchar_t` (16-bit on Windows) | UTF-16LE character |
| `TCHAR` | `CHAR` or `WCHAR` depending on `UNICODE` | Generic-text mapping |
| `LPSTR` | `char*` | Pointer to ANSI string |
| `LPCSTR` | `const char*` | Pointer to const ANSI string |
| `LPWSTR` | `WCHAR*` (aka `wchar_t*`) | Pointer to wide string |
| `LPCWSTR` | `const WCHAR*` | Pointer to const wide string |
| `LPTSTR` | `LPSTR` or `LPWSTR` | Generic pointer |
| `LPCTSTR` | `LPCSTR` or `LPCWSTR` | Generic const pointer |
| `BSTR` | `OLECHAR*` (with length prefix) | COM/OLE string |
| `LPBYTE` | `BYTE*` | Pointer to bytes (not null-terminated) |
| `PVOID` | `void*` | Generic pointer |
| `LPVOID` | `void*` | Same as PVOID (LP prefix is historical) |
| `LPCVOID` | `const void*` | Const generic pointer |

### LP/P Prefix Decoder

The `LP` prefix means "Long Pointer" -- a relic from 16-bit segmented memory.

- `LP` = Long Pointer = just a pointer (`*`)
- `C` = Const
- `STR` = String (char-based)
- `WSTR` = Wide String (WCHAR-based)
- `TSTR` = TCHAR String (generic)
- `P` = Pointer (same as LP in 32/64-bit)

So: `LPCWSTR` = Long Pointer to Const Wide String = `const wchar_t*`

### ANSI vs Unicode (A/W Suffixes)

Almost every WinAPI function that takes strings exists in two versions:

```c
// These are actually macros that resolve based on UNICODE #define
CreateFileA("test.txt", ...);    // ANSI version -- takes char*
CreateFileW(L"test.txt", ...);   // Wide version -- takes wchar_t*

// CreateFile (no suffix) is a macro:
// #ifdef UNICODE
// #define CreateFile CreateFileW
// #else
// #define CreateFile CreateFileA
// #endif
```

**Always use the W (wide) versions explicitly for security work.** Reasons:
1. No codepage ambiguity -- UTF-16LE is unambiguous
2. A versions internally convert to W and call the W version anyway
3. Paths can contain characters that A versions mangle
4. You can handle paths longer than MAX_PATH with `\\?\` prefix (W only)
5. Native NT APIs are all Unicode -- W is closer to the kernel

```c
// Explicit wide string literal
LPCWSTR path = L"C:\\Windows\\System32\\cmd.exe";

// UTF-8 to UTF-16 conversion when you need it
int wlen = MultiByteToWideChar(CP_UTF8, 0, utf8str, -1, NULL, 0);
LPWSTR wstr = (LPWSTR)malloc(wlen * sizeof(WCHAR));
MultiByteToWideChar(CP_UTF8, 0, utf8str, -1, wstr, wlen);

// UTF-16 to UTF-8
int u8len = WideCharToMultiByte(CP_UTF8, 0, wstr, -1, NULL, 0, NULL, NULL);
char *utf8 = (char*)malloc(u8len);
WideCharToMultiByte(CP_UTF8, 0, wstr, -1, utf8, u8len, NULL, NULL);
```

### BSTR (COM Strings)

```c
// BSTR has a 4-byte length prefix BEFORE the pointer
// Memory layout: [4-byte length][string data][null terminator]
// The BSTR pointer points at the string data, not the length

BSTR bstr = SysAllocString(L"Hello");
UINT len = SysStringLen(bstr);     // 5 (character count)
UINT bytes = SysStringByteLen(bstr); // 10 (byte count)
SysFreeString(bstr);

// You can pass BSTR to functions expecting LPWSTR (it's compatible)
// But you CANNOT pass LPWSTR to functions expecting BSTR (no length prefix)
```

### TCHAR and Generic-Text Mappings

```c
// These resolve based on _UNICODE / UNICODE defines
#ifdef UNICODE
    typedef WCHAR TCHAR;
    #define _T(x) L##x
    #define TEXT(x) L##x
    // _tcslen -> wcslen, _tcscpy -> wcscpy, etc.
#else
    typedef char TCHAR;
    #define _T(x) x
    #define TEXT(x) x
    // _tcslen -> strlen, _tcscpy -> strcpy, etc.
#endif
```

**Recommendation:** Don't use TCHAR in new code. Pick W (wide) and be explicit. TCHAR was for writing code that compiles for both Win9x (ANSI) and NT (Unicode). Win9x is dead.

---

## Boolean Types

| Type | Underlying | True | False | Header |
|---|---|---|---|---|
| `BOOL` | `int` (32-bit) | Any non-zero (usually `TRUE` = 1) | `FALSE` = 0 | `<windef.h>` |
| `BOOLEAN` | `BYTE` (8-bit) | `TRUE` = 1 | `FALSE` = 0 | `<winnt.h>` |

**Gotcha:** `BOOL` is NOT `bool`. It's a 32-bit int.

```c
// WRONG: some functions return values > 1 or < 0 that are still "true"
BOOL result = SomeFunction();
if (result == TRUE) { ... }  // WRONG -- might miss valid true values

// RIGHT:
if (result) { ... }          // any non-zero is true
if (!result) { ... }         // only zero is false

// BOOLEAN is 8-bit, used in native NT functions
// RtlAdjustPrivilege uses BOOLEAN, not BOOL
```

---

## GUID / UUID

```c
// All the same structure, different names for different contexts
typedef struct _GUID {
    unsigned long  Data1;        // 4 bytes
    unsigned short Data2;        // 2 bytes
    unsigned short Data3;        // 2 bytes
    unsigned char  Data4[8];     // 8 bytes
} GUID;

typedef GUID IID;      // COM Interface ID
typedef GUID CLSID;    // COM Class ID
typedef GUID UUID;     // RPC UUID
typedef GUID FMTID;    // Property set format ID

// Declaring a GUID constant
// {6B29FC40-CA47-1067-B31D-00DD010662DA}
DEFINE_GUID(MY_GUID,
    0x6b29fc40, 0xca47, 0x1067,
    0xb3, 0x1d, 0x00, 0xdd, 0x01, 0x06, 0x62, 0xda);

// Or inline:
const GUID MY_GUID = {
    0x6b29fc40, 0xca47, 0x1067,
    {0xb3, 0x1d, 0x00, 0xdd, 0x01, 0x06, 0x62, 0xda}
};

// String conversion
WCHAR guidStr[40];
StringFromGUID2(&MY_GUID, guidStr, 40);
// Result: L"{6B29FC40-CA47-1067-B31D-00DD010662DA}"

// Parse from string
GUID parsed;
CLSIDFromString(L"{6B29FC40-CA47-1067-B31D-00DD010662DA}", &parsed);

// Generate new GUID
GUID newGuid;
CoCreateGuid(&newGuid);
// or UuidCreate(&newGuid); // from rpc.h

// Comparison
if (IsEqualGUID(&guid1, &guid2)) { ... }
// or memcmp(&guid1, &guid2, sizeof(GUID)) == 0
```

---

## Error Code Types

### NTSTATUS

```c
typedef LONG NTSTATUS;  // 32-bit signed

// Bit layout:
// [31:30] Severity  (00=Success, 01=Informational, 10=Warning, 11=Error)
// [29]    Customer flag (1=customer-defined, 0=MS-defined)
// [28]    Reserved
// [27:16] Facility code
// [15:0]  Status code

// Examples:
// STATUS_SUCCESS            = 0x00000000
// STATUS_INFO_LENGTH_MISMATCH = 0xC0000004  (severity=11=Error)
// STATUS_BUFFER_OVERFLOW    = 0x80000005  (severity=10=Warning, but data is valid!)

// Test macros (from <winternl.h> or <ntstatus.h>):
#define NT_SUCCESS(Status)     (((NTSTATUS)(Status)) >= 0)
#define NT_INFORMATION(Status) ((((ULONG)(Status)) >> 30) == 1)
#define NT_WARNING(Status)     ((((ULONG)(Status)) >> 30) == 2)
#define NT_ERROR(Status)       ((((ULONG)(Status)) >> 30) == 3)
```

### HRESULT

```c
typedef LONG HRESULT;  // 32-bit signed

// Bit layout:
// [31]    Severity (0=Success, 1=Failure)
// [30:16] Facility code
// [15:0]  Error code

// Common values:
// S_OK      = 0x00000000
// S_FALSE   = 0x00000001  (success, but "false" result -- NOT a failure)
// E_FAIL    = 0x80004005
// E_ACCESSDENIED = 0x80070005

// Test macros:
#define SUCCEEDED(hr) (((HRESULT)(hr)) >= 0)
#define FAILED(hr)    (((HRESULT)(hr)) < 0)

// Convert Win32 error to HRESULT:
HRESULT hr = HRESULT_FROM_WIN32(GetLastError());
// Note: HRESULT_FROM_WIN32(ERROR_SUCCESS) == S_OK
```

### DWORD (Win32 Error)

```c
// Most Win32 functions set this on failure
DWORD err = GetLastError();  // 32-bit unsigned

// Common values defined in <winerror.h>:
// ERROR_SUCCESS             = 0
// ERROR_FILE_NOT_FOUND      = 2
// ERROR_ACCESS_DENIED       = 5
// ERROR_INVALID_HANDLE      = 6
```

See `error_handling.md` for the complete error code table and handling patterns.

---

## Struct Packing and Alignment

### Default Packing

MSVC defaults to natural alignment (members aligned to their size, up to 8 bytes). MinGW follows the same ABI.

```c
// This struct is 12 bytes with default packing:
typedef struct {
    BYTE  a;     // offset 0, 1 byte
                 // 3 bytes padding
    DWORD b;     // offset 4, 4 bytes
    WORD  c;     // offset 8, 2 bytes
                 // 2 bytes padding (struct padded to DWORD alignment)
} Example;       // sizeof = 12

// Reorder for minimal padding:
typedef struct {
    DWORD b;     // offset 0
    WORD  c;     // offset 4
    BYTE  a;     // offset 6
                 // 1 byte padding
} ExamplePacked; // sizeof = 8
```

### Packing Pragmas

```c
// MSVC and MinGW
#pragma pack(push, 1)  // set 1-byte packing
typedef struct {
    BYTE  a;     // offset 0
    DWORD b;     // offset 1  (unaligned!)
    WORD  c;     // offset 5
} PackedStruct;  // sizeof = 7
#pragma pack(pop)      // restore previous packing

// GCC/MinGW attribute (equivalent)
typedef struct __attribute__((packed)) {
    BYTE  a;
    DWORD b;
    WORD  c;
} PackedStruct;
```

**Gotcha:** Many WinAPI structs require `#include <pshpack1.h>` / `#include <poppack.h>` or specific packing. Network protocol structs and PE headers typically need `#pragma pack(push, 1)`.

### Structs with cbSize

Many WinAPI structs require you to set a size field before use:

```c
STARTUPINFOW si = { 0 };
si.cb = sizeof(STARTUPINFOW);  // REQUIRED -- API checks this

OSVERSIONINFOEXW osvi = { 0 };
osvi.dwOSVersionInfoSize = sizeof(OSVERSIONINFOEXW);  // REQUIRED

WNDCLASSEXW wc = { 0 };
wc.cbSize = sizeof(WNDCLASSEXW);  // REQUIRED
```

**If you forget to set cbSize, the API call silently fails or returns garbage.** This is a top-5 WinAPI bug.

### Variable-Length Structs

Some structs have a flexible array member at the end:

```c
typedef struct _TOKEN_PRIVILEGES {
    DWORD               PrivilegeCount;
    LUID_AND_ATTRIBUTES Privileges[ANYSIZE_ARRAY];  // ANYSIZE_ARRAY = 1
} TOKEN_PRIVILEGES;

// Allocate for multiple privileges:
size_t sz = sizeof(TOKEN_PRIVILEGES) + (count - 1) * sizeof(LUID_AND_ATTRIBUTES);
TOKEN_PRIVILEGES *tp = (TOKEN_PRIVILEGES*)malloc(sz);
tp->PrivilegeCount = count;
```

---

## Commonly Confusing Typedefs

| Pair | Are They The Same? | Notes |
|---|---|---|
| `HMODULE` / `HINSTANCE` | Yes | Identical typedef. Both are the module's base address. |
| `HANDLE` / `PVOID` | Technically yes | Both are `void*`, but semantically different. Don't interchange. |
| `WPARAM` / `UINT_PTR` | Yes | `WPARAM` is `UINT_PTR`. |
| `LPARAM` / `LONG_PTR` | Yes | `LPARAM` is `LONG_PTR`. |
| `LRESULT` / `LONG_PTR` | Yes | `LRESULT` is `LONG_PTR`. |
| `ATOM` / `WORD` | Yes | Both `unsigned short`. Returned by `RegisterClass`. |
| `COLORREF` / `DWORD` | Yes | Both `unsigned long`. RGB packed as `0x00BBGGRR`. |
| `HGLOBAL` / `HANDLE` | Yes | Legacy global memory handle. |
| `HLOCAL` / `HANDLE` | Yes | Legacy local memory handle. |
| `FARPROC` | `INT_PTR (__stdcall *)()` | Return type of `GetProcAddress`. Cast to actual signature. |
| `PROC` | Same as `FARPROC` | |
| `CALLBACK` | `__stdcall` | Calling convention macro for callback functions. |
| `WINAPI` | `__stdcall` | Calling convention macro for API functions. |
| `APIENTRY` | `__stdcall` | Same as WINAPI. |
| `NTAPI` | `__stdcall` | Used for NT native API functions. |

### Calling Conventions Matter

```c
// Most WinAPI functions are __stdcall (callee cleans stack)
// C default is __cdecl (caller cleans stack)
// Getting this wrong corrupts the stack

// Correct callback signature:
DWORD WINAPI ThreadProc(LPVOID lpParam);         // CreateThread callback
LRESULT CALLBACK WndProc(HWND, UINT, WPARAM, LPARAM);  // Window procedure
BOOL CALLBACK EnumWindowsProc(HWND, LPARAM);     // EnumWindows callback

// When casting GetProcAddress results, include the calling convention:
typedef NTSTATUS (NTAPI *pNtQueryInformation)(HANDLE, ULONG, PVOID, ULONG, PULONG);
pNtQueryInformation NtQueryInfo = (pNtQueryInformation)GetProcAddress(hNtdll, "NtQueryInformationProcess");
```

### VOID Variants

```c
typedef void             VOID;
typedef void*            PVOID;
typedef void*            LPVOID;
typedef const void*      LPCVOID;
// All just void/void* with different notation
```

### Pointer Typedefs (P-prefix pattern)

Almost every type `X` has `PX` (pointer) and `LPX` (long pointer) variants:

```c
typedef DWORD *PDWORD, *LPDWORD;
typedef BYTE  *PBYTE,  *LPBYTE;
typedef WORD  *PWORD,  *LPWORD;
typedef LONG  *PLONG,  *LPLONG;
typedef WCHAR *PWCHAR;
typedef CHAR  *PCHAR;
typedef BOOL  *PBOOL,  *LPBOOL;
// P and LP are always identical on 32/64-bit Windows
```

---

## Security Descriptor Types

```c
typedef PVOID PSECURITY_DESCRIPTOR;  // opaque, but actually points to SECURITY_DESCRIPTOR struct
typedef DWORD SECURITY_INFORMATION;  // bitmask
typedef PVOID PSID;                  // opaque Security Identifier

// SID is variable-length. Never stack-allocate a raw SID.
// Use ConvertStringSidToSid / ConvertSidToStringSid for string form:
// "S-1-5-18" = Local System
// "S-1-5-32-544" = Administrators group

typedef WORD SECURITY_DESCRIPTOR_CONTROL;  // flags
typedef DWORD ACCESS_MASK;                 // 32-bit access rights bitmask
```

---

## NT Native Types

These appear when working with undocumented/native APIs:

```c
// From <winternl.h> (partially documented) or ntddk.h (DDK)
typedef struct _UNICODE_STRING {
    USHORT Length;         // byte count, NOT including null terminator
    USHORT MaximumLength;  // buffer size in bytes
    PWSTR  Buffer;         // may or may NOT be null-terminated
} UNICODE_STRING, *PUNICODE_STRING;

typedef struct _OBJECT_ATTRIBUTES {
    ULONG           Length;           // sizeof(OBJECT_ATTRIBUTES)
    HANDLE          RootDirectory;
    PUNICODE_STRING ObjectName;
    ULONG           Attributes;       // OBJ_CASE_INSENSITIVE, etc.
    PVOID           SecurityDescriptor;
    PVOID           SecurityQualityOfService;
} OBJECT_ATTRIBUTES, *POBJECT_ATTRIBUTES;

// Initialize macro
#define InitializeObjectAttributes(p, n, a, r, s) { \
    (p)->Length = sizeof(OBJECT_ATTRIBUTES);         \
    (p)->RootDirectory = r;                          \
    (p)->Attributes = a;                             \
    (p)->ObjectName = n;                             \
    (p)->SecurityDescriptor = s;                     \
    (p)->SecurityQualityOfService = NULL;             \
}

typedef struct _CLIENT_ID {
    HANDLE UniqueProcess;   // PID (cast to HANDLE)
    HANDLE UniqueThread;    // TID (cast to HANDLE)
} CLIENT_ID, *PCLIENT_ID;

typedef struct _IO_STATUS_BLOCK {
    union {
        NTSTATUS Status;
        PVOID    Pointer;  // reserved
    };
    ULONG_PTR Information; // bytes transferred, etc.
} IO_STATUS_BLOCK, *PIO_STATUS_BLOCK;
```

**Gotcha:** `UNICODE_STRING.Buffer` is NOT guaranteed to be null-terminated. `Length` is in bytes, not characters. Always use `Length / sizeof(WCHAR)` for character count.

---

## Format Reference

Quick lookup for printf-family format specifiers with WinAPI types:

| Type | printf | wprintf |
|---|---|---|
| `DWORD` | `%lu` or `%u` | `%lu` |
| `LONG` | `%ld` | `%ld` |
| `SIZE_T` | `%zu` or `%Iu` | `%zu` or `%Iu` |
| `ULONG_PTR` / `DWORD_PTR` | `%Iu` | `%Iu` |
| `LONGLONG` | `%lld` or `%I64d` | same |
| `ULONGLONG` | `%llu` or `%I64u` | same |
| `HANDLE` / pointer | `%p` | `%p` |
| `HRESULT` / `NTSTATUS` | `0x%08lX` | same |
| `BOOL` | `%d` | `%d` |
| `WCHAR*` | N/A (use `%ls` or `wprintf`) | `%s` or `%ls` |
| `char*` | `%s` | `%hs` or `%S` |
