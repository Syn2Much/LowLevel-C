# WinAPI Synchronization Primitives Reference

## Mutex

Kernel object. Cross-process capable. Owned by a thread — only the owning thread can release it.

### CreateMutexA

```c
HANDLE CreateMutexA(
    LPSECURITY_ATTRIBUTES lpMutexAttributes,  // NULL for default
    BOOL                  bInitialOwner,       // TRUE = calling thread owns it immediately
    LPCSTR                lpName               // NULL for anonymous, or a name for cross-process
);
```

Returns `NULL` on failure. If the named mutex already exists, returns a handle to it **and** `GetLastError()` returns `ERROR_ALREADY_EXISTS`. This is the standard single-instance check pattern:

```c
HANDLE h_mutex = CreateMutexA(NULL, TRUE, "Global\\MyUniqueMutexName");
if (h_mutex == NULL) {
    // CreateMutex failed entirely
    return 1;
}
if (GetLastError() == ERROR_ALREADY_EXISTS) {
    // Another instance is already running
    CloseHandle(h_mutex);
    return 0;
}
// We are the first instance. h_mutex is owned by us.
// ... do work ...
ReleaseMutex(h_mutex);
CloseHandle(h_mutex);
```

### OpenMutexA

```c
HANDLE OpenMutexA(
    DWORD  dwDesiredAccess,  // MUTEX_ALL_ACCESS, SYNCHRONIZE, etc.
    BOOL   bInheritHandle,   // Can child processes inherit this handle
    LPCSTR lpName            // Must match the name used in CreateMutexA
);
```

Returns `NULL` if the mutex doesn't exist. Use this when you want to attach to an existing mutex without creating one.

### Named Mutex Naming

| Prefix | Scope |
|--------|-------|
| (none) | Current session's `Local\` namespace |
| `Local\` | Explicit current-session scope |
| `Global\` | All sessions (across terminal services, RDP, etc.) |

`Global\` is critical for services or cross-session tooling. Without it, a mutex in session 0 (services) and session 1 (user desktop) are **different objects**.

```c
// Service-to-user-app synchronization
HANDLE h = CreateMutexA(NULL, FALSE, "Global\\MyServiceMutex");
```

### WaitForSingleObject (with Mutex)

```c
DWORD result = WaitForSingleObject(h_mutex, INFINITE);
switch (result) {
case WAIT_OBJECT_0:
    // We own the mutex now
    // ... critical work ...
    ReleaseMutex(h_mutex);
    break;
case WAIT_ABANDONED:
    // The previous owner terminated without releasing.
    // We now own it, but shared state may be corrupt.
    // You MUST still call ReleaseMutex.
    ReleaseMutex(h_mutex);
    break;
case WAIT_TIMEOUT:
    // Only if you didn't pass INFINITE
    break;
case WAIT_FAILED:
    // GetLastError() for details
    break;
}
```

**Gotcha**: `WAIT_ABANDONED` means you *do* own the mutex. You must release it. The data it was protecting is suspect — another process died while holding it. This is how you detect crashed peers in cross-process scenarios.

### ReleaseMutex

```c
BOOL ReleaseMutex(HANDLE hMutex);
```

Must be called from the thread that owns it. Calling from another thread fails with `ERROR_NOT_OWNER`.

Mutexes have a recursion count. If the same thread calls `WaitForSingleObject` N times, it must call `ReleaseMutex` N times. The mutex is only released to other threads when the count hits zero.

---

## Critical Section

User-mode only (no kernel transition until contention). Fastest primitive for single-process thread synchronization.

### Lifecycle

```c
CRITICAL_SECTION cs;

// Initialize — must be done before any thread uses it
InitializeCriticalSection(&cs);

// Use
EnterCriticalSection(&cs);      // blocks until acquired
// ... critical work ...
LeaveCriticalSection(&cs);

