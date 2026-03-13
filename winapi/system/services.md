# WinAPI Service Management Reference

```c
#include <windows.h>
#include <winsvc.h>
```

Link with `-ladvapi32`.

---

## OpenSCManagerA — Open Service Control Manager

```c
SC_HANDLE OpenSCManagerA(
    LPCSTR lpMachineName,    // NULL for local machine, or "\\\\REMOTE"
    LPCSTR lpDatabaseName,   // NULL for default (SERVICES_ACTIVE_DATABASE)
    DWORD  dwDesiredAccess   // access rights
);
```

Returns `NULL` on failure. Call `GetLastError()`.

### SCM Access Rights

| Constant                          | Value        | Description                            |
|-----------------------------------|-------------|----------------------------------------|
| `SC_MANAGER_ALL_ACCESS`           | `0xF003F`   | Full access.                           |
| `SC_MANAGER_CREATE_SERVICE`       | `0x0002`    | Create services.                       |
| `SC_MANAGER_ENUMERATE_SERVICE`    | `0x0004`    | Enumerate services.                    |
| `SC_MANAGER_CONNECT`              | `0x0001`    | Connect to SCM. Implied by all others. |
| `SC_MANAGER_LOCK`                 | `0x0008`    | Lock the SCM database.                 |
| `SC_MANAGER_MODIFY_BOOT_CONFIG`   | `0x0020`    | Modify boot config.                    |
| `SC_MANAGER_QUERY_LOCK_STATUS`    | `0x0010`    | Query lock status.                     |

```c
SC_HANDLE scm = OpenSCManagerA(NULL, NULL, SC_MANAGER_ALL_ACCESS);
if (!scm) {
    printf("OpenSCManager failed: %lu\n", GetLastError());
    return 1;
}
// ...
CloseServiceHandle(scm);
```

**Gotcha**: `SC_MANAGER_ALL_ACCESS` requires elevation (run as admin). For read-only enumeration, use `SC_MANAGER_ENUMERATE_SERVICE | SC_MANAGER_CONNECT`.

---

## CreateServiceA

```c
SC_HANDLE CreateServiceA(
    SC_HANDLE hSCManager,
    LPCSTR    lpServiceName,       // internal name (used in `net start`)
    LPCSTR    lpDisplayName,       // display name (shown in services.msc)
    DWORD     dwDesiredAccess,     // access to the returned handle
    DWORD     dwServiceType,
    DWORD     dwStartType,
    DWORD     dwErrorControl,
    LPCSTR    lpBinaryPathName,    // full path to executable
    LPCSTR    lpLoadOrderGroup,    // NULL usually
    LPDWORD   lpdwTagId,           // NULL usually
    LPCSTR    lpDependencies,      // double-null-terminated list, or NULL
    LPCSTR    lpServiceStartName,  // account name, or NULL for LocalSystem
    LPCSTR    lpPassword           // password, or NULL
);
```

### Service Types

| Constant                            | Value    | Description                              |
|-------------------------------------|---------|------------------------------------------|
| `SERVICE_WIN32_OWN_PROCESS`         | `0x10`  | Own process. Most common for user services. |
| `SERVICE_WIN32_SHARE_PROCESS`       | `0x20`  | Shares process with other services (svchost). |
| `SERVICE_KERNEL_DRIVER`             | `0x01`  | Kernel driver (.sys).                    |
| `SERVICE_FILE_SYSTEM_DRIVER`        | `0x02`  | File system driver.                      |
| `SERVICE_INTERACTIVE_PROCESS`       | `0x100` | Can interact with desktop. Combine with `|`. Deprecated/broken since Vista (Session 0 isolation). |

### Start Types

| Constant                | Value | Description                                           |
|-------------------------|-------|-------------------------------------------------------|
| `SERVICE_BOOT_START`    | `0`   | Kernel driver loaded by boot loader. Drivers only.    |
| `SERVICE_SYSTEM_START`  | `1`   | Kernel driver loaded during kernel init. Drivers only.|
| `SERVICE_AUTO_START`    | `2`   | Started automatically at boot by SCM.                 |
| `SERVICE_DEMAND_START`  | `3`   | Started manually (on demand).                         |
| `SERVICE_DISABLED`      | `4`   | Cannot be started.                                    |

