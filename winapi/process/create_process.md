# WinAPI Process Creation Reference

## CreateProcessA / CreateProcessW

```c
BOOL CreateProcessA(
    LPCSTR                lpApplicationName,    // EXE path (can be NULL)
    LPSTR                 lpCommandLine,         // Command line (MUTABLE buffer required for A version)
    LPSECURITY_ATTRIBUTES lpProcessAttributes,   // Process handle inheritance
    LPSECURITY_ATTRIBUTES lpThreadAttributes,    // Thread handle inheritance
    BOOL                  bInheritHandles,       // Inherit caller's inheritable handles
    DWORD                 dwCreationFlags,       // Creation flags
    LPVOID                lpEnvironment,         // Environment block (NULL = inherit)
    LPCSTR                lpCurrentDirectory,    // Working directory (NULL = caller's cwd)
    LPSTARTUPINFOA        lpStartupInfo,         // STARTUPINFO or STARTUPINFOEX
    LPPROCESS_INFORMATION lpProcessInformation   // Receives handles + IDs
);
```

### Parameter Details

**lpApplicationName**: Full path to the executable. If NULL, the first token of `lpCommandLine` is used and searched via the standard search order (app dir, current dir, system32, windows dir, PATH). When non-NULL, no search is performed — the path must be exact (including `.exe` extension).

**lpCommandLine**: The full command line string including argv[0]. **CRITICAL GOTCHA**: For `CreateProcessA`, this buffer MUST be writable — it temporarily modifies it during parsing. Passing a string literal causes an access violation.

```c
// WRONG — access violation
CreateProcessA(NULL, "cmd.exe /c dir", ...);

// RIGHT
char cmd[] = "cmd.exe /c dir";
CreateProcessA(NULL, cmd, ...);

// CreateProcessW does NOT have this problem — lpCommandLine can be a literal
```

**lpProcessAttributes / lpThreadAttributes**: If NULL, handles are not inheritable. To make the returned process/thread handle inheritable by child processes:

```c
SECURITY_ATTRIBUTES sa = { sizeof(sa), NULL, TRUE };
CreateProcessA(NULL, cmd, &sa, &sa, TRUE, 0, NULL, NULL, &si, &pi);
```

**bInheritHandles**: If TRUE, every handle in the calling process marked as inheritable is copied into the child. Use with STARTUPINFOEX to restrict which handles are inherited (see below).

### PROCESS_INFORMATION

```c
typedef struct _PROCESS_INFORMATION {
    HANDLE hProcess;    // Handle to the new process
    HANDLE hThread;     // Handle to the primary thread
    DWORD  dwProcessId; // PID
    DWORD  dwThreadId;  // Primary thread ID
} PROCESS_INFORMATION;
```

**You MUST close both hProcess and hThread when done**, or you leak kernel objects.

```c
PROCESS_INFORMATION pi = {0};
if (CreateProcessA(NULL, cmd, NULL, NULL, FALSE, 0, NULL, NULL, &si, &pi)) {
    WaitForSingleObject(pi.hProcess, INFINITE);
    DWORD exit_code;
    GetExitCodeProcess(pi.hProcess, &exit_code);
    CloseHandle(pi.hProcess);
    CloseHandle(pi.hThread);
}
```

---

## Creation Flags

