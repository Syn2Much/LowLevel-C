# WinAPI Thread Management Reference

## CreateThread

```c
HANDLE CreateThread(
    LPSECURITY_ATTRIBUTES   lpThreadAttributes, // NULL = non-inheritable handle
    SIZE_T                  dwStackSize,         // 0 = default (1 MB)
    LPTHREAD_START_ROUTINE  lpStartAddress,      // Thread function
    LPVOID                  lpParameter,         // Argument to thread function
    DWORD                   dwCreationFlags,     // 0, CREATE_SUSPENDED, or STACK_SIZE_PARAM_IS_A_RESERVATION
    LPDWORD                 lpThreadId           // Out: thread ID (can be NULL)
);
```

### Thread Function Signature

```c
typedef DWORD (WINAPI *LPTHREAD_START_ROUTINE)(LPVOID lpParameter);

DWORD WINAPI my_thread(LPVOID param) {
    int *value = (int *)param;
    printf("Thread received: %d\n", *value);
    return 0; // Exit code
}
```

### Basic Usage

```c
int arg = 42;
DWORD tid;
HANDLE hThread = CreateThread(NULL, 0, my_thread, &arg, 0, &tid);

if (!hThread) {
    printf("CreateThread failed: %lu\n", GetLastError());
    return 1;
}

WaitForSingleObject(hThread, INFINITE);

DWORD exit_code;
GetExitCodeThread(hThread, &exit_code);
printf("Thread exited with: %lu\n", exit_code);

CloseHandle(hThread);
```

### Creation Flags

| Flag | Value | Description |
|------|-------|-------------|
| `0` | | Thread starts immediately |
| `CREATE_SUSPENDED` | `0x00000004` | Thread starts suspended, call `ResumeThread` to start |
| `STACK_SIZE_PARAM_IS_A_RESERVATION` | `0x00010000` | `dwStackSize` is the reserve size, not commit size |

### Stack Size

- Default: 1 MB reserved, one page committed, with guard pages for auto-growth.
- `dwStackSize` with no flags: sets the initial **commit** size (reservation stays at default or PE header value).
- `dwStackSize` with `STACK_SIZE_PARAM_IS_A_RESERVATION`: sets the **reservation** size.

```c
// 4 MB stack
HANDLE h = CreateThread(NULL, 4 * 1024 * 1024, func, NULL,
                        STACK_SIZE_PARAM_IS_A_RESERVATION, NULL);
```

**Gotcha**: `CreateThread` bypasses CRT initialization (TLS callbacks, per-thread CRT state). If your thread uses CRT functions (`strtok`, `errno`, `strerror`, etc.), use `_beginthreadex` instead:

```c
#include <process.h>

unsigned __stdcall my_thread(void *param) {
    // Safe to use CRT functions
    return 0;
}

HANDLE h = (HANDLE)_beginthreadex(NULL, 0, my_thread, NULL, 0, NULL);
```

---

## CreateRemoteThread

Create a thread in another process.

```c
HANDLE CreateRemoteThread(
    HANDLE                 hProcess,
    LPSECURITY_ATTRIBUTES  lpThreadAttributes,
    SIZE_T                 dwStackSize,
    LPTHREAD_START_ROUTINE lpStartAddress,    // Address in the REMOTE process
    LPVOID                 lpParameter,       // Argument (in the REMOTE process)
    DWORD                  dwCreationFlags,
    LPDWORD                lpThreadId
);
```

Required access on hProcess: `PROCESS_CREATE_THREAD | PROCESS_QUERY_INFORMATION | PROCESS_VM_OPERATION | PROCESS_VM_WRITE | PROCESS_VM_READ`.

```c
// Classic: call a function in the remote process
HANDLE h = OpenProcess(PROCESS_ALL_ACCESS, FALSE, pid);

// The function address must be valid in the remote process
// Kernel32.dll is loaded at the same base in all processes (per boot)
LPTHREAD_START_ROUTINE func =
    (LPTHREAD_START_ROUTINE)GetProcAddress(
        GetModuleHandleA("kernel32.dll"), "LoadLibraryA");

// Parameter must also be in the remote process's address space
// (use VirtualAllocEx + WriteProcessMemory to place it there)

HANDLE hThread = CreateRemoteThread(h, NULL, 0, func, remote_arg, 0, NULL);
WaitForSingleObject(hThread, INFINITE);
CloseHandle(hThread);
CloseHandle(h);
```

### CreateRemoteThreadEx

Extended version with attribute list support (same as `STARTUPINFOEX` concept).

