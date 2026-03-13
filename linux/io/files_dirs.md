# Linux File and Directory Operations — Systems Programming Reference

## open / openat

```c
#include <fcntl.h>
#include <sys/stat.h>

int open(const char *pathname, int flags);
int open(const char *pathname, int flags, mode_t mode);  // when O_CREAT or O_TMPFILE
int openat(int dirfd, const char *pathname, int flags);
int openat(int dirfd, const char *pathname, int flags, mode_t mode);
```

Returns fd on success, -1 on error. `openat` resolves relative paths against `dirfd` instead of CWD. Use `AT_FDCWD` for CWD behavior.

### Access Mode Flags (exactly one required)

| Flag | Value | Meaning |
|------|-------|---------|
| `O_RDONLY` | 0 | Read only |
| `O_WRONLY` | 1 | Write only |
| `O_RDWR` | 2 | Read and write |

### Creation and Status Flags

| Flag | Description |
|------|-------------|
| `O_CREAT` | Create file if it doesn't exist. Requires `mode` argument. |
| `O_EXCL` | With O_CREAT: fail if file exists (atomic create-if-not-exists). |
| `O_TRUNC` | Truncate file to zero length on open. |
| `O_APPEND` | Writes always append to end. Atomic on local filesystems (single write() call). |
| `O_NONBLOCK` | Non-blocking mode. For FIFOs: open returns immediately even if no reader/writer. For regular files: usually no effect (use io_uring for async file I/O). |
| `O_CLOEXEC` | Close fd on exec. **Always use this** unless deliberately passing fd to child. Prevents fd leaks and race conditions. |
| `O_DIRECTORY` | Fail if not a directory. Used with openat for safe directory traversal. |
| `O_NOFOLLOW` | Fail if pathname is a symlink. Prevents symlink attacks. |
| `O_TMPFILE` | Create unnamed temporary file. `pathname` must be a directory (the tmpdir). No directory entry created — file vanishes on close. Requires `mode`. Can be linked later with `linkat`. |
| `O_PATH` | Get a reference to the file without actually opening it for I/O. The fd can be used with `*at()` functions, `fstat`, and `/proc/self/fd/N`, but not read/write. Minimal permission check. |
| `O_NOCTTY` | If opening a terminal device, don't make it the controlling terminal. Relevant for daemons. |
| `O_SYNC` | Synchronous I/O: every write() waits until data and metadata are on disk. Equivalent to write() + fsync() per call. Slow. |
| `O_DSYNC` | Data-synchronous: every write() waits until data is on disk, but metadata may lag. Faster than O_SYNC for overwrites. |
| `O_DIRECT` | Bypass page cache. DMA directly between user buffer and disk. Buffer must be aligned (typically 512-byte or 4K). For databases and tools needing predictable I/O. |
| `O_NOATIME` | Don't update access time on read. Requires file owner or CAP_FOWNER. Reduces disk writes. |
| `O_LARGEFILE` | Allow files >2GB on 32-bit systems. On 64-bit, always implicit. |

### mode_t Values

Octal or macro constants. Applied when creating (O_CREAT / O_TMPFILE), ANDed with ~umask.

```c
// Common modes
0644  // rw-r--r-- (files)
0755  // rwxr-xr-x (executables/dirs)
0600  // rw------- (secrets)
0700  // rwx------ (private dirs)

// Macros: S_IRUSR, S_IWUSR, S_IXUSR, S_IRGRP, S_IWGRP, S_IXGRP, S_IROTH, S_IWOTH, S_IXOTH
// S_ISUID (04000), S_ISGID (02000), S_ISVTX (01000 — sticky bit)
```

### openat Use Case — Safe Directory Traversal

```c
// Open a directory, then open files relative to it — immune to TOCTOU on the directory path
int dirfd = open("/proc/1234", O_RDONLY | O_DIRECTORY | O_CLOEXEC);
int fd = openat(dirfd, "status", O_RDONLY | O_CLOEXEC);
// Even if /proc/1234 is a symlink that changes between calls, dirfd pins the original
close(dirfd);
```