| Flag | Value | Description |
|------|-------|-------------|
| `CREATE_SUSPENDED` | `0x00000004` | Primary thread starts suspended. Must call `ResumeThread` to start it. Essential for process hollowing and pre-execution inspection. |
| `CREATE_NEW_CONSOLE` | `0x00000010` | New console window for the child. Cannot combine with `DETACHED_PROCESS`. |
| `CREATE_NEW_PROCESS_GROUP` | `0x00000200` | New process group. The child won't receive Ctrl+C from the parent's console group. |
| `CREATE_NO_WINDOW` | `0x08000000` | No console window. For console apps that should run invisible. |
| `DETACHED_PROCESS` | `0x00000008` | No console at all — child has no access to parent's console. Cannot combine with `CREATE_NEW_CONSOLE`. |
| `CREATE_UNICODE_ENVIRONMENT` | `0x00000400` | lpEnvironment is a Unicode block. **Required** when passing a Unicode environment to `CreateProcessA`. |
| `EXTENDED_STARTUPINFO_PRESENT` | `0x00080000` | lpStartupInfo actually points to a `STARTUPINFOEX`. Required for attribute lists. |
| `CREATE_BREAKAWAY_FROM_JOB` | `0x01000000` | Child breaks away from the parent's job object (if the job allows it). |
| `CREATE_DEFAULT_ERROR_MODE` | `0x04000000` | Child gets default error mode instead of inheriting parent's. |
| `CREATE_PROTECTED_PROCESS` | `0x00040000` | Protected process. Requires a signed binary with specific EKU. |
| `DEBUG_PROCESS` | `0x00000001` | Caller becomes the debugger. Receives debug events for the child and its descendants. |
| `DEBUG_ONLY_THIS_PROCESS` | `0x00000002` | Caller debugs only this child, not its descendants. |
| `INHERIT_PARENT_AFFINITY` | `0x00010000` | Inherit processor affinity from parent. |
| `ABOVE_NORMAL_PRIORITY_CLASS` | `0x00008000` | |
| `BELOW_NORMAL_PRIORITY_CLASS` | `0x00004000` | |
| `HIGH_PRIORITY_CLASS` | `0x00000080` | |
| `IDLE_PRIORITY_CLASS` | `0x00000040` | |
| `NORMAL_PRIORITY_CLASS` | `0x00000020` | |
| `REALTIME_PRIORITY_CLASS` | `0x00000100` | Requires SeIncreaseBasePriorityPrivilege. |

### Common Flag Combos

```c
// Silent background process
CREATE_NO_WINDOW

// Suspended + no window (for injection / hollowing)
CREATE_SUSPENDED | CREATE_NO_WINDOW

// Process with its own console
CREATE_NEW_CONSOLE

// Fully detached (no console, own process group)
DETACHED_PROCESS | CREATE_NEW_PROCESS_GROUP

// Using STARTUPINFOEX
EXTENDED_STARTUPINFO_PRESENT | CREATE_SUSPENDED
```

---

## STARTUPINFO

```c
typedef struct _STARTUPINFOA {
    DWORD   cb;              // sizeof(STARTUPINFOA) — MUST set
    LPSTR   lpReserved;      // NULL
    LPSTR   lpDesktop;       // "WinSta0\\Default" for interactive desktop
    LPSTR   lpTitle;         // Console window title (NULL = exe name)
    DWORD   dwX;             // Window X position (if dwFlags & STARTF_USEPOSITION)
    DWORD   dwY;             // Window Y position
    DWORD   dwXSize;         // Window width (if dwFlags & STARTF_USESIZE)
    DWORD   dwYSize;         // Window height
    DWORD   dwXCountChars;   // Console buffer width in chars
    DWORD   dwYCountChars;   // Console buffer height in chars
    DWORD   dwFillAttribute; // Console text/background colors
    DWORD   dwFlags;         // Which fields are valid
    WORD    wShowWindow;     // SW_HIDE, SW_SHOW, etc. (if STARTF_USESHOWWINDOW)
    WORD    cbReserved2;     // 0
    LPBYTE  lpReserved2;     // NULL
    HANDLE  hStdInput;       // Redirected stdin (if STARTF_USESTDHANDLES)
    HANDLE  hStdOutput;      // Redirected stdout
    HANDLE  hStdError;       // Redirected stderr
} STARTUPINFOA;
```

### dwFlags Values

| Flag | Value | Meaning |
|------|-------|---------|
| `STARTF_USESHOWWINDOW` | `0x00000001` | wShowWindow is valid |
| `STARTF_USESIZE` | `0x00000002` | dwXSize/dwYSize are valid |
| `STARTF_USEPOSITION` | `0x00000004` | dwX/dwY are valid |
| `STARTF_USECOUNTCHARS` | `0x00000008` | dwXCountChars/dwYCountChars are valid |
| `STARTF_USEFILLATTRIBUTE` | `0x00000010` | dwFillAttribute is valid |
| `STARTF_USESTDHANDLES` | `0x00000100` | hStdInput/hStdOutput/hStdError are valid |
| `STARTF_USEHOTKEY` | `0x00000200` | hStdInput is a hotkey value |
| `STARTF_TITLEISLINKNAME` | `0x00000800` | lpTitle is a shortcut (.lnk) path |
| `STARTF_TITLEISAPPID` | `0x00001000` | lpTitle is an AppUserModelID |
| `STARTF_PREVENTPINNING` | `0x00002000` | Prevent pinning on taskbar |

