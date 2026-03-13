# Windows Tokens & Privileges Reference

Headers: `<windows.h>`, `<sddl.h>` (for SID string conversion), `<securitybaseapi.h>`
Link: `advapi32.lib`

---

## Opening Tokens

```c
HANDLE hToken;

// Process token
OpenProcessToken(GetCurrentProcess(), TOKEN_QUERY | TOKEN_ADJUST_PRIVILEGES, &hToken);

// Another process
HANDLE hProc = OpenProcess(PROCESS_QUERY_INFORMATION, FALSE, pid);
OpenProcessToken(hProc, TOKEN_QUERY, &hToken);

// Thread token (only exists if thread is impersonating)
// OpenAsSelf=TRUE means access check uses process token, not thread token
BOOL ok = OpenThreadToken(GetCurrentThread(), TOKEN_QUERY, TRUE, &hToken);
if (!ok && GetLastError() == ERROR_NO_TOKEN) {
    // Thread not impersonating — fall back to process token
    OpenProcessToken(GetCurrentProcess(), TOKEN_QUERY, &hToken);
}
```

### Token Access Rights

| Constant | Value | Use |
|---|---|---|
| `TOKEN_QUERY` | 0x0008 | Read token info (GetTokenInformation) |
| `TOKEN_QUERY_SOURCE` | 0x0010 | Query token source |
| `TOKEN_ADJUST_PRIVILEGES` | 0x0020 | Enable/disable privileges |
| `TOKEN_ADJUST_GROUPS` | 0x0040 | Adjust group SIDs |
| `TOKEN_ADJUST_DEFAULT` | 0x0080 | Change default owner/DACL |
| `TOKEN_ADJUST_SESSIONID` | 0x0100 | Change session ID |
| `TOKEN_DUPLICATE` | 0x0002 | DuplicateToken/DuplicateTokenEx |
| `TOKEN_IMPERSONATE` | 0x0004 | Impersonate using this token |
| `TOKEN_ASSIGN_PRIMARY` | 0x0001 | Use token in CreateProcessAsUser |
| `TOKEN_ALL_ACCESS` | 0x000F00FF | Full access (Win7+: 0x000F01FF) |
| `TOKEN_READ` | `STANDARD_RIGHTS_READ \| TOKEN_QUERY` | |
| `TOKEN_WRITE` | `STANDARD_RIGHTS_WRITE \| TOKEN_ADJUST_PRIVILEGES \| TOKEN_ADJUST_GROUPS \| TOKEN_ADJUST_DEFAULT` | |

**Gotcha**: `TOKEN_ALL_ACCESS` value changed between Vista and Win7. If you hardcode the numeric value, you'll get `ERROR_ACCESS_DENIED` on older systems. Use the symbolic constant.

---

## GetTokenInformation

```c
// General pattern: call twice — first to get size, then to get data
DWORD dwSize = 0;
GetTokenInformation(hToken, TokenUser, NULL, 0, &dwSize);
// GetLastError() == ERROR_INSUFFICIENT_BUFFER — this is expected

PTOKEN_USER pUser = (PTOKEN_USER)malloc(dwSize);
GetTokenInformation(hToken, TokenUser, pUser, dwSize, &dwSize);
// use pUser->User.Sid
free(pUser);
```

### TokenInformationClass Values

#### TokenUser — SID of the token owner

```c
DWORD dwSize = 0;
GetTokenInformation(hToken, TokenUser, NULL, 0, &dwSize);
PTOKEN_USER pUser = (PTOKEN_USER)malloc(dwSize);
GetTokenInformation(hToken, TokenUser, pUser, dwSize, &dwSize);

LPSTR szSid = NULL;
ConvertSidToStringSidA(pUser->User.Sid, &szSid);
printf("User SID: %s\n", szSid);  // e.g., S-1-5-21-...-1001
LocalFree(szSid);
free(pUser);
```

#### TokenGroups — All group SIDs and attributes

```c
GetTokenInformation(hToken, TokenGroups, NULL, 0, &dwSize);
PTOKEN_GROUPS pGroups = (PTOKEN_GROUPS)malloc(dwSize);
GetTokenInformation(hToken, TokenGroups, pGroups, dwSize, &dwSize);

for (DWORD i = 0; i < pGroups->GroupCount; i++) {
    LPSTR szSid = NULL;
    ConvertSidToStringSidA(pGroups->Groups[i].Sid, &szSid);
    printf("Group: %s  Attrs: 0x%08lX\n", szSid, pGroups->Groups[i].Attributes);
    LocalFree(szSid);
}
free(pGroups);
```