### O_TMPFILE — Anonymous Temporary Files

```c
int fd = open("/tmp", O_TMPFILE | O_RDWR | O_CLOEXEC, 0600);
// Write data...
// To persist: linkat(fd, "", AT_FDCWD, "/tmp/final_name", AT_EMPTY_PATH);
// Otherwise: close(fd) and it's gone. No cleanup needed.
```

Requires filesystem support (ext4, xfs, btrfs — yes. tmpfs — yes. NFS — no).

---

## read / write

```c
ssize_t read(int fd, void *buf, size_t count);
ssize_t write(int fd, const void *buf, size_t count);
```

Return bytes transferred, 0 on EOF (read), -1 on error. **Partial reads/writes are normal** — always loop.

### Robust Read/Write with EINTR Handling

```c
ssize_t read_full(int fd, void *buf, size_t count) {
    size_t total = 0;
    while (total < count) {
        ssize_t n = read(fd, (char *)buf + total, count - total);
        if (n == -1) {
            if (errno == EINTR) continue; // interrupted by signal, retry
            return -1;
        }
        if (n == 0) break; // EOF
        total += n;
    }
    return total;
}

ssize_t write_full(int fd, const void *buf, size_t count) {
    size_t total = 0;
    while (total < count) {
        ssize_t n = write(fd, (const char *)buf + total, count - total);
        if (n == -1) {
            if (errno == EINTR) continue;
            return -1;
        }
        total += n;
    }
    return total;
}
```

### readv / writev — Scatter/Gather I/O

```c
#include <sys/uio.h>

struct iovec iov[2];
iov[0].iov_base = header;
iov[0].iov_len = header_len;
iov[1].iov_base = payload;
iov[1].iov_len = payload_len;

ssize_t n = writev(fd, iov, 2); // Atomic write of both buffers
```

Avoids memcpy to assemble a contiguous buffer. Single syscall, atomic for pipes/sockets (if total <= PIPE_BUF).

---

## pread / pwrite — Positioned I/O

```c
ssize_t pread(int fd, void *buf, size_t count, off_t offset);
ssize_t pwrite(int fd, const void *buf, size_t count, off_t offset);
```

Read/write at a specific offset without changing the file position. Thread-safe — multiple threads can pread/pwrite the same fd concurrently without racing on the offset. Essential for concurrent file access.

---

## lseek

```c
off_t lseek(int fd, off_t offset, int whence);
```

| Whence | Position set to |
|--------|----------------|
| `SEEK_SET` | `offset` bytes from start |
| `SEEK_CUR` | Current position + `offset` |
| `SEEK_END` | File size + `offset` (offset usually 0 or negative) |
| `SEEK_DATA` | Next data region at or after `offset` (for sparse files) |
| `SEEK_HOLE` | Next hole at or after `offset` (for sparse files) |

Returns new offset on success, (off_t)-1 on error. `lseek(fd, 0, SEEK_CUR)` returns current position without moving.

### Sparse Files

```c
int fd = open("sparse", O_CREAT | O_WRONLY | O_CLOEXEC, 0644);
lseek(fd, 1024*1024*1024, SEEK_SET); // seek to 1GB
write(fd, "x", 1);                   // file is 1GB+1 but only 1 block on disk
```

Iterate data/holes:
```c
off_t pos = 0;
while (1) {
    off_t data = lseek(fd, pos, SEEK_DATA);
    if (data == -1) break;
    off_t hole = lseek(fd, data, SEEK_HOLE);
    printf("data region: %ld - %ld\n", data, hole);
    pos = hole;
}
```

---

## stat / fstat / lstat

```c
#include <sys/stat.h>

int stat(const char *pathname, struct stat *statbuf);   // follows symlinks
int lstat(const char *pathname, struct stat *statbuf);  // does NOT follow symlinks
int fstat(int fd, struct stat *statbuf);                // by fd
int fstatat(int dirfd, const char *pathname, struct stat *statbuf, int flags); // AT_SYMLINK_NOFOLLOW, AT_EMPTY_PATH
```

