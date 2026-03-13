# WinAPI System Information Reference

```c
#include <windows.h>
```

Some functions require linking with specific libraries or loading from ntdll.

---

## Computer and User Names

### GetComputerNameA

```c
char name[MAX_COMPUTERNAME_LENGTH + 1]; // MAX_COMPUTERNAME_LENGTH = 15
DWORD size = sizeof(name);
GetComputerNameA(name, &size);
printf("NetBIOS name: %s\n", name);
```

### GetComputerNameExA

```c
BOOL GetComputerNameExA(
    COMPUTER_NAME_FORMAT NameType,
    LPSTR   lpBuffer,
    LPDWORD nSize
);
```

| Format                                    | Value | Example                          |
|-------------------------------------------|-------|----------------------------------|
| `ComputerNameNetBIOS`                     | `0`   | `WORKSTATION1`                   |
| `ComputerNameDnsHostname`                 | `1`   | `workstation1`                   |
| `ComputerNameDnsDomain`                   | `2`   | `corp.example.com`               |
| `ComputerNameDnsFullyQualified`           | `3`   | `workstation1.corp.example.com`  |
| `ComputerNamePhysicalNetBIOS`             | `4`   | Same as 0 unless clustered       |
| `ComputerNamePhysicalDnsHostname`         | `5`   | Same as 1 unless clustered       |
| `ComputerNamePhysicalDnsDomain`           | `6`   | Same as 2 unless clustered       |
| `ComputerNamePhysicalDnsFullyQualified`   | `7`   | Same as 3 unless clustered       |

```c
char buf[256];
DWORD size = sizeof(buf);
GetComputerNameExA(ComputerNameDnsFullyQualified, buf, &size);
printf("FQDN: %s\n", buf);
```

**Gotcha**: `ComputerNameDnsDomain` returns an empty string if the machine isn't domain-joined.

### GetUserNameA

```c
char user[256];
DWORD size = sizeof(user);
GetUserNameA(user, &size);
printf("User: %s\n", user);
```

Returns the name of the user associated with the calling thread's token. If impersonating, returns the impersonated user.

---

## Processor and Architecture

### GetSystemInfo

```c
SYSTEM_INFO si;
GetSystemInfo(&si);
```

| Field                              | Type    | Description                                    |
|------------------------------------|---------|------------------------------------------------|
| `wProcessorArchitecture`          | WORD    | `PROCESSOR_ARCHITECTURE_AMD64` (9), `_INTEL` (0), `_ARM64` (12) |
| `dwNumberOfProcessors`            | DWORD   | Logical processor count.                       |
| `dwPageSize`                      | DWORD   | Page size in bytes (usually 4096).             |
| `dwAllocationGranularity`         | DWORD   | VirtualAlloc granularity (usually 65536).      |
| `lpMinimumApplicationAddress`     | LPVOID  | Lowest usable address.                         |
| `lpMaximumApplicationAddress`     | LPVOID  | Highest usable address.                        |
| `wProcessorLevel`                 | WORD    | CPU family/model.                              |
| `wProcessorRevision`              | WORD    | CPU stepping.                                  |

```c
SYSTEM_INFO si;
GetSystemInfo(&si);
printf("Processors: %lu\n", si.dwNumberOfProcessors);
printf("Page size: %lu\n", si.dwPageSize);
printf("Architecture: %u\n", si.wProcessorArchitecture);

const char *arch;
switch (si.wProcessorArchitecture) {
    case PROCESSOR_ARCHITECTURE_AMD64: arch = "x64"; break;
    case PROCESSOR_ARCHITECTURE_INTEL: arch = "x86"; break;
    case PROCESSOR_ARCHITECTURE_ARM64: arch = "ARM64"; break;
    default: arch = "unknown"; break;
}
printf("Arch: %s\n", arch);
```

### GetNativeSystemInfo