// Cleanup — no thread must be waiting on it
DeleteCriticalSection(&cs);
```

### TryEnterCriticalSection

```c
if (TryEnterCriticalSection(&cs)) {
    // Acquired — do work
    LeaveCriticalSection(&cs);
} else {
    // Already held by another thread — do something else
}
```

Non-blocking. Returns `TRUE` if acquired, `FALSE` if not. If the calling thread already owns it, it succeeds (recursive) and increments the lock count.

### InitializeCriticalSectionAndSpinCount

```c
InitializeCriticalSectionAndSpinCount(&cs, 4000);
```

On multiprocessor systems, threads spin in user mode before falling into a kernel wait. The spin count is how many times to loop before giving up and calling the kernel.

- **Default spin count**: 0 (go straight to kernel wait)
- **Heap manager uses**: 4000
- **Rule of thumb**: Set a spin count (2000–4000) when the critical section protects a very short operation and contention is expected. On single-processor systems the spin count is ignored (spinning is pointless — no other core to release the lock).

```c
// Returns FALSE only on pre-Vista if out of memory for the event object
if (!InitializeCriticalSectionAndSpinCount(&cs, 4000)) {
    // Handle error (very rare on modern Windows)
}
```

You can also change it later:

```c
SetCriticalSectionSpinCount(&cs, 8000);
```

### Gotchas

- **Cannot be shared cross-process.** It's a plain struct in your process's memory.
- **Recursive**: Same thread can enter multiple times. Must leave the same number of times.
- **DeleteCriticalSection while held** = undefined behavior.
- **No timeout.** `EnterCriticalSection` blocks forever. If you need a timeout, use a mutex.
- **No abandoned detection.** If a thread dies while holding a CS, you're deadlocked. The OS does not clean up like it does with mutexes.

---

## Event

Kernel object. Signaled or non-signaled state. Used for thread/process signaling. Two flavors: manual-reset and auto-reset.

### CreateEventA

```c
HANDLE CreateEventA(
    LPSECURITY_ATTRIBUTES lpEventAttributes,  // NULL for default
    BOOL                  bManualReset,        // TRUE = manual-reset, FALSE = auto-reset
    BOOL                  bInitialState,       // TRUE = signaled initially
    LPCSTR                lpName               // NULL for anonymous
);
```

### Manual-Reset vs Auto-Reset

| Behavior | Manual-Reset (`bManualReset = TRUE`) | Auto-Reset (`bManualReset = FALSE`) |
|----------|--------------------------------------|-------------------------------------|
| SetEvent | Stays signaled until `ResetEvent` called | Releases **one** waiting thread, then auto-resets to non-signaled |
| WaitForSingleObject returns | Does **not** change the event state | Automatically resets the event to non-signaled |
| Multiple waiters | **All** waiting threads released | **Exactly one** waiting thread released |
| Use case | Broadcast "work is done" to many threads | Serialized wake-one pattern |

**Manual-reset**: think "gate" — open it, everyone goes through, close it when you want.

**Auto-reset**: think "turnstile" — one person through per signal.

```c
// Producer-consumer signal: auto-reset event
HANDLE h_data_ready = CreateEventA(NULL, FALSE, FALSE, NULL);

// Producer
SetEvent(h_data_ready);  // Wakes exactly one consumer

// Consumer
WaitForSingleObject(h_data_ready, INFINITE);  // Auto-resets after waking
```

### SetEvent / ResetEvent

```c
SetEvent(hEvent);    // Signal the event
ResetEvent(hEvent);  // Reset to non-signaled (manual-reset events)
```

### PulseEvent (DEPRECATED — Do Not Use)

```c
PulseEvent(hEvent);  // DO NOT USE
```

`PulseEvent` signals the event, releases waiting threads, then immediately resets it. The problem: if no thread is currently in a wait call at the exact moment of the pulse, the signal is **lost**. Threads can be temporarily swapped out by the scheduler between checking a condition and calling `WaitForSingleObject`. There is no reliable way to use this function. Microsoft documents it as unreliable. Use condition variables instead.

---

## Semaphore

Kernel object. Maintains a count. Signaled when count > 0. Each successful wait decrements the count. Release increments it (up to the maximum).

### CreateSemaphoreA

```c
HANDLE CreateSemaphoreA(
    LPSECURITY_ATTRIBUTES lpSemaphoreAttributes,
    LONG                  lInitialCount,   // Starting count (>= 0, <= lMaximumCount)
    LONG                  lMaximumCount,   // Upper bound
    LPCSTR                lpName           // NULL for anonymous
);
```

### ReleaseSemaphore

```c
BOOL ReleaseSemaphore(
    HANDLE hSemaphore,
    LONG   lReleaseCount,      // How much to increment (usually 1)
    LPLONG lpPreviousCount     // Out: previous count (can be NULL)
);
```

Fails if incrementing would exceed `lMaximumCount`.

### Use Cases

**Connection pool** — limit concurrent connections:

```c
#define MAX_CONNECTIONS 10

