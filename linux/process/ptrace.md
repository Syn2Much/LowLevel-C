# ptrace — Linux Process Tracing Reference

## ptrace() System Call

```c
#include <sys/ptrace.h>
long ptrace(enum __ptrace_request request, pid_t pid,
            void *addr, void *data);
```

Returns -1 on error (check errno). For PEEK requests, -1 can be a valid return value — clear errno before the call and check it after.

---

## Attach / Detach

### PTRACE_TRACEME

```c
ptrace(PTRACE_TRACEME, 0, NULL, NULL);
```

Called by the **child** before exec. Makes the child's parent its tracer. The child stops at the next exec with SIGTRAP (or any signal delivery). Only one tracer per process.

### PTRACE_ATTACH

```c
ptrace(PTRACE_ATTACH, pid, NULL, NULL);
```

Sends SIGSTOP to the target and attaches. Caller becomes tracer. Target must be waitpid'd to confirm the stop. Requires: same UID (unless CAP_SYS_PTRACE), and YAMA /proc/sys/kernel/yama/ptrace_scope must permit it.

### PTRACE_SEIZE (Linux 3.4+)

```c
ptrace(PTRACE_SEIZE, pid, NULL, (void *)ptrace_options);
```

Attaches without stopping the target. Target can be interrupted later with `PTRACE_INTERRUPT`. Preferred over PTRACE_ATTACH — no initial SIGSTOP delivery ambiguity, cleaner semantics.

### PTRACE_INTERRUPT

```c
ptrace(PTRACE_INTERRUPT, pid, NULL, NULL);
```

Stops a SEIZE'd tracee. The tracee enters ptrace-stop with PTRACE_EVENT_STOP.

### PTRACE_DETACH

```c
ptrace(PTRACE_DETACH, pid, NULL, (void *)(long)sig);
```

Detaches from tracee. `sig` is signal to deliver on detach (0 for none). Tracee resumes execution. **Must detach cleanly** or tracee remains stopped forever.

---

## Reading / Writing Memory

### PTRACE_PEEKTEXT / PTRACE_PEEKDATA

```c
long word = ptrace(PTRACE_PEEKDATA, pid, (void *)addr, NULL);
```

Reads one `long` (8 bytes on x86_64) from tracee's address space. PEEKTEXT and PEEKDATA are identical on Linux (unified address space). Slow for large reads — one syscall per word.

### PTRACE_POKETEXT / PTRACE_POKEDATA

```c
ptrace(PTRACE_POKEDATA, pid, (void *)addr, (void *)new_value);
```

Writes one `long` to tracee's address space. Can write to read-only pages (ptrace bypasses page permissions).

### PTRACE_PEEKUSER / PTRACE_POKEUSER

```c
long val = ptrace(PTRACE_PEEKUSER, pid, (void *)offset, NULL);
ptrace(PTRACE_POKEUSER, pid, (void *)offset, (void *)new_val);
```

Read/write the `user` struct (register and debug info area). Offset is byte offset into `struct user`. Rarely used directly — GETREGS/SETREGS are more convenient.

### Bulk read/write: process_vm_readv/writev

```c
// Much faster than PEEKDATA for large regions — single syscall
struct iovec local = { .iov_base = buf, .iov_len = len };
struct iovec remote = { .iov_base = (void *)remote_addr, .iov_len = len };
ssize_t n = process_vm_readv(pid, &local, 1, &remote, 1, 0);
```

Same permission requirements as ptrace. Cannot write to read-only pages (unlike POKEDATA).

### Bulk read/write: /proc/pid/mem

```c
char buf[4096];
int fd = open("/proc/12345/mem", O_RDWR);
pread(fd, buf, sizeof(buf), (off_t)remote_addr);
pwrite(fd, payload, payload_len, (off_t)remote_addr);
```

Requires ptrace attachment or same process. Can write to read-only text pages. Efficient for large transfers.

---

## Register Access (x86_64)

### PTRACE_GETREGS / PTRACE_SETREGS

```c
#include <sys/user.h>

struct user_regs_struct regs;
ptrace(PTRACE_GETREGS, pid, NULL, &regs);
ptrace(PTRACE_SETREGS, pid, NULL, &regs);
```

### struct user_regs_struct (x86_64)

