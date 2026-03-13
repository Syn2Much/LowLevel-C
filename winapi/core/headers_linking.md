# WinAPI Headers and Linking Reference

Every header you need, what it provides, include order traps, linker flags, and the preprocessor defines that gate API availability.

---

## Critical Include Order Rules

### Rule 1: winsock2.h BEFORE windows.h

```c
// WRONG -- causes hundreds of redefinition errors
#include <windows.h>
#include <winsock2.h>

// RIGHT
#include <winsock2.h>
#include <ws2tcpip.h>   // getaddrinfo, inet_pton, etc.
#include <windows.h>

// OR use WIN32_LEAN_AND_MEAN to prevent windows.h from including winsock.h (v1):
#define WIN32_LEAN_AND_MEAN
#include <windows.h>
#include <winsock2.h>
#include <ws2tcpip.h>
```

`windows.h` includes `winsock.h` (Winsock 1.1) by default. `winsock2.h` redefines the same types. Include `winsock2.h` first or use `WIN32_LEAN_AND_MEAN`.

### Rule 2: WIN32_LEAN_AND_MEAN

```c
#define WIN32_LEAN_AND_MEAN
#include <windows.h>
```

Excludes from `windows.h`:
- Winsock 1.1 (`winsock.h`)
- Cryptography (`wincrypt.h`)
- DDE (`dde.h`, `ddeml.h`)
- RPC (`rpc.h`)
- Shell (`shellapi.h`)
- OLE/COM helpers
- MMSystem (`mmsystem.h`)

**Use it by default.** Then include what you actually need explicitly.

### Rule 3: UNICODE and _UNICODE Together

```c
// Both must be defined for full Unicode support
#define UNICODE     // WinAPI macros resolve to W versions
#define _UNICODE    // CRT _t* functions resolve to wide versions

// Or in build system:
// MSVC: /DUNICODE /D_UNICODE
// gcc: -DUNICODE -D_UNICODE

// UNICODE alone: CreateFile -> CreateFileW, but _tcslen is still strlen
// _UNICODE alone: _tcslen -> wcslen, but CreateFile is still CreateFileA
// Both: everything is consistent
```

---

## Major Headers Reference

### Core / Always Needed

| Header | Provides | Notes |
|---|---|---|
| `<windows.h>` | Meta-header that includes most Win32 API | Controls what's included via defines |
| `<windef.h>` | BYTE, WORD, DWORD, BOOL, HANDLE, HWND, etc. | Included by windows.h |
| `<winnt.h>` | LARGE_INTEGER, UNICODE_STRING, ACCESS_MASK, SID, ACL, TOKEN_*, memory constants, PE structures | Included by windows.h |
| `<winbase.h>` | CreateFile, CreateProcess, VirtualAlloc, Heap*, Thread*, Mutex, Event, Pipe, Console, File I/O, Module loading | Included by windows.h |
| `<winerror.h>` | ERROR_* constants, HRESULT values | Included by windows.h |
| `<winuser.h>` | Window management, messages, input, clipboard, menus | Included by windows.h |
| `<wingdi.h>` | GDI functions, HDC, HBITMAP, fonts, drawing | Included by windows.h |

### System Information and Processes

| Header | Provides | Link Flag |
|---|---|---|
| `<tlhelp32.h>` | CreateToolhelp32Snapshot, Process32First/Next, Thread32First/Next, Module32First/Next | (kernel32, already linked) |
| `<psapi.h>` | EnumProcesses, EnumProcessModules, GetModuleFileNameEx, GetProcessMemoryInfo | `-lpsapi` / `psapi.lib` |
| `<winternl.h>` | NtQueryInformationProcess, NtQuerySystemInformation, PEB, TEB (partial) | ntdll.dll (load dynamically or `-lntdll`) |
| `<ntstatus.h>` | STATUS_* constants | No lib needed (just defines) |
| `<processthreadsapi.h>` | CreateProcess, OpenProcess, CreateThread (modern SDK partitioned header) | (kernel32) |
| `<memoryapi.h>` | VirtualAlloc, VirtualProtect, ReadProcessMemory, WriteProcessMemory (partitioned) | (kernel32) |
| `<wow64apiset.h>` | IsWow64Process, IsWow64Process2 | (kernel32) |
| `<powerbase.h>` | CallNtPowerInformation | `-lpowrprof` / `powrprof.lib` |