**Delayed auto-start** is set separately via `ChangeServiceConfig2A` with `SERVICE_CONFIG_DELAYED_AUTO_START_INFO`.

### Error Control

| Constant                    | Value | Description                                                |
|-----------------------------|-------|------------------------------------------------------------|
| `SERVICE_ERROR_IGNORE`      | `0`   | Log error, continue startup.                               |
| `SERVICE_ERROR_NORMAL`      | `1`   | Log error, show message box, continue startup.             |
| `SERVICE_ERROR_SEVERE`      | `2`   | Log error, switch to last-known-good config.               |
| `SERVICE_ERROR_CRITICAL`    | `3`   | Log error, switch to last-known-good. If already LKG, BSOD.|

### Example: Create a basic service

```c
SC_HANDLE svc = CreateServiceA(
    scm,
    "MySvc",                            // internal name
    "My Service Display Name",          // display name
    SERVICE_ALL_ACCESS,
    SERVICE_WIN32_OWN_PROCESS,
    SERVICE_DEMAND_START,
    SERVICE_ERROR_NORMAL,
    "C:\\tools\\myservice.exe",
    NULL,                               // load order group
    NULL,                               // tag id
    NULL,                               // dependencies
    NULL,                               // LocalSystem account
    NULL                                // no password
);
if (!svc) {
    printf("CreateService failed: %lu\n", GetLastError());
} else {
    printf("Service created.\n");
    CloseServiceHandle(svc);
}
```

**Gotcha**: `lpBinaryPathName` can include arguments. If the path has spaces, wrap it in quotes: `"\"C:\\Program Files\\tool.exe\" --flag"`. The SCM parses this string using its own rules.

### Dependencies

Double-null-terminated string of service names or load order groups (prefix groups with `SC_GROUP_IDENTIFIER` which is `'+'`):

```c
// Depends on RpcSs and TcpIp
const char deps[] = "RpcSs\0Tcpip\0";  // compiler adds trailing \0
SC_HANDLE svc = CreateServiceA(scm, "MySvc", "My Svc",
    SERVICE_ALL_ACCESS, SERVICE_WIN32_OWN_PROCESS,
    SERVICE_DEMAND_START, SERVICE_ERROR_NORMAL,
    "C:\\tools\\svc.exe",
    NULL, NULL, deps, NULL, NULL);
```

---

## OpenServiceA

```c
SC_HANDLE OpenServiceA(
    SC_HANDLE hSCManager,
    LPCSTR    lpServiceName,     // internal name
    DWORD     dwDesiredAccess
);
```

### Service Access Rights

| Constant                    | Value       | Description                    |
|-----------------------------|------------|--------------------------------|
| `SERVICE_ALL_ACCESS`        | `0xF01FF`  | Full access.                   |
| `SERVICE_START`             | `0x0010`   | Start the service.             |
| `SERVICE_STOP`              | `0x0020`   | Stop the service.              |
| `SERVICE_PAUSE_CONTINUE`    | `0x0040`   | Pause/continue.                |
| `SERVICE_INTERROGATE`       | `0x0080`   | Query current status.          |
| `SERVICE_QUERY_STATUS`      | `0x0004`   | Query status.                  |
| `SERVICE_QUERY_CONFIG`      | `0x0001`   | Query configuration.           |
| `SERVICE_CHANGE_CONFIG`     | `0x0002`   | Change configuration.          |
| `SERVICE_ENUMERATE_DEPENDENTS` | `0x0008`| Enumerate dependents.          |
| `SERVICE_USER_DEFINED_CONTROL` | `0x0100`| Send custom control codes.     |
| `DELETE`                    | `0x10000`  | Delete the service.            |

```c
SC_HANDLE svc = OpenServiceA(scm, "MySvc", SERVICE_START | SERVICE_STOP | DELETE);
```

---

## StartServiceA

```c
BOOL StartServiceA(
    SC_HANDLE hService,
    DWORD     dwNumServiceArgs,  // number of args, usually 0
    LPCSTR    *lpServiceArgVectors  // array of string args, usually NULL
);
```