Same as `GetSystemInfo` but returns the native architecture even when called from a WOW64 process. A 32-bit process on 64-bit Windows gets `PROCESSOR_ARCHITECTURE_AMD64` from this function (vs `_INTEL` from `GetSystemInfo`).

```c
SYSTEM_INFO si;
GetNativeSystemInfo(&si);
// si.wProcessorArchitecture reflects the actual OS architecture
```

---

## WOW64 Detection

### IsWow64Process

```c
BOOL wow64;
IsWow64Process(GetCurrentProcess(), &wow64);
if (wow64) {
    printf("32-bit process on 64-bit Windows\n");
} else {
    printf("Native process (32 on 32 or 64 on 64)\n");
}
```

### IsWow64Process2 (Win10 1709+)

```c
USHORT process_machine, native_machine;
// Must load dynamically — not available on older Windows
typedef BOOL (WINAPI *pfnIsWow64Process2)(HANDLE, USHORT*, USHORT*);
pfnIsWow64Process2 pIsWow64Process2 = (pfnIsWow64Process2)
    GetProcAddress(GetModuleHandleA("kernel32"), "IsWow64Process2");

if (pIsWow64Process2) {
    pIsWow64Process2(GetCurrentProcess(), &process_machine, &native_machine);
    // process_machine: IMAGE_FILE_MACHINE_UNKNOWN if native, else emulated arch
    // native_machine: actual hardware architecture
    printf("Process: 0x%04X, Native: 0x%04X\n", process_machine, native_machine);
}
```

| Machine constant             | Value    | Arch    |
|------------------------------|---------|---------|
| `IMAGE_FILE_MACHINE_UNKNOWN` | `0`     | Native (not emulated) |
| `IMAGE_FILE_MACHINE_I386`    | `0x14C` | x86     |
| `IMAGE_FILE_MACHINE_AMD64`   | `0x8664`| x64     |
| `IMAGE_FILE_MACHINE_ARM64`   | `0xAA64`| ARM64   |

---

## OS Version

### GetVersionExA (Deprecated)

```c
OSVERSIONINFOEXA osvi = {0};
osvi.dwOSVersionInfoSize = sizeof(osvi);
// deprecated — lies to you starting with Windows 8.1 unless you have a manifest
GetVersionExA((OSVERSIONINFOA *)&osvi);
printf("Version: %lu.%lu build %lu\n",
    osvi.dwMajorVersion, osvi.dwMinorVersion, osvi.dwBuildNumber);
```

**Gotcha**: Without an application manifest declaring Windows 10 compatibility, `GetVersionExA` reports 6.2 (Windows 8) regardless of the actual OS version. Don't use this for version detection.

### RtlGetVersion (Reliable, from ntdll)

```c
typedef NTSTATUS (WINAPI *pfnRtlGetVersion)(PRTL_OSVERSIONINFOW);

pfnRtlGetVersion pRtlGetVersion = (pfnRtlGetVersion)
    GetProcAddress(GetModuleHandleA("ntdll"), "RtlGetVersion");

if (pRtlGetVersion) {
    RTL_OSVERSIONINFOW osvi = {0};
    osvi.dwOSVersionInfoSize = sizeof(osvi);
    pRtlGetVersion(&osvi);
    printf("Actual version: %lu.%lu.%lu\n",
        osvi.dwMajorVersion, osvi.dwMinorVersion, osvi.dwBuildNumber);
}
```

This bypasses the manifest check and returns the real version. Windows 10 returns 10.0.xxxxx. Windows 11 also returns 10.0.xxxxx — differentiate by build number (>= 22000 is Win11).

### Version Numbers Reference

| OS                  | Major | Minor | Build       |
|---------------------|-------|-------|-------------|
| Windows 7           | 6     | 1     | 7600/7601   |
| Windows 8           | 6     | 2     | 9200        |
| Windows 8.1         | 6     | 3     | 9600        |
| Windows 10          | 10    | 0     | 10240+      |
| Windows 11          | 10    | 0     | 22000+      |
| Windows Server 2016 | 10    | 0     | 14393       |
| Windows Server 2019 | 10    | 0     | 17763       |
| Windows Server 2022 | 10    | 0     | 20348       |