### Networking

| Header | Provides | Link Flag |
|---|---|---|
| `<winsock2.h>` | Socket functions: socket, bind, listen, connect, send, recv, select, WSAStartup | `-lws2_32` / `ws2_32.lib` |
| `<ws2tcpip.h>` | getaddrinfo, freeaddrinfo, inet_pton, inet_ntop, sockaddr_in6 | (same lib as winsock2) |
| `<mswsock.h>` | TransmitFile, AcceptEx, ConnectEx, DisconnectEx | `-lmswsock` / `mswsock.lib` |
| `<ws2ipdef.h>` | IP_MREQ, IPV6_MREQ, multicast structures | (included by ws2tcpip.h) |
| `<iphlpapi.h>` | GetAdaptersInfo, GetAdaptersAddresses, GetIpForwardTable, SendARP | `-liphlpapi` / `iphlpapi.lib` |
| `<icmpapi.h>` | IcmpSendEcho, IcmpCreateFile | `-liphlpapi` |
| `<wininet.h>` | InternetOpen, InternetOpenUrl, HttpOpenRequest, FTP functions | `-lwininet` / `wininet.lib` |
| `<winhttp.h>` | WinHttpOpen, WinHttpConnect, WinHttpOpenRequest (preferred over WinINet) | `-lwinhttp` / `winhttp.lib` |
| `<windns.h>` | DnsQuery, DnsRecordListFree | `-ldnsapi` / `dnsapi.lib` |

### Security and Cryptography

| Header | Provides | Link Flag |
|---|---|---|
| `<wincrypt.h>` | CryptoAPI: CryptAcquireContext, CryptEncrypt, CertOpenStore, certificate functions | `-lcrypt32 -ladvapi32` / `crypt32.lib advapi32.lib` |
| `<bcrypt.h>` | BCrypt* (modern crypto): BCryptOpenAlgorithmProvider, BCryptGenerateSymmetricKey, hashing | `-lbcrypt` / `bcrypt.lib` |
| `<ncrypt.h>` | NCrypt* (CNG key storage): NCryptOpenStorageProvider, NCryptCreatePersistedKey | `-lncrypt` / `ncrypt.lib` |
| `<security.h>` | SSPI: AcquireCredentialsHandle, InitializeSecurityContext (Kerberos, NTLM, Schannel) | `-lsecur32` / `secur32.lib` |
| `<ntsecapi.h>` | LsaOpenPolicy, LsaEnumerateAccountRights, audit/privilege functions | `-ladvapi32` |
| `<sddl.h>` | ConvertSidToStringSid, ConvertStringSecurityDescriptorToSecurityDescriptor | `-ladvapi32` |
| `<aclapi.h>` | GetNamedSecurityInfo, SetNamedSecurityInfo, SetEntriesInAcl | `-ladvapi32` |
| `<wintrust.h>` | WinVerifyTrust (Authenticode signature verification) | `-lwintrust` / `wintrust.lib` |
| `<dpapi.h>` | CryptProtectData, CryptUnprotectData (DPAPI) | `-lcrypt32` |
| `<subauth.h>` | SAM/LSA subauthentication types | No lib |

### Registry

| Header | Provides | Link Flag |
|---|---|---|
| `<winreg.h>` | RegOpenKeyEx, RegQueryValueEx, RegSetValueEx, RegEnumKeyEx, RegDeleteKey | `-ladvapi32` / `advapi32.lib` |

### Services

| Header | Provides | Link Flag |
|---|---|---|
| `<winsvc.h>` | OpenSCManager, CreateService, StartService, ControlService, service dispatch | `-ladvapi32` |

### COM / OLE