```c
if (!StartServiceA(svc, 0, NULL)) {
    DWORD err = GetLastError();
    if (err == ERROR_SERVICE_ALREADY_RUNNING) {
        printf("Already running.\n");
    } else {
        printf("StartService failed: %lu\n", err);
    }
}
```

---

## ControlService

```c
BOOL ControlService(
    SC_HANDLE        hService,
    DWORD            dwControl,
    LPSERVICE_STATUS lpServiceStatus  // receives current status
);
```

### Control Codes

| Constant                          | Value | Description               |
|-----------------------------------|-------|---------------------------|
| `SERVICE_CONTROL_STOP`            | `1`   | Stop the service.         |
| `SERVICE_CONTROL_PAUSE`           | `2`   | Pause the service.        |
| `SERVICE_CONTROL_CONTINUE`        | `3`   | Resume paused service.    |
| `SERVICE_CONTROL_INTERROGATE`     | `4`   | Query current status.     |
| `SERVICE_CONTROL_SHUTDOWN`        | `5`   | Sent during system shutdown. |
| `SERVICE_CONTROL_PARAMCHANGE`     | `6`   | Notify of param change.   |
| `128`–`255`                       | —     | User-defined controls.    |

```c
SERVICE_STATUS ss;
if (!ControlService(svc, SERVICE_CONTROL_STOP, &ss)) {
    printf("Stop failed: %lu\n", GetLastError());
} else {
    printf("Service state after stop request: %lu\n", ss.dwCurrentState);
}
```

**Gotcha**: `SERVICE_CONTROL_STOP` sends the stop request but the service may take time to stop. Poll with `QueryServiceStatusEx` until `dwCurrentState == SERVICE_STOPPED`.

---

## DeleteService

```c
BOOL DeleteService(SC_HANDLE hService);
```

Marks the service for deletion. It's actually deleted when all handles to it are closed and the service is stopped.

```c
SC_HANDLE svc = OpenServiceA(scm, "MySvc", DELETE | SERVICE_STOP);
SERVICE_STATUS ss;
ControlService(svc, SERVICE_CONTROL_STOP, &ss);
if (!DeleteService(svc)) {
    printf("DeleteService failed: %lu\n", GetLastError());
}
CloseServiceHandle(svc);
```

---

## ChangeServiceConfigA / ChangeServiceConfig2A

### ChangeServiceConfigA

Same parameters as `CreateServiceA`. Pass `SERVICE_NO_CHANGE` for any DWORD parameter you don't want to modify, and `NULL` for string parameters.

```c
// Change start type to auto-start
ChangeServiceConfigA(svc,
    SERVICE_NO_CHANGE,        // service type
    SERVICE_AUTO_START,       // start type — changing this
    SERVICE_NO_CHANGE,        // error control
    NULL,                     // binary path
    NULL, NULL, NULL, NULL, NULL, NULL);
```

### ChangeServiceConfig2A

```c
BOOL ChangeServiceConfig2A(
    SC_HANDLE hService,
    DWORD     dwInfoLevel,
    LPVOID    lpInfo
);
```

| Info Level                                  | Structure                                |
|---------------------------------------------|------------------------------------------|
| `SERVICE_CONFIG_DESCRIPTION` (1)            | `SERVICE_DESCRIPTIONA`                   |
| `SERVICE_CONFIG_FAILURE_ACTIONS` (2)        | `SERVICE_FAILURE_ACTIONSA`               |
| `SERVICE_CONFIG_DELAYED_AUTO_START_INFO` (3)| `SERVICE_DELAYED_AUTO_START_INFO`        |
| `SERVICE_CONFIG_FAILURE_ACTIONS_FLAG` (4)   | `SERVICE_FAILURE_ACTIONS_FLAG`           |
| `SERVICE_CONFIG_SERVICE_SID_INFO` (5)       | `SERVICE_SID_INFO`                       |
| `SERVICE_CONFIG_REQUIRED_PRIVILEGES_INFO` (6)| `SERVICE_REQUIRED_PRIVILEGES_INFOA`     |
| `SERVICE_CONFIG_PRESHUTDOWN_INFO` (7)       | `SERVICE_PRESHUTDOWN_INFO`              |