### struct stat Fields

```c
struct stat {
    dev_t     st_dev;     // Device ID containing file
    ino_t     st_ino;     // Inode number
    mode_t    st_mode;    // File type and permissions
    nlink_t   st_nlink;   // Number of hard links
    uid_t     st_uid;     // Owner UID
    gid_t     st_gid;     // Owner GID
    dev_t     st_rdev;    // Device ID (if special file)
    off_t     st_size;    // Size in bytes (for regular files, symlink target length)
    blksize_t st_blksize; // Preferred I/O block size
    blkcnt_t  st_blocks;  // Number of 512-byte blocks allocated
    struct timespec st_atim; // Last access time
    struct timespec st_mtim; // Last modification time
    struct timespec st_ctim; // Last status change time (NOT creation time)
};
// Backward compat macros: st_atime = st_atim.tv_sec, etc.
```

### File Type Macros (applied to st_mode)

| Macro | Tests for |
|-------|-----------|
| `S_ISREG(m)` | Regular file |
| `S_ISDIR(m)` | Directory |
| `S_ISLNK(m)` | Symbolic link (only via lstat) |
| `S_ISCHR(m)` | Character device |
| `S_ISBLK(m)` | Block device |
| `S_ISFIFO(m)` | FIFO/named pipe |
| `S_ISSOCK(m)` | Socket |

```c
struct stat st;
if (lstat(path, &st) == -1) { perror("lstat"); return; }

if (S_ISLNK(st.st_mode)) printf("symlink\n");
else if (S_ISDIR(st.st_mode)) printf("directory\n");
else if (S_ISREG(st.st_mode)) printf("regular file, %ld bytes\n", st.st_size);

// Permission check
if (st.st_mode & S_ISUID) printf("setuid!\n");
if (st.st_mode & S_ISGID) printf("setgid!\n");

// Time with nanosecond precision
printf("modified: %ld.%09ld\n", st.st_mtim.tv_sec, st.st_mtim.tv_nsec);
```

---

## chmod / fchmod, chown / fchown / lchown

```c
int chmod(const char *pathname, mode_t mode);   // follows symlinks
int fchmod(int fd, mode_t mode);
int fchmodat(int dirfd, const char *pathname, mode_t mode, int flags); // AT_SYMLINK_NOFOLLOW

int chown(const char *pathname, uid_t owner, gid_t group);  // follows symlinks
int fchown(int fd, uid_t owner, gid_t group);
int lchown(const char *pathname, uid_t owner, gid_t group); // does NOT follow symlinks
```

Pass -1 for owner or group to leave unchanged. Only root can chown to another user. Non-root chown clears setuid/setgid bits.

---

## link / symlink / readlink / unlink / rename

```c
int link(const char *oldpath, const char *newpath);        // Hard link
int symlink(const char *target, const char *linkpath);     // Symbolic link
ssize_t readlink(const char *pathname, char *buf, size_t bufsiz); // Read symlink target
int unlink(const char *pathname);                          // Remove directory entry
int rename(const char *oldpath, const char *newpath);      // Atomic rename
```

`readlink` does NOT null-terminate. Always:
```c
char buf[PATH_MAX];
ssize_t len = readlink(path, buf, sizeof(buf) - 1);
if (len == -1) { perror("readlink"); return; }
buf[len] = '\0';
```

`rename` is atomic on the same filesystem. Cross-filesystem rename fails with EXDEV — must copy + unlink.

`linkat`, `symlinkat`, `readlinkat`, `unlinkat`, `renameat2` — *at variants for dirfd-relative operations.

`renameat2` flags:
- `RENAME_NOREPLACE` — fail if newpath exists (atomic create-if-not-exists)
- `RENAME_EXCHANGE` — atomically swap two paths
- `RENAME_WHITEOUT` — overlayfs whiteout

---

## mkdir / rmdir