### Minimal Init

```c
STARTUPINFOA si = {0};
si.cb = sizeof(si);

// Hidden window
si.dwFlags = STARTF_USESHOWWINDOW;
si.wShowWindow = SW_HIDE;
```

---

## STARTUPINFOEX — Attribute Lists

Used for parent process spoofing, handle list restriction, mitigation policies, and more.

```c
typedef struct _STARTUPINFOEXA {
    STARTUPINFOA                 StartupInfo;
    LPPROC_THREAD_ATTRIBUTE_LIST lpAttributeList;
} STARTUPINFOEXA;
```

### Initializing an Attribute List

```c
SIZE_T attr_size = 0;
// First call — get required size
InitializeProcThreadAttributeList(NULL, 1, 0, &attr_size);

LPPROC_THREAD_ATTRIBUTE_LIST attr_list = (LPPROC_THREAD_ATTRIBUTE_LIST)HeapAlloc(
    GetProcessHeap(), 0, attr_size
);

InitializeProcThreadAttributeList(attr_list, 1, 0, &attr_size);
```

The second argument to `InitializeProcThreadAttributeList` is the **number of attributes** you will add. If you plan to add 2 attributes, pass 2.

### Parent Process Spoofing (PPID Spoofing)

Makes the child appear as a child of a different process. The spoofed parent must be openable with `PROCESS_CREATE_PROCESS`.

```c
#include <windows.h>
#include <stdio.h>

int ppid_spoof(DWORD parent_pid) {
    HANDLE h_parent = OpenProcess(PROCESS_CREATE_PROCESS, FALSE, parent_pid);
    if (!h_parent) return -1;

    SIZE_T attr_size = 0;
    InitializeProcThreadAttributeList(NULL, 1, 0, &attr_size);

    LPPROC_THREAD_ATTRIBUTE_LIST attr_list = HeapAlloc(GetProcessHeap(), 0, attr_size);
    InitializeProcThreadAttributeList(attr_list, 1, 0, &attr_size);

    UpdateProcThreadAttribute(
        attr_list, 0,
        PROC_THREAD_ATTRIBUTE_PARENT_PROCESS,
        &h_parent, sizeof(HANDLE),
        NULL, NULL
    );

    STARTUPINFOEXA si = {0};
    si.StartupInfo.cb = sizeof(si);
    si.lpAttributeList = attr_list;

    PROCESS_INFORMATION pi = {0};
    char cmd[] = "notepad.exe";

    BOOL ok = CreateProcessA(
        NULL, cmd, NULL, NULL, FALSE,
        EXTENDED_STARTUPINFO_PRESENT | CREATE_NO_WINDOW,
        NULL, NULL,
        (LPSTARTUPINFOA)&si, &pi
    );

    if (ok) {
        printf("Created PID %lu under parent %lu\n", pi.dwProcessId, parent_pid);
        CloseHandle(pi.hProcess);
        CloseHandle(pi.hThread);
    }

    DeleteProcThreadAttributeList(attr_list);
    HeapFree(GetProcessHeap(), 0, attr_list);
    CloseHandle(h_parent);
    return ok ? 0 : -1;
}
```

### Restricting Handle Inheritance

Instead of inheriting ALL inheritable handles, you can specify exactly which ones:

```c
HANDLE handles_to_inherit[] = { h_pipe_read, h_pipe_write };

UpdateProcThreadAttribute(
    attr_list, 0,
    PROC_THREAD_ATTRIBUTE_HANDLE_LIST,
    handles_to_inherit, sizeof(handles_to_inherit),
    NULL, NULL
);
```

**Gotcha**: You still need `bInheritHandles = TRUE` in `CreateProcess`, AND each handle in the list must have its inheritable flag set.