```c
// Set description
SERVICE_DESCRIPTIONA desc;
desc.lpDescription = "My service does important things.";
ChangeServiceConfig2A(svc, SERVICE_CONFIG_DESCRIPTION, &desc);

// Enable delayed auto-start
SERVICE_DELAYED_AUTO_START_INFO delay;
delay.fDelayedAutostart = TRUE;
ChangeServiceConfig2A(svc, SERVICE_CONFIG_DELAYED_AUTO_START_INFO, &delay);
```

### Setting failure/restart actions

```c
SC_ACTION actions[3] = {
    { SC_ACTION_RESTART, 5000 },   // restart after 5 seconds
    { SC_ACTION_RESTART, 10000 },  // restart after 10 seconds
    { SC_ACTION_NONE, 0 }          // do nothing on third failure
};

SERVICE_FAILURE_ACTIONSA fa = {0};
fa.dwResetPeriod = 86400;    // reset failure count after 1 day (seconds)
fa.lpRebootMsg = NULL;
fa.lpCommand = NULL;
fa.cActions = 3;
fa.lpsaActions = actions;

ChangeServiceConfig2A(svc, SERVICE_CONFIG_FAILURE_ACTIONS, &fa);
```

---

## QueryServiceStatusEx

```c
BOOL QueryServiceStatusEx(
    SC_HANDLE      hService,
    SC_STATUS_TYPE InfoLevel,         // SC_STATUS_PROCESS_INFO
    LPBYTE         lpBuffer,          // SERVICE_STATUS_PROCESS*
    DWORD          cbBufSize,
    LPDWORD        pcbBytesNeeded
);
```

### SERVICE_STATUS_PROCESS

```c
typedef struct _SERVICE_STATUS_PROCESS {
    DWORD dwServiceType;
    DWORD dwCurrentState;
    DWORD dwControlsAccepted;
    DWORD dwWin32ExitCode;
    DWORD dwServiceSpecificExitCode;
    DWORD dwCheckPoint;
    DWORD dwWaitHint;
    DWORD dwProcessId;           // PID of the service process
    DWORD dwServiceFlags;
} SERVICE_STATUS_PROCESS;
```

### Service States (dwCurrentState)

| Constant                    | Value | Description                  |
|-----------------------------|-------|------------------------------|
| `SERVICE_STOPPED`           | `1`   | Not running.                 |
| `SERVICE_START_PENDING`     | `2`   | Starting.                    |
| `SERVICE_STOP_PENDING`      | `3`   | Stopping.                    |
| `SERVICE_RUNNING`           | `4`   | Running.                     |
| `SERVICE_CONTINUE_PENDING`  | `5`   | Resuming from pause.         |
| `SERVICE_PAUSE_PENDING`     | `6`   | Pausing.                     |
| `SERVICE_PAUSED`            | `7`   | Paused.                      |

### Controls Accepted (dwControlsAccepted)

| Constant                                | Value    |
|-----------------------------------------|---------|
| `SERVICE_ACCEPT_STOP`                   | `0x01`  |
| `SERVICE_ACCEPT_PAUSE_CONTINUE`         | `0x02`  |
| `SERVICE_ACCEPT_SHUTDOWN`               | `0x04`  |
| `SERVICE_ACCEPT_PARAMCHANGE`            | `0x08`  |
| `SERVICE_ACCEPT_PRESHUTDOWN`            | `0x100` |
| `SERVICE_ACCEPT_HARDWAREPROFILECHANGE`  | `0x20`  |
| `SERVICE_ACCEPT_POWEREVENT`             | `0x40`  |
| `SERVICE_ACCEPT_SESSIONCHANGE`          | `0x80`  |

```c
SERVICE_STATUS_PROCESS ssp;
DWORD needed;
QueryServiceStatusEx(svc, SC_STATUS_PROCESS_INFO,
    (LPBYTE)&ssp, sizeof(ssp), &needed);
printf("State: %lu, PID: %lu\n", ssp.dwCurrentState, ssp.dwProcessId);
```