HANDLE h_pool = CreateSemaphoreA(NULL, MAX_CONNECTIONS, MAX_CONNECTIONS, NULL);

// Worker thread: acquire a slot
WaitForSingleObject(h_pool, INFINITE);  // Blocks when all 10 are in use
// ... use connection ...
ReleaseSemaphore(h_pool, 1, NULL);      // Return slot to pool
```

**Rate limiting** — throttle work items:

```c
// Allow 5 concurrent operations
HANDLE h_throttle = CreateSemaphoreA(NULL, 5, 5, NULL);

for (int i = 0; i < 100; i++) {
    WaitForSingleObject(h_throttle, INFINITE);
    // Launch async work that calls ReleaseSemaphore when done
    QueueUserWorkItem(worker_func, h_throttle, 0);
}
```

**Gotcha**: Unlike a mutex, a semaphore has no owner. Any thread can release it. Releasing more times than you waited is a bug the OS won't catch until you exceed `lMaximumCount`.

---

## Slim Reader/Writer Lock (SRWLock)

User-mode. Size of a single pointer. Cannot be shared cross-process. Non-recursive.

### API

```c
SRWLOCK srw = SRWLOCK_INIT;  // Static init, no cleanup needed

// Exclusive (writer)
AcquireSRWLockExclusive(&srw);
// ... write ...
ReleaseSRWLockExclusive(&srw);

// Shared (reader)
AcquireSRWLockShared(&srw);
// ... read ...
ReleaseSRWLockShared(&srw);

// Try variants (non-blocking, return BOOLEAN)
if (TryAcquireSRWLockExclusive(&srw)) {
    // ... write ...
    ReleaseSRWLockExclusive(&srw);
}

if (TryAcquireSRWLockShared(&srw)) {
    // ... read ...
    ReleaseSRWLockShared(&srw);
}
```

### Behavior

- Multiple readers can hold the shared lock simultaneously.
- A writer blocks until all readers release, and blocks new readers.
- **Not recursive.** Acquiring exclusive twice from the same thread = deadlock.
- **No cleanup function.** `SRWLOCK_INIT` is just zero. No resources to free.
- **No upgrade.** You cannot go from shared to exclusive without releasing first. Attempting to acquire exclusive while holding shared = deadlock.
- **Prefer over CriticalSection** when you have a read-heavy workload. For write-only workloads, CriticalSection with spin count may be faster.

---

## Condition Variable

Used with either a CriticalSection or an SRWLock. Allows a thread to atomically release a lock and sleep until a condition is signaled.

### API

```c
CONDITION_VARIABLE cv = CONDITION_VARIABLE_INIT;  // Static init, no cleanup

// With CriticalSection
SleepConditionVariableCS(&cv, &cs, INFINITE);
// On return, cs is re-acquired

// With SRWLock
SleepConditionVariableSRW(&cv, &srw, INFINITE, 0);
// flags: 0 = exclusive, CONDITION_VARIABLE_LOCKMODE_SHARED = shared
// On return, srw is re-acquired in the mode specified by flags

// Wake one waiter
WakeConditionVariable(&cv);