### Mitigation Policies

Block non-Microsoft DLLs from loading in the child (anti-DLL injection):

```c
DWORD64 policy = PROCESS_CREATION_MITIGATION_POLICY_BLOCK_NON_MICROSOFT_BINARIES_ALWAYS_ON;

UpdateProcThreadAttribute(
    attr_list, 0,
    PROC_THREAD_ATTRIBUTE_MITIGATION_POLICY,
    &policy, sizeof(policy),
    NULL, NULL
);
```

### All PROC_THREAD_ATTRIBUTE_* Constants

| Attribute | Description |
|-----------|-------------|
| `PROC_THREAD_ATTRIBUTE_PARENT_PROCESS` | PPID spoofing |
| `PROC_THREAD_ATTRIBUTE_HANDLE_LIST` | Explicit handle inheritance list |
| `PROC_THREAD_ATTRIBUTE_MITIGATION_POLICY` | Process mitigation policy flags |
| `PROC_THREAD_ATTRIBUTE_CHILD_PROCESS_POLICY` | Restrict child process creation |
| `PROC_THREAD_ATTRIBUTE_DESKTOP_APP_POLICY` | Desktop app policy |
| `PROC_THREAD_ATTRIBUTE_JOB_LIST` | Job objects to assign at creation |
| `PROC_THREAD_ATTRIBUTE_PROTECTION_LEVEL` | Protected process level |
| `PROC_THREAD_ATTRIBUTE_SECURITY_CAPABILITIES` | AppContainer capabilities |
| `PROC_THREAD_ATTRIBUTE_PREFERRED_NODE` | NUMA node preference |
| `PROC_THREAD_ATTRIBUTE_GROUP_AFFINITY` | Processor group affinity |
| `PROC_THREAD_ATTRIBUTE_PSEUDO_CONSOLE` | Pseudo console handle (ConPTY) |
| `PROC_THREAD_ATTRIBUTE_MACHINE_TYPE` | ARM64EC / x86 / x64 machine type |

---

## Redirecting stdin/stdout/stderr with Pipes

Full working example — launch a child, write to its stdin, read from its stdout.

```c
#include <windows.h>
#include <stdio.h>

int main(void) {
    SECURITY_ATTRIBUTES sa = { sizeof(sa), NULL, TRUE }; // Inheritable handles

    HANDLE h_stdout_read, h_stdout_write;
    HANDLE h_stdin_read, h_stdin_write;

    // Create pipes
    CreatePipe(&h_stdout_read, &h_stdout_write, &sa, 0);
    CreatePipe(&h_stdin_read, &h_stdin_write, &sa, 0);

    // Prevent the parent's ends from being inherited
    SetHandleInformation(h_stdout_read, HANDLE_FLAG_INHERIT, 0);
    SetHandleInformation(h_stdin_write, HANDLE_FLAG_INHERIT, 0);

    STARTUPINFOA si = {0};
    si.cb = sizeof(si);
    si.dwFlags = STARTF_USESTDHANDLES | STARTF_USESHOWWINDOW;
    si.wShowWindow = SW_HIDE;
    si.hStdInput  = h_stdin_read;
    si.hStdOutput = h_stdout_write;
    si.hStdError  = h_stdout_write; // Merge stderr into stdout

    PROCESS_INFORMATION pi = {0};
    char cmd[] = "cmd.exe /c dir C:\\";

    if (!CreateProcessA(NULL, cmd, NULL, NULL, TRUE, CREATE_NO_WINDOW, NULL, NULL, &si, &pi)) {
        printf("CreateProcess failed: %lu\n", GetLastError());
        return 1;
    }

    // Close the child's ends in the parent
    CloseHandle(h_stdout_write);
    CloseHandle(h_stdin_read);

    // Read all output
    char buf[4096];
    DWORD bytes_read;
    while (ReadFile(h_stdout_read, buf, sizeof(buf) - 1, &bytes_read, NULL) && bytes_read > 0) {
        buf[bytes_read] = '\0';
        printf("%s", buf);
    }

    WaitForSingleObject(pi.hProcess, INFINITE);

    DWORD exit_code;
    GetExitCodeProcess(pi.hProcess, &exit_code);
    printf("\nExit code: %lu\n", exit_code);

    CloseHandle(h_stdout_read);
    CloseHandle(h_stdin_write);
    CloseHandle(pi.hProcess);
    CloseHandle(pi.hThread);
    return 0;
}
```

