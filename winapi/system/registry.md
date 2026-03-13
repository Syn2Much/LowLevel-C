# WinAPI Registry Operations Reference

```c
#include <windows.h>
#include <winreg.h>
```

---

## Root Keys (Predefined)

| Handle                 | Abbreviation | Description                                      |
|------------------------|--------------|--------------------------------------------------|
| `HKEY_LOCAL_MACHINE`   | HKLM         | System-wide settings. Requires admin for writes. |
| `HKEY_CURRENT_USER`    | HKCU         | Per-user settings. No elevation needed.          |
| `HKEY_CLASSES_ROOT`    | HKCR         | Merged view of HKLM\SOFTWARE\Classes + HKCU\SOFTWARE\Classes |
| `HKEY_USERS`           | HKU          | All loaded user profiles. `.DEFAULT` is the default profile. |
| `HKEY_CURRENT_CONFIG`  | HKCC         | Current hardware profile (rarely useful).        |

These are **not real HKEY handles** — they're predefined constants (`0x80000000`–`0x80000005`). Don't close them.

---

## RegOpenKeyExA

```c
LSTATUS RegOpenKeyExA(
    HKEY    hKey,           // parent key (root or opened handle)
    LPCSTR  lpSubKey,       // subkey path, backslash-delimited
    DWORD   ulOptions,      // reserved, must be 0
    REGSAM  samDesired,     // access mask
    PHKEY   phkResult       // receives opened handle
);
```

Returns `ERROR_SUCCESS` (0) on success. Any other value is an error code — use `FormatMessageA` to get text.

### Access Rights (REGSAM)

| Constant              | Value        | Notes                                        |
|-----------------------|-------------|----------------------------------------------|
| `KEY_READ`            | `0x20019`   | `KEY_QUERY_VALUE \| KEY_ENUMERATE_SUB_KEYS \| KEY_NOTIFY` |
| `KEY_WRITE`           | `0x20006`   | `KEY_SET_VALUE \| KEY_CREATE_SUB_KEY`        |
| `KEY_ALL_ACCESS`      | `0xF003F`   | Full access. Requires appropriate privileges.|
| `KEY_QUERY_VALUE`     | `0x0001`    | Read values only.                            |
| `KEY_SET_VALUE`       | `0x0002`    | Write values only.                           |
| `KEY_CREATE_SUB_KEY`  | `0x0004`    | Create subkeys.                              |
| `KEY_ENUMERATE_SUB_KEYS` | `0x0008` | Enumerate subkeys.                           |
| `KEY_NOTIFY`          | `0x0010`    | Request change notifications.                |
| `KEY_WOW64_64KEY`     | `0x0100`    | Access 64-bit registry view (from 32-bit process). |
| `KEY_WOW64_32KEY`     | `0x0200`    | Access 32-bit registry view (from 64-bit process). |

```c
HKEY hkey;
LSTATUS status = RegOpenKeyExA(
    HKEY_LOCAL_MACHINE,
    "SOFTWARE\\Microsoft\\Windows\\CurrentVersion",
    0,
    KEY_READ,
    &hkey
);
if (status != ERROR_SUCCESS) {
    // handle error
}
// ... use hkey ...
RegCloseKey(hkey);
```

**Gotcha**: Always call `RegCloseKey` on handles you open. Leaking handles will eventually exhaust the registry quota for the process.

---

## RegCreateKeyExA

```c
LSTATUS RegCreateKeyExA(
    HKEY    hKey,
    LPCSTR  lpSubKey,
    DWORD   Reserved,        // must be 0
    LPSTR   lpClass,         // usually NULL
    DWORD   dwOptions,       // REG_OPTION_*
    REGSAM  samDesired,
    const LPSECURITY_ATTRIBUTES lpSecurityAttributes, // usually NULL
    PHKEY   phkResult,
    LPDWORD lpdwDisposition  // REG_CREATED_NEW_KEY or REG_OPENED_EXISTING_KEY, can be NULL
);
```

### Options

| Constant                    | Value | Description                                        |
|-----------------------------|-------|----------------------------------------------------|
| `REG_OPTION_NON_VOLATILE`   | `0`   | Default. Persists across reboots.                  |
| `REG_OPTION_VOLATILE`       | `1`   | Key exists only until the system is restarted.     |
| `REG_OPTION_BACKUP_RESTORE` | `4`   | Opens with backup/restore privileges regardless of ACL. |