```c
int mkdir(const char *pathname, mode_t mode);
int mkdirat(int dirfd, const char *pathname, mode_t mode);
int rmdir(const char *pathname); // Must be empty
```

Recursive mkdir:
```c
int mkdir_p(const char *path, mode_t mode) {
    char tmp[PATH_MAX];
    snprintf(tmp, sizeof(tmp), "%s", path);
    for (char *p = tmp + 1; *p; p++) {
        if (*p == '/') {
            *p = '\0';
            mkdir(tmp, mode); // ignore EEXIST
            *p = '/';
        }
    }
    return mkdir(tmp, mode);
}
```

---

## opendir / readdir / closedir

```c
#include <dirent.h>

DIR *opendir(const char *name);
DIR *fdopendir(int fd);
struct dirent *readdir(DIR *dirp);
int closedir(DIR *dirp);
```

### struct dirent

```c
struct dirent {
    ino_t  d_ino;       // Inode number
    off_t  d_off;       // Offset to next dirent (opaque)
    unsigned short d_reclen; // Length of this record
    unsigned char  d_type;   // File type (not all filesystems fill this)
    char   d_name[256]; // Null-terminated filename
};
```

`d_type` values: `DT_REG`, `DT_DIR`, `DT_LNK`, `DT_FIFO`, `DT_SOCK`, `DT_CHR`, `DT_BLK`, `DT_UNKNOWN`. If `DT_UNKNOWN`, fall back to stat().

```c
DIR *dir = opendir("/proc");
if (!dir) { perror("opendir"); return; }

struct dirent *ent;
while ((ent = readdir(dir)) != NULL) {
    if (ent->d_name[0] == '.') continue; // skip . and ..
    printf("%s (type=%d, ino=%lu)\n", ent->d_name, ent->d_type, ent->d_ino);
}
closedir(dir);
```

---

## getdents64 — Raw Syscall Directory Reading

Faster than opendir/readdir — single syscall fills buffer with multiple entries. No libc overhead. Useful for scanning large directories (e.g., /proc for process enumeration).

```c
#include <fcntl.h>
#include <unistd.h>
#include <sys/syscall.h>
#include <linux/types.h>

struct linux_dirent64 {
    __u64        d_ino;
    __s64        d_off;
    unsigned short d_reclen;
    unsigned char  d_type;
    char           d_name[];
};

void list_dir(const char *path) {
    int fd = open(path, O_RDONLY | O_DIRECTORY | O_CLOEXEC);
    if (fd == -1) return;

    char buf[8192];
    for (;;) {
        long nread = syscall(SYS_getdents64, fd, buf, sizeof(buf));
        if (nread <= 0) break;

        for (long off = 0; off < nread; ) {
            struct linux_dirent64 *d = (struct linux_dirent64 *)(buf + off);
            // d->d_name, d->d_type, d->d_ino available
            printf("%s\n", d->d_name);
            off += d->d_reclen;
        }
    }
    close(fd);
}
```

---

## fcntl

```c
#include <fcntl.h>
int fcntl(int fd, int cmd, ...);
```

### File Descriptor Flags

```c
// Get/set close-on-exec
int flags = fcntl(fd, F_GETFD);
fcntl(fd, F_SETFD, flags | FD_CLOEXEC);

// Duplicate fd with close-on-exec
int newfd = fcntl(fd, F_DUPFD_CLOEXEC, 0); // lowest available fd >= 0
```

### File Status Flags

```c
// Get current flags
int flags = fcntl(fd, F_GETFL);

// Add O_NONBLOCK
fcntl(fd, F_SETFL, flags | O_NONBLOCK);

// Remove O_NONBLOCK
fcntl(fd, F_SETFL, flags & ~O_NONBLOCK);
```

Only some flags are changeable: O_APPEND, O_NONBLOCK, O_ASYNC, O_DIRECT, O_NOATIME. O_RDONLY/O_WRONLY/O_RDWR cannot be changed.

### Advisory File Locking (POSIX / fcntl)

