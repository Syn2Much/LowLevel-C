# Linux Memory Management — Systems Programming Reference

## mmap

```c
#include <sys/mman.h>

void *mmap(void *addr, size_t length, int prot, int flags, int fd, off_t offset);
```

Returns mapped address on success, `MAP_FAILED` ((void *)-1) on error. `addr` is a hint (kernel may ignore unless MAP_FIXED).

### Protection Flags (prot)

| Flag | Value | Meaning |
|------|-------|---------|
| `PROT_NONE` | 0x0 | No access — useful as guard pages |
| `PROT_READ` | 0x1 | Pages can be read |
| `PROT_WRITE` | 0x2 | Pages can be written |
| `PROT_EXEC` | 0x4 | Pages can be executed |

Combine with OR: `PROT_READ | PROT_WRITE | PROT_EXEC` for RWX. Modern kernels with SELinux/PaX may deny `PROT_WRITE | PROT_EXEC` simultaneously — see W^X policy. Use mprotect to transition.

### Map Flags (flags)

Must include exactly one of `MAP_SHARED` or `MAP_PRIVATE`.

| Flag | Description |
|------|-------------|
| `MAP_SHARED` | Changes visible to other processes mapping the same file. Writes update the underlying file (with msync or on unmap). |
| `MAP_PRIVATE` | Copy-on-write. Changes are private, not written to file. |
| `MAP_ANONYMOUS` | Not backed by any file. `fd` must be -1 (portable), `offset` must be 0. Content initialized to zero. |
| `MAP_FIXED` | Place mapping at exactly `addr`. Silently unmaps anything already there — dangerous but precise. |
| `MAP_FIXED_NOREPLACE` | Like MAP_FIXED but fails with EEXIST if range overlaps existing mapping. Safer. (Linux 4.17+) |
| `MAP_NORESERVE` | Don't reserve swap space. Overcommit — may get SIGBUS on access if no physical memory available. |
| `MAP_GROWSDOWN` | Mapping grows downward (stack-like). Kernel allocates guard page below. |
| `MAP_HUGETLB` | Use huge pages (2MB or 1GB). Combine with `MAP_HUGE_2MB` / `MAP_HUGE_1GB`. Requires hugepage support configured. |
| `MAP_STACK` | Hint that mapping is for a stack. Currently a no-op on most architectures but future-proofing. |
| `MAP_POPULATE` | Pre-fault all pages (read them into RAM). Avoids page faults later. For MAP_PRIVATE file mappings, triggers read-ahead. |
| `MAP_LOCKED` | Lock pages in RAM (like mlock after mmap). Requires CAP_IPC_LOCK or within RLIMIT_MEMLOCK. |
| `MAP_UNINITIALIZED` | Don't zero anonymous pages. Only honored on embedded kernels with CONFIG_MMAP_ALLOW_UNINITIALIZED. Security risk — leaks old data. |
| `MAP_32BIT` | x86-64 only. Map in the first 2GB of address space. Useful for code that needs 32-bit pointers. |

### Common Patterns

```c
// Anonymous RW memory (like malloc but page-aligned)
void *buf = mmap(NULL, 4096, PROT_READ | PROT_WRITE,
                 MAP_PRIVATE | MAP_ANONYMOUS, -1, 0);

// Map a file read-only
int fd = open("data.bin", O_RDONLY);
struct stat st;
fstat(fd, &st);
void *data = mmap(NULL, st.st_size, PROT_READ, MAP_PRIVATE, fd, 0);
close(fd); // fd can be closed after mmap

// Shared memory between processes
void *shared = mmap(NULL, 4096, PROT_READ | PROT_WRITE,
                    MAP_SHARED | MAP_ANONYMOUS, -1, 0);
// fork() — both parent and child see each other's writes to `shared`
```

---

## munmap

```c
int munmap(void *addr, size_t length);
```

Unmap pages. `addr` must be page-aligned. Returns 0 on success, -1 on error. Accessing unmapped memory after this causes SIGSEGV. Partial unmapping is allowed — can punch holes in existing mappings.

---

## msync

```c
int msync(void *addr, size_t length, int flags);
```

Flush changes to a file-backed mapping back to disk.

| Flag | Behavior |
|------|----------|
| `MS_SYNC` | Synchronous — blocks until write completes |
| `MS_ASYNC` | Asynchronous — schedules writeback, returns immediately |
| `MS_INVALIDATE` | Invalidate other mappings of the same file — forces them to re-read from disk |