### VerifyVersionInfoA with Condition Masks

For feature-gating rather than exact version detection:

```c
// Check if running Windows 10 or later
OSVERSIONINFOEXA osvi = {0};
osvi.dwOSVersionInfoSize = sizeof(osvi);
osvi.dwMajorVersion = 10;
osvi.dwMinorVersion = 0;

DWORDLONG mask = 0;
VER_SET_CONDITION(mask, VER_MAJORVERSION, VER_GREATER_EQUAL);
VER_SET_CONDITION(mask, VER_MINORVERSION, VER_GREATER_EQUAL);

BOOL is_win10_plus = VerifyVersionInfoA(&osvi,
    VER_MAJORVERSION | VER_MINORVERSION, mask);
```

**Gotcha**: Same manifest dependency as `GetVersionExA`. Subject to the same lies. Use `RtlGetVersion` for reliable detection.

---

## System Directories

```c
char path[MAX_PATH];

GetSystemDirectoryA(path, MAX_PATH);
printf("System32: %s\n", path);       // e.g., C:\Windows\System32

GetWindowsDirectoryA(path, MAX_PATH);
printf("Windows: %s\n", path);        // e.g., C:\Windows

// On 64-bit, returns the actual Windows directory even from WOW64 processes
// (GetWindowsDirectory may return SysWOW64 path in some edge cases)
GetSystemWindowsDirectoryA(path, MAX_PATH);
printf("System Windows: %s\n", path); // e.g., C:\Windows

GetTempPathA(MAX_PATH, path);
printf("Temp: %s\n", path);           // e.g., C:\Users\user\AppData\Local\Temp\
```

**Gotcha**: `GetTempPathA` checks `TMP`, then `TEMP`, then `USERPROFILE`, then the Windows directory. The returned path has a trailing backslash.

---

## Environment Variables

### GetEnvironmentVariableA

```c
char val[32768];  // max env var value is 32767 chars
DWORD len = GetEnvironmentVariableA("PATH", val, sizeof(val));
if (len == 0 && GetLastError() == ERROR_ENVVAR_NOT_FOUND) {
    printf("Not set.\n");
} else if (len > sizeof(val)) {
    printf("Buffer too small, need %lu bytes.\n", len);
} else {
    printf("PATH=%s\n", val);
}
```

### SetEnvironmentVariableA

```c
// Set (only affects current process and child processes)
SetEnvironmentVariableA("MY_VAR", "my_value");

// Delete
SetEnvironmentVariableA("MY_VAR", NULL);
```

### GetEnvironmentStrings

Returns the entire environment block as a double-null-terminated string.

```c
LPCH env = GetEnvironmentStrings();
if (env) {
    LPCH p = env;
    while (*p) {
        printf("%s\n", p);
        p += strlen(p) + 1;
    }
    FreeEnvironmentStringsA(env);
}
```

### ExpandEnvironmentStringsA

```c
char expanded[1024];
ExpandEnvironmentStringsA("%SystemRoot%\\System32", expanded, sizeof(expanded));
printf("%s\n", expanded);  // C:\Windows\System32
```

---

## Drive and Disk Information

### GetLogicalDrives

```c
DWORD drives = GetLogicalDrives();  // bitmask: bit 0 = A:, bit 1 = B:, bit 2 = C:, etc.
for (int i = 0; i < 26; i++) {
    if (drives & (1 << i)) {
        printf("%c:\\ ", 'A' + i);
    }
}
printf("\n");
```

### GetLogicalDriveStringsA

```c
char buf[256];
DWORD len = GetLogicalDriveStringsA(sizeof(buf), buf);
// buf = "C:\\\0D:\\\0E:\\\0\0"
char *p = buf;
while (*p) {
    printf("Drive: %s\n", p);
    p += strlen(p) + 1;
}
```