```c
struct user_regs_struct {
    unsigned long long r15, r14, r13, r12;
    unsigned long long rbp, rbx;
    unsigned long long r11, r10, r9, r8;
    unsigned long long rax, rcx, rdx, rsi, rdi;
    unsigned long long orig_rax;    // syscall number (before kernel modifies rax)
    unsigned long long rip;         // instruction pointer
    unsigned long long cs;          // code segment
    unsigned long long eflags;      // flags register
    unsigned long long rsp;         // stack pointer
    unsigned long long ss;          // stack segment
    unsigned long long fs_base;     // FS segment base
    unsigned long long gs_base;     // GS segment base
    unsigned long long ds, es, fs, gs; // segment registers
};
```

### Syscall ABI (x86_64)

| Register | Purpose |
|----------|---------|
| `rax` | Syscall number (before), return value (after) |
| `orig_rax` | Original syscall number (preserved by kernel) |
| `rdi` | Arg 1 |
| `rsi` | Arg 2 |
| `rdx` | Arg 3 |
| `r10` | Arg 4 |
| `r8` | Arg 5 |
| `r9` | Arg 6 |

### PTRACE_GETFPREGS / PTRACE_SETFPREGS

```c
struct user_fpregs_struct fpregs;
ptrace(PTRACE_GETFPREGS, pid, NULL, &fpregs);
```

### PTRACE_GETREGSET / PTRACE_SETREGSET (architecture-independent)

```c
#include <linux/elf.h>
struct iovec iov = { .iov_base = &regs, .iov_len = sizeof(regs) };
ptrace(PTRACE_GETREGSET, pid, (void *)NT_PRSTATUS, &iov);
```

Use `NT_PRSTATUS` for general regs, `NT_FPREGSET` for FP, `NT_ARM_SYSTEM_CALL` on ARM, etc.

---

## Execution Control

### PTRACE_CONT

```c
ptrace(PTRACE_CONT, pid, NULL, (void *)(long)sig);
```

Resume execution. `sig` = signal to deliver (0 = none). If the tracee was stopped by a signal, pass 0 to suppress it or the signal number to deliver it.

### PTRACE_SYSCALL

```c
ptrace(PTRACE_SYSCALL, pid, NULL, NULL);
```

Resume and stop at the next syscall entry or exit. The tracee alternates between syscall-enter-stop and syscall-exit-stop.

### PTRACE_SINGLESTEP

```c
ptrace(PTRACE_SINGLESTEP, pid, NULL, NULL);
```

Execute one instruction and stop. The tracee gets SIGTRAP after each instruction.

### PTRACE_SYSEMU

```c
ptrace(PTRACE_SYSEMU, pid, NULL, NULL);
```

Like PTRACE_SYSCALL but the kernel skips executing the syscall. Used by UML (User-Mode Linux) and similar to emulate syscalls entirely in userspace.

---

## PTRACE_SETOPTIONS

```c
ptrace(PTRACE_SETOPTIONS, pid, NULL, (void *)(long)options);
```

| Option | Effect |
|--------|--------|
| `PTRACE_O_TRACESYSGOOD` | Set bit 7 of signal number on syscall stops (SIGTRAP\|0x80). Distinguishes syscall stops from breakpoints. **Always set this.** |
| `PTRACE_O_TRACEFORK` | Stop tracee at fork, auto-attach to child |
| `PTRACE_O_TRACEVFORK` | Stop tracee at vfork, auto-attach to child |
| `PTRACE_O_TRACECLONE` | Stop tracee at clone, auto-attach to child |
| `PTRACE_O_TRACEEXEC` | Stop tracee at exec with PTRACE_EVENT_EXEC |
| `PTRACE_O_TRACEEXIT` | Stop tracee at exit (before it actually exits) |
| `PTRACE_O_TRACESECCOMP` | Stop on seccomp SECCOMP_RET_TRACE |
| `PTRACE_O_EXITKILL` | Send SIGKILL to tracee if tracer exits. Prevents tracee from running unsupervised. **Use for security.** |
| `PTRACE_O_SUSPEND_SECCOMP` | Suspend tracee's seccomp filters (CAP_SYS_ADMIN required) |

### PTRACE_GETEVENTMSG

```c
unsigned long msg;
ptrace(PTRACE_GETEVENTMSG, pid, NULL, &msg);
```

After an event stop (fork/vfork/clone/exec/exit), retrieve event data:
- Fork/vfork/clone: child PID
- Exec: old thread group ID
- Exit: exit status

### Detecting stop type

When waitpid returns, `WSTOPSIG(status)` tells you the signal. With `PTRACE_O_TRACESYSGOOD`:

```c
int sig = WSTOPSIG(status);
if (sig == (SIGTRAP | 0x80)) {
    // syscall stop (entry or exit)
} else if (sig == SIGTRAP) {
    // Check for event stop
    int event = (status >> 16) & 0xff;
    switch (event) {
    case PTRACE_EVENT_FORK:
    case PTRACE_EVENT_VFORK:
    case PTRACE_EVENT_CLONE:
    case PTRACE_EVENT_EXEC:
    case PTRACE_EVENT_EXIT:
    case PTRACE_EVENT_STOP:
    case PTRACE_EVENT_SECCOMP:
        break;
    default:
        // plain SIGTRAP (breakpoint, singlestep)
        break;
    }
} else {
    // signal-delivery-stop: tracee received signal `sig`
    // pass it through or suppress it with PTRACE_CONT(..., 0)
}
```

---

## Full Syscall Tracer (strace-like)

```c
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <sys/ptrace.h>
#include <sys/wait.h>
#include <sys/user.h>
#include <sys/syscall.h>
#include <errno.h>

int main(int argc, char **argv) {
    if (argc < 2) {
        fprintf(stderr, "usage: %s program [args...]\n", argv[0]);
        return 1;
    }

    pid_t pid = fork();
    if (pid == 0) {
        ptrace(PTRACE_TRACEME, 0, NULL, NULL);
        raise(SIGSTOP); // stop so parent can set options
        execvp(argv[1], argv + 1);
        perror("execvp");
        _exit(127);
    }

    int status;
    waitpid(pid, &status, 0); // wait for initial SIGSTOP

    ptrace(PTRACE_SETOPTIONS, pid, NULL,
           (void *)(PTRACE_O_TRACESYSGOOD | PTRACE_O_EXITKILL));

    // Enter first syscall
    ptrace(PTRACE_SYSCALL, pid, NULL, NULL);

    int in_syscall = 0;
    while (1) {
        if (waitpid(pid, &status, 0) < 0) break;

        if (WIFEXITED(status)) {
            fprintf(stderr, "+++ exited with %d +++\n", WEXITSTATUS(status));
            break;
        }
        if (WIFSIGNALED(status)) {
            fprintf(stderr, "+++ killed by %d +++\n", WTERMSIG(status));
            break;
        }

        if (WIFSTOPPED(status) && WSTOPSIG(status) == (SIGTRAP | 0x80)) {
            struct user_regs_struct regs;
            ptrace(PTRACE_GETREGS, pid, NULL, &regs);

            if (!in_syscall) {
                // syscall entry
                fprintf(stderr, "syscall(%lld, %#llx, %#llx, %#llx, %#llx, %#llx, %#llx)",
                        regs.orig_rax,
                        regs.rdi, regs.rsi, regs.rdx,
                        regs.r10, regs.r8, regs.r9);
                in_syscall = 1;
            } else {
                // syscall exit
                fprintf(stderr, " = %#llx\n", regs.rax);
                in_syscall = 0;
            }
        } else if (WIFSTOPPED(status)) {
            // real signal — deliver it
            int sig = WSTOPSIG(status);
            ptrace(PTRACE_SYSCALL, pid, NULL, (void *)(long)sig);
            continue;
        }

        ptrace(PTRACE_SYSCALL, pid, NULL, NULL);
    }

    return 0;
}
```

---

## Syscall Interception — Modifying Args and Return Values

### Change syscall argument (entry)

```c
// At syscall entry stop:
struct user_regs_struct regs;
ptrace(PTRACE_GETREGS, pid, NULL, &regs);

if (regs.orig_rax == SYS_open) {
    // Redirect path: write new string to tracee's stack, point rdi there
    char new_path[] = "/tmp/fake\0";
    unsigned long sp = regs.rsp - 128; // red zone safe area

    // Write string to tracee memory
    for (size_t i = 0; i < sizeof(new_path); i += sizeof(long)) {
        long word = 0;
        memcpy(&word, new_path + i,
               (sizeof(new_path) - i < sizeof(long)) ? sizeof(new_path) - i : sizeof(long));
        ptrace(PTRACE_POKEDATA, pid, (void *)(sp + i), (void *)word);
    }

    regs.rdi = sp; // point first arg to new string
    ptrace(PTRACE_SETREGS, pid, NULL, &regs);
}
```

### Change syscall return value (exit)