```c
struct flock fl = {
    .l_type   = F_WRLCK,    // F_RDLCK, F_WRLCK, F_UNLCK
    .l_whence = SEEK_SET,
    .l_start  = 0,
    .l_len    = 0,           // 0 = entire file
    .l_pid    = 0            // filled by F_GETLK
};

// Try lock (non-blocking)
if (fcntl(fd, F_SETLK, &fl) == -1) {
    if (errno == EACCES || errno == EAGAIN) { /* locked by another */ }
}

// Blocking lock
fcntl(fd, F_SETLKW, &fl); // waits until lock available

// Check who holds the lock
fl.l_type = F_WRLCK;
fcntl(fd, F_GETLK, &fl);
if (fl.l_type != F_UNLCK) {
    printf("locked by pid %d\n", fl.l_pid);
}

// Unlock
fl.l_type = F_UNLCK;
fcntl(fd, F_SETLK, &fl);
```

fcntl locks are per-process (not per-fd). Closing ANY fd to the same file releases all locks. They are also not inherited across fork.

### OFD Locks (Open File Description Locks, Linux 3.15+)

Use `F_OFD_SETLK`, `F_OFD_SETLKW`, `F_OFD_GETLK`. These are per-open-file-description (not per-process). Inherited across fork/dup. Set `l_pid = 0`.

---

## dup / dup2 / dup3

```c
int dup(int oldfd);                        // Duplicate to lowest available fd
int dup2(int oldfd, int newfd);            // Duplicate to specific fd (closes newfd first)
int dup3(int oldfd, int newfd, int flags); // Like dup2 with O_CLOEXEC flag
```

Classic fd redirection:
```c
// Redirect stdout to a file
int fd = open("log.txt", O_WRONLY | O_CREAT | O_TRUNC | O_CLOEXEC, 0644);
dup2(fd, STDOUT_FILENO); // now printf() writes to log.txt
close(fd); // original fd no longer needed
```

---

## File Locking Summary

| Method | Granularity | Scope | Inherited on fork | Mandatory? |
|--------|-------------|-------|-------------------|------------|
| `flock()` | Whole file | Per open-file-description | Yes (shared via dup/fork) | No (advisory) |
| `fcntl()` POSIX locks | Byte range | Per process | No | Optional (mount -o mand) |
| `fcntl()` OFD locks | Byte range | Per open-file-description | Yes | No |
| `lockf()` | Byte range from current pos | Wrapper around fcntl | No | No |

```c
#include <sys/file.h>

// flock — simple whole-file lock
flock(fd, LOCK_EX);          // Exclusive (write) lock, blocking
flock(fd, LOCK_SH);          // Shared (read) lock, blocking
flock(fd, LOCK_EX | LOCK_NB); // Non-blocking, returns EWOULDBLOCK
flock(fd, LOCK_UN);          // Unlock
```

---

## sendfile — Zero-Copy File Transfer

```c
#include <sys/sendfile.h>

ssize_t sendfile(int out_fd, int in_fd, off_t *offset, size_t count);
```

Transfers data between file descriptors in kernel space — no user-space buffer. Originally out_fd had to be a socket; since Linux 2.6.33, can be any file.

```c
// Send entire file over socket
struct stat st;
fstat(in_fd, &st);
off_t offset = 0;
size_t remaining = st.st_size;
while (remaining > 0) {
    ssize_t sent = sendfile(sock_fd, in_fd, &offset, remaining);
    if (sent == -1) {
        if (errno == EINTR || errno == EAGAIN) continue;
        break;
    }
    remaining -= sent;
}
```

---

## splice / tee / vmsplice — Zero-Copy Pipe Operations

```c
#include <fcntl.h>

ssize_t splice(int fd_in, off_t *off_in, int fd_out, off_t *off_out, size_t len, unsigned int flags);
ssize_t tee(int fd_in, int fd_out, size_t len, unsigned int flags);
ssize_t vmsplice(int fd, const struct iovec *iov, size_t nr_segs, unsigned int flags);
```