Group attribute flags:
| Flag | Value | Meaning |
|---|---|---|
| `SE_GROUP_ENABLED` | 0x00000004 | Group is enabled |
| `SE_GROUP_ENABLED_BY_DEFAULT` | 0x00000002 | Enabled by default |
| `SE_GROUP_MANDATORY` | 0x00000001 | Cannot be disabled |
| `SE_GROUP_OWNER` | 0x00000008 | Group used for owner of new objects |
| `SE_GROUP_USE_FOR_DENY_ONLY` | 0x00000010 | Only used for deny ACEs (integrity/restricted) |
| `SE_GROUP_INTEGRITY` | 0x00000020 | Integrity SID |
| `SE_GROUP_INTEGRITY_ENABLED` | 0x00000040 | Integrity SID enabled |
| `SE_GROUP_LOGON_ID` | 0xC0000000 | Logon session SID |

#### TokenPrivileges — Enumerate all privileges

```c
GetTokenInformation(hToken, TokenPrivileges, NULL, 0, &dwSize);
PTOKEN_PRIVILEGES pPrivs = (PTOKEN_PRIVILEGES)malloc(dwSize);
GetTokenInformation(hToken, TokenPrivileges, pPrivs, dwSize, &dwSize);

for (DWORD i = 0; i < pPrivs->PrivilegeCount; i++) {
    char name[256];
    DWORD nameLen = sizeof(name);
    LookupPrivilegeNameA(NULL, &pPrivs->Privileges[i].Luid, name, &nameLen);

    DWORD attrs = pPrivs->Privileges[i].Attributes;
    printf("%-40s %s%s%s\n", name,
        (attrs & SE_PRIVILEGE_ENABLED)            ? "ENABLED "     : "",
        (attrs & SE_PRIVILEGE_ENABLED_BY_DEFAULT) ? "DEFAULT "     : "",
        (attrs & SE_PRIVILEGE_REMOVED)            ? "REMOVED "     : "");
}
free(pPrivs);
```

Privilege attribute flags:
| Flag | Value |
|---|---|
| `SE_PRIVILEGE_ENABLED` | 0x00000002 |
| `SE_PRIVILEGE_ENABLED_BY_DEFAULT` | 0x00000001 |
| `SE_PRIVILEGE_REMOVED` | 0x00000004 |
| `SE_PRIVILEGE_USED_FOR_ACCESS` | 0x80000000 |

#### TokenOwner — Default owner SID for new objects

```c
GetTokenInformation(hToken, TokenOwner, NULL, 0, &dwSize);
PTOKEN_OWNER pOwner = (PTOKEN_OWNER)malloc(dwSize);
GetTokenInformation(hToken, TokenOwner, pOwner, dwSize, &dwSize);
// pOwner->Owner is a PSID
```

#### TokenPrimaryGroup — Default primary group for new objects

```c
GetTokenInformation(hToken, TokenPrimaryGroup, NULL, 0, &dwSize);
PTOKEN_PRIMARY_GROUP pPG = (PTOKEN_PRIMARY_GROUP)malloc(dwSize);
GetTokenInformation(hToken, TokenPrimaryGroup, pPG, dwSize, &dwSize);
// pPG->PrimaryGroup is a PSID
```

#### TokenType — Primary vs Impersonation

```c
TOKEN_TYPE type;
DWORD ret;
GetTokenInformation(hToken, TokenType, &type, sizeof(type), &ret);
// TokenPrimary (1) — process token
// TokenImpersonation (2) — thread impersonation token
```

#### TokenImpersonationLevel

Only valid when TokenType == TokenImpersonation.

```c
SECURITY_IMPERSONATION_LEVEL level;
GetTokenInformation(hToken, TokenImpersonationLevel, &level, sizeof(level), &ret);
```

| Level | Value | Meaning |
|---|---|---|
| `SecurityAnonymous` | 0 | Server cannot obtain client identification |
| `SecurityIdentification` | 1 | Server can get client identity/privileges, cannot impersonate |
| `SecurityImpersonation` | 2 | Server can impersonate client locally |
| `SecurityDelegation` | 3 | Server can impersonate client locally and remotely |

#### TokenElevation — Is token elevated?

```c
TOKEN_ELEVATION elevation;
GetTokenInformation(hToken, TokenElevation, &elevation, sizeof(elevation), &ret);
// elevation.TokenIsElevated != 0 means elevated
```

#### TokenElevationType

```c
TOKEN_ELEVATION_TYPE elevType;
GetTokenInformation(hToken, TokenElevationType, &elevType, sizeof(elevType), &ret);
// TokenElevationTypeDefault  (1) — UAC disabled or built-in admin
// TokenElevationTypeFull     (2) — elevated token
// TokenElevationTypeLimited  (3) — filtered (non-elevated) token
```

#### TokenIntegrityLevel