// Wake all waiters
WakeAllConditionVariable(&cv);
```

### Gotchas

- **Spurious wakes are possible.** Always re-check the condition in a loop:

```c
EnterCriticalSection(&cs);
while (!condition_met) {
    SleepConditionVariableCS(&cv, &cs, INFINITE);
}
// condition_met is true, cs is held
LeaveCriticalSection(&cs);
```

- `SleepConditionVariableCS` returns `FALSE` on timeout. Check `GetLastError() == ERROR_TIMEOUT`.
- No cleanup needed. `CONDITION_VARIABLE_INIT` is just zero.

---

## Interlocked Operations

Lock-free atomic operations. Compiled to single CPU instructions (e.g., `lock xadd`, `lock cmpxchg`). No kernel transition, no lock object. The variable **must be aligned** (naturally aligned to its size).

### Core Operations

```c
// All operate on LONG (32-bit) by default
LONG volatile counter = 0;

LONG new_val = InterlockedIncrement(&counter);   // ++counter, returns new value
LONG new_val = InterlockedDecrement(&counter);   // --counter, returns new value

// Exchange: set new value, return old
LONG old = InterlockedExchange(&counter, 42);

// Compare-and-swap: if *dest == comparand, set *dest = exchange, return old *dest
LONG old = InterlockedCompareExchange(&counter, new_value, expected_old);
// CAS succeeded if (old == expected_old)

// Add arbitrary value, return old value
LONG old = InterlockedExchangeAdd(&counter, 10);

// Bitwise operations, return old value
LONG old = InterlockedOr(&flags, FLAG_READY);
LONG old = InterlockedAnd(&flags, ~FLAG_READY);
LONG old = InterlockedXor(&flags, TOGGLE_MASK);
```

### 64-bit Variants

Append `64` to the function name. Operate on `LONGLONG` (`__int64`).

```c
LONGLONG volatile counter64 = 0;

LONGLONG new_val = InterlockedIncrement64(&counter64);
LONGLONG new_val = InterlockedDecrement64(&counter64);
LONGLONG old     = InterlockedExchange64(&counter64, 42);
LONGLONG old     = InterlockedCompareExchange64(&counter64, new_value, expected_old);
LONGLONG old     = InterlockedExchangeAdd64(&counter64, 10);
LONGLONG old     = InterlockedOr64(&flags64, FLAG_READY);
LONGLONG old     = InterlockedAnd64(&flags64, ~FLAG_READY);
LONGLONG old     = InterlockedXor64(&flags64, TOGGLE_MASK);
```

### Pointer-width Variants

```c
// For pointer-sized values (32-bit on x86, 64-bit on x64)
PVOID old = InterlockedExchangePointer(&ptr, new_ptr);
PVOID old = InterlockedCompareExchangePointer(&ptr, new_ptr, expected_old);
```

### CAS Loop Pattern

```c
// Lock-free stack push (Treiber stack)
typedef struct _node {
    struct _node *next;
    int data;
} node_t;

node_t *volatile stack_head = NULL;