At least one of fd_in/fd_out must be a pipe.

| Function | Purpose |
|----------|---------|
| `splice` | Move data between a pipe and a file/socket (zero-copy) |
| `tee` | Duplicate data between two pipes (zero-copy, data stays in source pipe) |
| `vmsplice` | Move data from user-space memory into a pipe (zero-copy with SPLICE_F_GIFT) |

Flags: `SPLICE_F_MOVE` (hint to move pages), `SPLICE_F_NONBLOCK`, `SPLICE_F_MORE` (more data coming), `SPLICE_F_GIFT` (vmsplice: give pages to kernel).

```c
// Proxy: splice from socket to pipe, then pipe to another socket
int pipefd[2];
pipe(pipefd);
splice(client_fd, NULL, pipefd[1], NULL, 65536, SPLICE_F_MOVE);
splice(pipefd[0], NULL, server_fd, NULL, 65536, SPLICE_F_MOVE);
```

---

## inotify — File Monitoring

```c
#include <sys/inotify.h>

int inotify_init1(int flags);     // flags: IN_NONBLOCK, IN_CLOEXEC
int inotify_add_watch(int fd, const char *pathname, uint32_t mask);
int inotify_rm_watch(int fd, int wd);
```

### Event Masks

| Mask | Trigger |
|------|---------|
| `IN_CREATE` | File/dir created in watched dir |
| `IN_DELETE` | File/dir deleted from watched dir |
| `IN_DELETE_SELF` | Watched file/dir itself deleted |
| `IN_MODIFY` | File content modified |
| `IN_CLOSE_WRITE` | File opened for writing closed |
| `IN_CLOSE_NOWRITE` | File opened read-only closed |
| `IN_OPEN` | File opened |
| `IN_MOVED_FROM` | File moved out of watched dir |
| `IN_MOVED_TO` | File moved into watched dir |
| `IN_ATTRIB` | Metadata changed (permissions, timestamps, xattrs, link count) |
| `IN_ACCESS` | File read |
| `IN_MOVE_SELF` | Watched file/dir moved |
| `IN_ISDIR` | Event is for a directory (set in returned events) |
| `IN_ONESHOT` | Remove watch after first event |
| `IN_EXCL_UNLINK` | Don't generate events for unlinked files |

### Reading Events

```c
int fd = inotify_init1(IN_NONBLOCK | IN_CLOEXEC);
int wd = inotify_add_watch(fd, "/tmp", IN_CREATE | IN_DELETE | IN_MODIFY);

char buf[4096] __attribute__((aligned(__alignof__(struct inotify_event))));
for (;;) {
    ssize_t len = read(fd, buf, sizeof(buf));
    if (len == -1) {
        if (errno == EAGAIN) break; // no more events
        perror("read");
        break;
    }

    for (char *ptr = buf; ptr < buf + len; ) {
        struct inotify_event *event = (struct inotify_event *)ptr;
        if (event->mask & IN_CREATE) printf("created: %s\n", event->name);
        if (event->mask & IN_DELETE) printf("deleted: %s\n", event->name);
        if (event->mask & IN_MODIFY) printf("modified: %s\n", event->name);
        ptr += sizeof(struct inotify_event) + event->len;
    }
}
```

inotify fd is pollable — integrates with epoll. Does NOT watch subdirectories recursively — must add watches for each subdirectory manually.

---

## fanotify — Filesystem-Wide Monitoring

```c
#include <sys/fanotify.h>

int fanotify_init(unsigned int flags, unsigned int event_f_flags);
int fanotify_mark(int fanotify_fd, unsigned int flags, uint64_t mask, int dirfd, const char *pathname);
```

Requires `CAP_SYS_ADMIN` (or CAP_AUDIT for some marks). Can monitor entire mount points, not just individual files/dirs.