`MS_SYNC` and `MS_ASYNC` are mutually exclusive. For MAP_ANONYMOUS or MAP_PRIVATE, msync is a no-op.

---

## mprotect

```c
int mprotect(void *addr, size_t len, int prot);
```

Change protection on existing pages. `addr` must be page-aligned. Uses same PROT_* flags.

Key use: write shellcode to RW memory, then flip to RX before execution.

```c
// Allocate RW
void *mem = mmap(NULL, 4096, PROT_READ | PROT_WRITE,
                 MAP_PRIVATE | MAP_ANONYMOUS, -1, 0);
// Write code into mem...
memcpy(mem, shellcode, shellcode_len);

// Flip to RX (remove write, add exec)
mprotect(mem, 4096, PROT_READ | PROT_EXEC);

// Execute
((void (*)(void))mem)();
```

On systems with W^X enforcement, you cannot have WRITE+EXEC simultaneously. The pattern is: allocate RW -> write -> mprotect to RX -> execute. Some hardened kernels (grsecurity/PaX) may deny mprotect to EXEC on pages that were ever writable (MPROTECT restriction).

### SELinux Considerations

If SELinux is enforcing, `execmem` boolean must be on, or the process needs `process:execmem` permission. Otherwise mprotect to PROT_EXEC on anonymous memory fails with EACCES.

---

## mlock / munlock / mlockall / munlockall

Prevent pages from being swapped to disk. Critical for sensitive data (keys, shellcode) — prevents recovery from swap partition.

```c
int mlock(const void *addr, size_t len);      // Lock specific range
int munlock(const void *addr, size_t len);     // Unlock specific range
int mlockall(int flags);                        // Lock all current/future pages
int munlockall(void);                           // Unlock everything
```

mlockall flags:

| Flag | Effect |
|------|--------|
| `MCL_CURRENT` | Lock all pages currently mapped |
| `MCL_FUTURE` | Lock all pages mapped in the future |
| `MCL_ONFAULT` | (Linux 4.4+) Lock pages when they are faulted in, not immediately |

Subject to `RLIMIT_MEMLOCK` (check with `ulimit -l`). Root or `CAP_IPC_LOCK` can lock unlimited.

```c
// Lock sensitive buffer
unsigned char key[32];
mlock(key, sizeof(key));
// ... use key ...
explicit_bzero(key, sizeof(key)); // wipe before unlocking
munlock(key, sizeof(key));
```

---

## mremap

```c
void *mremap(void *old_address, size_t old_size, size_t new_size, int flags, ... /* void *new_address */);
```

Resize or move an existing mapping. Linux-specific (not POSIX).

| Flag | Meaning |
|------|---------|
| `MREMAP_MAYMOVE` | Kernel may move the mapping to a new address if it can't grow in place |
| `MREMAP_FIXED` | Move to specific address (5th arg). Requires MREMAP_MAYMOVE. Unmaps anything at target. |
| `MREMAP_DONTUNMAP` | (Linux 5.7+) Don't unmap old location when moving. Old pages become inaccessible (PROT_NONE). Useful for UFFD. |

```c
// Grow a mapping
void *new_ptr = mremap(old_ptr, old_size, new_size, MREMAP_MAYMOVE);
if (new_ptr == MAP_FAILED) { perror("mremap"); }
// new_ptr may differ from old_ptr
```

---

## madvise

```c
int madvise(void *addr, size_t length, int advice);
```

Hint to the kernel about intended usage pattern.

| Advice | Effect |
|--------|--------|
| `MADV_NORMAL` | Default. No special treatment. |
| `MADV_SEQUENTIAL` | Expect sequential access. Aggressive read-ahead, quick freeing of already-read pages. |
| `MADV_RANDOM` | Expect random access. Disables read-ahead. |
| `MADV_WILLNEED` | Pre-fault pages (like MAP_POPULATE after the fact). Initiates read-ahead. |
| `MADV_DONTNEED` | Pages can be freed immediately. For anonymous private mappings, pages are zeroed on next access (effectively discards content). For shared/file mappings, marks for reclaim but content recoverable from file. |
| `MADV_FREE` | (Linux 4.5+) Lazy free — pages are freed when memory pressure exists. Faster than DONTNEED because no immediate work. Content may still be present on next access if not yet reclaimed. |
| `MADV_HUGEPAGE` | Enable transparent huge pages for this range. |
| `MADV_NOHUGEPAGE` | Disable transparent huge pages. |
| `MADV_DONTFORK` | Don't make this mapping available in child after fork(). Useful if mapping contains hardware DMA addresses. |
| `MADV_DOFORK` | Undo DONTFORK. |
| `MADV_MERGEABLE` | Enable KSM (Kernel Same-page Merging) for this range. Deduplicates identical pages. |
| `MADV_WIPEONFORK` | (Linux 4.14+) Zero this memory in the child after fork(). Ideal for sensitive data — child doesn't inherit secrets. |
| `MADV_COLD` | (Linux 5.4+) Hint that pages are not expected to be used soon. Deprioritizes for reclaim. |
| `MADV_PAGEOUT` | (Linux 5.4+) Actively page out this range. Forces swap-out. |