| Header | Provides | Link Flag |
|---|---|---|
| `<objbase.h>` | CoInitializeEx, CoCreateInstance, CoTaskMemAlloc | `-lole32` / `ole32.lib` |
| `<combaseapi.h>` | Modern partitioned COM base | `-lole32` |
| `<oleauto.h>` | SysAllocString, SysFreeString, VariantInit, SafeArray*, IDispatch helpers | `-loleaut32` / `oleaut32.lib` |
| `<oaidl.h>` | IDispatch, VARIANT, SAFEARRAY type definitions | (no lib, just types) |
| `<unknwn.h>` | IUnknown definition | (no lib) |
| `<comdef.h>` | C++ COM helpers: _com_ptr_t, _bstr_t, _variant_t | (MSVC C++ only) |
| `<wbemidl.h>` | WMI: IWbemLocator, IWbemServices | `-lole32 -loleaut32 -lwbemuuid` |
| `<taskschd.h>` | Task Scheduler 2.0 COM interfaces | `-ltaskschd -lole32` |

### Shell / UI

| Header | Provides | Link Flag |
|---|---|---|
| `<shellapi.h>` | ShellExecute, SHGetFileInfo, SHGetFolderPath, NOTIFYICONDATA (tray icons) | `-lshell32` / `shell32.lib` |
| `<shlobj.h>` | SHGetKnownFolderPath, SHBrowseForFolder, IShellLink, advanced shell | `-lshell32 -lole32` |
| `<shlwapi.h>` | Path* helpers (PathCombine, PathFindExtension), StrStr*, URL* | `-lshlwapi` / `shlwapi.lib` |
| `<commctrl.h>` | Common controls: ListView, TreeView, ToolBar, etc. | `-lcomctl32` / `comctl32.lib` |
| `<commdlg.h>` | GetOpenFileName, GetSaveFileName, ChooseColor, ChooseFont | `-lcomdlg32` / `comdlg32.lib` |
| `<uxtheme.h>` | Visual styles/themes: OpenThemeData, DrawThemeBackground | `-luxtheme` / `uxtheme.lib` |
| `<dwmapi.h>` | Desktop Window Manager: DwmExtendFrameIntoClientArea, DwmSetWindowAttribute | `-ldwmapi` / `dwmapi.lib` |

### Debugging and Diagnostics

| Header | Provides | Link Flag |
|---|---|---|
| `<dbghelp.h>` | StackWalk64, SymFromAddr, SymInitialize, MiniDumpWriteDump, UnDecorateSymbolName | `-ldbghelp` / `dbghelp.lib` |
| `<imagehlp.h>` | ImageLoad, CheckSumMappedFile, MapAndLoad (PE utilities) | `-limagehlp` / `imagehlp.lib` |
| `<evntrace.h>` | ETW: StartTrace, EnableTrace, OpenTrace, ProcessTrace | `-ladvapi32` (or `-ltdh` for consumer) |
| `<tdh.h>` | ETW consumer: TdhGetEventInformation, TdhGetEventMapInformation | `-ltdh` / `tdh.lib` |
| `<evntprov.h>` | ETW provider: EventRegister, EventWrite | `-ladvapi32` |

### File System and I/O

| Header | Provides | Link Flag |
|---|---|---|
| `<fileapi.h>` | CreateFile, ReadFile, WriteFile, GetFileSize, FindFirstFile (partitioned) | (kernel32) |
| `<ioapiset.h>` | DeviceIoControl, GetOverlappedResult, CancelIo | (kernel32) |
| `<namedpipeapi.h>` | CreateNamedPipe, ConnectNamedPipe | (kernel32) |
| `<winioctl.h>` | IOCTL_* constants, FSCTL_* constants, disk/volume control codes | (just defines) |

### Threading and Synchronization

| Header | Provides | Link Flag |
|---|---|---|
| `<synchapi.h>` | Critical sections, SRW locks, condition variables, WaitForSingleObject | (kernel32) |
| `<threadpoolapiset.h>` | CreateThreadpoolWork, SubmitThreadpoolWork, thread pool callbacks | (kernel32) |

### Versioning

| Header | Provides | Link Flag |
|---|---|---|
| `<versionhelpers.h>` | IsWindows10OrGreater, IsWindowsVistaOrGreater, etc. (inline functions) | (no lib, inline) |
| `<winver.h>` | GetFileVersionInfo, VerQueryValue | `-lversion` / `version.lib` |

### Miscellaneous