```c
HANDLE CreateRemoteThreadEx(
    HANDLE                       hProcess,
    LPSECURITY_ATTRIBUTES        lpThreadAttributes,
    SIZE_T                       dwStackSize,
    LPTHREAD_START_ROUTINE       lpStartAddress,
    LPVOID                       lpParameter,
    DWORD                        dwCreationFlags,
    LPPROC_THREAD_ATTRIBUTE_LIST lpAttributeList, // Can specify CPU group affinity, etc.
    LPDWORD                      lpThreadId
);
```

---

## NtCreateThreadEx (ntdll)

Lower-level thread creation. Bypasses some user-mode hooks. More control over thread creation flags.

```c
typedef NTSTATUS (NTAPI *pNtCreateThreadEx)(
    PHANDLE     ThreadHandle,
    ACCESS_MASK DesiredAccess,
    PVOID       ObjectAttributes,    // NULL
    HANDLE      ProcessHandle,
    PVOID       StartRoutine,        // Thread function address
    PVOID       Argument,            // Parameter
    ULONG       CreateFlags,         // See below
    SIZE_T      ZeroBits,
    SIZE_T      StackSize,
    SIZE_T      MaximumStackSize,
    PVOID       AttributeList        // PS_ATTRIBUTE_LIST (NULL usually)
);
```

### NtCreateThreadEx Flags

| Flag | Value | Description |
|------|-------|-------------|
| `THREAD_CREATE_FLAGS_CREATE_SUSPENDED` | `0x00000001` | Start suspended |
| `THREAD_CREATE_FLAGS_SKIP_THREAD_ATTACH` | `0x00000002` | Skip DLL_THREAD_ATTACH notifications |
| `THREAD_CREATE_FLAGS_HIDE_FROM_DEBUGGER` | `0x00000004` | Thread hidden from debugger |
| `THREAD_CREATE_FLAGS_LOADER_WORKER` | `0x00000010` | Loader worker thread |
| `THREAD_CREATE_FLAGS_SKIP_LOADER_INIT` | `0x00000020` | Skip loader initialization |
| `THREAD_CREATE_FLAGS_BYPASS_PROCESS_FREEZE` | `0x00000040` | Bypass process freeze |

```c
pNtCreateThreadEx NtCreateThreadEx =
    (pNtCreateThreadEx)GetProcAddress(
        GetModuleHandleA("ntdll.dll"), "NtCreateThreadEx");

HANDLE hThread = NULL;
NTSTATUS status = NtCreateThreadEx(
    &hThread,
    THREAD_ALL_ACCESS,
    NULL,
    hProcess,            // Target process
    start_address,       // Function address in target
    argument,            // Parameter in target
    0x00000004,          // HIDE_FROM_DEBUGGER
    0,
    0,
    0,
    NULL
);

if (status != 0) {
    printf("NtCreateThreadEx failed: 0x%08lx\n", status);
}
```

**Gotcha**: `THREAD_CREATE_FLAGS_SKIP_THREAD_ATTACH` is powerful — DLLs with hooks in `DllMain(DLL_THREAD_ATTACH)` won't see this thread being created. Useful for stealth, but can cause issues if the target process depends on TLS initialization in DllMain.

---

## Thread Context

### CONTEXT Structure (x64)

```c
typedef struct _CONTEXT {
    DWORD64 P1Home, P2Home, P3Home, P4Home, P5Home, P6Home;
    DWORD   ContextFlags;    // Which register groups to get/set
    DWORD   MxCsr;
    WORD    SegCs, SegDs, SegEs, SegFs, SegGs, SegSs;
    DWORD   EFlags;

    // Debug registers
    DWORD64 Dr0, Dr1, Dr2, Dr3, Dr6, Dr7;

    // Integer registers
    DWORD64 Rax, Rcx, Rdx, Rbx, Rsp, Rbp, Rsi, Rdi;
    DWORD64 R8, R9, R10, R11, R12, R13, R14, R15;
    DWORD64 Rip;             // Instruction pointer

    // Floating point / SSE
    M128A   Xmm0 through Xmm15;
    // ... (XMM, legacy FP, vector registers)
} CONTEXT;
```

### ContextFlags Values

| Flag | Description |
|------|-------------|
| `CONTEXT_CONTROL` | Rsp, Rip, SegCs, SegSs, EFlags |
| `CONTEXT_INTEGER` | Rax, Rcx, Rdx, Rbx, Rsi, Rdi, Rbp, R8-R15 |
| `CONTEXT_SEGMENTS` | SegDs, SegEs, SegFs, SegGs |
| `CONTEXT_FLOATING_POINT` | x87 FP state |
| `CONTEXT_DEBUG_REGISTERS` | Dr0-Dr3, Dr6, Dr7 |
| `CONTEXT_XSTATE` | AVX (YMM) registers |
| `CONTEXT_FULL` | `CONTEXT_CONTROL \| CONTEXT_INTEGER \| CONTEXT_FLOATING_POINT` |
| `CONTEXT_ALL` | Everything |