Security-relevant: `MADV_WIPEONFORK` is excellent for key material. `MADV_DONTNEED` on anonymous private pages is a way to zero memory without explicitly writing zeros.

---

## mincore

```c
int mincore(void *addr, size_t length, unsigned char *vec);
```

Determine which pages of a mapping are resident in RAM. `vec` must be large enough: `(length + PAGE_SIZE - 1) / PAGE_SIZE` bytes. Each byte's LSB: 1 = resident, 0 = not.

```c
size_t pages = (map_len + 4095) / 4096;
unsigned char *vec = malloc(pages);
mincore(map_addr, map_len, vec);
for (size_t i = 0; i < pages; i++) {
    if (vec[i] & 1) { /* page i is in RAM */ }
}
```

Historically used as a side-channel to detect page cache state of files (CVE-2019-5489). Modern kernels restrict mincore on file mappings to only report pages the process itself faulted in.

---

## memfd_create

```c
#include <sys/mman.h>

int memfd_create(const char *name, unsigned int flags);
```

Creates an anonymous file in memory. Returns a file descriptor. The file lives in RAM only — never touches a filesystem. Visible in `/proc/self/fd/N` and shows as `memfd:name` in `/proc/self/maps`.

| Flag | Effect |
|------|--------|
| `MFD_CLOEXEC` | Set close-on-exec. Always use this unless deliberately passing to exec'd child. |
| `MFD_ALLOW_SEALING` | Allow fcntl seals (F_SEAL_WRITE, F_SEAL_SHRINK, etc.) |
| `MFD_HUGETLB` | Use huge pages |
| `MFD_NOEXEC_SEAL` | (Linux 6.3+) Deny exec on this memfd. |

```c
int fd = memfd_create("payload", MFD_CLOEXEC);
write(fd, elf_data, elf_size);
```

### memfd + fexecve — Fileless Execution

Execute an ELF binary entirely from memory. Nothing written to disk. The classic pattern for in-memory execution of implants.

```c
#include <sys/mman.h>
#include <unistd.h>
#include <string.h>

// elf_buf = your ELF binary in memory, elf_len = its size
int memfd_exec(const void *elf_buf, size_t elf_len, char *const argv[], char *const envp[]) {
    int fd = memfd_create("", MFD_CLOEXEC);
    if (fd == -1) return -1;

    // Write the ELF to the memfd
    size_t written = 0;
    while (written < elf_len) {
        ssize_t n = write(fd, (const char *)elf_buf + written, elf_len - written);
        if (n == -1) { close(fd); return -1; }
        written += n;
    }

    // Execute it
    fexecve(fd, argv, envp);
    // If we get here, fexecve failed
    close(fd);
    return -1;
}
```

Detection: defenders look for `execve` on `/proc/self/fd/N` paths, or `memfd:` entries in `/proc/pid/maps`. Naming the memfd empty string `""` is less conspicuous than a descriptive name.

Alternative without fexecve (older kernels):
```c
char path[64];
snprintf(path, sizeof(path), "/proc/self/fd/%d", fd);
execve(path, argv, envp);
```

Some hardened kernels block exec on memfd entirely (vm.memfd_noexec sysctl, Linux 6.3+).

---

## brk / sbrk — Historical Heap Management

```c
#include <unistd.h>

int brk(void *addr);        // Set program break to addr
void *sbrk(intptr_t increment); // Increment program break by increment bytes
```

The program break is the end of the data segment. `sbrk(0)` returns current break. `sbrk(n)` extends it by n bytes. `brk` sets it absolutely.

Modern glibc `malloc` uses brk for small allocations and mmap for large ones (threshold typically 128KB, tunable via `mallopt(M_MMAP_THRESHOLD, ...)`). Direct use of brk/sbrk is rare outside custom allocators or shellcode.