| Header | Provides | Link Flag |
|---|---|---|
| `<userenv.h>` | CreateEnvironmentBlock, GetUserProfileDirectory, LoadUserProfile | `-luserenv` / `userenv.lib` |
| `<lm.h>` | NetUserEnum, NetShareEnum, NetLocalGroupGetMembers (LAN Manager) | `-lnetapi32` / `netapi32.lib` |
| `<dsgetdc.h>` | DsGetDcName (domain controller discovery) | `-lnetapi32` |
| `<ntsecapi.h>` | LsaOpenPolicy, LsaEnumerateAccountRights | `-ladvapi32` |
| `<setupapi.h>` | Device enumeration: SetupDiGetClassDevs, SetupDiEnumDeviceInfo | `-lsetupapi` / `setupapi.lib` |
| `<cfgmgr32.h>` | PnP device configuration | `-lcfgmgr32` / `cfgmgr32.lib` |
| `<pdh.h>` | Performance counters: PdhOpenQuery, PdhAddCounter | `-lpdh` / `pdh.lib` |
| `<rpc.h>` | RPC runtime: UuidCreate, RpcStringBindingCompose | `-lrpcrt4` / `rpcrt4.lib` |
| `<intrin.h>` | Compiler intrinsics: __cpuid, __rdtsc, _mm_*, __debugbreak | (no lib, compiler built-in) |
| `<immintrin.h>` | SIMD intrinsics (SSE, AVX) | (no lib) |

---

## Version Macros

These control which APIs are available. Define them BEFORE any Windows header include.

### _WIN32_WINNT / WINVER

```c
// Must define BOTH -- some headers check one, some check the other
#define _WIN32_WINNT 0x0A00   // Windows 10
#define WINVER       0x0A00

// Common values:
// 0x0501 = Windows XP
// 0x0502 = Windows XP SP2 / Server 2003
// 0x0600 = Windows Vista / Server 2008
// 0x0601 = Windows 7 / Server 2008 R2
// 0x0602 = Windows 8 / Server 2012
// 0x0603 = Windows 8.1 / Server 2012 R2
// 0x0A00 = Windows 10 / Server 2016+

#include <windows.h>
```

### NTDDI_VERSION (Fine-Grained)

```c
// More precise than _WIN32_WINNT -- includes service pack level
#define NTDDI_VERSION NTDDI_WIN10_RS5  // Windows 10 1809

// Constants:
// NTDDI_WINXP     = 0x05010000
// NTDDI_WINXPSP2  = 0x05010200
// NTDDI_VISTA     = 0x06000000
// NTDDI_VISTASP1  = 0x06000100
// NTDDI_WIN7      = 0x06010000
// NTDDI_WIN8      = 0x06020000
// NTDDI_WINBLUE   = 0x06030000  (Windows 8.1)
// NTDDI_WIN10     = 0x0A000000
// NTDDI_WIN10_TH2 = 0x0A000001  (1511)
// NTDDI_WIN10_RS1 = 0x0A000002  (1607)
// NTDDI_WIN10_RS2 = 0x0A000003  (1703)
// NTDDI_WIN10_RS3 = 0x0A000004  (1709)
// NTDDI_WIN10_RS4 = 0x0A000005  (1803)
// NTDDI_WIN10_RS5 = 0x0A000006  (1809)
// NTDDI_WIN10_19H1 = 0x0A000007 (1903)
// ... continues for each Windows 10/11 release
```

### APIs Unlocked by Version

| Minimum Version | APIs Available |
|---|---|
| 0x0600 (Vista) | `InitializeCriticalSectionEx`, `InitOnceExecuteOnce`, `GetTickCount64`, `CancelIoEx`, `CreateSymbolicLink`, `CreateEventEx`, `GetFinalPathNameByHandle`, ETW consumer APIs, SRW locks, condition variables |
| 0x0601 (Win7) | `SetProcessDEPPolicy` (deprecated), `GetProcessIdOfThread`, `QueryFullProcessImageName`, `Wow64GetThreadContext`, `InitializeProcThreadAttributeList`, `UpdateProcThreadAttribute` |
| 0x0602 (Win8) | `GetSystemTimePreciseAsFileTime`, `SetThreadInformation`, `GetThreadInformation`, `IsProcessCritical`, `GetPackagePath` |
| 0x0603 (Win8.1) | `IsProcessCritical`, `SetProcessMitigationPolicy`, `GetProcessMitigationPolicy` |
| 0x0A00 (Win10) | `IsWow64Process2`, `SetThreadDescription`, `GetThreadDescription`, `SetProcessDefaultCpuSets` |