### GetThreadContext / SetThreadContext

**The thread MUST be suspended** before calling these. Results are undefined on a running thread.

```c
HANDLE hThread = OpenThread(
    THREAD_GET_CONTEXT | THREAD_SET_CONTEXT | THREAD_SUSPEND_RESUME,
    FALSE, tid);

SuspendThread(hThread);

CONTEXT ctx = {0};
ctx.ContextFlags = CONTEXT_FULL;
GetThreadContext(hThread, &ctx);

printf("RIP: 0x%llx\n", ctx.Rip);
printf("RSP: 0x%llx\n", ctx.Rsp);
printf("RAX: 0x%llx\n", ctx.Rax);

// Hijack execution — point RIP somewhere else
ctx.Rip = (DWORD64)shellcode_addr;
ctx.ContextFlags = CONTEXT_CONTROL;
SetThreadContext(hThread, &ctx);

ResumeThread(hThread);
CloseHandle(hThread);
```

### Hardware Breakpoints via Debug Registers

```c
CONTEXT ctx = {0};
ctx.ContextFlags = CONTEXT_DEBUG_REGISTERS;
GetThreadContext(hThread, &ctx);

// Set hardware breakpoint on execution at target_addr
ctx.Dr0 = (DWORD64)target_addr;
ctx.Dr7 = (ctx.Dr7 & ~0x000F0003ULL) | 0x00000001ULL;
// Dr7 bits:
//   Bit 0: Local enable for Dr0
//   Bits 16-17: Condition for Dr0 (00=execute, 01=write, 11=read/write)
//   Bits 18-19: Length for Dr0 (00=1 byte for execute)

SetThreadContext(hThread, &ctx);
```

Dr7 encoding per breakpoint slot:

| DR slot | Enable bit (local) | Condition bits | Length bits |
|---------|-------------------|----------------|-------------|
| Dr0 | Bit 0 | Bits 16-17 | Bits 18-19 |
| Dr1 | Bit 2 | Bits 20-21 | Bits 22-23 |
| Dr2 | Bit 4 | Bits 24-25 | Bits 26-27 |
| Dr3 | Bit 6 | Bits 28-29 | Bits 30-31 |

Condition values: `00` = execute, `01` = data write, `10` = I/O (not commonly used), `11` = data read/write.

Length values: `00` = 1 byte, `01` = 2 bytes, `10` = 8 bytes (x64), `11` = 4 bytes.

---

## SuspendThread / ResumeThread

```c
DWORD SuspendThread(HANDLE hThread);  // Returns previous suspend count
DWORD ResumeThread(HANDLE hThread);   // Returns previous suspend count
```

Suspend count stacks — if you call `SuspendThread` 3 times, you need 3 `ResumeThread` calls. Returns `(DWORD)-1` on failure.

```c
HANDLE h = OpenThread(THREAD_SUSPEND_RESUME, FALSE, tid);

DWORD prev = SuspendThread(h); // prev = 0 if thread was running
printf("Previous suspend count: %lu\n", prev);

// Do work while thread is frozen (get context, patch memory, etc.)

ResumeThread(h); // Decrements count; thread runs when count hits 0
CloseHandle(h);
```

### NtSuspendProcess / NtResumeProcess

Suspend/resume ALL threads in a process atomically:

```c
typedef NTSTATUS (NTAPI *pNtSuspendProcess)(HANDLE ProcessHandle);
typedef NTSTATUS (NTAPI *pNtResumeProcess)(HANDLE ProcessHandle);

pNtSuspendProcess NtSuspendProcess =
    (pNtSuspendProcess)GetProcAddress(GetModuleHandleA("ntdll.dll"), "NtSuspendProcess");

HANDLE h = OpenProcess(PROCESS_SUSPEND_RESUME, FALSE, pid);
NtSuspendProcess(h);
// ... inspect ...
pNtResumeProcess NtResumeProcess =
    (pNtResumeProcess)GetProcAddress(GetModuleHandleA("ntdll.dll"), "NtResumeProcess");
NtResumeProcess(h);
CloseHandle(h);
```

---

## Thread Priorities

### SetThreadPriority / GetThreadPriority