### Pipe Gotchas

- **Close the write end in the parent** before reading, otherwise `ReadFile` blocks forever (the pipe never sees EOF).
- `SetHandleInformation` to clear `HANDLE_FLAG_INHERIT` on the parent's ends — otherwise the child inherits both ends and the pipe never closes.
- For async/overlapped I/O on pipes, create them with `CreateNamedPipe` instead of `CreatePipe`.
- `CreatePipe` pipe size (last param): 0 = system default (4096). For large throughput, set higher.

---

## CreateProcessAsUserA/W

Creates a process in the security context of a different user. Requires the caller to hold `SeAssignPrimaryTokenPrivilege` and `SeIncreaseQuotaPrivilege` (typically, must be running as SYSTEM or have these privileges enabled).

```c
BOOL CreateProcessAsUserA(
    HANDLE                hToken,               // Primary token of the target user
    LPCSTR                lpApplicationName,
    LPSTR                 lpCommandLine,
    LPSECURITY_ATTRIBUTES lpProcessAttributes,
    LPSECURITY_ATTRIBUTES lpThreadAttributes,
    BOOL                  bInheritHandles,
    DWORD                 dwCreationFlags,
    LPVOID                lpEnvironment,
    LPCSTR                lpCurrentDirectory,
    LPSTARTUPINFOA        lpStartupInfo,
    LPPROCESS_INFORMATION lpProcessInformation
);
```

### Getting a Token

```c
HANDLE h_token;

// From a logged-on user (requires SeTcbPrivilege for some scenarios)
LogonUserA("username", "DOMAIN", "password",
           LOGON32_LOGON_INTERACTIVE, LOGON32_PROVIDER_DEFAULT,
           &h_token);

// Duplicate an existing token
HANDLE h_dup;
DuplicateTokenEx(h_token, MAXIMUM_ALLOWED, NULL,
                 SecurityImpersonation, TokenPrimary, &h_dup);
```

### Loading the User's Profile/Environment

```c
LPVOID env = NULL;
CreateEnvironmentBlock(&env, h_token, FALSE);

CreateProcessAsUserA(h_token, NULL, cmd, NULL, NULL, FALSE,
                     CREATE_UNICODE_ENVIRONMENT | CREATE_NO_WINDOW,
                     env, NULL, &si, &pi);

DestroyEnvironmentBlock(env);
```

**Gotcha**: `CreateEnvironmentBlock` returns a Unicode environment block. You MUST pass `CREATE_UNICODE_ENVIRONMENT` even if using the A function.

### Required Privileges

| Privilege | When Needed |
|-----------|-------------|
| `SeAssignPrimaryTokenPrivilege` | Always for non-interactive logon tokens |
| `SeIncreaseQuotaPrivilege` | Always |
| `SeTcbPrivilege` | If the caller is not SYSTEM and the logon session is not already created |

If running as a service under LocalSystem, you typically already have these.

---

## CreateProcessWithTokenW

Uses an impersonation or primary token. Only available as W (Unicode). Requires `SeImpersonatePrivilege`.

```c
BOOL CreateProcessWithTokenW(
    HANDLE                hToken,           // Primary or impersonation token
    DWORD                 dwLogonFlags,     // LOGON_WITH_PROFILE or LOGON_NETCREDENTIALS_ONLY
    LPCWSTR               lpApplicationName,
    LPWSTR                lpCommandLine,
    DWORD                 dwCreationFlags,
    LPVOID                lpEnvironment,
    LPCWSTR               lpCurrentDirectory,
    LPSTARTUPINFOW        lpStartupInfo,
    LPPROCESS_INFORMATION lpProcessInformation
);
```

### Logon Flags

| Flag | Value | Description |
|------|-------|-------------|
| `LOGON_WITH_PROFILE` | `0x00000001` | Load the user's profile (HKCU) |
| `LOGON_NETCREDENTIALS_ONLY` | `0x00000002` | Use token only for remote access (like `runas /netonly`) |