```c
GetTokenInformation(hToken, TokenIntegrityLevel, NULL, 0, &dwSize);
PTOKEN_MANDATORY_LABEL pLabel = (PTOKEN_MANDATORY_LABEL)malloc(dwSize);
GetTokenInformation(hToken, TokenIntegrityLevel, pLabel, dwSize, &dwSize);

DWORD intLevel = *GetSidSubAuthority(pLabel->Label.Sid,
    (DWORD)(UCHAR)(*GetSidSubAuthorityCount(pLabel->Label.Sid) - 1));

printf("Integrity Level: ");
if (intLevel == SECURITY_MANDATORY_UNTRUSTED_RID)        printf("Untrusted\n");
else if (intLevel == SECURITY_MANDATORY_LOW_RID)          printf("Low\n");
else if (intLevel >= SECURITY_MANDATORY_MEDIUM_RID &&
         intLevel < SECURITY_MANDATORY_HIGH_RID)          printf("Medium\n");
else if (intLevel >= SECURITY_MANDATORY_HIGH_RID &&
         intLevel < SECURITY_MANDATORY_SYSTEM_RID)        printf("High\n");
else if (intLevel >= SECURITY_MANDATORY_SYSTEM_RID)       printf("System\n");

free(pLabel);
```

#### TokenSessionId

```c
DWORD sessionId;
GetTokenInformation(hToken, TokenSessionId, &sessionId, sizeof(sessionId), &ret);
printf("Session ID: %lu\n", sessionId);
```

#### Other useful TokenInformationClass values

| Value | Returns | Notes |
|---|---|---|
| `TokenSource` | `TOKEN_SOURCE` | Name and LUID of logon session |
| `TokenStatistics` | `TOKEN_STATISTICS` | Token ID, auth ID, expiry, type, impersonation level, group/priv counts |
| `TokenRestrictedSids` | `TOKEN_GROUPS` | Restricted SIDs (restricted tokens) |
| `TokenSandBoxInert` | `DWORD` | Nonzero if SandboxInert |
| `TokenOrigin` | `TOKEN_ORIGIN` | Originating logon session LUID |
| `TokenLinkedToken` | `TOKEN_LINKED_TOKEN` | The linked elevated/limited token (UAC) |
| `TokenVirtualizationAllowed` | `DWORD` | File/registry virtualization allowed |
| `TokenVirtualizationEnabled` | `DWORD` | File/registry virtualization enabled |
| `TokenAccessInformation` | `TOKEN_ACCESS_INFORMATION` | Fast access info for kernel callers |
| `TokenIsAppContainer` | `DWORD` | App container token |
| `TokenAppContainerSid` | `TOKEN_APPCONTAINER_INFORMATION` | App container SID |

---

## LookupPrivilegeValueA / LookupPrivilegeNameA

```c
// Name -> LUID
LUID luid;
LookupPrivilegeValueA(NULL, "SeDebugPrivilege", &luid);
// First param is system name — NULL for local machine

// LUID -> Name
char name[256];
DWORD nameLen = sizeof(name);
LookupPrivilegeNameA(NULL, &luid, name, &nameLen);
```

**Gotcha**: These use the A (ANSI) suffix. The W variants take wide strings. The privilege names are case-insensitive but conventionally written in PascalCase with "Se" prefix.

---

## AdjustTokenPrivileges

### Enable a single privilege

```c
BOOL enable_privilege(HANDLE hToken, LPCSTR privilege) {
    TOKEN_PRIVILEGES tp;
    tp.PrivilegeCount = 1;
    tp.Privileges[0].Attributes = SE_PRIVILEGE_ENABLED;

    if (!LookupPrivilegeValueA(NULL, privilege, &tp.Privileges[0].Luid))
        return FALSE;

    if (!AdjustTokenPrivileges(hToken, FALSE, &tp, sizeof(tp), NULL, NULL))
        return FALSE;

    // AdjustTokenPrivileges can "succeed" but not actually adjust
    return GetLastError() != ERROR_NOT_ALL_ASSIGNED;
}

// Usage:
HANDLE hToken;
OpenProcessToken(GetCurrentProcess(), TOKEN_ADJUST_PRIVILEGES | TOKEN_QUERY, &hToken);
if (enable_privilege(hToken, "SeDebugPrivilege")) {
    printf("SeDebugPrivilege enabled\n");
}
CloseHandle(hToken);
```

**Critical gotcha**: `AdjustTokenPrivileges` returns `TRUE` even when it fails to adjust some/all privileges. You MUST check `GetLastError() == ERROR_NOT_ALL_ASSIGNED`. This is the single most common bug with this API.

### Disable a privilege

```c
tp.Privileges[0].Attributes = 0;  // 0 = disabled
AdjustTokenPrivileges(hToken, FALSE, &tp, sizeof(tp), NULL, NULL);
```

### Remove a privilege (irreversible for this token)

```c
tp.Privileges[0].Attributes = SE_PRIVILEGE_REMOVED;
AdjustTokenPrivileges(hToken, FALSE, &tp, sizeof(tp), NULL, NULL);
```

### Disable ALL privileges

```c
AdjustTokenPrivileges(hToken, TRUE, NULL, 0, NULL, NULL);
// Second param TRUE = disable all, NewState ignored
```