```c
BOOL SetThreadPriority(HANDLE hThread, int nPriority);
int  GetThreadPriority(HANDLE hThread); // Returns THREAD_PRIORITY_ERROR_RETURN on failure
```

### Priority Levels

| Constant | Value | Description |
|----------|-------|-------------|
| `THREAD_PRIORITY_IDLE` | `-15` | Lowest (runs only when system idle) |
| `THREAD_PRIORITY_LOWEST` | `-2` | Two below normal |
| `THREAD_PRIORITY_BELOW_NORMAL` | `-1` | One below normal |
| `THREAD_PRIORITY_NORMAL` | `0` | Default |
| `THREAD_PRIORITY_ABOVE_NORMAL` | `1` | One above normal |
| `THREAD_PRIORITY_HIGHEST` | `2` | Two above normal |
| `THREAD_PRIORITY_TIME_CRITICAL` | `15` | Highest (real-time class behavior) |
| `THREAD_MODE_BACKGROUND_BEGIN` | `0x00010000` | Lower I/O and scheduling priority |
| `THREAD_MODE_BACKGROUND_END` | `0x00020000` | End background mode |

Effective priority = process priority class + thread priority delta, clamped to 1-31.

```c
SetThreadPriority(GetCurrentThread(), THREAD_PRIORITY_ABOVE_NORMAL);

// Background mode (lower I/O and CPU priority)
SetThreadPriority(GetCurrentThread(), THREAD_MODE_BACKGROUND_BEGIN);
// ... do background work ...
SetThreadPriority(GetCurrentThread(), THREAD_MODE_BACKGROUND_END);
```

---

## Thread-Local Storage (TLS)

Per-thread storage slots. Each thread gets its own value for the same index.

```c
DWORD TlsAlloc(void);                               // Allocate a TLS index
BOOL  TlsSetValue(DWORD dwTlsIndex, LPVOID lpValue); // Set value for current thread
LPVOID TlsGetValue(DWORD dwTlsIndex);                // Get value for current thread
BOOL  TlsFree(DWORD dwTlsIndex);                     // Free the TLS index
```

### Usage

```c
static DWORD g_tls_index;

void init_tls(void) {
    g_tls_index = TlsAlloc();
    if (g_tls_index == TLS_OUT_OF_INDEXES) {
        // All 1088 slots used (64 static + 1024 dynamic)
        printf("TlsAlloc failed\n");
        return;
    }
}

DWORD WINAPI worker(LPVOID param) {
    // Each thread has its own per_thread_data pointer
    struct thread_data *td = HeapAlloc(GetProcessHeap(), HEAP_ZERO_MEMORY, sizeof(*td));
    TlsSetValue(g_tls_index, td);

    // Later, in any function called from this thread:
    struct thread_data *my_data = (struct thread_data *)TlsGetValue(g_tls_index);

    // Cleanup before thread exits
    HeapFree(GetProcessHeap(), 0, TlsGetValue(g_tls_index));
    return 0;
}

void cleanup_tls(void) {
    TlsFree(g_tls_index);
}
```

**Gotcha**: `TlsGetValue` sets `GetLastError()` to `ERROR_SUCCESS` when the stored value is 0/NULL and the call succeeds. Check `GetLastError()`, not the return value, to detect errors:

```c
SetLastError(ERROR_SUCCESS);
LPVOID val = TlsGetValue(idx);
if (!val && GetLastError() != ERROR_SUCCESS) {
    // Actual error
}
```

### Static TLS (__declspec(thread))

```c
__declspec(thread) int per_thread_counter = 0;

// Each thread sees its own 'per_thread_counter'
// Limitation: doesn't work reliably in DLLs loaded with LoadLibrary on older Windows (pre-Vista)
```

---

## Thread Pool API

Modern thread pool for efficient work dispatch. Manages threads automatically.

### Basic Work Items

```c
VOID CALLBACK work_callback(
    PTP_CALLBACK_INSTANCE Instance,
    PVOID                 Context,
    PTP_WORK              Work
) {
    int *value = (int *)Context;
    printf("Work item: %d (thread %lu)\n", *value, GetCurrentThreadId());
}

int main(void) {
    int values[10];

    for (int i = 0; i < 10; i++) {
        values[i] = i;
        PTP_WORK work = CreateThreadpoolWork(work_callback, &values[i], NULL);
        SubmitThreadpoolWork(work);
    }

    // Wait for all work to complete
    // (You'd need to track the PTP_WORK handles to wait properly)
    Sleep(1000); // Lazy wait — use a cleanup group in production

    return 0;
}
```