```c
// Raw heap allocation via sbrk
void *chunk = sbrk(4096); // allocate 4096 bytes
if (chunk == (void *)-1) { /* OOM */ }
// No free — sbrk can only shrink if nothing else grew after you
```

---

## malloc / calloc / realloc / free — ptmalloc2 Internals

glibc uses ptmalloc2 (derived from dlmalloc). Understanding the internals is critical for heap exploitation.

### Chunk Layout

Every allocation is wrapped in a `malloc_chunk`:

```
┌────────────────────────────────┐
│ prev_size (if previous free)   │  8 bytes (only valid if prev chunk is free)
├────────────────────────────────┤
│ size | A | M | P               │  8 bytes (chunk size + 3 flag bits)
├────────────────────────────────┤
│ user data starts here          │  ← pointer returned by malloc
│ ...                            │
│ (if free: fd pointer)          │
│ (if free: bk pointer)          │
└────────────────────────────────┘
```

Size field low 3 bits:
- **P** (PREV_INUSE, 0x1): previous chunk is allocated (not free)
- **M** (IS_MMAPPED, 0x2): chunk was mmap'd (not from arena)
- **A** (NON_MAIN_ARENA, 0x4): chunk belongs to a thread arena

Minimum chunk size: 32 bytes on 64-bit (16 bytes header + 16 bytes minimum data, aligned to 16).

### Bins

| Bin Type | Size Range (64-bit) | Structure | Count |
|----------|-------------------|-----------|-------|
| Fast bins | 32–160 bytes (10 sizes) | Singly-linked LIFO | 10 |
| Small bins | 32–1008 bytes | Doubly-linked FIFO | 62 |
| Large bins | 1024+ bytes | Doubly-linked, sorted by size | 63 |
| Unsorted bin | Any freed chunk (temporary) | Doubly-linked | 1 |
| Tcache | Per-thread, 64 bins (24–1032 bytes) | Singly-linked LIFO | 64 per thread |

**Tcache** (thread-local cache, glibc 2.26+): Each thread has up to 64 bins, each holding up to 7 chunks. First check on malloc, first destination on free. No locking — fast. Simplified metadata makes it a popular exploitation target (tcache poisoning).

**Fast bins**: No coalescing, no doubly-linked unlink. LIFO. Consolidated on `malloc_consolidate()` (triggered by large allocations or explicit calls).

### Key Functions

```c
void *malloc(size_t size);    // Allocate at least size bytes, uninitialized
void *calloc(size_t n, size_t size); // Allocate n*size, zero-initialized, checks overflow
void *realloc(void *ptr, size_t size); // Resize. May move. realloc(NULL,n)==malloc(n). realloc(p,0)==free(p) (deprecated behavior)
void free(void *ptr);         // Free chunk. NULL is a no-op.
```

### mallopt Tunable Parameters

```c
#include <malloc.h>
mallopt(M_MMAP_THRESHOLD, 256*1024); // mmap for allocs >= this size
mallopt(M_TRIM_THRESHOLD, 128*1024); // Threshold for returning memory to OS
mallopt(M_ARENA_MAX, 2);             // Max arenas (limits memory overhead for many threads)
```

### malloc_usable_size

```c
size_t malloc_usable_size(void *ptr);
```

Returns actual usable size of an allocation (may be larger than requested due to alignment/minimum size).

---

## Allocator Alternatives

### mmap for Large Allocations

malloc already does this above M_MMAP_THRESHOLD. Direct mmap gives you:
- Page-aligned addresses
- Exact control over permissions
- munmap returns memory immediately (no fragmentation)
- MAP_POPULATE for no page faults

### Custom Arena Allocator

```c
typedef struct {
    void *base;
    size_t capacity;
    size_t used;
} arena_t;

arena_t arena_create(size_t capacity) {
    void *base = mmap(NULL, capacity, PROT_READ | PROT_WRITE,
                      MAP_PRIVATE | MAP_ANONYMOUS, -1, 0);
    return (arena_t){ .base = base, .capacity = capacity, .used = 0 };
}

void *arena_alloc(arena_t *a, size_t size) {
    size = (size + 15) & ~15; // align to 16
    if (a->used + size > a->capacity) return NULL;
    void *ptr = (char *)a->base + a->used;
    a->used += size;
    return ptr;
}

void arena_reset(arena_t *a) {
    a->used = 0;
    madvise(a->base, a->capacity, MADV_DONTNEED); // release physical pages
}

void arena_destroy(arena_t *a) {
    munmap(a->base, a->capacity);
}
```