### Typical Usage

```c
// Steal a token from another process
HANDLE h_proc = OpenProcess(PROCESS_QUERY_INFORMATION, FALSE, target_pid);
HANDLE h_token;
OpenProcessToken(h_proc, TOKEN_DUPLICATE | TOKEN_ASSIGN_PRIMARY | TOKEN_QUERY, &h_token);

HANDLE h_dup;
DuplicateTokenEx(h_token, MAXIMUM_ALLOWED, NULL,
                 SecurityImpersonation, TokenPrimary, &h_dup);

STARTUPINFOW si = { sizeof(si) };
PROCESS_INFORMATION pi = {0};
wchar_t cmd[] = L"cmd.exe";

CreateProcessWithTokenW(h_dup, LOGON_WITH_PROFILE, NULL, cmd,
                        CREATE_NEW_CONSOLE, NULL, NULL, &si, &pi);

CloseHandle(h_dup);
CloseHandle(h_token);
CloseHandle(h_proc);
```

---

## CreateProcessWithLogonW

Creates a process under different credentials **without needing special privileges**. Calls the Secondary Logon service (seclogon). Only W version exists.

```c
BOOL CreateProcessWithLogonW(
    LPCWSTR               lpUsername,
    LPCWSTR               lpDomain,         // "." for local machine
    LPCWSTR               lpPassword,
    DWORD                 dwLogonFlags,     // Same as CreateProcessWithTokenW
    LPCWSTR               lpApplicationName,
    LPWSTR                lpCommandLine,
    DWORD                 dwCreationFlags,
    LPVOID                lpEnvironment,
    LPCWSTR               lpCurrentDirectory,
    LPSTARTUPINFOW        lpStartupInfo,
    LPPROCESS_INFORMATION lpProcessInformation
);
```

```c
wchar_t cmd[] = L"cmd.exe";
STARTUPINFOW si = { sizeof(si) };
PROCESS_INFORMATION pi = {0};

CreateProcessWithLogonW(
    L"admin", L".", L"P@ssw0rd",
    LOGON_WITH_PROFILE,
    NULL, cmd,
    CREATE_NEW_CONSOLE, NULL, NULL, &si, &pi
);
```

**Gotcha**: Does NOT support `CREATE_SUSPENDED`. The secondary logon service creates the process, and it doesn't relay the suspend flag correctly. If you need suspended + different creds, use `CreateProcessAsUser` or `CreateProcessWithToken`.

---

## WinExec, ShellExecute, ShellExecuteEx

### WinExec (Legacy, avoid)

```c
UINT WinExec(LPCSTR lpCmdLine, UINT uCmdShow);
```

16-bit compatibility wrapper. Don't use in new code. Returns a value > 31 on success. No process handle, no PID.

### ShellExecuteA/W

```c
HINSTANCE ShellExecuteA(
    HWND   hwnd,          // Parent window (can be NULL)
    LPCSTR lpOperation,   // "open", "runas", "edit", "print", NULL (default verb)
    LPCSTR lpFile,        // File or URL
    LPCSTR lpParameters,  // Arguments
    LPCSTR lpDirectory,   // Working directory
    INT    nShowCmd       // SW_SHOW, SW_HIDE, etc.
);
```