```c
HKEY hkey;
DWORD disposition;
LSTATUS status = RegCreateKeyExA(
    HKEY_CURRENT_USER,
    "SOFTWARE\\MyTool",
    0, NULL,
    REG_OPTION_NON_VOLATILE,
    KEY_ALL_ACCESS,
    NULL,
    &hkey,
    &disposition
);
if (status == ERROR_SUCCESS) {
    if (disposition == REG_CREATED_NEW_KEY) {
        // key was created fresh
    } else {
        // REG_OPENED_EXISTING_KEY — already existed
    }
    RegCloseKey(hkey);
}
```

---

## RegQueryValueExA

```c
LSTATUS RegQueryValueExA(
    HKEY    hKey,
    LPCSTR  lpValueName,  // value name, or NULL/"" for default value
    LPDWORD lpReserved,   // must be NULL
    LPDWORD lpType,       // receives type (REG_SZ, etc.), can be NULL
    LPBYTE  lpData,       // receives data, can be NULL to query size
    LPDWORD lpcbData      // in: buffer size, out: data size (bytes)
);
```

**Two-call pattern**: Call once with `lpData = NULL` to get required size, allocate, call again.

```c
DWORD type, size = 0;
// first call — get size
RegQueryValueExA(hkey, "ValueName", NULL, &type, NULL, &size);
BYTE *data = (BYTE *)malloc(size);
// second call — get data
RegQueryValueExA(hkey, "ValueName", NULL, &type, data, &size);
```

### Value Types

| Type              | Value  | Description                              |
|-------------------|--------|------------------------------------------|
| `REG_NONE`        | `0`    | No defined type.                         |
| `REG_SZ`          | `1`    | Null-terminated string.                  |
| `REG_EXPAND_SZ`   | `2`    | String with unexpanded env vars (`%PATH%`). |
| `REG_BINARY`      | `3`    | Raw bytes.                               |
| `REG_DWORD`       | `4`    | 32-bit integer (little-endian).          |
| `REG_DWORD_BIG_ENDIAN` | `5` | 32-bit integer (big-endian). Rare.     |
| `REG_LINK`        | `6`    | Symbolic link (Unicode). Internal use.   |
| `REG_MULTI_SZ`    | `7`    | Array of null-terminated strings, double-null terminated. |
| `REG_QWORD`       | `11`   | 64-bit integer.                          |

### Reading REG_SZ

```c
char buf[256];
DWORD size = sizeof(buf);
DWORD type;
LSTATUS status = RegQueryValueExA(hkey, "DisplayName", NULL, &type, (LPBYTE)buf, &size);
if (status == ERROR_SUCCESS && type == REG_SZ) {
    printf("Value: %s\n", buf);
}
```

**Gotcha**: The returned string may or may not be null-terminated. `size` includes the null terminator if present. Always ensure your buffer has space for a null terminator, or null-terminate manually: `buf[size / sizeof(char)] = '\0';` — but only if `size < sizeof(buf)`.

### Reading REG_EXPAND_SZ

Same as REG_SZ but you must expand environment variables yourself:

```c
char raw[512], expanded[1024];
DWORD size = sizeof(raw);
RegQueryValueExA(hkey, "ImagePath", NULL, NULL, (LPBYTE)raw, &size);
ExpandEnvironmentStringsA(raw, expanded, sizeof(expanded));
printf("Expanded: %s\n", expanded);
```

### Reading REG_MULTI_SZ

Double-null-terminated list of strings:

```c
// Data looks like: "str1\0str2\0str3\0\0"
char buf[4096];
DWORD size = sizeof(buf);
RegQueryValueExA(hkey, "DependOnService", NULL, NULL, (LPBYTE)buf, &size);

// Parse: walk through null-terminated strings until empty string
char *p = buf;
while (*p) {
    printf("Entry: %s\n", p);
    p += strlen(p) + 1;  // skip past null terminator to next string
}
```

### Reading REG_DWORD

```c
DWORD value;
DWORD size = sizeof(DWORD);
RegQueryValueExA(hkey, "Start", NULL, NULL, (LPBYTE)&value, &size);
printf("Start type: %lu\n", value);
```

### Reading REG_QWORD

```c
ULONGLONG value;
DWORD size = sizeof(ULONGLONG);
RegQueryValueExA(hkey, "SomeQword", NULL, NULL, (LPBYTE)&value, &size);
printf("Value: %llu\n", value);
```

### Reading REG_BINARY