No free() calls needed — just reset or destroy the whole arena. Ideal for request-scoped or phase-scoped allocations. Zero fragmentation.

---

## /proc/self/maps — Memory Layout

```
address           perms offset  dev   inode  pathname
559a3c000000-559a3c001000 r--p 00000000 08:01 1234567 /usr/bin/foo
559a3c001000-559a3c002000 r-xp 00001000 08:01 1234567 /usr/bin/foo
559a3c002000-559a3c003000 r--p 00002000 08:01 1234567 /usr/bin/foo
559a3c003000-559a3c004000 rw-p 00002000 08:01 1234567 /usr/bin/foo
559a3c400000-559a3c421000 rw-p 00000000 00:00 0       [heap]
7f3a12000000-7f3a12021000 rw-p 00000000 00:00 0
7ffd4c9e1000-7ffd4ca02000 rw-p 00000000 00:00 0       [stack]
7ffd4cb9e000-7ffd4cba2000 r--p 00000000 00:00 0       [vvar]
7ffd4cba2000-7ffd4cba4000 r-xp 00000000 00:00 0       [vdso]
```

Permissions: `r` read, `w` write, `x` exec, `p` private (CoW), `s` shared.

### Parsing /proc/self/maps

```c
#include <stdio.h>
#include <stdint.h>

typedef struct {
    uintptr_t start;
    uintptr_t end;
    char perms[5];
    char pathname[256];
} map_entry_t;

int parse_maps(map_entry_t *entries, size_t max_entries) {
    FILE *f = fopen("/proc/self/maps", "r");
    if (!f) return -1;

    int count = 0;
    char line[512];
    while (fgets(line, sizeof(line), f) && count < (int)max_entries) {
        map_entry_t *e = &entries[count];
        e->pathname[0] = '\0';
        unsigned long start, end;
        int offset, dev_major, dev_minor;
        unsigned long inode;
        int n = sscanf(line, "%lx-%lx %4s %x %x:%x %lu %255[^\n]",
                       &start, &end, e->perms, &offset,
                       &dev_major, &dev_minor, &inode, e->pathname);
        if (n >= 7) {
            e->start = start;
            e->end = end;
            count++;
        }
    }
    fclose(f);
    return count;
}

// Find a specific mapping
uintptr_t find_mapping(const char *name) {
    map_entry_t entries[256];
    int n = parse_maps(entries, 256);
    for (int i = 0; i < n; i++) {
        if (strstr(entries[i].pathname, name))
            return entries[i].start;
    }
    return 0;
}
```

---

## Position-Independent Shellcode Using mmap

Shellcode that allocates its own RWX memory via raw syscall (no libc dependency):

```c
// x86-64 shellcode concept — allocate RWX page via syscall
// syscall number for mmap: 9
// rdi = addr (0 = NULL)
// rsi = length
// rdx = prot (PROT_READ|PROT_WRITE|PROT_EXEC = 7)
// r10 = flags (MAP_PRIVATE|MAP_ANONYMOUS = 0x22)
// r8  = fd (-1)
// r9  = offset (0)

// In position-independent assembly:
//   xor rdi, rdi          ; addr = NULL
//   mov rsi, 0x1000       ; 4096 bytes
//   mov rdx, 7            ; PROT_READ|PROT_WRITE|PROT_EXEC
//   mov r10, 0x22         ; MAP_PRIVATE|MAP_ANONYMOUS
//   mov r8, -1            ; fd = -1 (mov r8, 0xffffffffffffffff or xor+dec)
//   xor r9, r9            ; offset = 0
//   mov rax, 9            ; __NR_mmap
//   syscall               ; rax = address of new RWX page
```

For NULL-free shellcode: use `xor` to zero registers, `push/pop` for small constants, `lea` for address-relative references.

---

## Anonymous Shared Memory Between Processes

```c
#include <sys/mman.h>
#include <sys/wait.h>
#include <unistd.h>
#include <stdio.h>
#include <string.h>

int main(void) {
    // Shared anonymous mapping — survives fork, both processes see same physical pages
    size_t size = 4096;
    int *shared = mmap(NULL, size, PROT_READ | PROT_WRITE,
                       MAP_SHARED | MAP_ANONYMOUS, -1, 0);
    if (shared == MAP_FAILED) return 1;

    shared[0] = 0; // counter

    pid_t pid = fork();
    if (pid == 0) {
        // Child: increment counter
        __atomic_add_fetch(&shared[0], 1, __ATOMIC_SEQ_CST);
        _exit(0);
    }
    waitpid(pid, NULL, 0);
    printf("counter = %d\n", shared[0]); // prints 1

    munmap(shared, size);
    return 0;
}
```