### Enable multiple privileges

```c
// Stack-allocate for known count, heap-allocate for variable count
BYTE buf[sizeof(TOKEN_PRIVILEGES) + sizeof(LUID_AND_ATTRIBUTES)];
PTOKEN_PRIVILEGES pTP = (PTOKEN_PRIVILEGES)buf;
pTP->PrivilegeCount = 2;

LookupPrivilegeValueA(NULL, "SeDebugPrivilege", &pTP->Privileges[0].Luid);
pTP->Privileges[0].Attributes = SE_PRIVILEGE_ENABLED;

LookupPrivilegeValueA(NULL, "SeBackupPrivilege", &pTP->Privileges[1].Luid);
pTP->Privileges[1].Attributes = SE_PRIVILEGE_ENABLED;

AdjustTokenPrivileges(hToken, FALSE, pTP, sizeof(buf), NULL, NULL);
```

### Saving and restoring previous state

```c
TOKEN_PRIVILEGES oldState;
DWORD retLen;
AdjustTokenPrivileges(hToken, FALSE, &tp, sizeof(TOKEN_PRIVILEGES), &oldState, &retLen);

// ... do work ...

// Restore
AdjustTokenPrivileges(hToken, FALSE, &oldState, retLen, NULL, NULL);
```

---

## Privilege Reference

### SeDebugPrivilege
- **Allows**: Open any process regardless of its security descriptor. Read/write arbitrary process memory.
- **Default holders**: Administrators (disabled by default)
- **Danger level**: God-mode for processes. Required for `OpenProcess(PROCESS_ALL_ACCESS, ...)` against protected processes like `lsass.exe`.
- **Note**: Doesn't bypass Protected Process Light (PPL). Use a vulnerable driver or `SeLoadDriverPrivilege` for that.

### SeBackupPrivilege
- **Allows**: Read any file/registry key regardless of ACL, if opened with `FILE_FLAG_BACKUP_SEMANTICS`.
- **Default holders**: Administrators, Backup Operators
- **Use**: Read SAM/SYSTEM hives, read any file. The backup semantics flag is key — normal `CreateFile` won't bypass ACLs even with this privilege.

### SeRestorePrivilege
- **Allows**: Write any file/registry key regardless of ACL. Set file ownership. Set any valid ACL on any object.
- **Default holders**: Administrators, Backup Operators
- **Use**: Write to protected registry keys, overwrite protected files.

### SeTakeOwnershipPrivilege
- **Allows**: Take ownership of any securable object without being granted discretionary access.
- **Default holders**: Administrators
- **Use**: Take ownership, then modify the DACL to grant yourself access.

### SeImpersonatePrivilege
- **Allows**: Impersonate a client token obtained via named pipe, COM, DDE, or other IPC.
- **Default holders**: Administrators, LOCAL SERVICE, NETWORK SERVICE, SERVICE
- **Use**: Token impersonation via `ImpersonateNamedPipeClient`, `SetThreadToken`, etc. Without this, impersonation only works up to `SecurityIdentification` level.
- **Potato attacks**: Various potato exploits abuse this to escalate from service accounts to SYSTEM.

### SeAssignPrimaryTokenPrivilege
- **Allows**: Replace the primary token of a process.
- **Default holders**: LOCAL SERVICE, NETWORK SERVICE
- **Use**: `CreateProcessAsUser` needs this or `SeTcbPrivilege`.

### SeLoadDriverPrivilege
- **Allows**: Load and unload kernel drivers via `NtLoadDriver`.
- **Default holders**: Administrators
- **Use**: Load vulnerable drivers for kernel-level access. Can be used for PPL bypass.

### SeTcbPrivilege ("Act as part of the operating system")
- **Allows**: Create logon sessions, set session IDs, act as trusted module. Essentially marks the caller as part of the TCB (Trusted Computing Base).
- **Default holders**: SYSTEM only
- **Use**: `LsaLogonUser` for S4U logon, manipulate tokens freely.

### SeCreateTokenPrivilege
- **Allows**: Create primary tokens via `NtCreateToken` (undocumented).
- **Default holders**: SYSTEM only (via LSA)
- **Use**: Forge arbitrary tokens. Essentially create a token with any SID, any privileges.

### SeIncreaseQuotaPrivilege
- **Allows**: Increase quota limits for a process. Required by `CreateProcessAsUser`.
- **Default holders**: Administrators, LOCAL SERVICE, NETWORK SERVICE

### SeSecurityPrivilege
- **Allows**: Read and write the SACL of any object (audit ACEs). Manage security event log.
- **Default holders**: Administrators
- **Note**: Required to set `SACL` with `SetSecurityInfo`/`SetNamedSecurityInfo`.

### SeShutdownPrivilege
- **Allows**: Shut down the local system.
- **Default holders**: Administrators, Backup Operators, Users