### Cleanup Group (Proper Lifecycle)

```c
PTP_POOL pool = CreateThreadpool(NULL);
SetThreadpoolThreadMinimum(pool, 2);
SetThreadpoolThreadMaximum(pool, 8);

TP_CALLBACK_ENVIRON env;
InitializeThreadpoolEnvironment(&env);
SetThreadpoolCallbackPool(&env, pool);

PTP_CLEANUP_GROUP cleanup = CreateThreadpoolCleanupGroup();
SetThreadpoolCallbackCleanupGroup(&env, cleanup, NULL);

// Submit work
for (int i = 0; i < 100; i++) {
    PTP_WORK work = CreateThreadpoolWork(work_callback, &data[i], &env);
    SubmitThreadpoolWork(work);
}

// Wait for everything and clean up
CloseThreadpoolCleanupGroupMembers(cleanup, FALSE, NULL);
// FALSE = wait for pending callbacks; TRUE = cancel them

CloseThreadpoolCleanupGroup(cleanup);
DestroyThreadpoolEnvironment(&env);
CloseThreadpool(pool);
```

### Timer Callbacks

```c
VOID CALLBACK timer_callback(
    PTP_CALLBACK_INSTANCE Instance,
    PVOID Context,
    PTP_TIMER Timer
) {
    printf("Timer fired: %lu\n", GetCurrentThreadId());
}

PTP_TIMER timer = CreateThreadpoolTimer(timer_callback, NULL, NULL);

FILETIME ft;
ULARGE_INTEGER due;
due.QuadPart = -(10000000LL * 2); // 2 seconds from now (negative = relative)
ft.dwLowDateTime = due.LowPart;
ft.dwHighDateTime = due.HighPart;

SetThreadpoolTimer(timer, &ft,
    1000,  // Period in ms (0 = one-shot)
    500    // Window in ms (jitter tolerance for coalescing)
);

// Cancel
SetThreadpoolTimer(timer, NULL, 0, 0);
WaitForThreadpoolTimerCallbacks(timer, TRUE); // TRUE = cancel pending
CloseThreadpoolTimer(timer);
```

### Wait Callbacks (Wait on a Kernel Object)

```c
VOID CALLBACK wait_callback(
    PTP_CALLBACK_INSTANCE Instance,
    PVOID Context,
    PTP_WAIT Wait,
    TP_WAIT_RESULT WaitResult
) {
    if (WaitResult == WAIT_OBJECT_0) {
        printf("Object signaled\n");
    } else if (WaitResult == WAIT_TIMEOUT) {
        printf("Wait timed out\n");
    }
}

HANDLE hEvent = CreateEventA(NULL, FALSE, FALSE, NULL);
PTP_WAIT wait = CreateThreadpoolWait(wait_callback, NULL, NULL);
SetThreadpoolWait(wait, hEvent, NULL); // NULL timeout = infinite

// Later: SetEvent(hEvent) triggers the callback
```

---

## QueueUserAPC / NtQueueApcThread

Asynchronous Procedure Calls. Queue a function to run in the context of a specific thread.

### QueueUserAPC

```c
DWORD QueueUserAPC(
    PAPCFUNC  pfnAPC,     // Function to call
    HANDLE    hThread,     // Target thread
    ULONG_PTR dwData      // Parameter
);
```

The APC runs when the target thread enters an **alertable wait** state (`SleepEx`, `WaitForSingleObjectEx`, `SignalObjectAndWait`, `MsgWaitForMultipleObjectsEx` — all with `bAlertable = TRUE`).

```c
VOID CALLBACK my_apc(ULONG_PTR param) {
    printf("APC called with: %llu\n", (unsigned long long)param);
}

// Target thread must be in an alertable wait
QueueUserAPC(my_apc, hTargetThread, 0x1234);
```

### APC Injection (Remote Process)

```c
// 1. Allocate + write shellcode to remote process
// 2. Find a thread in an alertable wait (or queue to all threads and hope)
// 3. Queue APC

HANDLE hThread = OpenThread(THREAD_SET_CONTEXT, FALSE, remote_tid);
QueueUserAPC((PAPCFUNC)remote_shellcode_addr, hThread, 0);
CloseHandle(hThread);
```

**Gotcha**: The APC only fires when the thread enters an alertable wait. If the thread never does, the APC never runs. Spray all threads to increase chances:

```c
// Enumerate all threads of the target process, queue APC to each
HANDLE snap = CreateToolhelp32Snapshot(TH32CS_SNAPTHREAD, 0);
THREADENTRY32 te = { .dwSize = sizeof(te) };

if (Thread32First(snap, &te)) {
    do {
        if (te.th32OwnerProcessID == target_pid) {
            HANDLE h = OpenThread(THREAD_SET_CONTEXT, FALSE, te.th32ThreadID);
            if (h) {
                QueueUserAPC((PAPCFUNC)remote_addr, h, 0);
                CloseHandle(h);
            }
        }
    } while (Thread32Next(snap, &te));
}
CloseHandle(snap);
```

### NtQueueApcThread

```c
typedef NTSTATUS (NTAPI *pNtQueueApcThread)(
    HANDLE          ThreadHandle,
    PIO_APC_ROUTINE ApcRoutine,
    PVOID           ApcRoutineContext, // arg1
    PIO_STATUS_BLOCK ApcStatusBlock,   // arg2
    ULONG           ApcReserved        // arg3
);
```

### NtQueueApcThreadEx (Early Bird Injection)

Queue APC to a thread that hasn't started yet (created suspended). The APC runs before the thread's start address.

```c
typedef NTSTATUS (NTAPI *pNtQueueApcThreadEx)(
    HANDLE          ThreadHandle,
    HANDLE          UserApcReserveHandle, // NULL or special handle
    PIO_APC_ROUTINE ApcRoutine,
    PVOID           Arg1,
    PVOID           Arg2,
    PVOID           Arg3
);
```

Early Bird pattern:
1. `CreateProcess` with `CREATE_SUSPENDED`
2. `VirtualAllocEx` + `WriteProcessMemory` to place payload
3. `QueueUserAPC` targeting the suspended primary thread
4. `ResumeThread` — APC fires before the entry point

```c
STARTUPINFOA si = { sizeof(si) };
PROCESS_INFORMATION pi = {0};
char cmd[] = "svchost.exe";

CreateProcessA(NULL, cmd, NULL, NULL, FALSE, CREATE_SUSPENDED, NULL, NULL, &si, &pi);

void *remote = VirtualAllocEx(pi.hProcess, NULL, sc_len,
                              MEM_COMMIT | MEM_RESERVE, PAGE_EXECUTE_READWRITE);
WriteProcessMemory(pi.hProcess, remote, shellcode, sc_len, NULL);

QueueUserAPC((PAPCFUNC)remote, pi.hThread, 0);
ResumeThread(pi.hThread);
```

---

## WaitForSingleObject / WaitForMultipleObjects

### WaitForSingleObject

```c
DWORD WaitForSingleObject(
    HANDLE hHandle,        // Any waitable object (thread, process, mutex, event, semaphore, etc.)
    DWORD  dwMilliseconds  // Timeout (INFINITE = wait forever)
);
```

### WaitForMultipleObjects

```c
DWORD WaitForMultipleObjects(
    DWORD  nCount,          // Number of handles (max 64 = MAXIMUM_WAIT_OBJECTS)
    const HANDLE *lpHandles,
    BOOL   bWaitAll,        // TRUE = wait for all; FALSE = wait for any
    DWORD  dwMilliseconds
);
```

### Return Values

| Return | Meaning |
|--------|---------|
| `WAIT_OBJECT_0` | Object signaled (for WaitForMultiple: `WAIT_OBJECT_0 + index`) |
| `WAIT_ABANDONED` | Mutex was abandoned (owning thread died). You now own it. |
| `WAIT_ABANDONED_0 + n` | Specific abandoned mutex in array |
| `WAIT_TIMEOUT` | Timeout elapsed |
| `WAIT_FAILED` | Error — call `GetLastError()` |
| `WAIT_IO_COMPLETION` | APC was queued (only from `WaitForSingleObjectEx` with alertable=TRUE) |

### Alertable Waits

```c
// Alertable wait — allows APCs to fire
DWORD result = WaitForSingleObjectEx(hEvent, INFINITE, TRUE);

if (result == WAIT_IO_COMPLETION) {
    printf("An APC was dispatched\n");
}
```

### Waiting for Multiple Threads

```c
#define NUM_THREADS 4
HANDLE threads[NUM_THREADS];

for (int i = 0; i < NUM_THREADS; i++) {
    threads[i] = CreateThread(NULL, 0, worker, &args[i], 0, NULL);
}

// Wait for all to complete
DWORD result = WaitForMultipleObjects(NUM_THREADS, threads, TRUE, 30000);

if (result == WAIT_TIMEOUT) {
    printf("Some threads didn't finish in 30 seconds\n");
} else if (result >= WAIT_OBJECT_0 && result < WAIT_OBJECT_0 + NUM_THREADS) {
    printf("All threads completed\n");
}

for (int i = 0; i < NUM_THREADS; i++) {
    CloseHandle(threads[i]);
}

// Wait for ANY one
result = WaitForMultipleObjects(NUM_THREADS, threads, FALSE, INFINITE);
DWORD index = result - WAIT_OBJECT_0;
printf("Thread %lu finished first\n", index);
```