---

## EnumServicesStatusExA — Enumerate All Services

```c
BOOL EnumServicesStatusExA(
    SC_HANDLE  hSCManager,
    SC_ENUM_TYPE InfoLevel,       // SC_ENUM_PROCESS_INFO
    DWORD      dwServiceType,     // SERVICE_WIN32 or SERVICE_DRIVER or both
    DWORD      dwServiceState,    // SERVICE_STATE_ALL, SERVICE_ACTIVE, SERVICE_INACTIVE
    LPBYTE     lpServices,        // buffer for ENUM_SERVICE_STATUS_PROCESSA array
    DWORD      cbBufSize,
    LPDWORD    pcbBytesNeeded,
    LPDWORD    lpServicesReturned,
    LPDWORD    lpResumeHandle,    // must init to 0
    LPCSTR     pszGroupName       // NULL for all groups
);
```

### Enumeration Example

```c
SC_HANDLE scm = OpenSCManagerA(NULL, NULL, SC_MANAGER_ENUMERATE_SERVICE);

DWORD needed = 0, count = 0, resume = 0;

// first call to get required buffer size
EnumServicesStatusExA(scm, SC_ENUM_PROCESS_INFO,
    SERVICE_WIN32, SERVICE_STATE_ALL,
    NULL, 0, &needed, &count, &resume, NULL);

BYTE *buf = (BYTE *)malloc(needed);
resume = 0;

EnumServicesStatusExA(scm, SC_ENUM_PROCESS_INFO,
    SERVICE_WIN32, SERVICE_STATE_ALL,
    buf, needed, &needed, &count, &resume, NULL);

ENUM_SERVICE_STATUS_PROCESSA *services = (ENUM_SERVICE_STATUS_PROCESSA *)buf;
for (DWORD i = 0; i < count; i++) {
    const char *state;
    switch (services[i].ServiceStatusProcess.dwCurrentState) {
        case SERVICE_RUNNING: state = "RUNNING"; break;
        case SERVICE_STOPPED: state = "STOPPED"; break;
        case SERVICE_PAUSED:  state = "PAUSED"; break;
        default:              state = "OTHER"; break;
    }
    printf("%-40s %-10s PID=%lu\n",
        services[i].lpServiceName,
        state,
        services[i].ServiceStatusProcess.dwProcessId);
}

free(buf);
CloseServiceHandle(scm);
```

---

## Service Program Structure

A Windows service binary must follow a specific structure. The SCM calls into your process at specific entry points.

### SERVICE_TABLE_ENTRY and StartServiceCtrlDispatcherA

The `main()` function of a service executable must call `StartServiceCtrlDispatcherA` with a table mapping service names to their `ServiceMain` functions.

```c
SERVICE_TABLE_ENTRYA service_table[] = {
    { "MySvc", ServiceMain },
    { NULL, NULL }           // must be null-terminated
};

int main(void) {
    if (!StartServiceCtrlDispatcherA(service_table)) {
        DWORD err = GetLastError();
        if (err == ERROR_FAILED_SERVICE_CONTROLLER_CONNECT) {
            // not being run by SCM — probably started from console for testing
            printf("Not running as service. Running interactively.\n");
            // could run your logic directly here for debugging
        }
    }
    return 0;
}
```

**Gotcha**: `StartServiceCtrlDispatcherA` blocks until all services in the table have stopped. If you need to do non-service work, you need a separate thread.

### ServiceMain

```c
void WINAPI ServiceMain(DWORD argc, LPSTR *argv) {
    // 1. Register control handler
    g_status_handle = RegisterServiceCtrlHandlerExA("MySvc", ServiceCtrlHandler, NULL);
    if (!g_status_handle) return;

    // 2. Report SERVICE_START_PENDING
    report_status(SERVICE_START_PENDING, NO_ERROR, 3000);

    // 3. Initialize your service (open files, sockets, etc.)
    g_stop_event = CreateEventA(NULL, TRUE, FALSE, NULL);
    if (!g_stop_event) {
        report_status(SERVICE_STOPPED, GetLastError(), 0);
        return;
    }

    // 4. Report SERVICE_RUNNING
    report_status(SERVICE_RUNNING, NO_ERROR, 0);

    // 5. Do work (main loop)
    while (WaitForSingleObject(g_stop_event, 5000) == WAIT_TIMEOUT) {
        // periodic work here
    }

    // 6. Cleanup and report stopped
    CloseHandle(g_stop_event);
    report_status(SERVICE_STOPPED, NO_ERROR, 0);
}
```