### GetDriveTypeA

```c
UINT type = GetDriveTypeA("C:\\");
```

| Return value              | Constant | Description         |
|---------------------------|----------|---------------------|
| `DRIVE_UNKNOWN`           | 0        | Unknown.            |
| `DRIVE_NO_ROOT_DIR`       | 1        | Invalid root.       |
| `DRIVE_REMOVABLE`         | 2        | USB, floppy.        |
| `DRIVE_FIXED`             | 3        | Hard disk, SSD.     |
| `DRIVE_REMOTE`            | 4        | Network drive.      |
| `DRIVE_CDROM`             | 5        | CD/DVD.             |
| `DRIVE_RAMDISK`           | 6        | RAM disk.           |

### GetDiskFreeSpaceExA

```c
ULARGE_INTEGER free_avail, total, total_free;
GetDiskFreeSpaceExA("C:\\", &free_avail, &total, &total_free);
printf("Total: %llu GB\n", total.QuadPart / (1024*1024*1024));
printf("Free:  %llu GB\n", total_free.QuadPart / (1024*1024*1024));
printf("Available to caller: %llu GB\n", free_avail.QuadPart / (1024*1024*1024));
```

`free_avail` respects user disk quotas, `total_free` is the actual free space.

---

## Time Functions

### GetSystemTime / GetLocalTime

```c
SYSTEMTIME st;
GetSystemTime(&st);   // UTC
GetLocalTime(&st);    // local time zone

printf("%04d-%02d-%02d %02d:%02d:%02d.%03d\n",
    st.wYear, st.wMonth, st.wDay,
    st.wHour, st.wMinute, st.wSecond, st.wMilliseconds);
```

### SYSTEMTIME Structure

```c
typedef struct _SYSTEMTIME {
    WORD wYear;          // 1601–30827
    WORD wMonth;         // 1–12
    WORD wDayOfWeek;     // 0 = Sunday
    WORD wDay;           // 1–31
    WORD wHour;          // 0–23
    WORD wMinute;        // 0–59
    WORD wSecond;        // 0–59
    WORD wMilliseconds;  // 0–999
} SYSTEMTIME;
```

### SystemTimeToFileTime / FileTimeToSystemTime

```c
SYSTEMTIME st;
FILETIME ft;

GetSystemTime(&st);
SystemTimeToFileTime(&st, &ft);

// FILETIME = 100-nanosecond intervals since January 1, 1601 UTC
ULARGE_INTEGER uli;
uli.LowPart = ft.dwLowDateTime;
uli.HighPart = ft.dwHighDateTime;
printf("FILETIME: %llu\n", uli.QuadPart);

// convert back
SYSTEMTIME st2;
FileTimeToSystemTime(&ft, &st2);
```

### GetTickCount64

```c
ULONGLONG uptime_ms = GetTickCount64();
printf("System uptime: %llu seconds\n", uptime_ms / 1000);
printf("(%llu days, %llu hours)\n",
    uptime_ms / 1000 / 86400,
    (uptime_ms / 1000 % 86400) / 3600);
```

Returns milliseconds since boot. Does not wrap (unlike `GetTickCount` which wraps at 49.7 days).

### QueryPerformanceCounter / QueryPerformanceFrequency

High-resolution timer for benchmarking:

```c
LARGE_INTEGER freq, start, end;
QueryPerformanceFrequency(&freq);  // ticks per second
QueryPerformanceCounter(&start);

// ... code to benchmark ...

QueryPerformanceCounter(&end);

double elapsed_ms = (double)(end.QuadPart - start.QuadPart) * 1000.0 / freq.QuadPart;
double elapsed_us = (double)(end.QuadPart - start.QuadPart) * 1000000.0 / freq.QuadPart;
printf("Elapsed: %.3f ms (%.1f us)\n", elapsed_ms, elapsed_us);
```