```c
BYTE buf[1024];
DWORD size = sizeof(buf);
RegQueryValueExA(hkey, "BinaryBlob", NULL, NULL, buf, &size);
for (DWORD i = 0; i < size; i++) {
    printf("%02X ", buf[i]);
}
printf("\n");
```

---

## RegSetValueExA

```c
LSTATUS RegSetValueExA(
    HKEY    hKey,
    LPCSTR  lpValueName,
    DWORD   Reserved,      // must be 0
    DWORD   dwType,
    const BYTE *lpData,
    DWORD   cbData         // size in bytes
);
```

### Writing REG_SZ

```c
const char *val = "C:\\tools\\agent.exe";
RegSetValueExA(hkey, "ImagePath", 0, REG_SZ,
    (const BYTE *)val, (DWORD)(strlen(val) + 1));  // +1 for null terminator
```

### Writing REG_EXPAND_SZ

```c
const char *val = "%SystemRoot%\\System32\\svchost.exe -k netsvcs";
RegSetValueExA(hkey, "ImagePath", 0, REG_EXPAND_SZ,
    (const BYTE *)val, (DWORD)(strlen(val) + 1));
```

### Writing REG_MULTI_SZ

```c
// must be double-null terminated
const char multi[] = "RpcSs\0SamSs\0";  // compiler adds final \0
RegSetValueExA(hkey, "DependOnService", 0, REG_MULTI_SZ,
    (const BYTE *)multi, sizeof(multi));
```

**Gotcha**: `sizeof(multi)` includes the implicit trailing `\0` from the string literal, giving you the double-null termination. If you're building this dynamically, make sure the final two bytes are `\0\0`.

### Writing REG_DWORD

```c
DWORD val = 2;  // SERVICE_AUTO_START
RegSetValueExA(hkey, "Start", 0, REG_DWORD, (const BYTE *)&val, sizeof(DWORD));
```

### Writing REG_QWORD

```c
ULONGLONG val = 0x00000001FFFFFFFF;
RegSetValueExA(hkey, "LargeValue", 0, REG_QWORD, (const BYTE *)&val, sizeof(ULONGLONG));
```

### Writing REG_BINARY

```c
BYTE data[] = { 0xDE, 0xAD, 0xBE, 0xEF };
RegSetValueExA(hkey, "Config", 0, REG_BINARY, data, sizeof(data));
```

---

## Deleting Keys and Values

### RegDeleteValueA

```c
// Deletes a single value from a key
RegDeleteValueA(hkey, "ValueName");
```

### RegDeleteKeyA

```c
// Deletes a subkey (must have no subkeys of its own on NT-based systems)
RegDeleteKeyA(HKEY_CURRENT_USER, "SOFTWARE\\MyTool\\SubKey");
```

**Gotcha**: On NT-based Windows, `RegDeleteKeyA` fails with `ERROR_ACCESS_DENIED` if the key has subkeys. Use `RegDeleteTree` for recursive deletion.

### RegDeleteKeyExA

```c
// Like RegDeleteKeyA but lets you specify WOW64 view
LSTATUS RegDeleteKeyExA(
    HKEY   hKey,
    LPCSTR lpSubKey,
    REGSAM samDesired,   // KEY_WOW64_32KEY or KEY_WOW64_64KEY, or 0
    DWORD  Reserved      // must be 0
);
```

### RegDeleteTree

```c
// Recursively deletes all subkeys and values under the specified key
// Pass NULL as lpSubKey to delete all subkeys/values of hKey itself (but not hKey)
RegDeleteTreeA(HKEY_CURRENT_USER, "SOFTWARE\\MyTool");
```

Available on Vista+. On XP, use `SHDeleteKey` from `shlwapi.h` instead.

---

## RegEnumKeyExA — Enumerate Subkeys

```c
LSTATUS RegEnumKeyExA(
    HKEY    hKey,
    DWORD   dwIndex,       // 0-based index
    LPSTR   lpName,        // receives subkey name
    LPDWORD lpcchName,     // in/out: name buffer size in chars (not bytes)
    LPDWORD lpReserved,    // must be NULL
    LPSTR   lpClass,       // receives class string, usually NULL
    LPDWORD lpcchClass,    // class buffer size, usually NULL
    PFILETIME lpftLastWriteTime  // can be NULL
);
```

Returns `ERROR_NO_MORE_ITEMS` when enumeration is complete.