void push(node_t *new_node) {
    node_t *old_head;
    do {
        old_head = stack_head;
        new_node->next = old_head;
    } while (InterlockedCompareExchangePointer(
        (PVOID *)&stack_head, new_node, old_head) != old_head);
}
```

### Gotchas

- **Alignment required.** `LONG` must be 4-byte aligned, `LONGLONG` must be 8-byte aligned. Misaligned access = undefined behavior on some architectures, silent corruption on others. Use `__declspec(align(4))` or `__declspec(align(8))` if needed.
- `volatile` is not a substitute for atomics in general, but MSVC's `volatile` does provide acquire/release semantics on reads/writes. Still, use Interlocked functions for read-modify-write.
- Interlocked operations provide full memory barriers on x86/x64. On ARM64 Windows, use `InterlockedIncrementAcquire` / `InterlockedIncrementRelease` etc. for finer control.

---

## WaitForSingleObject / WaitForMultipleObjects

### WaitForSingleObject

```c
DWORD WaitForSingleObject(
    HANDLE hHandle,         // Mutex, event, semaphore, process, thread, timer, etc.
    DWORD  dwMilliseconds   // INFINITE, 0, or timeout in ms
);
```

Pass `0` for a non-blocking poll (returns immediately).

### WaitForMultipleObjects

```c
DWORD WaitForMultipleObjects(
    DWORD        nCount,          // Number of handles (max 64 = MAXIMUM_WAIT_OBJECTS)
    const HANDLE *lpHandles,      // Array of handles
    BOOL         bWaitAll,        // TRUE = wait for ALL, FALSE = wait for ANY
    DWORD        dwMilliseconds
);
```

### Return Values

| Constant | Value | Meaning |
|----------|-------|---------|
| `WAIT_OBJECT_0` | 0x00000000 | Object is signaled. For `WaitForMultipleObjects` with `bWaitAll=FALSE`, the signaled object index is `return_value - WAIT_OBJECT_0`. |
| `WAIT_ABANDONED_0` | 0x00000080 | Mutex abandoned (owner died). Same indexing as above for multiple objects. |
| `WAIT_TIMEOUT` | 0x00000102 | Timeout elapsed, no objects signaled. |
| `WAIT_FAILED` | 0xFFFFFFFF | Error. Call `GetLastError()`. |

### bWaitAll Behavior

**`bWaitAll = FALSE`** (wait for any):
- Returns `WAIT_OBJECT_0 + index` where `index` is the lowest-index signaled object.
- If multiple objects are signaled, you get the lowest index. You must check again for others.

**`bWaitAll = TRUE`** (wait for all):
- Returns `WAIT_OBJECT_0` when **all** objects are signaled.
- Atomic: it doesn't acquire objects one-by-one (which would risk deadlock). It waits until all are simultaneously available, then acquires all at once.

```c
HANDLE handles[3] = { h_mutex, h_event, h_semaphore };

// Wait for any one
DWORD result = WaitForMultipleObjects(3, handles, FALSE, 5000);
if (result >= WAIT_OBJECT_0 && result < WAIT_OBJECT_0 + 3) {
    DWORD index = result - WAIT_OBJECT_0;
    printf("Object %lu signaled\n", index);
}

// Wait for all
result = WaitForMultipleObjects(3, handles, TRUE, INFINITE);
if (result == WAIT_OBJECT_0) {
    // All three are acquired
}
```

### MAXIMUM_WAIT_OBJECTS Limit (64)

If you need to wait on more than 64 objects, options:
1. Split into groups and use multiple threads, each waiting on ≤64.
2. Use I/O completion ports instead.
3. Use `RegisterWaitForSingleObject` to register callbacks for each handle.

### MsgWaitForMultipleObjects

For GUI threads that must also process window messages:

```c
DWORD MsgWaitForMultipleObjects(
    DWORD        nCount,
    const HANDLE *pHandles,
    BOOL         fWaitAll,
    DWORD        dwMilliseconds,
    DWORD        dwWakeMask       // QS_ALLINPUT, QS_PAINT, QS_TIMER, etc.
);
```

Returns `WAIT_OBJECT_0 + nCount` when a message matching `dwWakeMask` is in the queue. You must pump the message:

```c
HANDLE h_work_done = CreateEventA(NULL, TRUE, FALSE, NULL);