### Other Controlling Defines

```c
// Before including windows.h:
#define WIN32_LEAN_AND_MEAN        // exclude rarely-used stuff
#define NOMINMAX                   // prevent min/max macros (conflict with C++ STL)
#define NOCOMM                     // exclude serial comm API
#define NOGDI                      // exclude GDI
#define NOUSER                     // exclude USER (window management)
#define NOSOUND                    // exclude sound
#define NOKANJI                    // exclude kanji
#define NOCRYPT                    // exclude CryptoAPI
#define NOMCX                      // exclude modem config
#define NOIME                      // exclude IME
#define NOSERVICE                  // exclude service APIs
#define STRICT                     // strict type checking (HANDLE != HWND, etc.)

// STRICT is on by default in modern SDKs. Don't turn it off.
```

---

## Linking

### MSVC (#pragma comment)

```c
// Inline in source files -- convenient for single-file tools
#pragma comment(lib, "ws2_32.lib")      // Winsock2
#pragma comment(lib, "advapi32.lib")    // Registry, security, services, crypto, ETW
#pragma comment(lib, "shell32.lib")     // Shell functions
#pragma comment(lib, "user32.lib")      // Window management
#pragma comment(lib, "kernel32.lib")    // (usually linked automatically)
#pragma comment(lib, "ntdll.lib")       // NT native API (need Windows SDK)
#pragma comment(lib, "crypt32.lib")     // Certificate, DPAPI
#pragma comment(lib, "bcrypt.lib")      // BCrypt* (CNG)
#pragma comment(lib, "ncrypt.lib")      // NCrypt* (CNG key storage)
#pragma comment(lib, "secur32.lib")     // SSPI (Kerberos, NTLM, Schannel)
#pragma comment(lib, "ole32.lib")       // COM
#pragma comment(lib, "oleaut32.lib")    // OLE Automation (BSTR, VARIANT, IDispatch)
#pragma comment(lib, "shlwapi.lib")     // Shell lightweight utility
#pragma comment(lib, "iphlpapi.lib")    // IP Helper (adapters, routes, ARP)
#pragma comment(lib, "psapi.lib")       // Process status
#pragma comment(lib, "dbghelp.lib")     // Debug helpers (stack walking, symbols, minidumps)
#pragma comment(lib, "version.lib")     // File version info
#pragma comment(lib, "winhttp.lib")     // WinHTTP
#pragma comment(lib, "wininet.lib")     // WinINet
#pragma comment(lib, "dnsapi.lib")      // DNS query
#pragma comment(lib, "mswsock.lib")     // TransmitFile, AcceptEx, ConnectEx
#pragma comment(lib, "rpcrt4.lib")      // RPC runtime, UuidCreate
#pragma comment(lib, "wintrust.lib")    // Authenticode verification
#pragma comment(lib, "setupapi.lib")    // Device enumeration
#pragma comment(lib, "netapi32.lib")    // Net* (user/share/group enumeration)
#pragma comment(lib, "userenv.lib")     // User environment/profile
#pragma comment(lib, "wtsapi32.lib")    // Terminal Services (session enumeration)
#pragma comment(lib, "pdh.lib")         // Performance counters
#pragma comment(lib, "tdh.lib")         // ETW trace data helper
#pragma comment(lib, "comctl32.lib")    // Common controls
#pragma comment(lib, "comdlg32.lib")    // Common dialogs (file open/save)
#pragma comment(lib, "gdi32.lib")       // GDI (CreateDC, BitBlt, etc.)
#pragma comment(lib, "wbemuuid.lib")    // WMI GUIDs
```

### GCC / MinGW (-l flags)