```c
char name[256];
DWORD index = 0;
DWORD name_len;

while (1) {
    name_len = sizeof(name);
    LSTATUS status = RegEnumKeyExA(hkey, index, name, &name_len, NULL, NULL, NULL, NULL);
    if (status == ERROR_NO_MORE_ITEMS) break;
    if (status != ERROR_SUCCESS) break;
    printf("Subkey[%lu]: %s\n", index, name);
    index++;
}
```

**Gotcha**: `lpcchName` is in **characters**, not bytes. For ANSI functions they're the same, but keep this in mind if you switch to `RegEnumKeyExW`.

---

## RegEnumValueA — Enumerate Values

```c
LSTATUS RegEnumValueA(
    HKEY    hKey,
    DWORD   dwIndex,
    LPSTR   lpValueName,
    LPDWORD lpcchValueName,  // in/out: name size in chars
    LPDWORD lpReserved,      // must be NULL
    LPDWORD lpType,          // receives value type
    LPBYTE  lpData,          // receives value data, can be NULL
    LPDWORD lpcbData         // in/out: data size in bytes, can be NULL only if lpData is NULL
);
```

```c
char name[256];
BYTE data[4096];
DWORD index = 0;

while (1) {
    DWORD name_len = sizeof(name);
    DWORD data_len = sizeof(data);
    DWORD type;

    LSTATUS status = RegEnumValueA(hkey, index, name, &name_len,
                                    NULL, &type, data, &data_len);
    if (status == ERROR_NO_MORE_ITEMS) break;
    if (status != ERROR_SUCCESS) break;

    printf("Value[%lu]: name=\"%s\" type=%lu size=%lu\n",
           index, name, type, data_len);
    index++;
}
```

**Gotcha**: You must reset `name_len` and `data_len` before each call — they're modified by the function.

---

## RegNotifyChangeKeyValue — Watch for Changes

```c
LSTATUS RegNotifyChangeKeyValue(
    HKEY   hKey,
    BOOL   bWatchSubtree,     // TRUE to watch entire subtree
    DWORD  dwNotifyFilter,    // what changes to watch
    HANDLE hEvent,            // event handle, or NULL for synchronous
    BOOL   fAsynchronous      // TRUE if using event handle
);
```

### Notify Filter Flags

| Flag                            | Value    | Watches for                        |
|---------------------------------|----------|------------------------------------|
| `REG_NOTIFY_CHANGE_NAME`        | `0x01`   | Subkey added or deleted.           |
| `REG_NOTIFY_CHANGE_ATTRIBUTES`  | `0x02`   | Attribute changes (security descriptor). |
| `REG_NOTIFY_CHANGE_LAST_SET`    | `0x04`   | Value changes.                     |
| `REG_NOTIFY_CHANGE_SECURITY`    | `0x08`   | Security descriptor changes.       |

Combine with `|` for multiple types.

### Synchronous monitoring (blocks)

```c
HKEY hkey;
RegOpenKeyExA(HKEY_CURRENT_USER, "SOFTWARE\\MyTool", 0, KEY_NOTIFY, &hkey);

// This blocks until a change occurs
RegNotifyChangeKeyValue(hkey, TRUE,
    REG_NOTIFY_CHANGE_NAME | REG_NOTIFY_CHANGE_LAST_SET,
    NULL, FALSE);

printf("Registry key changed!\n");
RegCloseKey(hkey);
```

### Asynchronous monitoring (event-based)

```c
HKEY hkey;
RegOpenKeyExA(HKEY_CURRENT_USER, "SOFTWARE\\MyTool", 0,
              KEY_NOTIFY | KEY_READ, &hkey);

HANDLE event = CreateEventA(NULL, TRUE, FALSE, NULL);

while (1) {
    RegNotifyChangeKeyValue(hkey, TRUE,
        REG_NOTIFY_CHANGE_LAST_SET, event, TRUE);

    DWORD wait = WaitForSingleObject(event, INFINITE);
    if (wait == WAIT_OBJECT_0) {
        printf("Change detected!\n");
        ResetEvent(event);
        // re-read values, re-register notification
    }
}

CloseHandle(event);
RegCloseKey(hkey);
```

**Gotcha**: The notification fires **once**. You must re-register after each notification. The key must remain open — if you close and reopen, you lose pending notifications.

---

## Registry Redirection (WOW6432Node)

On 64-bit Windows, 32-bit applications see a redirected view of certain registry keys:

| Actual key                          | 32-bit process sees                              |
|-------------------------------------|--------------------------------------------------|
| `HKLM\SOFTWARE`                     | `HKLM\SOFTWARE\WOW6432Node`                     |
| `HKLM\SOFTWARE\Classes`             | `HKLM\SOFTWARE\Classes\WOW6432Node`             |
| `HKCU\SOFTWARE\Classes`             | `HKCU\SOFTWARE\Classes\WOW6432Node`             |

**Not all keys are redirected.** Keys like `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Run` are **shared** (reflected), not redirected.

To explicitly access a specific view:

```c
// From a 32-bit process, access the 64-bit registry
RegOpenKeyExA(HKEY_LOCAL_MACHINE, "SOFTWARE\\SomeApp", 0,
              KEY_READ | KEY_WOW64_64KEY, &hkey);

// From a 64-bit process, access the 32-bit registry
RegOpenKeyExA(HKEY_LOCAL_MACHINE, "SOFTWARE\\SomeApp", 0,
              KEY_READ | KEY_WOW64_32KEY, &hkey);
```

**Gotcha**: If you're writing a 32-bit implant/tool running on 64-bit Windows, you'll silently read from `WOW6432Node` unless you specify `KEY_WOW64_64KEY`. This is a common source of "the key doesn't exist" bugs.

---

## Common Registry Locations

### Persistence — Run Keys

```
HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Run          # current user, login
HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\RunOnce      # current user, once
HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Run          # all users, login (admin)
HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\RunOnce      # all users, once (admin)
```

Values are `REG_SZ` or `REG_EXPAND_SZ` containing the command line.

### Installed Software

```
HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\{GUID}
HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\{GUID}
# 32-bit apps on 64-bit:
HKLM\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall\{GUID}
```

Key values: `DisplayName`, `DisplayVersion`, `Publisher`, `InstallLocation`, `UninstallString`.

### Services

```
HKLM\SYSTEM\CurrentControlSet\Services\<ServiceName>
```

Key values: `Start` (DWORD, start type), `Type` (DWORD, service type), `ImagePath` (REG_EXPAND_SZ, binary path), `ObjectName` (account), `Description`, `DependOnService` (REG_MULTI_SZ).

### Network Configuration

```
HKLM\SYSTEM\CurrentControlSet\Services\Tcpip\Parameters\Interfaces\{GUID}
```

Values: `IPAddress`, `SubnetMask`, `DefaultGateway`, `NameServer` (DNS), `DhcpIPAddress`, `EnableDHCP`.

```
HKLM\SYSTEM\CurrentControlSet\Services\Tcpip\Parameters
```

Values: `Hostname`, `Domain`, `SearchList`.

### Environment Variables

```
HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\Environment   # system-wide
HKCU\Environment                                                     # per-user
```

### File Associations

```
HKCR\.txt                          # maps extension to ProgID
HKCR\txtfile\shell\open\command    # command line for opening
```

### Other Useful Locations

```
HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion    # OS version, build, product name
HKLM\SYSTEM\CurrentControlSet\Control\ComputerName\ActiveComputerName
HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System  # UAC settings
HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\Shell Folders
```

---

## Full Example: Enumerate All Values Under a Key

```c
#include <windows.h>
#include <stdio.h>

void enumerate_values(HKEY root, const char *subkey_path) {
    HKEY hkey;
    LSTATUS status = RegOpenKeyExA(root, subkey_path, 0, KEY_READ, &hkey);
    if (status != ERROR_SUCCESS) {
        printf("Failed to open key: %ld\n", status);
        return;
    }

    DWORD num_values, max_name_len, max_data_len;
    RegQueryInfoKeyA(hkey, NULL, NULL, NULL, NULL, NULL, NULL,
                     &num_values, &max_name_len, &max_data_len, NULL, NULL);

    max_name_len++;  // account for null terminator
    char *name = (char *)malloc(max_name_len);
    BYTE *data = (BYTE *)malloc(max_data_len);

    for (DWORD i = 0; i < num_values; i++) {
        DWORD name_len = max_name_len;
        DWORD data_len = max_data_len;
        DWORD type;

        status = RegEnumValueA(hkey, i, name, &name_len, NULL, &type, data, &data_len);
        if (status != ERROR_SUCCESS) continue;

        printf("[%lu] \"%s\" (type=%lu, %lu bytes) = ", i, name, type, data_len);

        switch (type) {
        case REG_SZ:
        case REG_EXPAND_SZ:
            printf("\"%s\"\n", (char *)data);
            break;
        case REG_DWORD:
            printf("0x%08lX (%lu)\n", *(DWORD *)data, *(DWORD *)data);
            break;
        case REG_QWORD:
            printf("0x%016llX\n", *(ULONGLONG *)data);
            break;
        case REG_MULTI_SZ: {
            char *p = (char *)data;
            printf("{ ");
            while (*p) {
                printf("\"%s\" ", p);
                p += strlen(p) + 1;
            }
            printf("}\n");
            break;
        }
        case REG_BINARY:
        default:
            for (DWORD j = 0; j < data_len && j < 32; j++)
                printf("%02X ", data[j]);
            if (data_len > 32) printf("...");
            printf("\n");
            break;
        }
    }

    free(name);
    free(data);
    RegCloseKey(hkey);
}

int main(void) {
    enumerate_values(HKEY_LOCAL_MACHINE,
        "SOFTWARE\\Microsoft\\Windows\\CurrentVersion\\Run");
    return 0;
}
```