for (;;) {
    DWORD result = MsgWaitForMultipleObjects(1, &h_work_done, FALSE, INFINITE, QS_ALLINPUT);
    if (result == WAIT_OBJECT_0) {
        // Work is done
        break;
    } else if (result == WAIT_OBJECT_0 + 1) {
        // Message available — pump it
        MSG msg;
        while (PeekMessage(&msg, NULL, 0, 0, PM_REMOVE)) {
            if (msg.message == WM_QUIT) goto done;
            TranslateMessage(&msg);
            DispatchMessage(&msg);
        }
    }
}
done:
```

---

## Waitable Timer

Kernel object. Can be one-shot or periodic. Useful for scheduling work without `Sleep` (which blocks and can't be combined with `WaitForMultipleObjects`).

### CreateWaitableTimerA

```c
HANDLE CreateWaitableTimerA(
    LPSECURITY_ATTRIBUTES lpTimerAttributes,
    BOOL                  bManualReset,       // TRUE = stays signaled until SetWaitableTimer again
    LPCSTR                lpTimerName
);
```

### SetWaitableTimer

```c
BOOL SetWaitableTimer(
    HANDLE              hTimer,
    const LARGE_INTEGER *lpDueTime,      // When to first signal
    LONG                lPeriod,          // Re-signal period in ms (0 = one-shot)
    PTIMERAPCROUTINE    pfnCompletionRoutine,  // APC callback (NULL for wait-based usage)
    LPVOID              lpArgToCompletionRoutine,
    BOOL                fResume           // Wake system from sleep/hibernate
);
```

`lpDueTime`: Negative = relative (in 100-nanosecond intervals). Positive = absolute (FILETIME).

```c
// One-shot timer: fire after 5 seconds
HANDLE h_timer = CreateWaitableTimerA(NULL, TRUE, NULL);
LARGE_INTEGER due;
due.QuadPart = -50000000LL;  // 5 seconds * 10,000,000 (100ns units), negative = relative
SetWaitableTimer(h_timer, &due, 0, NULL, NULL, FALSE);
WaitForSingleObject(h_timer, INFINITE);
printf("Timer fired\n");
CloseHandle(h_timer);
```

```c
// Periodic timer: fire every 2 seconds, first fire after 1 second
HANDLE h_timer = CreateWaitableTimerA(NULL, FALSE, NULL);  // auto-reset
LARGE_INTEGER due;
due.QuadPart = -10000000LL;  // 1 second relative
SetWaitableTimer(h_timer, &due, 2000, NULL, NULL, FALSE);  // 2000ms period

for (int i = 0; i < 10; i++) {
    WaitForSingleObject(h_timer, INFINITE);
    printf("Tick %d\n", i);
}
CancelWaitableTimer(h_timer);
CloseHandle(h_timer);
```

### Gotcha

- The period starts from when the timer becomes signaled, not from when you wait on it. If you're slow to process, firings don't "stack up" — the timer just stays signaled.
- `fResume = TRUE` can wake the machine from sleep. Only use this if you actually need it (e.g., scheduled tasks).

---

## One-Time Initialization (InitOnce)

Thread-safe lazy initialization without explicit locking.

### Synchronous Mode (Callback)

```c
INIT_ONCE g_init_once = INIT_ONCE_STATIC_INIT;

typedef struct {
    int value;
} my_config_t;

my_config_t *g_config = NULL;

BOOL CALLBACK init_config(PINIT_ONCE init_once, PVOID param, PVOID *context) {
    my_config_t *cfg = (my_config_t *)malloc(sizeof(my_config_t));
    if (!cfg) return FALSE;
    cfg->value = 42;
    *context = cfg;
    return TRUE;
}

my_config_t *get_config(void) {
    PVOID ctx = NULL;
    if (!InitOnceExecuteOnce(&g_init_once, init_config, NULL, &ctx)) {
        return NULL;  // Init failed
    }
    return (my_config_t *)ctx;
}
```

Multiple threads calling `get_config()` simultaneously: exactly one executes the callback, others block until it completes.

### Asynchronous Mode (Manual)

```c
INIT_ONCE g_init = INIT_ONCE_STATIC_INIT;
HANDLE g_resource = NULL;

HANDLE get_resource(void) {
    PVOID ctx = NULL;
    BOOL pending;

    if (!InitOnceBeginInitialize(&g_init, 0, &pending, &ctx)) {
        return NULL;
    }

    if (pending) {
        // We are the initializer
        HANDLE h = create_expensive_resource();
        if (h) {
            InitOnceComplete(&g_init, 0, h);
            return h;
        } else {
            // Failed — let another thread try
            InitOnceComplete(&g_init, INIT_ONCE_INIT_FAILED, NULL);
            return NULL;
        }
    } else {
        // Already initialized
        return (HANDLE)ctx;
    }
}
```

---

## Full Example: Producer-Consumer with Events

```c
#include <windows.h>
#include <stdio.h>

#define BUFFER_SIZE 16

typedef struct {
    int buffer[BUFFER_SIZE];
    size_t read_idx;
    size_t write_idx;
    size_t count;
    CRITICAL_SECTION cs;
    HANDLE h_not_full;   // auto-reset event
    HANDLE h_not_empty;  // auto-reset event
    BOOL shutdown;
} ring_buffer_t;