```c
// At syscall exit stop:
struct user_regs_struct regs;
ptrace(PTRACE_GETREGS, pid, NULL, &regs);

if (regs.orig_rax == SYS_getpid) {
    regs.rax = 1337; // fake PID
    ptrace(PTRACE_SETREGS, pid, NULL, &regs);
}
```

### Cancel a syscall

```c
// At syscall entry, set orig_rax to -1 (invalid syscall number)
regs.orig_rax = -1;
ptrace(PTRACE_SETREGS, pid, NULL, &regs);
// Then at syscall exit, set return value
regs.rax = -EPERM; // make it look like permission denied
ptrace(PTRACE_SETREGS, pid, NULL, &regs);
```

---

## Code Injection via ptrace

### Write shellcode, set RIP, continue

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <sys/ptrace.h>
#include <sys/wait.h>
#include <sys/user.h>
#include <sys/mman.h>

// x86_64 shellcode: execve("/bin/sh", NULL, NULL)
unsigned char shellcode[] =
    "\x48\x31\xd2"                 // xor rdx, rdx
    "\x48\x31\xf6"                 // xor rsi, rsi
    "\x48\xbb\x2f\x62\x69\x6e"    // mov rbx, "/bin/sh\0"
    "\x2f\x73\x68\x00"
    "\x53"                         // push rbx
    "\x48\x89\xe7"                 // mov rdi, rsp
    "\x48\x31\xc0"                 // xor rax, rax
    "\xb0\x3b"                     // mov al, 59 (SYS_execve)
    "\x0f\x05";                    // syscall

void inject(pid_t pid, unsigned long addr) {
    // Save original code
    size_t sc_len = sizeof(shellcode) - 1;
    long *backup = malloc(sc_len + sizeof(long));
    for (size_t i = 0; i < sc_len; i += sizeof(long)) {
        backup[i / sizeof(long)] = ptrace(PTRACE_PEEKDATA, pid,
                                          (void *)(addr + i), NULL);
    }

    // Write shellcode
    for (size_t i = 0; i < sc_len; i += sizeof(long)) {
        long word = 0;
        memcpy(&word, shellcode + i,
               (sc_len - i < sizeof(long)) ? sc_len - i : sizeof(long));
        ptrace(PTRACE_POKEDATA, pid, (void *)(addr + i), (void *)word);
    }

    // Set RIP to shellcode
    struct user_regs_struct regs;
    ptrace(PTRACE_GETREGS, pid, NULL, &regs);
    regs.rip = addr;
    ptrace(PTRACE_SETREGS, pid, NULL, &regs);

    // Continue execution
    ptrace(PTRACE_CONT, pid, NULL, NULL);
}
```

### Inject with mmap (allocate executable memory in target)

```c
void inject_with_mmap(pid_t pid) {
    struct user_regs_struct regs, saved_regs;
    ptrace(PTRACE_GETREGS, pid, NULL, &saved_regs);
    regs = saved_regs;

    // Set up mmap syscall: mmap(NULL, 4096, PROT_READ|PROT_WRITE|PROT_EXEC,
    //                          MAP_PRIVATE|MAP_ANONYMOUS, -1, 0)
    regs.rax = 9;         // SYS_mmap
    regs.rdi = 0;         // addr = NULL
    regs.rsi = 4096;      // length
    regs.rdx = 7;         // PROT_READ|PROT_WRITE|PROT_EXEC
    regs.r10 = 0x22;      // MAP_PRIVATE|MAP_ANONYMOUS
    regs.r8 = -1;         // fd
    regs.r9 = 0;          // offset
    regs.rip = find_syscall_instruction(pid); // address of a `syscall` gadget

    ptrace(PTRACE_SETREGS, pid, NULL, &regs);
    ptrace(PTRACE_SINGLESTEP, pid, NULL, NULL);
    waitpid(pid, NULL, 0);

    ptrace(PTRACE_GETREGS, pid, NULL, &regs);
    unsigned long mmap_addr = regs.rax; // allocated page

    // Write shellcode to the new page
    for (size_t i = 0; i < sizeof(shellcode) - 1; i += sizeof(long)) {
        long word = 0;
        memcpy(&word, shellcode + i,
               (sizeof(shellcode) - 1 - i < sizeof(long)) ?
               sizeof(shellcode) - 1 - i : sizeof(long));
        ptrace(PTRACE_POKEDATA, pid, (void *)(mmap_addr + i), (void *)word);
    }

    // Restore original registers but redirect RIP to shellcode
    saved_regs.rip = mmap_addr;
    ptrace(PTRACE_SETREGS, pid, NULL, &saved_regs);
    ptrace(PTRACE_DETACH, pid, NULL, NULL);
}
```

---

## Breakpoint Implementation

### INT3 (0xCC) insertion

```c
struct breakpoint {
    unsigned long addr;
    long original_word;
};