### SeRemoteShutdownPrivilege
- **Allows**: Shut down a system remotely.
- **Default holders**: Administrators

### SeSystemtimePrivilege
- **Allows**: Modify system time.
- **Default holders**: Administrators, LOCAL SERVICE

### SeChangeNotifyPrivilege
- **Allows**: Bypass traverse checking (directory traversal). Receive file change notifications.
- **Default holders**: Everyone, all service accounts
- **Note**: Almost always present. Removing it means the user cannot traverse directories they lack explicit access to.

### Other notable privileges

| Privilege | What it does |
|---|---|
| `SeIncreaseBasePriorityPrivilege` | Set base priority of a process (e.g., REALTIME_PRIORITY_CLASS) |
| `SeCreatePagefilePrivilege` | Create a pagefile |
| `SeLockMemoryPrivilege` | Lock pages in physical memory |
| `SeProfileSingleProcessPrivilege` | Profile a single process |
| `SeSystemProfilePrivilege` | Profile system performance |
| `SeUndockPrivilege` | Undock a laptop |
| `SeManageVolumePrivilege` | Manage volumes (can read raw disk) |
| `SeCreateGlobalPrivilege` | Create global objects in session 0 |
| `SeEnableDelegationPrivilege` | Enable trusted for delegation on account |
| `SeAuditPrivilege` | Generate security audits |
| `SeSyncAgentPrivilege` | Active Directory sync |
| `SeTrustedCredManAccessPrivilege` | Access Credential Manager as trusted caller |
| `SeRelabelPrivilege` | Modify mandatory integrity level of an object |
| `SeTimeZonePrivilege` | Change time zone |
| `SeCreateSymbolicLinkPrivilege` | Create symbolic links |
| `SeDelegateSessionUserImpersonatePrivilege` | Win10+ session 0 impersonation |

---

## DuplicateTokenEx

```c
HANDLE hNewToken;
BOOL ok = DuplicateTokenEx(
    hExistingToken,              // Source token
    TOKEN_ALL_ACCESS,            // Desired access for new token
    NULL,                        // SECURITY_ATTRIBUTES (NULL = default)
    SecurityImpersonation,       // SECURITY_IMPERSONATION_LEVEL
    TokenPrimary,                // TOKEN_TYPE: TokenPrimary or TokenImpersonation
    &hNewToken                   // Output
);
```

### SECURITY_IMPERSONATION_LEVEL

| Level | Value | What the server can do |
|---|---|---|
| `SecurityAnonymous` | 0 | Cannot identify or impersonate |
| `SecurityIdentification` | 1 | Can identify (read SID, privs) but NOT impersonate |
| `SecurityImpersonation` | 2 | Can impersonate locally |
| `SecurityDelegation` | 3 | Can impersonate locally AND remotely (network hops) |

### TOKEN_TYPE

| Type | Value | Use |
|---|---|---|
| `TokenPrimary` | 1 | Used for `CreateProcessAsUser` / `CreateProcessWithTokenW` |
| `TokenImpersonation` | 2 | Used for `SetThreadToken` / `ImpersonateLoggedOnUser` |

**Gotcha**: `CreateProcessAsUser` requires a primary token. `SetThreadToken` requires an impersonation token. Use `DuplicateTokenEx` to convert between them.

**Gotcha**: If you duplicate a restricted/filtered token, the new token inherits restrictions. Duplicating doesn't grant additional access.

---

## Impersonation

### ImpersonateLoggedOnUser

```c
// Makes the calling thread impersonate the token's user
// Token can be primary OR impersonation
BOOL ok = ImpersonateLoggedOnUser(hToken);
// Thread now runs as that user
// ...
RevertToSelf();  // Stop impersonating
```

### SetThreadToken

```c
// NULL first param = calling thread
// Token MUST be impersonation type
SetThreadToken(NULL, hImpersonationToken);
// ...
SetThreadToken(NULL, NULL);  // Revert (or call RevertToSelf)
```

### RevertToSelf

```c
// Stops impersonation on calling thread
RevertToSelf();
```

**Gotcha**: Always call `RevertToSelf` in error paths too. If you return while impersonating, the thread continues running as the impersonated user, which is a security bug.

---

## CreateProcessWithTokenW

```c
// Requires SeImpersonatePrivilege
STARTUPINFOW si = { .cb = sizeof(si) };
PROCESS_INFORMATION pi = {0};

BOOL ok = CreateProcessWithTokenW(
    hToken,                 // Must be primary token
    LOGON_WITH_PROFILE,     // Logon flags: LOGON_WITH_PROFILE or LOGON_NETCREDENTIALS_ONLY
    L"C:\\Windows\\System32\\cmd.exe",  // Application
    NULL,                   // Command line (mutable!)
    0,                      // Creation flags
    NULL,                   // Environment (NULL = inherit)
    NULL,                   // Current directory
    &si,
    &pi
);
CloseHandle(pi.hThread);
CloseHandle(pi.hProcess);
```