fanotify_init flags: `FAN_CLASS_NOTIF` (notification only), `FAN_CLASS_CONTENT` (can inspect/modify), `FAN_CLASS_PRE_CONTENT` (before content available). Combine with `FAN_CLOEXEC`, `FAN_NONBLOCK`, `FAN_REPORT_FID` (report file handles instead of fds, Linux 5.1+).

fanotify_mark flags: `FAN_MARK_ADD`, `FAN_MARK_REMOVE`, `FAN_MARK_FLUSH`. Target: `FAN_MARK_MOUNT` (entire mount), `FAN_MARK_FILESYSTEM` (entire filesystem, Linux 4.20+).

Event masks: `FAN_ACCESS`, `FAN_MODIFY`, `FAN_CLOSE_WRITE`, `FAN_CLOSE_NOWRITE`, `FAN_OPEN`, `FAN_OPEN_PERM` (permission event — can deny), `FAN_ACCESS_PERM`, `FAN_OPEN_EXEC_PERM` (Linux 5.0+, can deny exec), `FAN_CREATE`, `FAN_DELETE`, `FAN_MOVE` (Linux 5.1+ with FAN_REPORT_FID).

```c
int fan_fd = fanotify_init(FAN_CLASS_NOTIF | FAN_CLOEXEC, O_RDONLY | O_CLOEXEC);
fanotify_mark(fan_fd, FAN_MARK_ADD | FAN_MARK_MOUNT,
              FAN_OPEN | FAN_CLOSE_WRITE, AT_FDCWD, "/");
// Read events similar to inotify, struct fanotify_event_metadata
```

---

## Extended Attributes (xattr)

```c
#include <sys/xattr.h>

ssize_t getxattr(const char *path, const char *name, void *value, size_t size);
int setxattr(const char *path, const char *name, const void *value, size_t size, int flags);
int removexattr(const char *path, const char *name);
ssize_t listxattr(const char *path, char *list, size_t size);
// Also: lgetxattr, fgetxattr, etc. (l = no follow symlink, f = by fd)
```

Namespaces: `user.` (anyone), `security.` (SELinux labels, capabilities), `trusted.` (CAP_SYS_ADMIN), `system.` (ACLs).

```c
// Set a custom attribute
setxattr("/tmp/file", "user.hidden", "true", 4, 0);

// List all attributes
char list[1024];
ssize_t len = listxattr("/tmp/file", list, sizeof(list));
for (char *p = list; p < list + len; p += strlen(p) + 1) {
    printf("attr: %s\n", p);
}
```