int set_breakpoint(pid_t pid, struct breakpoint *bp, unsigned long addr) {
    bp->addr = addr;
    bp->original_word = ptrace(PTRACE_PEEKDATA, pid, (void *)addr, NULL);

    // Replace first byte with 0xCC (INT3)
    long modified = (bp->original_word & ~0xFFL) | 0xCC;
    ptrace(PTRACE_POKEDATA, pid, (void *)addr, (void *)modified);
    return 0;
}

int handle_breakpoint(pid_t pid, struct breakpoint *bp) {
    // Restore original instruction
    ptrace(PTRACE_POKEDATA, pid, (void *)bp->addr, (void *)bp->original_word);

    // Back up RIP by 1 (INT3 already incremented it)
    struct user_regs_struct regs;
    ptrace(PTRACE_GETREGS, pid, NULL, &regs);
    regs.rip = bp->addr;
    ptrace(PTRACE_SETREGS, pid, NULL, &regs);

    return 0;
}

int continue_from_breakpoint(pid_t pid, struct breakpoint *bp) {
    // Single-step past the original instruction
    ptrace(PTRACE_SINGLESTEP, pid, NULL, NULL);
    int status;
    waitpid(pid, &status, 0);

    // Re-insert breakpoint
    long current = ptrace(PTRACE_PEEKDATA, pid, (void *)bp->addr, NULL);
    long modified = (current & ~0xFFL) | 0xCC;
    ptrace(PTRACE_POKEDATA, pid, (void *)bp->addr, (void *)modified);

    // Continue
    ptrace(PTRACE_CONT, pid, NULL, NULL);
    return 0;
}
```

### Hardware breakpoints via debug registers

x86_64 has DR0-DR3 (4 hardware breakpoints) and DR7 (control). Access via PTRACE_POKEUSER at offsets into struct user:

```c
#include <sys/user.h>

// Set hardware breakpoint at addr in DR0
ptrace(PTRACE_POKEUSER, pid,
       (void *)offsetof(struct user, u_debugreg[0]), (void *)addr);

// Enable DR0 with local enable, break on execution, 1-byte length
// DR7 bits: L0=1 (bit 0), R/W0=00 (execute, bits 16-17), LEN0=00 (1 byte, bits 18-19)
unsigned long dr7 = 0x1; // L0 enable, execute, 1 byte
ptrace(PTRACE_POKEUSER, pid,
       (void *)offsetof(struct user, u_debugreg[7]), (void *)dr7);
```

DR7 encoding per breakpoint slot n (n=0..3):
- Bit 2n: local enable
- Bits 16+4n to 17+4n: condition (00=exec, 01=write, 11=read/write)
- Bits 18+4n to 19+4n: length (00=1, 01=2, 11=4 bytes; 10=8 bytes on x86_64)

---

## Reading /proc/pid/maps

```c
#include <stdio.h>

struct map_entry {
    unsigned long start, end;
    char perms[5];       // rwxp or rwxs
    unsigned long offset;
    char dev[12];
    unsigned long inode;
    char pathname[256];
};

int parse_maps(pid_t pid, struct map_entry *entries, int max_entries) {
    char path[64];
    snprintf(path, sizeof(path), "/proc/%d/maps", pid);
    FILE *f = fopen(path, "r");
    if (!f) return -1;

    int count = 0;
    char line[512];
    while (fgets(line, sizeof(line), f) && count < max_entries) {
        struct map_entry *e = &entries[count];
        e->pathname[0] = '\0';
        int n = sscanf(line, "%lx-%lx %4s %lx %11s %lu %255s",
                       &e->start, &e->end, e->perms,
                       &e->offset, e->dev, &e->inode, e->pathname);
        if (n >= 6) count++;
    }
    fclose(f);
    return count;
}