Returns HINSTANCE > 32 on success (not a real handle — it's an int disguised as a pointer).

```c
// Open a URL
ShellExecuteA(NULL, "open", "https://example.com", NULL, NULL, SW_SHOW);

// Run as admin (UAC prompt)
ShellExecuteA(NULL, "runas", "cmd.exe", "/k whoami", NULL, SW_SHOW);

// Open a file with its default app
ShellExecuteA(NULL, NULL, "C:\\report.pdf", NULL, NULL, SW_SHOW);
```

### ShellExecuteExA/W

Extended version that returns a process handle.

```c
typedef struct _SHELLEXECUTEINFOA {
    DWORD     cbSize;       // sizeof(SHELLEXECUTEINFOA)
    ULONG     fMask;        // SEE_MASK_* flags
    HWND      hwnd;
    LPCSTR    lpVerb;       // "open", "runas", etc.
    LPCSTR    lpFile;
    LPCSTR    lpParameters;
    LPCSTR    lpDirectory;
    int       nShow;
    HINSTANCE hInstApp;     // Out: error code on failure
    LPVOID    lpIDList;     // PIDL
    LPCSTR    lpClass;      // File class
    HKEY      hkeyClass;
    DWORD     dwHotKey;
    HANDLE    hIcon;        // or hMonitor
    HANDLE    hProcess;     // Out: process handle (if SEE_MASK_NOCLOSEPROCESS)
} SHELLEXECUTEINFOA;
```

```c
SHELLEXECUTEINFOA sei = {0};
sei.cbSize = sizeof(sei);
sei.fMask = SEE_MASK_NOCLOSEPROCESS; // Get process handle back
sei.lpVerb = "runas";
sei.lpFile = "cmd.exe";
sei.lpParameters = "/k echo elevated";
sei.nShow = SW_SHOW;

if (ShellExecuteExA(&sei)) {
    WaitForSingleObject(sei.hProcess, INFINITE);
    CloseHandle(sei.hProcess);
}
```

### When to Use Each

| Function | Use Case |
|----------|----------|
| `CreateProcess` | Full control, need handles, pipes, flags |
| `CreateProcessAsUser` | Run as different user from SYSTEM/privileged context |
| `CreateProcessWithTokenW` | Run with a stolen/duplicated token |
| `CreateProcessWithLogonW` | Run as different user from unprivileged context |
| `ShellExecuteEx` | UAC elevation ("runas"), open files/URLs with default handler |
| `ShellExecute` | Simple fire-and-forget open/runas |
| `WinExec` | Never. Legacy. |

---

## Process Exit and Termination

### ExitProcess

```c
void ExitProcess(UINT uExitCode);
```

Terminates the calling process and all its threads. DLLs receive `DLL_PROCESS_DETACH`. This is a clean exit. CRT `exit()` calls this internally.

### TerminateProcess

```c
BOOL TerminateProcess(HANDLE hProcess, UINT uExitCode);
```

Forcibly kills a process. **No DLL_PROCESS_DETACH, no cleanup, no destructors.** Use only when necessary. Requires `PROCESS_TERMINATE` access right.

```c
HANDLE h = OpenProcess(PROCESS_TERMINATE, FALSE, target_pid);
if (h) {
    TerminateProcess(h, 1);
    CloseHandle(h);
}
```

**Gotcha**: `TerminateProcess` is asynchronous. The process may still be alive briefly after the call returns. Use `WaitForSingleObject` on the process handle to confirm it's dead.

### GetExitCodeProcess

```c
BOOL GetExitCodeProcess(HANDLE hProcess, LPDWORD lpExitCode);
```

Returns `STILL_ACTIVE` (259) if the process hasn't exited yet. Don't use exit code 259 in your programs.

---

## Job Objects

Job objects let you group processes and apply resource limits, restrictions, or kill them all at once.

### CreateJobObject

```c
HANDLE hJob = CreateJobObjectA(NULL, "MyJob"); // Named, or NULL for anonymous
```

### AssignProcessToJobObject

```c
AssignProcessToJobObject(hJob, pi.hProcess);
```

**Gotcha**: On Windows 7 and earlier, a process can only belong to one job. Windows 8+ supports nested jobs.

### Setting Limits

```c
JOBOBJECT_EXTENDED_LIMIT_INFORMATION jeli = {0};

// Kill all processes when the job handle is closed
jeli.BasicLimitInformation.LimitFlags = JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE;

SetInformationJobObject(hJob, JobObjectExtendedLimitInformation,
                        &jeli, sizeof(jeli));
```

### Common Limit Flags

| Flag | Description |
|------|-------------|
| `JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE` | Kill all processes when job handle closes |
| `JOB_OBJECT_LIMIT_ACTIVE_PROCESS` | Limit number of active processes |
| `JOB_OBJECT_LIMIT_PROCESS_MEMORY` | Per-process memory limit |
| `JOB_OBJECT_LIMIT_JOB_MEMORY` | Total memory limit for all processes |
| `JOB_OBJECT_LIMIT_PROCESS_TIME` | Per-process CPU time limit |
| `JOB_OBJECT_LIMIT_JOB_TIME` | Total CPU time for all processes |
| `JOB_OBJECT_LIMIT_DIE_ON_UNHANDLED_EXCEPTION` | Processes die on unhandled exceptions |
| `JOB_OBJECT_LIMIT_BREAKAWAY_OK` | Allow children to break away with CREATE_BREAKAWAY_FROM_JOB |
| `JOB_OBJECT_LIMIT_SILENT_BREAKAWAY_OK` | Children automatically break away |

### UI Restrictions

```c
JOBOBJECT_BASIC_UI_RESTRICTIONS jbur = {0};
jbur.UIRestrictionsClass = JOB_OBJECT_UILIMIT_DESKTOP |
                           JOB_OBJECT_UILIMIT_HANDLES |
                           JOB_OBJECT_UILIMIT_READCLIPBOARD |
                           JOB_OBJECT_UILIMIT_WRITECLIPBOARD |
                           JOB_OBJECT_UILIMIT_SYSTEMPARAMETERS |
                           JOB_OBJECT_UILIMIT_EXITWINDOWS |
                           JOB_OBJECT_UILIMIT_GLOBALATOMS |
                           JOB_OBJECT_UILIMIT_DISPLAYSETTINGS;

SetInformationJobObject(hJob, JobObjectBasicUIRestrictions, &jbur, sizeof(jbur));
```

### Full Job Object Example — Sandboxed Process

```c
#include <windows.h>
#include <stdio.h>

int main(void) {
    HANDLE hJob = CreateJobObjectA(NULL, NULL);

    JOBOBJECT_EXTENDED_LIMIT_INFORMATION jeli = {0};
    jeli.BasicLimitInformation.LimitFlags =
        JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE |
        JOB_OBJECT_LIMIT_ACTIVE_PROCESS;
    jeli.BasicLimitInformation.ActiveProcessLimit = 3;
    jeli.ProcessMemoryLimit = 50 * 1024 * 1024; // 50 MB

    SetInformationJobObject(hJob, JobObjectExtendedLimitInformation,
                            &jeli, sizeof(jeli));

    STARTUPINFOA si = { sizeof(si) };
    PROCESS_INFORMATION pi = {0};
    char cmd[] = "notepad.exe";

    CreateProcessA(NULL, cmd, NULL, NULL, FALSE,
                   CREATE_SUSPENDED, NULL, NULL, &si, &pi);

    AssignProcessToJobObject(hJob, pi.hProcess);
    ResumeThread(pi.hThread);

    WaitForSingleObject(pi.hProcess, INFINITE);

    CloseHandle(pi.hProcess);
    CloseHandle(pi.hThread);
    CloseHandle(hJob); // Kills any remaining processes in the job
    return 0;
}
```

### Querying Job Info

```c
JOBOBJECT_BASIC_ACCOUNTING_INFORMATION jbai;
QueryInformationJobObject(hJob, JobObjectBasicAccountingInformation,
                          &jbai, sizeof(jbai), NULL);

printf("Total processes: %lu\n", jbai.TotalProcesses);
printf("Active processes: %lu\n", jbai.ActiveProcesses);
```

---

## Common Error Codes

| Error | Value | Cause |
|-------|-------|-------|
| `ERROR_FILE_NOT_FOUND` | 2 | Bad path in lpApplicationName/lpCommandLine |
| `ERROR_ACCESS_DENIED` | 5 | Insufficient privileges |
| `ERROR_INVALID_HANDLE` | 6 | Bad handle in STARTUPINFO |
| `ERROR_BAD_EXE_FORMAT` | 193 | Not a valid PE / architecture mismatch |
| `ERROR_ELEVATION_REQUIRED` | 740 | Needs UAC elevation — use ShellExecuteEx with "runas" |
| `ERROR_PRIVILEGE_NOT_HELD` | 1314 | Missing SeAssignPrimaryToken or similar |
| `ERROR_LOGON_FAILURE` | 1326 | Bad username/password in CreateProcessWithLogonW |