**Gotcha**: `MAXIMUM_WAIT_OBJECTS` is 64. For more, use a thread pool, completion port, or chain waits with `WaitForMultipleObjects` in batches using `RegisterWaitForSingleObject`.

---

## Thread Affinity

### SetThreadAffinityMask

Restrict a thread to specific CPUs.

```c
DWORD_PTR SetThreadAffinityMask(
    HANDLE    hThread,
    DWORD_PTR dwThreadAffinityMask  // Bitmask of allowed CPUs
);
// Returns previous affinity mask, or 0 on failure
```

```c
// Pin thread to CPU 0
SetThreadAffinityMask(GetCurrentThread(), 1);

// Pin to CPUs 0 and 1
SetThreadAffinityMask(GetCurrentThread(), 0x3);

// Pin to CPU 3
SetThreadAffinityMask(GetCurrentThread(), 1 << 3);
```

### SetThreadIdealProcessor

Suggest (not force) a preferred CPU:

```c
SetThreadIdealProcessor(GetCurrentThread(), 2); // Prefer CPU 2
```

### Processor Groups (>64 CPUs)

For systems with more than 64 logical processors:

```c
GROUP_AFFINITY affinity = {0};
affinity.Group = 1;     // Processor group
affinity.Mask = 0xFF;   // CPUs 0-7 within that group

SetThreadGroupAffinity(GetCurrentThread(), &affinity, NULL);
```

---

## Thread Identification

```c
DWORD GetCurrentThreadId(void);         // Current thread's TID
DWORD GetThreadId(HANDLE hThread);      // TID from handle
HANDLE GetCurrentThread(void);          // Pseudo-handle (-2), always refers to current thread
HANDLE OpenThread(DWORD dwDesiredAccess, BOOL bInheritHandle, DWORD dwThreadId);
```

**Gotcha**: `GetCurrentThread()` returns a pseudo-handle that is only valid in the calling thread's context. To get a real handle (e.g., to pass to another thread), use `DuplicateHandle`:

```c
HANDLE real_handle;
DuplicateHandle(GetCurrentProcess(), GetCurrentThread(),
                GetCurrentProcess(), &real_handle, 0, FALSE, DUPLICATE_SAME_ACCESS);
// Now real_handle can be used from any thread. Don't forget to CloseHandle it.
```

### Thread Access Rights

| Right | Value | Used By |
|-------|-------|---------|
| `THREAD_TERMINATE` | `0x0001` | TerminateThread |
| `THREAD_SUSPEND_RESUME` | `0x0002` | SuspendThread, ResumeThread |
| `THREAD_GET_CONTEXT` | `0x0008` | GetThreadContext |
| `THREAD_SET_CONTEXT` | `0x0010` | SetThreadContext |
| `THREAD_SET_INFORMATION` | `0x0020` | SetThreadPriority |
| `THREAD_QUERY_INFORMATION` | `0x0040` | GetExitCodeThread |
| `THREAD_SET_THREAD_TOKEN` | `0x0080` | SetThreadToken |
| `THREAD_IMPERSONATE` | `0x0100` | Direct impersonation |
| `THREAD_DIRECT_IMPERSONATION` | `0x0200` | NtImpersonateThread |
| `THREAD_SET_LIMITED_INFORMATION` | `0x0400` | Limited info set |
| `THREAD_QUERY_LIMITED_INFORMATION` | `0x0800` | GetThreadId |
| `THREAD_ALL_ACCESS` | `0x001FFFFF` | Everything |
| `SYNCHRONIZE` | `0x00100000` | WaitForSingleObject |

---

## Fiber API

Fibers are cooperative (non-preemptive) threads. Manually scheduled. Useful for implementing coroutines or porting code that uses its own threading model.

### Core API