For named shared memory between unrelated processes, use `shm_open` + `ftruncate` + `mmap`:

```c
int fd = shm_open("/myshm", O_CREAT | O_RDWR, 0600);
ftruncate(fd, 4096);
void *p = mmap(NULL, 4096, PROT_READ | PROT_WRITE, MAP_SHARED, fd, 0);
close(fd);
// ... use p ...
shm_unlink("/myshm"); // remove the name when done
```

Link with `-lrt`.

---

## Full Example: RWX Allocation, Write Code, Execute

```c
#include <sys/mman.h>
#include <string.h>
#include <stdio.h>

int main(void) {
    // x86-64: return 42
    // mov eax, 42; ret
    unsigned char code[] = {
        0xb8, 0x2a, 0x00, 0x00, 0x00, // mov eax, 42
        0xc3                            // ret
    };

    size_t page_size = 4096;

    // Method 1: Allocate RW, write, mprotect to RX (W^X compliant)
    void *mem = mmap(NULL, page_size, PROT_READ | PROT_WRITE,
                     MAP_PRIVATE | MAP_ANONYMOUS, -1, 0);
    if (mem == MAP_FAILED) { perror("mmap"); return 1; }

    memcpy(mem, code, sizeof(code));

    // Remove write, add exec
    if (mprotect(mem, page_size, PROT_READ | PROT_EXEC) == -1) {
        perror("mprotect");
        return 1;
    }

    // Cast to function pointer and call
    int (*func)(void) = (int (*)(void))mem;
    int result = func();
    printf("result = %d\n", result); // 42

    munmap(mem, page_size);

    // Method 2: Direct RWX (works on permissive systems)
    void *rwx = mmap(NULL, page_size, PROT_READ | PROT_WRITE | PROT_EXEC,
                     MAP_PRIVATE | MAP_ANONYMOUS, -1, 0);
    if (rwx == MAP_FAILED) { perror("mmap rwx"); return 1; }

    memcpy(rwx, code, sizeof(code));

    // __builtin___clear_cache is needed on ARM/MIPS — x86 has coherent I/D cache
    // __builtin___clear_cache(rwx, (char *)rwx + sizeof(code));

    result = ((int (*)(void))rwx)();
    printf("result = %d\n", result); // 42

    munmap(rwx, page_size);
    return 0;
}
```

### Compile and test:
```bash
gcc -o rwx_test rwx_test.c
# If SELinux denies: setsebool -P allow_execmem 1
# Or: setenforce 0 (permissive mode, testing only)
```

---

## Syscall Numbers (x86-64)

Quick reference for raw syscall usage in shellcode/assembly:

| Syscall | Number | Args |
|---------|--------|------|
| `mmap` | 9 | addr, length, prot, flags, fd, offset |
| `mprotect` | 10 | addr, len, prot |
| `munmap` | 11 | addr, length |
| `brk` | 12 | addr |
| `mremap` | 25 | old_addr, old_size, new_size, flags, new_addr |
| `msync` | 26 | addr, length, flags |
| `mincore` | 27 | addr, length, vec |
| `madvise` | 28 | addr, length, advice |
| `mlock` | 149 | addr, len |
| `munlock` | 150 | addr, len |
| `mlockall` | 151 | flags |
| `munlockall` | 152 | — |
| `memfd_create` | 319 | name, flags |

---

## Notes

- **Page size**: Almost always 4096 on x86-64. Get it with `sysconf(_SC_PAGESIZE)` or `getpagesize()`. All mmap addresses and lengths should be page-aligned.
- **Overcommit**: Linux overcommits by default (`/proc/sys/vm/overcommit_memory` = 0). mmap may succeed but actual access can OOM-kill you. Set to 2 for strict accounting.
- **ASLR**: mmap addresses are randomized. Check `/proc/sys/kernel/randomize_va_space` (0=off, 1=stack/libs, 2=full including brk).
- **Transparent Huge Pages**: `/sys/kernel/mm/transparent_hugepage/enabled`. Can cause latency spikes. Use `madvise(MADV_NOHUGEPAGE)` to opt out per-mapping.