```bash
# Order matters with gcc! Libraries must come AFTER the source files that use them.
# If A depends on B, A must come first: -lA -lB

# Basic build
gcc -o tool.exe tool.c -lkernel32 -luser32

# Networking tool
gcc -o net.exe net.c -lws2_32 -liphlpapi -lwinhttp -ldnsapi -lmswsock

# Security tool
gcc -o sec.exe sec.c -ladvapi32 -lcrypt32 -lbcrypt -lncrypt -lsecur32 -lwintrust

# Process/debug tool
gcc -o proc.exe proc.c -lpsapi -ldbghelp -lntdll

# COM/WMI tool
gcc -o wmi.exe wmi.c -lole32 -loleaut32 -lwbemuuid

# Shell tool
gcc -o shell.exe shell.c -lshell32 -lshlwapi

# Service tool
gcc -o svc.exe svc.c -ladvapi32

# Everything kitchen sink
gcc -o tool.exe tool.c \
    -lws2_32 -liphlpapi -lwinhttp -ldnsapi \
    -ladvapi32 -lcrypt32 -lbcrypt -lsecur32 \
    -lshell32 -lshlwapi -lole32 -loleaut32 \
    -lpsapi -ldbghelp -lntdll -lversion \
    -luser32 -lkernel32 -lnetapi32 -luserenv \
    -lrpcrt4 -lsetupapi
```

### MinGW vs MSVC Library Name Differences

Most are the same, but watch for:

| MSVC | MinGW | Notes |
|---|---|---|
| `ntdll.lib` | `-lntdll` | MinGW includes an import lib. MSVC needs Windows SDK or DDK. |
| `wbemuuid.lib` | `-lwbemuuid` | May not exist in older MinGW. Generate from ntdll.def if needed. |
| `uuid.lib` | `-luuid` | COM interface GUIDs. MinGW has it. |

---

## Static vs Dynamic Linking

### Import Libraries (Default)

All the `.lib` / `-l` linking above is import library linking. The actual code lives in DLLs loaded at runtime. The `.lib` just contains stubs.

### Runtime Dynamic Loading

```c
// Load DLL and resolve function at runtime (no import lib needed)
HMODULE hMod = LoadLibraryA("ntdll.dll");
if (!hMod) { /* error */ }

typedef NTSTATUS (NTAPI *NtQuerySystemInformation_t)(
    ULONG, PVOID, ULONG, PULONG);

NtQuerySystemInformation_t pNtQuerySystemInformation =
    (NtQuerySystemInformation_t)GetProcAddress(hMod, "NtQuerySystemInformation");

if (!pNtQuerySystemInformation) { /* error */ }

// Use it
NTSTATUS status = pNtQuerySystemInformation(...);

// Free when done (if you loaded it)
FreeLibrary(hMod);

// For system DLLs already loaded in every process, use GetModuleHandle (no ref count):
HMODULE hNtdll = GetModuleHandleA("ntdll.dll");   // always loaded, never NULL
HMODULE hK32 = GetModuleHandleA("kernel32.dll");   // always loaded
```

**When to use dynamic loading:**
- Undocumented/native NT APIs (no official import lib or header)
- Optional functionality (check if API exists on this OS version)
- Avoiding static imports (AV evasion, reducing IAT footprint)
- Loading DLLs from non-standard paths

### GetProcAddress by Ordinal

```c
// Some DLL exports are by ordinal only (no name)
FARPROC fn = GetProcAddress(hMod, MAKEINTRESOURCEA(ordinal));
// MAKEINTRESOURCE casts the integer to a string pointer (low 16 bits)
```

### Delay-Load (MSVC)

```c
// Link at compile time but don't resolve until first call
// Fails at runtime instead of load time if DLL is missing
#pragma comment(lib, "delayimp.lib")
#pragma comment(linker, "/DELAYLOAD:winhttp.dll")

// MinGW equivalent: not directly supported. Use LoadLibrary pattern.
```

---

## Common Undefined Reference Errors

When you get `undefined reference to 'FunctionName'`, here's what to link:

| Function | Add This |
|---|---|
| `WSAStartup`, `socket`, `connect`, `send`, `recv`, `select` | `-lws2_32` |
| `inet_pton`, `getaddrinfo`, `freeaddrinfo` | `-lws2_32` (and include `<ws2tcpip.h>`) |
| `RegOpenKeyExA/W`, `RegQueryValueExA/W` | `-ladvapi32` |
| `OpenSCManager`, `CreateService`, `StartService` | `-ladvapi32` |
| `CryptAcquireContext`, `CertOpenStore` | `-lcrypt32` and/or `-ladvapi32` |
| `BCryptOpenAlgorithmProvider` | `-lbcrypt` |
| `AcquireCredentialsHandle`, `InitializeSecurityContext` | `-lsecur32` |
| `CoInitializeEx`, `CoCreateInstance` | `-lole32` |
| `SysAllocString`, `VariantInit` | `-loleaut32` |
| `SHGetKnownFolderPath` | `-lshell32` |
| `PathCombineA/W`, `StrStrIA/W` | `-lshlwapi` |
| `EnumProcesses`, `GetModuleFileNameExA/W` | `-lpsapi` |
| `StackWalk64`, `SymFromAddr`, `MiniDumpWriteDump` | `-ldbghelp` |
| `GetFileVersionInfoA/W`, `VerQueryValueA/W` | `-lversion` |
| `NtQuerySystemInformation`, `RtlNtStatusToDosError` | `-lntdll` |
| `WinHttpOpen`, `WinHttpConnect` | `-lwinhttp` |
| `InternetOpenA/W`, `InternetOpenUrlA/W` | `-lwininet` |
| `DnsQuery_A/W` | `-ldnsapi` |
| `GetAdaptersAddresses`, `GetIpForwardTable` | `-liphlpapi` |
| `UuidCreate`, `RpcStringBindingCompose` | `-lrpcrt4` |
| `NetUserEnum`, `NetShareEnum`, `DsGetDcName` | `-lnetapi32` |
| `SetupDiGetClassDevs`, `SetupDiEnumDeviceInfo` | `-lsetupapi` |
| `WinVerifyTrust` | `-lwintrust` |
| `CreateEnvironmentBlock`, `GetUserProfileDirectory` | `-luserenv` |
| `PdhOpenQuery`, `PdhAddCounter` | `-lpdh` |
| `SendMessage`, `PostMessage`, `MessageBox`, `FindWindow` | `-luser32` |
| `CreateDC`, `BitBlt`, `GetObject` | `-lgdi32` |
| `CryptProtectData`, `CryptUnprotectData` | `-lcrypt32` |
| `LsaOpenPolicy`, `LsaEnumerateAccountRights` | `-ladvapi32` |
| `WTSEnumerateSessions`, `WTSQuerySessionInformation` | `-lwtsapi32` |
| `InitCommonControlsEx` | `-lcomctl32` |
| `GetOpenFileNameA/W` | `-lcomdlg32` |
| `DwmExtendFrameIntoClientArea` | `-ldwmapi` |

---

## Typical File Templates

### Minimal Networking Tool

```c
#define _WIN32_WINNT 0x0601
#define WIN32_LEAN_AND_MEAN
#include <winsock2.h>
#include <ws2tcpip.h>
#include <windows.h>
#include <stdio.h>

#pragma comment(lib, "ws2_32.lib")

int main(void) {
    WSADATA wsa;
    if (WSAStartup(MAKEWORD(2, 2), &wsa) != 0) return 1;
    // ...
    WSACleanup();
    return 0;
}
```

### Process Inspection Tool

```c
#define _WIN32_WINNT 0x0601
#define WIN32_LEAN_AND_MEAN
#include <windows.h>
#include <tlhelp32.h>
#include <psapi.h>
#include <stdio.h>

#pragma comment(lib, "psapi.lib")

int main(void) {
    // ...
    return 0;
}
```

### Security / Crypto Tool

```c
#define _WIN32_WINNT 0x0601
#define WIN32_LEAN_AND_MEAN
#include <windows.h>
#include <bcrypt.h>
#include <ntstatus.h>  // for STATUS_* constants
#include <sddl.h>
#include <stdio.h>

#pragma comment(lib, "bcrypt.lib")
#pragma comment(lib, "advapi32.lib")

int main(void) {
    // ...
    return 0;
}
```

### Native API Tool