```c
LPVOID ConvertThreadToFiber(LPVOID lpParameter);       // Convert calling thread to a fiber
LPVOID ConvertThreadToFiberEx(LPVOID lpParameter, DWORD dwFlags); // FIBER_FLAG_FLOAT_SWITCH
BOOL   ConvertFiberToThread(void);                      // Revert back to a regular thread
LPVOID CreateFiber(SIZE_T dwStackSize, LPFIBER_START_ROUTINE lpStartAddress, LPVOID lpParameter);
LPVOID CreateFiberEx(SIZE_T dwStackCommitSize, SIZE_T dwStackReserveSize, DWORD dwFlags,
                     LPFIBER_START_ROUTINE lpStartAddress, LPVOID lpParameter);
void   SwitchToFiber(LPVOID lpFiber);                   // Yield to another fiber
void   DeleteFiber(LPVOID lpFiber);                      // Delete a fiber
LPVOID GetCurrentFiber(void);                            // Get current fiber address
LPVOID GetFiberData(void);                               // Get current fiber's parameter
BOOL   IsThreadAFiber(void);                             // Check if current thread is a fiber
```

### Fiber Function Signature

```c
typedef VOID (WINAPI *LPFIBER_START_ROUTINE)(LPVOID lpFiberParameter);

VOID WINAPI fiber_func(LPVOID param) {
    printf("Fiber running with param: %p\n", param);

    // Switch back to the main fiber
    SwitchToFiber(main_fiber);

    // Execution continues here when someone switches back to this fiber
    printf("Fiber resumed\n");
    SwitchToFiber(main_fiber);
}
```

### Full Example — Simple Fiber Scheduling

```c
#include <windows.h>
#include <stdio.h>

LPVOID main_fiber;
LPVOID worker_fibers[3];
int fiber_done[3] = {0};

VOID WINAPI fiber_worker(LPVOID param) {
    int id = (int)(ULONG_PTR)param;

    for (int i = 0; i < 3; i++) {
        printf("Fiber %d: iteration %d\n", id, i);
        SwitchToFiber(main_fiber); // Yield
    }

    fiber_done[id] = 1;
    SwitchToFiber(main_fiber);
}

int main(void) {
    main_fiber = ConvertThreadToFiber(NULL);
    if (!main_fiber) {
        printf("ConvertThreadToFiber failed: %lu\n", GetLastError());
        return 1;
    }

    for (int i = 0; i < 3; i++) {
        worker_fibers[i] = CreateFiber(0, fiber_worker, (LPVOID)(ULONG_PTR)i);
    }

    // Round-robin schedule
    int all_done = 0;
    while (!all_done) {
        all_done = 1;
        for (int i = 0; i < 3; i++) {
            if (!fiber_done[i]) {
                all_done = 0;
                SwitchToFiber(worker_fibers[i]);
            }
        }
    }

    for (int i = 0; i < 3; i++) {
        DeleteFiber(worker_fibers[i]);
    }

    ConvertFiberToThread();
    return 0;
}
```

### Fiber Gotchas

- **A fiber that returns from its function causes the entire thread to exit.** Always `SwitchToFiber` back before the function ends, or call `ExitThread`.
- `SwitchToFiber` to a fiber that has already completed (returned) causes a crash.
- Only ONE fiber runs at a time per thread. Fibers are not parallelism — they're cooperative multitasking.
- Fiber-local storage: use `FlsAlloc`/`FlsSetValue`/`FlsGetValue`/`FlsFree` (fiber-safe version of TLS).
- `ConvertThreadToFiber` fails if the thread is already a fiber (`ERROR_ALREADY_FIBER`). Check with `IsThreadAFiber()`.
- Fibers can be used for shellcode execution — allocate a fiber pointing at shellcode, switch to it.

### Fiber for Shellcode Execution

```c
void *sc_mem = VirtualAlloc(NULL, sc_len, MEM_COMMIT | MEM_RESERVE, PAGE_EXECUTE_READWRITE);
memcpy(sc_mem, shellcode, sc_len);

LPVOID main_fiber = ConvertThreadToFiber(NULL);
LPVOID sc_fiber = CreateFiber(0, (LPFIBER_START_ROUTINE)sc_mem, NULL);
SwitchToFiber(sc_fiber);
// Returns here if shellcode calls SwitchToFiber(main_fiber)
```

---

## Thread Termination

### ExitThread

```c
void ExitThread(DWORD dwExitCode);
```

Cleanly exits the current thread. Runs DLL_THREAD_DETACH handlers. CRT `_endthreadex` calls this.

### TerminateThread

```c
BOOL TerminateThread(HANDLE hThread, DWORD dwExitCode);
```

**Avoid this.** No cleanup, no DLL notifications, no destructor calls. Stack is not freed. TLS destructors don't run. Owned mutexes are not released (become abandoned). Only use if the thread is stuck and you're about to terminate the whole process anyway.

### Thread Exit Code

```c
DWORD exit_code;
GetExitCodeThread(hThread, &exit_code);
// STILL_ACTIVE (259) if thread is still running
```