Logon flags:
| Flag | Value | Meaning |
|---|---|---|
| `LOGON_WITH_PROFILE` | 0x1 | Load user profile (HKCU) |
| `LOGON_NETCREDENTIALS_ONLY` | 0x2 | Use token only for network access |

## CreateProcessAsUserA

```c
// Requires SeAssignPrimaryTokenPrivilege AND SeIncreaseQuotaPrivilege
// OR call from SYSTEM
STARTUPINFOA si = { .cb = sizeof(si) };
PROCESS_INFORMATION pi = {0};

BOOL ok = CreateProcessAsUserA(
    hToken,                 // Must be primary token
    "C:\\Windows\\System32\\cmd.exe",
    NULL,                   // Command line
    NULL, NULL,             // Process/thread security attributes
    FALSE,                  // Inherit handles
    0,                      // Creation flags
    NULL,                   // Environment
    NULL,                   // Current directory
    &si,
    &pi
);
```

**Gotcha**: If you want the new process on a different desktop/window station, set `si.lpDesktop` and make sure the token has access to that desktop. Otherwise you get `ERROR_ACCESS_DENIED`.

**Gotcha**: `CreateProcessAsUserA` doesn't load the user's profile by default. Call `LoadUserProfile` first if you need `HKCU`.

---

## LogonUserA

```c
HANDLE hToken;
BOOL ok = LogonUserA(
    "username",         // Username
    "DOMAIN",           // Domain (NULL or "." for local)
    "password",         // Password
    LOGON32_LOGON_INTERACTIVE,  // Logon type
    LOGON32_PROVIDER_DEFAULT,   // Logon provider
    &hToken
);
```

### Logon Types

| Type | Value | Use |
|---|---|---|
| `LOGON32_LOGON_INTERACTIVE` | 2 | Local interactive logon. Creates full token with profile. |
| `LOGON32_LOGON_NETWORK` | 3 | Network logon. Non-interactive, no profile. Used for SMB/HTTP auth. |
| `LOGON32_LOGON_BATCH` | 4 | Batch logon (scheduled tasks). |
| `LOGON32_LOGON_SERVICE` | 5 | Service logon. |
| `LOGON32_LOGON_NETWORK_CLEARTEXT` | 8 | Like NETWORK but caches creds for outbound network connections. |
| `LOGON32_LOGON_NEW_CREDENTIALS` | 9 | Clones current token, uses supplied creds for outbound network only. Local access still as original user. The `runas /netonly` equivalent. |

### Logon Providers

| Provider | Value |
|---|---|
| `LOGON32_PROVIDER_DEFAULT` | 0 |
| `LOGON32_PROVIDER_WINNT35` | 1 |
| `LOGON32_PROVIDER_WINNT40` | 2 |
| `LOGON32_PROVIDER_WINNT50` | 3 |
| `LOGON32_PROVIDER_VIRTUAL` | 4 |

**Gotcha**: `LOGON32_LOGON_NEW_CREDENTIALS` always succeeds even with wrong credentials — it doesn't validate them. Creds are only checked when used for network access.

**Gotcha**: `LogonUserA` requires `SeTcbPrivilege` for certain logon types (SERVICE, BATCH) unless the caller is SYSTEM. For INTERACTIVE and NETWORK, any user can call it with valid credentials.

---

## SID Manipulation

### Convert SID to/from string

```c
#include <sddl.h>  // for ConvertSidToStringSidA, ConvertStringSidToSidA

// SID -> String
LPSTR szSid = NULL;
ConvertSidToStringSidA(pSid, &szSid);
printf("%s\n", szSid);  // e.g., "S-1-5-18"
LocalFree(szSid);

// String -> SID
PSID pSid = NULL;
ConvertStringSidToSidA("S-1-5-18", &pSid);
// use pSid...
LocalFree(pSid);
```

### Well-Known SIDs

| SID String | Name | Notes |
|---|---|---|
| `S-1-0-0` | Nobody / Null SID | |
| `S-1-1-0` | Everyone | |
| `S-1-5-7` | ANONYMOUS LOGON | |
| `S-1-5-11` | Authenticated Users | |
| `S-1-5-18` | LOCAL SYSTEM | The SYSTEM account |
| `S-1-5-19` | LOCAL SERVICE | |
| `S-1-5-20` | NETWORK SERVICE | |
| `S-1-5-32-544` | BUILTIN\Administrators | |
| `S-1-5-32-545` | BUILTIN\Users | |
| `S-1-5-32-551` | BUILTIN\Backup Operators | |
| `S-1-5-114` | NT AUTHORITY\Local account and member of Administrators group | |
| `S-1-15-2-1` | ALL APPLICATION PACKAGES | UWP/AppContainer |
| `S-1-16-0` | Untrusted Mandatory Level | |
| `S-1-16-4096` | Low Mandatory Level | |
| `S-1-16-8192` | Medium Mandatory Level | |
| `S-1-16-8448` | Medium Plus Mandatory Level | |
| `S-1-16-12288` | High Mandatory Level | |
| `S-1-16-16384` | System Mandatory Level | |
| `S-1-16-20480` | Protected Process Mandatory Level | |