```c
#define _WIN32_WINNT 0x0601
#define WIN32_LEAN_AND_MEAN
#include <windows.h>
#include <winternl.h>
#include <stdio.h>

// ntdll functions must be resolved dynamically or linked with ntdll.lib
#pragma comment(lib, "ntdll.lib")

// winternl.h only declares a few functions. For others, declare manually:
typedef NTSTATUS (NTAPI *NtAllocateVirtualMemory_t)(
    HANDLE ProcessHandle,
    PVOID *BaseAddress,
    ULONG_PTR ZeroBits,
    PSIZE_T RegionSize,
    ULONG AllocationType,
    ULONG Protect
);

int main(void) {
    NtAllocateVirtualMemory_t pNtAllocateVirtualMemory =
        (NtAllocateVirtualMemory_t)GetProcAddress(
            GetModuleHandleA("ntdll.dll"), "NtAllocateVirtualMemory");
    // ...
    return 0;
}
```

### COM / WMI Tool

```c
#define _WIN32_WINNT 0x0601
#define WIN32_LEAN_AND_MEAN
#include <windows.h>
#include <objbase.h>
#include <wbemidl.h>
#include <stdio.h>

#pragma comment(lib, "ole32.lib")
#pragma comment(lib, "oleaut32.lib")
#pragma comment(lib, "wbemuuid.lib")

int main(void) {
    HRESULT hr = CoInitializeEx(NULL, COINIT_MULTITHREADED);
    if (FAILED(hr)) return 1;
    // ...
    CoUninitialize();
    return 0;
}
```

---

## Header Conflict Troubleshooting

### "redefinition of struct sockaddr" / winsock conflicts

**Cause:** `windows.h` pulled in `winsock.h` (v1) before you included `winsock2.h`.

**Fix:** Either include `winsock2.h` first, or define `WIN32_LEAN_AND_MEAN` before `windows.h`.

### "NTSTATUS undeclared"

**Cause:** `<winternl.h>` uses NTSTATUS but it's conditionally defined.

**Fix:**
```c
#include <windows.h>
#include <winternl.h>
// If NTSTATUS still not available:
typedef LONG NTSTATUS;
```

### STATUS_* constants not defined

**Cause:** `<ntstatus.h>` conflicts with `<windows.h>` because both define some STATUS_ values.

**Fix:**
```c
// Define this BEFORE including windows.h to suppress its STATUS_ definitions:
#define WIN32_NO_STATUS
#include <windows.h>
#undef WIN32_NO_STATUS
#include <ntstatus.h>   // now has exclusive control of STATUS_ definitions
```

### "BCRYPT_ALG_HANDLE undeclared" / bcrypt types missing

**Cause:** `<bcrypt.h>` needs to be included explicitly (not part of windows.h).

**Fix:**
```c
#include <windows.h>
#include <bcrypt.h>
// Link: -lbcrypt
```

### SECURITY_STATUS / Schannel types missing

```c
#define SECURITY_WIN32  // REQUIRED before security.h
#include <security.h>
#include <schannel.h>
// Link: -lsecur32 -lcrypt32
```

### MIN / MAX macro conflicts (C++)

```c
// windows.h defines min() and max() macros that break std::min/std::max
#define NOMINMAX
#include <windows.h>
// Now std::min and std::max work correctly
```

### _WIN32_WINNT not defined warning

```c
// If you don't define it, SDK picks a default (usually current OS).
// But builds may break on older SDKs. Always define it explicitly.
// Put it in your build system, not scattered in source files.

// CMake:
// target_compile_definitions(mytool PRIVATE _WIN32_WINNT=0x0601 WINVER=0x0601)

// Makefile:
// CFLAGS += -D_WIN32_WINNT=0x0601 -DWINVER=0x0601
```

### Missing GUID definitions (LNK2001: unresolved external symbol)

```c
// COM interface GUIDs are declared in headers but defined in uuid.lib
// If you get unresolved GUID/IID/CLSID symbols:
#pragma comment(lib, "uuid.lib")

// Or define INITGUID before the first header that uses DEFINE_GUID:
#define INITGUID
#include <guiddef.h>
// This makes DEFINE_GUID actually emit the GUID data instead of just declaring extern
// Only do this in ONE translation unit or you get duplicate symbols
```