### RegisterServiceCtrlHandlerExA

```c
SERVICE_STATUS_HANDLE RegisterServiceCtrlHandlerExA(
    LPCSTR                  lpServiceName,
    LPHANDLER_FUNCTION_EX   lpHandlerProc,   // your control handler
    LPVOID                  lpContext         // passed to handler
);
```

### Control Handler

```c
DWORD WINAPI ServiceCtrlHandler(DWORD dwControl, DWORD dwEventType,
                                 LPVOID lpEventData, LPVOID lpContext) {
    switch (dwControl) {
    case SERVICE_CONTROL_STOP:
        report_status(SERVICE_STOP_PENDING, NO_ERROR, 3000);
        SetEvent(g_stop_event);
        return NO_ERROR;

    case SERVICE_CONTROL_INTERROGATE:
        return NO_ERROR;

    case SERVICE_CONTROL_SHUTDOWN:
        report_status(SERVICE_STOP_PENDING, NO_ERROR, 0);
        SetEvent(g_stop_event);
        return NO_ERROR;

    default:
        return ERROR_CALL_NOT_IMPLEMENTED;
    }
}
```

### SetServiceStatus — State Reporting Helper

```c
static SERVICE_STATUS_HANDLE g_status_handle = NULL;
static HANDLE g_stop_event = NULL;

void report_status(DWORD state, DWORD exit_code, DWORD wait_hint) {
    static DWORD checkpoint = 1;

    SERVICE_STATUS ss = {0};
    ss.dwServiceType = SERVICE_WIN32_OWN_PROCESS;
    ss.dwCurrentState = state;
    ss.dwWin32ExitCode = exit_code;
    ss.dwWaitHint = wait_hint;

    if (state == SERVICE_START_PENDING) {
        ss.dwControlsAccepted = 0;
    } else {
        ss.dwControlsAccepted = SERVICE_ACCEPT_STOP | SERVICE_ACCEPT_SHUTDOWN;
    }

    if (state == SERVICE_RUNNING || state == SERVICE_STOPPED) {
        ss.dwCheckPoint = 0;
    } else {
        ss.dwCheckPoint = checkpoint++;
    }

    SetServiceStatus(g_status_handle, &ss);
}
```

**State transition rules**:
- `START_PENDING` -> `RUNNING` or `STOPPED`
- `RUNNING` -> `STOP_PENDING` or `PAUSE_PENDING`
- `STOP_PENDING` -> `STOPPED`
- `PAUSE_PENDING` -> `PAUSED`
- `PAUSED` -> `CONTINUE_PENDING` or `STOP_PENDING`
- `CONTINUE_PENDING` -> `RUNNING`

**Gotcha**: The SCM expects you to call `SetServiceStatus` within the `dwWaitHint` you specified. If you go silent too long, the SCM assumes your service is hung and kills it. Use `dwCheckPoint` increments during long initialization to keep the SCM happy.

---

## Full Minimal Service Skeleton