### CreateWellKnownSid

```c
BYTE sidBuf[SECURITY_MAX_SID_SIZE];
DWORD sidSize = sizeof(sidBuf);
CreateWellKnownSid(WinLocalSystemSid, NULL, sidBuf, &sidSize);
// WinBuiltinAdministratorsSid, WinWorldSid (Everyone), etc.
```

### EqualSid

```c
if (EqualSid(pSid1, pSid2)) {
    // Same SID
}
```

### Building a SID manually

```c
SID_IDENTIFIER_AUTHORITY ntAuth = SECURITY_NT_AUTHORITY;  // {0,0,0,0,0,5}
PSID pSid = NULL;
AllocateAndInitializeSid(&ntAuth,
    2,                              // SubAuthorityCount
    SECURITY_BUILTIN_DOMAIN_RID,    // 32
    DOMAIN_ALIAS_RID_ADMINS,        // 544
    0, 0, 0, 0, 0, 0,              // Unused sub-authorities
    &pSid);
// pSid == S-1-5-32-544 (Administrators)
// ...
FreeSid(pSid);
```

---

## Integrity Levels

| Constant | Value (RID) | Meaning |
|---|---|---|
| `SECURITY_MANDATORY_UNTRUSTED_RID` | 0x0000 | Untrusted |
| `SECURITY_MANDATORY_LOW_RID` | 0x1000 (4096) | Low (IE Protected Mode, Chrome sandboxed tabs) |
| `SECURITY_MANDATORY_MEDIUM_RID` | 0x2000 (8192) | Medium (standard user processes) |
| `SECURITY_MANDATORY_MEDIUM_PLUS_RID` | 0x2100 (8448) | Medium+ (elevated IE) |
| `SECURITY_MANDATORY_HIGH_RID` | 0x3000 (12288) | High (elevated admin processes) |
| `SECURITY_MANDATORY_SYSTEM_RID` | 0x4000 (16384) | System (services, kernel) |
| `SECURITY_MANDATORY_PROTECTED_PROCESS_RID` | 0x5000 (20480) | Protected Process |

### Setting integrity level on a token

```c
// Lower a token's integrity level (e.g., create a low-integrity process)
SID_IDENTIFIER_AUTHORITY mandatoryAuth = SECURITY_MANDATORY_LABEL_AUTHORITY;
PSID pIntSid = NULL;
AllocateAndInitializeSid(&mandatoryAuth, 1, SECURITY_MANDATORY_LOW_RID,
    0, 0, 0, 0, 0, 0, 0, &pIntSid);

TOKEN_MANDATORY_LABEL tml = {0};
tml.Label.Attributes = SE_GROUP_INTEGRITY;
tml.Label.Sid = pIntSid;

SetTokenInformation(hToken, TokenIntegrityLevel, &tml, sizeof(tml) + GetLengthSid(pIntSid));
FreeSid(pIntSid);
```

**Gotcha**: You can lower integrity but never raise it above your own. A medium-integrity process can create low-integrity tokens but not high-integrity ones.

---

## Checking If Running As Admin

### Method 1: IsUserAnAdmin() (shell32)

```c
#include <shlobj.h>
// Simple but links shell32. Deprecated per MS docs but still works.
if (IsUserAnAdmin()) {
    printf("Admin\n");
}
```

### Method 2: CheckTokenMembership (recommended)

```c
BOOL is_elevated(void) {
    BOOL isAdmin = FALSE;
    PSID adminGroup = NULL;
    SID_IDENTIFIER_AUTHORITY ntAuth = SECURITY_NT_AUTHORITY;

    AllocateAndInitializeSid(&ntAuth, 2,
        SECURITY_BUILTIN_DOMAIN_RID, DOMAIN_ALIAS_RID_ADMINS,
        0, 0, 0, 0, 0, 0, &adminGroup);

    CheckTokenMembership(NULL, adminGroup, &isAdmin);
    FreeSid(adminGroup);
    return isAdmin;
}
```

### Method 3: Token elevation check

```c
BOOL is_token_elevated(void) {
    HANDLE hToken;
    TOKEN_ELEVATION elevation;
    DWORD dwSize;

    OpenProcessToken(GetCurrentProcess(), TOKEN_QUERY, &hToken);
    GetTokenInformation(hToken, TokenElevation, &elevation, sizeof(elevation), &dwSize);
    CloseHandle(hToken);

    return elevation.TokenIsElevated != 0;
}
```