**Gotcha**: `QueryPerformanceFrequency` never fails on Windows XP+ and returns a fixed frequency on modern Windows (typically 10 MHz on Win10+). Safe to call once and cache.

---

## Memory Information

### GlobalMemoryStatusEx

```c
MEMORYSTATUSEX ms = {0};
ms.dwLength = sizeof(ms);
GlobalMemoryStatusEx(&ms);

printf("Memory load:    %lu%%\n", ms.dwMemoryLoad);
printf("Total physical: %llu MB\n", ms.ullTotalPhys / (1024*1024));
printf("Avail physical: %llu MB\n", ms.ullAvailPhys / (1024*1024));
printf("Total pagefile: %llu MB\n", ms.ullTotalPageFile / (1024*1024));
printf("Avail pagefile: %llu MB\n", ms.ullAvailPageFile / (1024*1024));
printf("Total virtual:  %llu MB\n", ms.ullTotalVirtual / (1024*1024));
printf("Avail virtual:  %llu MB\n", ms.ullAvailVirtual / (1024*1024));
```

**Gotcha**: You must set `ms.dwLength = sizeof(ms)` before calling. The function fails silently if you don't.

---

## Product and Edition Information

### GetProductInfo (Vista+)

```c
DWORD product_type;
GetProductInfo(
    10, 0,    // OS version (major, minor)
    0, 0,     // SP version (major, minor)
    &product_type
);
```

| Constant                           | Value    | Description              |
|------------------------------------|---------|--------------------------|
| `PRODUCT_PROFESSIONAL`             | `0x30`  | Windows 10/11 Pro        |
| `PRODUCT_HOME_BASIC`               | `0x02`  | Home Basic               |
| `PRODUCT_HOME_PREMIUM`             | `0x03`  | Home Premium             |
| `PRODUCT_ENTERPRISE`               | `0x04`  | Enterprise               |
| `PRODUCT_EDUCATION`                | `0x79`  | Education                |
| `PRODUCT_STANDARD_SERVER`          | `0x07`  | Server Standard          |
| `PRODUCT_DATACENTER_SERVER`        | `0x08`  | Server Datacenter        |

Full list: hundreds of values in `winnt.h`.

**Gotcha**: Pass the actual OS version from `RtlGetVersion`, not hardcoded values. Wrong version params return `PRODUCT_UNDEFINED`.

---

## Power Status

### GetSystemPowerStatus

```c
SYSTEM_POWER_STATUS ps;
GetSystemPowerStatus(&ps);

printf("AC: %s\n",
    ps.ACLineStatus == 0 ? "Offline" :
    ps.ACLineStatus == 1 ? "Online" : "Unknown");

printf("Battery: %u%%\n", ps.BatteryLifePercent);  // 255 = unknown
printf("Battery flag: 0x%02X\n", ps.BatteryFlag);
printf("Battery life remaining: %lu seconds\n", ps.BatteryLifeTime);  // -1 = unknown
printf("Battery full life: %lu seconds\n", ps.BatteryFullLifeTime);
```

| BatteryFlag | Meaning                          |
|-------------|----------------------------------|
| `1`         | High (>66%)                      |
| `2`         | Low (<33%)                       |
| `4`         | Critical (<5%)                   |
| `8`         | Charging                         |
| `128`       | No battery                       |
| `255`       | Unknown                          |

---

## Full Example: System Fingerprint