```c
#include <windows.h>
#include <stdio.h>

#define SERVICE_NAME "MySvc"

static SERVICE_STATUS_HANDLE g_status_handle;
static HANDLE g_stop_event;

void report_status(DWORD state, DWORD exit_code, DWORD wait_hint) {
    static DWORD checkpoint = 1;
    SERVICE_STATUS ss = {0};
    ss.dwServiceType = SERVICE_WIN32_OWN_PROCESS;
    ss.dwCurrentState = state;
    ss.dwWin32ExitCode = exit_code;
    ss.dwWaitHint = wait_hint;
    ss.dwControlsAccepted = (state == SERVICE_START_PENDING)
        ? 0 : SERVICE_ACCEPT_STOP | SERVICE_ACCEPT_SHUTDOWN;
    ss.dwCheckPoint = (state == SERVICE_RUNNING || state == SERVICE_STOPPED)
        ? 0 : checkpoint++;
    SetServiceStatus(g_status_handle, &ss);
}

DWORD WINAPI ctrl_handler(DWORD ctrl, DWORD event_type,
                           LPVOID event_data, LPVOID context) {
    switch (ctrl) {
    case SERVICE_CONTROL_STOP:
    case SERVICE_CONTROL_SHUTDOWN:
        report_status(SERVICE_STOP_PENDING, NO_ERROR, 3000);
        SetEvent(g_stop_event);
        return NO_ERROR;
    case SERVICE_CONTROL_INTERROGATE:
        return NO_ERROR;
    default:
        return ERROR_CALL_NOT_IMPLEMENTED;
    }
}

void WINAPI service_main(DWORD argc, LPSTR *argv) {
    g_status_handle = RegisterServiceCtrlHandlerExA(SERVICE_NAME, ctrl_handler, NULL);
    if (!g_status_handle) return;

    report_status(SERVICE_START_PENDING, NO_ERROR, 3000);

    g_stop_event = CreateEventA(NULL, TRUE, FALSE, NULL);
    if (!g_stop_event) {
        report_status(SERVICE_STOPPED, GetLastError(), 0);
        return;
    }

    // --- initialization complete ---
    report_status(SERVICE_RUNNING, NO_ERROR, 0);

    // main work loop
    while (WaitForSingleObject(g_stop_event, 10000) == WAIT_TIMEOUT) {
        // do periodic work here
        // e.g., check a socket, process a queue, phone home
    }

    CloseHandle(g_stop_event);
    report_status(SERVICE_STOPPED, NO_ERROR, 0);
}

int main(void) {
    SERVICE_TABLE_ENTRYA table[] = {
        { SERVICE_NAME, service_main },
        { NULL, NULL }
    };

    if (!StartServiceCtrlDispatcherA(table)) {
        // running from console, not SCM
        printf("Run as a service, or install with sc.exe:\n");
        printf("  sc create %s binPath= \"%s\"\n", SERVICE_NAME, "C:\\path\\to\\svc.exe");
        printf("  sc start %s\n", SERVICE_NAME);
    }
    return 0;
}
```

### Installing/managing from command line

```
sc create MySvc binPath= "C:\tools\myservice.exe" start= auto
sc description MySvc "My cool service"
sc start MySvc
sc query MySvc
sc stop MySvc
sc delete MySvc
```

**Gotcha**: `sc create` requires a space after `binPath=`. That's `binPath= "C:\..."`, not `binPath="C:\..."`. Same for all `sc` parameters.

---

## General Gotchas

1. **Session 0 isolation** (Vista+): Services run in Session 0, users in Session 1+. Services cannot display UI to users. Use `WTSSendMessage` or a separate user-mode process if you need UI.
2. **Service accounts**: `LocalSystem` has full local access but limited network identity. `LocalService` has minimal privileges + anonymous network. `NetworkService` has minimal privileges + machine credentials on network.
3. **Don't call `ExitProcess` in a service** — use `SetServiceStatus(SERVICE_STOPPED)` and return from `ServiceMain`. `ExitProcess` can deadlock.
4. **Service names are case-insensitive** but must be unique.
5. **Binary path with arguments**: `"\"C:\\Program Files\\tool.exe\" -config C:\\conf.ini"`. The SCM does its own quoting/splitting.
6. **Shared process services** (`SERVICE_WIN32_SHARE_PROCESS` / svchost) require a `ServiceMain` export in a DLL and registry-based dispatch. Much more complex than own-process.
7. **`DeleteService` doesn't delete immediately** — it marks for deletion. The service entry persists until all open handles are closed AND the service is stopped. If you call `CreateService` with the same name immediately, you get `ERROR_SERVICE_MARKED_FOR_DELETE`.
8. **Service SIDs**: Windows can assign a per-service SID (`NT SERVICE\MySvc`) for granular ACL control. Configure with `SERVICE_CONFIG_SERVICE_SID_INFO`.