`flags` for setxattr: `XATTR_CREATE` (fail if exists), `XATTR_REPLACE` (fail if doesn't exist), 0 (create or replace).

---

## Temporary Files

```c
#include <stdlib.h>

// mkstemp — create and open a temp file. Template MUST end with XXXXXX.
char path[] = "/tmp/myapp-XXXXXX";
int fd = mkstemp(path); // path modified in-place with actual name
// unlink immediately if you don't need the name
unlink(path);
// fd still valid until close

// mkostemp — like mkstemp but with flags (O_CLOEXEC, O_APPEND)
char path2[] = "/tmp/myapp-XXXXXX";
int fd2 = mkostemp(path2, O_CLOEXEC);

// mkdtemp — create a temp directory
char dpath[] = "/tmp/mydir-XXXXXX";
char *dir = mkdtemp(dpath);

// O_TMPFILE — best option, no directory entry at all (see open section above)
```

Security note: `mktemp()` (without the 's') is **unsafe** — creates a race condition. Never use it. `tmpnam()` and `tempnam()` are also unsafe. Always use `mkstemp`, `mkostemp`, or `O_TMPFILE`.

---

## Full Recursive Directory Walker

```c
#include <dirent.h>
#include <sys/stat.h>
#include <string.h>
#include <stdio.h>
#include <limits.h>

typedef int (*walk_fn)(const char *path, const struct stat *st, void *ctx);

int walk_dir(const char *dirpath, walk_fn callback, void *ctx) {
    DIR *dir = opendir(dirpath);
    if (!dir) return -1;

    struct dirent *ent;
    char path[PATH_MAX];
    int ret = 0;

    while ((ent = readdir(dir)) != NULL) {
        if (ent->d_name[0] == '.' &&
            (ent->d_name[1] == '\0' ||
             (ent->d_name[1] == '.' && ent->d_name[2] == '\0')))
            continue;

        int n = snprintf(path, sizeof(path), "%s/%s", dirpath, ent->d_name);
        if (n >= (int)sizeof(path)) continue; // path too long

        struct stat st;
        if (lstat(path, &st) == -1) continue;

        ret = callback(path, &st, ctx);
        if (ret != 0) break;

        if (S_ISDIR(st.st_mode)) {
            ret = walk_dir(path, callback, ctx);
            if (ret != 0) break;
        }
    }

    closedir(dir);
    return ret;
}

// Usage
int print_entry(const char *path, const struct stat *st, void *ctx) {
    (void)ctx;
    const char *type = S_ISDIR(st->st_mode) ? "DIR" :
                       S_ISLNK(st->st_mode) ? "LNK" :
                       S_ISREG(st->st_mode) ? "REG" : "???";
    printf("[%s] %s (%ld bytes)\n", type, path, st->st_size);
    return 0;
}

int main(void) {
    walk_dir("/etc", print_entry, NULL);
    return 0;
}
```

### nftw — Standard Library Alternative

```c
#define _XOPEN_SOURCE 500
#include <ftw.h>

int callback(const char *path, const struct stat *st, int typeflag, struct FTW *ftwbuf) {
    // typeflag: FTW_F (file), FTW_D (dir), FTW_SL (symlink), FTW_DNR (unreadable dir)
    // ftwbuf->level = depth, ftwbuf->base = offset of basename in path
    printf("%*s%s\n", ftwbuf->level * 2, "", path + ftwbuf->base);
    return 0; // non-zero stops the walk
}

nftw("/etc", callback, 20, FTW_PHYS); // FTW_PHYS = don't follow symlinks, 20 = max open fds
```

### getdents64-Based Walker (No libc)

For minimal-dependency tools (shellcode, static binaries):
```c
void walk_raw(int dirfd, const char *prefix) {
    char buf[4096];
    for (;;) {
        long n = syscall(SYS_getdents64, dirfd, buf, sizeof(buf));
        if (n <= 0) break;

        for (long off = 0; off < n; ) {
            struct linux_dirent64 *d = (struct linux_dirent64 *)(buf + off);
            off += d->d_reclen;

            if (d->d_name[0] == '.') continue;

            char path[PATH_MAX];
            snprintf(path, sizeof(path), "%s/%s", prefix, d->d_name);

            if (d->d_type == DT_DIR) {
                int sub = openat(dirfd, d->d_name, O_RDONLY | O_DIRECTORY | O_CLOEXEC);
                if (sub != -1) {
                    walk_raw(sub, path);
                    close(sub);
                }
            }
            // process d->d_name, d->d_type, d->d_ino
        }
    }
}
```

---

## Timestamp Manipulation

```c
#include <sys/stat.h>
#include <fcntl.h>

// utimensat — nanosecond precision timestamp modification
struct timespec times[2];
times[0].tv_sec = 1609459200; // atime: 2021-01-01 00:00:00 UTC
times[0].tv_nsec = 0;
times[1].tv_sec = 1609459200; // mtime: same
times[1].tv_nsec = 0;
utimensat(AT_FDCWD, "file.txt", times, 0);

// Special values:
// UTIME_NOW — set to current time
// UTIME_OMIT — don't change this timestamp
times[0].tv_nsec = UTIME_OMIT; // leave atime unchanged
times[1].tv_nsec = UTIME_NOW;  // set mtime to now
utimensat(AT_FDCWD, "file.txt", times, 0);

// futimens — by fd
futimens(fd, times);
```

Note: `st_ctim` (ctime / status change time) cannot be set by user-space. It updates automatically on any metadata change. Forensic tools check for ctime inconsistencies.