void rb_init(ring_buffer_t *rb) {
    memset(rb->buffer, 0, sizeof(rb->buffer));
    rb->read_idx = 0;
    rb->write_idx = 0;
    rb->count = 0;
    rb->shutdown = FALSE;
    InitializeCriticalSectionAndSpinCount(&rb->cs, 4000);
    rb->h_not_full = CreateEventA(NULL, FALSE, FALSE, NULL);
    rb->h_not_empty = CreateEventA(NULL, FALSE, FALSE, NULL);
}

void rb_destroy(ring_buffer_t *rb) {
    DeleteCriticalSection(&rb->cs);
    CloseHandle(rb->h_not_full);
    CloseHandle(rb->h_not_empty);
}

BOOL rb_produce(ring_buffer_t *rb, int value) {
    for (;;) {
        EnterCriticalSection(&rb->cs);
        if (rb->shutdown) {
            LeaveCriticalSection(&rb->cs);
            return FALSE;
        }
        if (rb->count < BUFFER_SIZE) {
            rb->buffer[rb->write_idx] = value;
            rb->write_idx = (rb->write_idx + 1) % BUFFER_SIZE;
            rb->count++;
            SetEvent(rb->h_not_empty);  // Wake one consumer
            LeaveCriticalSection(&rb->cs);
            return TRUE;
        }
        LeaveCriticalSection(&rb->cs);
        WaitForSingleObject(rb->h_not_full, INFINITE);
    }
}

BOOL rb_consume(ring_buffer_t *rb, int *out) {
    for (;;) {
        EnterCriticalSection(&rb->cs);
        if (rb->count > 0) {
            *out = rb->buffer[rb->read_idx];
            rb->read_idx = (rb->read_idx + 1) % BUFFER_SIZE;
            rb->count--;
            SetEvent(rb->h_not_full);  // Wake one producer
            LeaveCriticalSection(&rb->cs);
            return TRUE;
        }
        if (rb->shutdown) {
            LeaveCriticalSection(&rb->cs);
            return FALSE;
        }
        LeaveCriticalSection(&rb->cs);
        WaitForSingleObject(rb->h_not_empty, INFINITE);
    }
}

DWORD WINAPI producer_thread(LPVOID param) {
    ring_buffer_t *rb = (ring_buffer_t *)param;
    for (int i = 0; i < 100; i++) {
        if (!rb_produce(rb, i)) break;
        printf("[P] Produced: %d\n", i);
    }
    return 0;
}

DWORD WINAPI consumer_thread(LPVOID param) {
    ring_buffer_t *rb = (ring_buffer_t *)param;
    int value;
    while (rb_consume(rb, &value)) {
        printf("[C] Consumed: %d\n", value);
    }
    return 0;
}

int main(void) {
    ring_buffer_t rb;
    rb_init(&rb);

    HANDLE h_producer = CreateThread(NULL, 0, producer_thread, &rb, 0, NULL);
    HANDLE h_consumer = CreateThread(NULL, 0, consumer_thread, &rb, 0, NULL);

    WaitForSingleObject(h_producer, INFINITE);

    // Producer done — drain remaining items then shut down
    EnterCriticalSection(&rb.cs);
    rb.shutdown = TRUE;
    SetEvent(rb.h_not_empty);  // Wake consumer if it's waiting
    SetEvent(rb.h_not_full);   // Wake producer if it's waiting
    LeaveCriticalSection(&rb.cs);

    WaitForSingleObject(h_consumer, INFINITE);

    CloseHandle(h_producer);
    CloseHandle(h_consumer);
    rb_destroy(&rb);
    return 0;
}
```

---

## Full Example: Reader-Writer with SRWLock + Condition Variables

```c
#include <windows.h>
#include <stdio.h>

typedef struct {
    int data;
    BOOL has_data;
    BOOL shutdown;
    SRWLOCK srw;
    CONDITION_VARIABLE cv_data_ready;
    CONDITION_VARIABLE cv_data_consumed;
} shared_state_t;