---

## Full Example: Monitor a Key for Changes

```c
#include <windows.h>
#include <stdio.h>

int main(void) {
    HKEY hkey;
    const char *target = "SOFTWARE\\Microsoft\\Windows\\CurrentVersion\\Run";

    LSTATUS status = RegOpenKeyExA(
        HKEY_CURRENT_USER, target, 0,
        KEY_NOTIFY | KEY_READ, &hkey
    );
    if (status != ERROR_SUCCESS) {
        printf("RegOpenKeyExA failed: %ld\n", status);
        return 1;
    }

    HANDLE event = CreateEventA(NULL, TRUE, FALSE, NULL);
    if (!event) {
        RegCloseKey(hkey);
        return 1;
    }

    printf("Monitoring HKCU\\%s for changes...\n", target);
    printf("Press Ctrl+C to stop.\n\n");

    while (1) {
        status = RegNotifyChangeKeyValue(
            hkey, TRUE,
            REG_NOTIFY_CHANGE_NAME | REG_NOTIFY_CHANGE_LAST_SET,
            event, TRUE
        );
        if (status != ERROR_SUCCESS) {
            printf("RegNotifyChangeKeyValue failed: %ld\n", status);
            break;
        }

        WaitForSingleObject(event, INFINITE);
        ResetEvent(event);

        // get timestamp
        SYSTEMTIME st;
        GetLocalTime(&st);
        printf("[%02d:%02d:%02d] Change detected! Current values:\n",
               st.wHour, st.wMinute, st.wSecond);

        // re-enumerate values
        char name[256];
        BYTE data[1024];
        DWORD idx = 0;
        while (1) {
            DWORD name_len = sizeof(name);
            DWORD data_len = sizeof(data);
            DWORD type;
            LSTATUS s = RegEnumValueA(hkey, idx, name, &name_len,
                                       NULL, &type, data, &data_len);
            if (s == ERROR_NO_MORE_ITEMS) break;
            if (s != ERROR_SUCCESS) break;
            if (type == REG_SZ || type == REG_EXPAND_SZ) {
                printf("  \"%s\" = \"%s\"\n", name, (char *)data);
            }
            idx++;
        }
        printf("\n");
    }

    CloseHandle(event);
    RegCloseKey(hkey);
    return 0;
}
```

---

## General Gotchas

1. **String sizes are in bytes**, not characters, for `RegQueryValueExA` and `RegSetValueExA`. For ANSI it doesn't matter, but it will bite you if you port to Unicode.
2. **`RegQueryValueExA` can return `ERROR_MORE_DATA`** — the buffer was too small. The required size is written to `lpcbData`. Always handle this.
3. **Default values** have an empty string name (`""`). Pass `NULL` or `""` as `lpValueName`.
4. **`RegDeleteKeyA` is NOT recursive** on NT-based Windows. Use `RegDeleteTree` or `SHDeleteKey`.
5. **Registry transactions** (`RegCreateKeyTransacted`, etc.) exist but are rarely used. They tie into KTM (Kernel Transaction Manager).
6. **Remote registry**: `RegConnectRegistryA` lets you open `HKLM`/`HKU` on a remote machine (requires Remote Registry service running).
7. **Max key name length**: 255 characters. Max value name length: 16,383 characters. Max value data: 1 MB (but in practice, keep it small).
8. **`REG_NOTIFY_CHANGE_LAST_SET` fires for any value change** under the key, not just a specific value. You must re-read to determine what changed.