**Gotcha**: Method 2 checks if the user IS an admin (even if running non-elevated). Method 3 checks if the process IS elevated. On a UAC-enabled system, an admin running non-elevated will return TRUE for method 2 but FALSE for method 3.

---

## Full Example: Enable SeDebugPrivilege and Open a Process

```c
#include <windows.h>
#include <stdio.h>

static BOOL enable_privilege(HANDLE hToken, LPCSTR priv) {
    TOKEN_PRIVILEGES tp;
    tp.PrivilegeCount = 1;
    tp.Privileges[0].Attributes = SE_PRIVILEGE_ENABLED;
    if (!LookupPrivilegeValueA(NULL, priv, &tp.Privileges[0].Luid))
        return FALSE;
    if (!AdjustTokenPrivileges(hToken, FALSE, &tp, sizeof(tp), NULL, NULL))
        return FALSE;
    return GetLastError() != ERROR_NOT_ALL_ASSIGNED;
}

int main(int argc, char *argv[]) {
    if (argc < 2) {
        fprintf(stderr, "Usage: %s <pid>\n", argv[0]);
        return 1;
    }

    DWORD pid = (DWORD)atoi(argv[1]);
    HANDLE hToken;

    if (!OpenProcessToken(GetCurrentProcess(),
            TOKEN_ADJUST_PRIVILEGES | TOKEN_QUERY, &hToken)) {
        fprintf(stderr, "OpenProcessToken: %lu\n", GetLastError());
        return 1;
    }

    if (!enable_privilege(hToken, "SeDebugPrivilege")) {
        fprintf(stderr, "Failed to enable SeDebugPrivilege: %lu\n", GetLastError());
        CloseHandle(hToken);
        return 1;
    }
    CloseHandle(hToken);

    HANDLE hProc = OpenProcess(PROCESS_ALL_ACCESS, FALSE, pid);
    if (!hProc) {
        fprintf(stderr, "OpenProcess(%lu): %lu\n", pid, GetLastError());
        return 1;
    }

    printf("Opened process %lu with full access\n", pid);

    // Example: read first 16 bytes at base address
    BYTE buf[16];
    SIZE_T bytesRead;
    if (ReadProcessMemory(hProc, (LPCVOID)0x00400000, buf, sizeof(buf), &bytesRead)) {
        printf("Read %zu bytes: ", bytesRead);
        for (SIZE_T i = 0; i < bytesRead; i++) printf("%02X ", buf[i]);
        printf("\n");
    }

    CloseHandle(hProc);
    return 0;
}
```

## Full Example: Duplicate Token and Spawn Process as SYSTEM

```c
#include <windows.h>
#include <tlhelp32.h>
#include <stdio.h>

static DWORD find_pid(const char *name) {
    HANDLE snap = CreateToolhelp32Snapshot(TH32CS_SNAPPROCESS, 0);
    PROCESSENTRY32 pe = { .dwSize = sizeof(pe) };
    DWORD pid = 0;
    if (Process32First(snap, &pe)) {
        do {
            if (_stricmp(pe.szExeFile, name) == 0) {
                pid = pe.th32ProcessID;
                break;
            }
        } while (Process32Next(snap, &pe));
    }
    CloseHandle(snap);
    return pid;
}

int main(void) {
    // Enable SeDebugPrivilege first (see above)

    DWORD pid = find_pid("winlogon.exe");
    if (!pid) { fprintf(stderr, "winlogon not found\n"); return 1; }

    HANDLE hProc = OpenProcess(PROCESS_QUERY_INFORMATION, FALSE, pid);
    if (!hProc) { fprintf(stderr, "OpenProcess: %lu\n", GetLastError()); return 1; }

    HANDLE hToken;
    OpenProcessToken(hProc, TOKEN_DUPLICATE | TOKEN_QUERY | TOKEN_IMPERSONATE | TOKEN_ASSIGN_PRIMARY, &hToken);
    CloseHandle(hProc);

    HANDLE hNewToken;
    DuplicateTokenEx(hToken, TOKEN_ALL_ACCESS, NULL,
        SecurityImpersonation, TokenPrimary, &hNewToken);
    CloseHandle(hToken);

    STARTUPINFOW si = { .cb = sizeof(si) };
    // si.lpDesktop = L"winsta0\\default";  // if targeting interactive desktop
    PROCESS_INFORMATION pi = {0};

    if (CreateProcessWithTokenW(hNewToken, LOGON_WITH_PROFILE,
            L"C:\\Windows\\System32\\cmd.exe", NULL,
            CREATE_NEW_CONSOLE, NULL, NULL, &si, &pi)) {
        printf("Spawned SYSTEM cmd.exe (PID %lu)\n", pi.dwProcessId);
        CloseHandle(pi.hThread);
        CloseHandle(pi.hProcess);
    } else {
        fprintf(stderr, "CreateProcessWithTokenW: %lu\n", GetLastError());
    }

    CloseHandle(hNewToken);
    return 0;
}
```