void state_init(shared_state_t *s) {
    s->data = 0;
    s->has_data = FALSE;
    s->shutdown = FALSE;
    InitializeSRWLock(&s->srw);
    InitializeConditionVariable(&s->cv_data_ready);
    InitializeConditionVariable(&s->cv_data_consumed);
}

DWORD WINAPI writer_thread(LPVOID param) {
    shared_state_t *s = (shared_state_t *)param;

    for (int i = 1; i <= 20; i++) {
        AcquireSRWLockExclusive(&s->srw);

        // Wait until previous data is consumed
        while (s->has_data && !s->shutdown) {
            SleepConditionVariableSRW(&s->cv_data_consumed, &s->srw, INFINITE, 0);
        }

        if (s->shutdown) {
            ReleaseSRWLockExclusive(&s->srw);
            break;
        }

        s->data = i;
        s->has_data = TRUE;
        printf("[W] Wrote: %d\n", i);

        WakeAllConditionVariable(&s->cv_data_ready);
        ReleaseSRWLockExclusive(&s->srw);
    }

    // Signal shutdown
    AcquireSRWLockExclusive(&s->srw);
    s->shutdown = TRUE;
    WakeAllConditionVariable(&s->cv_data_ready);
    ReleaseSRWLockExclusive(&s->srw);

    return 0;
}

DWORD WINAPI reader_thread(LPVOID param) {
    shared_state_t *s = (shared_state_t *)param;
    DWORD tid = GetCurrentThreadId();

    for (;;) {
        AcquireSRWLockShared(&s->srw);

        while (!s->has_data && !s->shutdown) {
            // SleepConditionVariableSRW with CONDITION_VARIABLE_LOCKMODE_SHARED
            // releases the shared lock, sleeps, re-acquires shared on wake
            SleepConditionVariableSRW(&s->cv_data_ready, &s->srw,
                                      INFINITE, CONDITION_VARIABLE_LOCKMODE_SHARED);
        }

        if (s->shutdown && !s->has_data) {
            ReleaseSRWLockShared(&s->srw);
            break;
        }

        int val = s->data;
        printf("[R:%lu] Read: %d\n", tid, val);

        ReleaseSRWLockShared(&s->srw);

        // One reader signals consumption — in a real system you'd coordinate this.
        // Here, the last reader to finish triggers the writer.
        AcquireSRWLockExclusive(&s->srw);
        if (s->has_data) {
            s->has_data = FALSE;
            WakeConditionVariable(&s->cv_data_consumed);
        }
        ReleaseSRWLockExclusive(&s->srw);
    }

    return 0;
}

int main(void) {
    shared_state_t state;
    state_init(&state);

    HANDLE threads[4];
    threads[0] = CreateThread(NULL, 0, writer_thread, &state, 0, NULL);
    threads[1] = CreateThread(NULL, 0, reader_thread, &state, 0, NULL);
    threads[2] = CreateThread(NULL, 0, reader_thread, &state, 0, NULL);
    threads[3] = CreateThread(NULL, 0, reader_thread, &state, 0, NULL);

    WaitForMultipleObjects(4, threads, TRUE, INFINITE);

    for (int i = 0; i < 4; i++) {
        CloseHandle(threads[i]);
    }

    return 0;
}
```

---

## Quick Reference Table

| Primitive | Kernel Object | Cross-Process | Recursive | Timeout Support | Cleanup Required |
|-----------|:---:|:---:|:---:|:---:|:---:|
| Mutex | Yes | Yes | Yes | Yes | CloseHandle |
| Critical Section | No | No | Yes | No | DeleteCriticalSection |
| Event | Yes | Yes | N/A | Yes (on wait) | CloseHandle |
| Semaphore | Yes | Yes | N/A | Yes (on wait) | CloseHandle |
| SRWLock | No | No | No | No | None |
| Condition Variable | No | No | N/A | Yes | None |
| Interlocked | No | No | N/A | N/A | None |
| Waitable Timer | Yes | Yes | N/A | Yes (on wait) | CloseHandle |
| InitOnce | No | No | N/A | N/A | None |