```c
#include <windows.h>
#include <stdio.h>

typedef NTSTATUS (WINAPI *pfnRtlGetVersion)(PRTL_OSVERSIONINFOW);

int main(void) {
    // Computer name
    char computer[256];
    DWORD sz = sizeof(computer);
    GetComputerNameExA(ComputerNameDnsFullyQualified, computer, &sz);
    printf("Computer: %s\n", computer);

    // User
    char user[256];
    sz = sizeof(user);
    GetUserNameA(user, &sz);
    printf("User: %s\n", user);

    // OS version (reliable)
    pfnRtlGetVersion pRtlGetVersion = (pfnRtlGetVersion)
        GetProcAddress(GetModuleHandleA("ntdll"), "RtlGetVersion");
    if (pRtlGetVersion) {
        RTL_OSVERSIONINFOW osvi = {0};
        osvi.dwOSVersionInfoSize = sizeof(osvi);
        pRtlGetVersion(&osvi);
        printf("OS: Windows %lu.%lu build %lu\n",
            osvi.dwMajorVersion, osvi.dwMinorVersion, osvi.dwBuildNumber);
    }

    // Architecture
    SYSTEM_INFO si;
    GetNativeSystemInfo(&si);
    printf("Arch: %s\n",
        si.wProcessorArchitecture == PROCESSOR_ARCHITECTURE_AMD64 ? "x64" :
        si.wProcessorArchitecture == PROCESSOR_ARCHITECTURE_INTEL ? "x86" :
        si.wProcessorArchitecture == 12 ? "ARM64" : "unknown");
    printf("Processors: %lu\n", si.dwNumberOfProcessors);

    // WOW64
    BOOL wow64 = FALSE;
    IsWow64Process(GetCurrentProcess(), &wow64);
    printf("WOW64: %s\n", wow64 ? "yes" : "no");

    // Memory
    MEMORYSTATUSEX ms = {0};
    ms.dwLength = sizeof(ms);
    GlobalMemoryStatusEx(&ms);
    printf("RAM: %llu MB total, %llu MB free\n",
        ms.ullTotalPhys / (1024*1024), ms.ullAvailPhys / (1024*1024));

    // Uptime
    printf("Uptime: %llu seconds\n", GetTickCount64() / 1000);

    // Drives
    char drives[256];
    GetLogicalDriveStringsA(sizeof(drives), drives);
    char *p = drives;
    printf("Drives: ");
    while (*p) {
        UINT type = GetDriveTypeA(p);
        const char *tname;
        switch (type) {
            case DRIVE_FIXED:     tname = "fixed"; break;
            case DRIVE_REMOVABLE: tname = "removable"; break;
            case DRIVE_REMOTE:    tname = "network"; break;
            case DRIVE_CDROM:     tname = "cdrom"; break;
            default:              tname = "other"; break;
        }
        printf("%s(%s) ", p, tname);
        p += strlen(p) + 1;
    }
    printf("\n");

    // Directories
    char path[MAX_PATH];
    GetSystemDirectoryA(path, MAX_PATH);
    printf("System32: %s\n", path);
    GetWindowsDirectoryA(path, MAX_PATH);
    printf("Windows: %s\n", path);

    // Power
    SYSTEM_POWER_STATUS ps;
    GetSystemPowerStatus(&ps);
    printf("AC: %s, Battery: %u%%\n",
        ps.ACLineStatus == 1 ? "online" : "offline",
        ps.BatteryLifePercent);

    return 0;
}
```

---

## General Gotchas

1. **MAX_PATH = 260**. Some paths can exceed this. Use `\\?\` prefix or wide-char APIs for long path support (Win10 1607+ with registry opt-in).
2. **`GetSystemInfo` in WOW64** returns x86 architecture even on x64 Windows. Use `GetNativeSystemInfo` for the real answer.
3. **`GetVersionExA` lies** without a manifest. Always use `RtlGetVersion` for reliable version detection.
4. **Environment variable changes via `SetEnvironmentVariableA`** only affect the current process and its children. To persist changes, write to the registry (`HKCU\Environment` or `HKLM\...\Session Manager\Environment`) and broadcast `WM_SETTINGCHANGE`.
5. **`GetTickCount64` resolution** is typically 15.6ms (same as the system timer). For sub-millisecond precision, use `QueryPerformanceCounter`.
6. **`GlobalMemoryStatusEx` can report > 4GB** — that's why it uses `ULONGLONG` fields. The old `GlobalMemoryStatus` (without Ex) caps at 4GB.