// Find executable segment (for code injection target)
unsigned long find_executable_region(pid_t pid) {
    struct map_entry maps[256];
    int n = parse_maps(pid, maps, 256);
    for (int i = 0; i < n; i++) {
        if (maps[i].perms[2] == 'x' && maps[i].perms[3] == 'p')
            return maps[i].start;
    }
    return 0;
}
```

---

## Anti-ptrace Techniques

### Self-attach (PTRACE_TRACEME)

```c
// Process can only have one tracer. Self-attaching prevents debuggers.
if (ptrace(PTRACE_TRACEME, 0, NULL, NULL) < 0) {
    // Already being traced — debugger attached
    _exit(1);
}
```

### Check TracerPid

```c
int is_traced(void) {
    FILE *f = fopen("/proc/self/status", "r");
    if (!f) return 0;
    char line[256];
    while (fgets(line, sizeof(line), f)) {
        if (strncmp(line, "TracerPid:", 10) == 0) {
            int tracer = atoi(line + 10);
            fclose(f);
            return tracer != 0;
        }
    }
    fclose(f);
    return 0;
}
```

### Timing checks

```c
#include <time.h>

struct timespec t1, t2;
clock_gettime(CLOCK_MONOTONIC, &t1);
// ... suspicious code block ...
clock_gettime(CLOCK_MONOTONIC, &t2);
long elapsed_ns = (t2.tv_sec - t1.tv_sec) * 1000000000L + (t2.tv_nsec - t1.tv_nsec);
if (elapsed_ns > 1000000) { // > 1ms is suspicious for a few instructions
    _exit(1);
}
```

### Detect breakpoints (INT3 scanning)

```c
// Check own code for 0xCC bytes
extern void func_start(void);
extern void func_end(void);
unsigned char *p = (unsigned char *)func_start;
while (p < (unsigned char *)func_end) {
    if (*p == 0xCC) _exit(1);
    p++;
}
```

### Counter-anti-ptrace (as tracer)

- For PTRACE_TRACEME self-attach: attach before the target calls TRACEME
- For TracerPid check: use POKEDATA to make the target's fopen/read return fake data, or intercept the open/read syscalls
- For timing checks: intercept clock_gettime syscall and return consistent values

---

## YAMA ptrace_scope

`/proc/sys/kernel/yama/ptrace_scope`:

| Value | Restriction |
|-------|-------------|
| 0 | No restrictions (classic ptrace permissions) |
| 1 | Only parent can trace children (default on Ubuntu). Use `prctl(PR_SET_PTRACER, tracer_pid)` to allow specific PID. |
| 2 | Only CAP_SYS_PTRACE can attach |
| 3 | No ptrace at all (even root) |

```c
// Allow specific PID to trace us (YAMA scope 1 bypass)
prctl(PR_SET_PTRACER, tracer_pid, 0, 0, 0);

// Allow any process to trace us
prctl(PR_SET_PTRACER, PR_SET_PTRACER_ANY, 0, 0, 0);
```

---

## ptrace and Threads

- PTRACE_ATTACH attaches to a single thread (LWP), not the whole process
- To trace all threads: read `/proc/[pid]/task/` and attach to each TID
- `PTRACE_O_TRACECLONE` auto-attaches to new threads created by the tracee
- Use `tgkill(tgid, tid, sig)` to signal specific threads
- `waitpid(-1, ...)` or `waitpid(tid, ...)` to wait for specific thread events

```c
// Attach to all threads of a process
char path[64];
snprintf(path, sizeof(path), "/proc/%d/task", pid);
DIR *d = opendir(path);
struct dirent *de;
while ((de = readdir(d)) != NULL) {
    if (de->d_name[0] == '.') continue;
    pid_t tid = atoi(de->d_name);
    ptrace(PTRACE_SEIZE, tid, NULL,
           (void *)(long)(PTRACE_O_TRACESYSGOOD | PTRACE_O_TRACECLONE |
                          PTRACE_O_EXITKILL));
    ptrace(PTRACE_INTERRUPT, tid, NULL, NULL);
}
closedir(d);
```

---

## seccomp-bpf via ptrace

With `PTRACE_O_TRACESECCOMP`, the tracer is notified when the tracee hits a `SECCOMP_RET_TRACE` rule:

```c
ptrace(PTRACE_SETOPTIONS, pid, NULL,
       (void *)(long)(PTRACE_O_TRACESECCOMP | PTRACE_O_TRACESYSGOOD));

// When tracee hits SECCOMP_RET_TRACE:
// status >> 16 == PTRACE_EVENT_SECCOMP
// PTRACE_GETEVENTMSG returns the SECCOMP_RET_DATA value
// Tracer can then inspect/modify registers and PTRACE_CONT

// With PTRACE_O_SUSPEND_SECCOMP (CAP_SYS_ADMIN):
// Completely disable tracee's seccomp filters while traced
```
