# IPC Mechanisms — Linux Systems Programming Reference

## Pipes

### Anonymous Pipes

```c
#include <unistd.h>

int pipefd[2];
pipe(pipefd);       // pipefd[0] = read end, pipefd[1] = write end

// with flags (Linux 2.6.27+)
pipe2(pipefd, O_CLOEXEC | O_NONBLOCK);
```

Pipes are unidirectional. For bidirectional communication, create two pipes.

```c
int to_child[2], from_child[2];
pipe2(to_child, O_CLOEXEC);
pipe2(from_child, O_CLOEXEC);

pid_t pid = fork();
if (pid == 0) {
    // child
    close(to_child[1]);     // close write end of to_child
    close(from_child[0]);   // close read end of from_child
    dup2(to_child[0], STDIN_FILENO);
    dup2(from_child[1], STDOUT_FILENO);
    close(to_child[0]);
    close(from_child[1]);
    execl("/bin/sh", "sh", "-c", "cat", NULL);
    _exit(1);
} else {
    // parent
    close(to_child[0]);
    close(from_child[1]);
    write(to_child[1], "hello\n", 6);
    char buf[256];
    ssize_t n = read(from_child[0], buf, sizeof(buf));
    // ...
}
```

**Key behaviors:**
- `write()` to a pipe with no readers: `SIGPIPE` + `EPIPE` (ignore `SIGPIPE` in daemons)
- `read()` from pipe with no writers: returns 0 (EOF)
- `write()` of `PIPE_BUF` bytes or less is atomic (typically 4096, check with `fpathconf(fd, _PC_PIPE_BUF)`)
- Default pipe capacity: 65536 bytes on Linux. Change with `fcntl(fd, F_SETPIPE_SZ, size)`.

---

## FIFOs (Named Pipes)

```c
#include <sys/stat.h>
#include <fcntl.h>

mkfifo("/tmp/myfifo", 0666);  // create the FIFO node

// or from command line: mkfifo /tmp/myfifo

int fd = open("/tmp/myfifo", O_WRONLY);  // blocks until a reader opens it
int fd = open("/tmp/myfifo", O_RDONLY);  // blocks until a writer opens it
int fd = open("/tmp/myfifo", O_RDONLY | O_NONBLOCK);  // returns immediately
int fd = open("/tmp/myfifo", O_WRONLY | O_NONBLOCK);  // ENXIO if no reader

// after open, behaves exactly like an anonymous pipe
unlink("/tmp/myfifo");  // cleanup
```

- Opening for read+write (`O_RDWR`) prevents blocking but is non-standard.
- Multiple writers are safe if each write is <= `PIPE_BUF`.

---

## POSIX Shared Memory

```c
#include <sys/mman.h>
#include <sys/stat.h>
#include <fcntl.h>

// create or open shared memory object (appears in /dev/shm/)
int fd = shm_open("/myshm", O_CREAT | O_RDWR, 0666);

// set size
ftruncate(fd, 4096);

// map into address space
void *ptr = mmap(NULL, 4096, PROT_READ | PROT_WRITE, MAP_SHARED, fd, 0);
close(fd);  // fd no longer needed after mmap

// use the memory
memcpy(ptr, "hello", 5);

// unmap
munmap(ptr, 4096);

// remove the shared memory object
shm_unlink("/myshm");
```

Link with `-lrt`.

### Producer/Consumer with Shared Memory + POSIX Semaphores

```c
#include <sys/mman.h>
#include <semaphore.h>
#include <fcntl.h>
#include <string.h>
#include <unistd.h>

typedef struct {
    sem_t mutex;
    sem_t items;        // counts available items
    sem_t spaces;       // counts empty slots
    int head, tail;
    int count;
    char data[16][256]; // 16 slots of 256 bytes
} shared_queue_t;

// --- Setup (once) ---
int fd = shm_open("/myqueue", O_CREAT | O_RDWR, 0666);
ftruncate(fd, sizeof(shared_queue_t));
shared_queue_t *q = mmap(NULL, sizeof(shared_queue_t),
                         PROT_READ | PROT_WRITE, MAP_SHARED, fd, 0);
close(fd);

// init semaphores for inter-process use (pshared=1)
sem_init(&q->mutex,  1, 1);
sem_init(&q->items,  1, 0);
sem_init(&q->spaces, 1, 16);
q->head = q->tail = q->count = 0;

// --- Producer ---
void produce(shared_queue_t *q, const char *msg)
{
    sem_wait(&q->spaces);
    sem_wait(&q->mutex);
    strncpy(q->data[q->tail], msg, 255);
    q->tail = (q->tail + 1) % 16;
    q->count++;
    sem_post(&q->mutex);
    sem_post(&q->items);
}

// --- Consumer ---
void consume(shared_queue_t *q, char *out, size_t outsz)
{
    sem_wait(&q->items);
    sem_wait(&q->mutex);
    strncpy(out, q->data[q->head], outsz - 1);
    q->head = (q->head + 1) % 16;
    q->count--;
    sem_post(&q->mutex);
    sem_post(&q->spaces);
}
```

---

## SysV Shared Memory

```c
#include <sys/ipc.h>
#include <sys/shm.h>

key_t key = ftok("/tmp/myapp", 'A');  // generate IPC key from path + id

// create segment
int shmid = shmget(key, 4096, IPC_CREAT | 0666);

// attach to address space
void *ptr = shmat(shmid, NULL, 0);     // NULL = kernel chooses address
// void *ptr = shmat(shmid, NULL, SHM_RDONLY);  // read-only attach

// use the memory...

// detach
shmdt(ptr);

// destroy (after all processes detach)
shmctl(shmid, IPC_RMID, NULL);

// get info
struct shmid_ds info;
shmctl(shmid, IPC_STAT, &info);
// info.shm_nattch  — number of current attaches
// info.shm_segsz   — segment size
// info.shm_cpid    — creator PID
// info.shm_lpid    — last operation PID
```

List/inspect from shell: `ipcs -m`, remove: `ipcrm -m <shmid>`

---

## POSIX Message Queues

```c
#include <mqueue.h>
#include <fcntl.h>

struct mq_attr attr = {
    .mq_flags   = 0,
    .mq_maxmsg  = 10,     // max messages in queue
    .mq_msgsize = 256,    // max message size in bytes
    .mq_curmsgs = 0,
};

mqd_t mq = mq_open("/myqueue", O_CREAT | O_RDWR, 0666, &attr);

// send (priority: higher = dequeued first)
const char *msg = "hello";
mq_send(mq, msg, strlen(msg) + 1, /* priority */ 0);

// receive
char buf[256];
unsigned int prio;
ssize_t n = mq_receive(mq, buf, sizeof(buf), &prio);
// buf contains message, prio contains its priority

// timed receive
struct timespec ts;
clock_gettime(CLOCK_REALTIME, &ts);
ts.tv_sec += 5;  // 5 second timeout
n = mq_timedreceive(mq, buf, sizeof(buf), &prio, &ts);

// async notification (signal or thread when message arrives)
struct sigevent sev = {
    .sigev_notify = SIGEV_THREAD,
    .sigev_notify_function = my_callback,
    .sigev_notify_attributes = NULL,
};
mq_notify(mq, &sev);  // one-shot — must re-register after each notification

mq_close(mq);
mq_unlink("/myqueue");
```

Link with `-lrt`. Message queues appear in `/dev/mqueue/`.

Max limits in `/proc/sys/fs/mqueue/`:
- `msg_max` — max messages per queue (default 10)
- `msgsize_max` — max message size (default 8192)
- `queues_max` — system-wide max queues

---

## SysV Message Queues

```c
#include <sys/ipc.h>
#include <sys/msg.h>

struct msgbuf {
    long mtype;       // message type, must be > 0
    char mtext[256];  // payload
};

key_t key = ftok("/tmp/myapp", 'B');
int msqid = msgget(key, IPC_CREAT | 0666);

// send
struct msgbuf msg = { .mtype = 1 };
strcpy(msg.mtext, "hello");
msgsnd(msqid, &msg, strlen(msg.mtext) + 1, 0);

// receive
struct msgbuf rcv;
msgrcv(msqid, &rcv, sizeof(rcv.mtext), 1, 0);
// mtype arg: 0 = any type, >0 = specific type, <0 = lowest type <= |mtype|

// non-blocking
msgrcv(msqid, &rcv, sizeof(rcv.mtext), 0, IPC_NOWAIT);

// destroy
msgctl(msqid, IPC_RMID, NULL);
```

---

## POSIX Semaphores

### Named Semaphores (inter-process)

```c
#include <semaphore.h>
#include <fcntl.h>

// create/open
sem_t *sem = sem_open("/mysem", O_CREAT, 0666, /* initial_value */ 1);

sem_wait(sem);           // decrement (blocks if 0)
sem_trywait(sem);        // non-blocking, returns EAGAIN if 0
sem_timedwait(sem, &ts); // blocks until timeout

// critical section...

sem_post(sem);           // increment

// get current value
int val;
sem_getvalue(sem, &val);

sem_close(sem);          // close this process's handle
sem_unlink("/mysem");    // remove from filesystem
```

### Unnamed Semaphores (shared memory or threads)

```c
sem_t sem;

// for threads (pshared=0)
sem_init(&sem, 0, 1);

// for processes via shared memory (pshared=1)
// sem must be in shared memory (mmap MAP_SHARED, SysV shm, etc.)
sem_init(&sem, 1, 1);

sem_wait(&sem);
sem_post(&sem);

sem_destroy(&sem);
```

Link with `-lpthread`.

---

## SysV Semaphores

```c
#include <sys/ipc.h>
#include <sys/sem.h>

// need to define this ourselves for semctl
union semun {
    int              val;
    struct semid_ds *buf;
    unsigned short  *array;
};

key_t key = ftok("/tmp/myapp", 'C');
int semid = semget(key, 1, IPC_CREAT | 0666);  // 1 semaphore in the set

// initialize
union semun arg = { .val = 1 };
semctl(semid, 0, SETVAL, arg);  // set semaphore 0 to value 1

// P (wait/decrement)
struct sembuf op = { .sem_num = 0, .sem_op = -1, .sem_flg = 0 };
semop(semid, &op, 1);

// V (signal/increment)
struct sembuf op2 = { .sem_num = 0, .sem_op = 1, .sem_flg = 0 };
semop(semid, &op2, 1);

// SEM_UNDO flag — auto-undo on process exit (prevents deadlock from crash)
struct sembuf op3 = { .sem_num = 0, .sem_op = -1, .sem_flg = SEM_UNDO };

// non-blocking
struct sembuf op4 = { .sem_num = 0, .sem_op = -1, .sem_flg = IPC_NOWAIT };

// destroy
semctl(semid, 0, IPC_RMID);
```

---

## Unix Domain Sockets

### SOCK_STREAM (connection-oriented)

```c
#include <sys/socket.h>
#include <sys/un.h>

// --- Server ---
int srv = socket(AF_UNIX, SOCK_STREAM | SOCK_CLOEXEC, 0);

struct sockaddr_un addr = { .sun_family = AF_UNIX };
strncpy(addr.sun_path, "/tmp/mysock", sizeof(addr.sun_path) - 1);
unlink(addr.sun_path);  // remove stale socket file

bind(srv, (struct sockaddr *)&addr, sizeof(addr));
listen(srv, 5);

int client = accept(srv, NULL, NULL);
// read/write on client fd

// --- Client ---
int fd = socket(AF_UNIX, SOCK_STREAM | SOCK_CLOEXEC, 0);
struct sockaddr_un addr = { .sun_family = AF_UNIX };
strncpy(addr.sun_path, "/tmp/mysock", sizeof(addr.sun_path) - 1);
connect(fd, (struct sockaddr *)&addr, sizeof(addr));
```

### SOCK_DGRAM (datagram)

Connectionless. Each `sendto`/`recvfrom` is a discrete message. No connect needed (but connect can be used to set default destination).

### SOCK_SEQPACKET

Message boundaries preserved (like DGRAM) but connection-oriented and reliable (like STREAM). Good for structured IPC.

```c
int fd = socket(AF_UNIX, SOCK_SEQPACKET | SOCK_CLOEXEC, 0);
// rest identical to SOCK_STREAM setup
// send/recv preserve message boundaries — each send() maps to one recv()
```

### Abstract Namespace (Linux-specific)

No filesystem entry. Socket disappears when all references close. Set `sun_path[0] = '\0'` and the name follows.

```c
struct sockaddr_un addr = { .sun_family = AF_UNIX };
addr.sun_path[0] = '\0';
memcpy(addr.sun_path + 1, "myabstract", 10);

// bind length must be exact: offsetof + 1 (null byte) + name length
socklen_t len = offsetof(struct sockaddr_un, sun_path) + 1 + 10;
bind(fd, (struct sockaddr *)&addr, len);
```

Abstract sockets are namespace-global — any process can connect. Use `SO_PEERCRED` for access control.

---

## File Descriptor Passing (SCM_RIGHTS)

Send open file descriptors between processes over Unix domain sockets.

```c
#include <sys/socket.h>
#include <sys/un.h>

// --- Sending an fd ---
void send_fd(int unix_sock, int fd_to_send)
{
    char dummy = 'x';
    struct iovec iov = { .iov_base = &dummy, .iov_len = 1 };

    // ancillary data buffer
    union {
        char buf[CMSG_SPACE(sizeof(int))];
        struct cmsghdr align;
    } u;

    struct msghdr msg = {
        .msg_iov        = &iov,
        .msg_iovlen     = 1,
        .msg_control    = u.buf,
        .msg_controllen = sizeof(u.buf),
    };

    struct cmsghdr *cmsg = CMSG_FIRSTHDR(&msg);
    cmsg->cmsg_level = SOL_SOCKET;
    cmsg->cmsg_type  = SCM_RIGHTS;
    cmsg->cmsg_len   = CMSG_LEN(sizeof(int));
    memcpy(CMSG_DATA(cmsg), &fd_to_send, sizeof(int));

    sendmsg(unix_sock, &msg, 0);
}

// --- Receiving an fd ---
int recv_fd(int unix_sock)
{
    char dummy;
    struct iovec iov = { .iov_base = &dummy, .iov_len = 1 };

    union {
        char buf[CMSG_SPACE(sizeof(int))];
        struct cmsghdr align;
    } u;

    struct msghdr msg = {
        .msg_iov        = &iov,
        .msg_iovlen     = 1,
        .msg_control    = u.buf,
        .msg_controllen = sizeof(u.buf),
    };

    recvmsg(unix_sock, &msg, 0);

    struct cmsghdr *cmsg = CMSG_FIRSTHDR(&msg);
    int fd;
    memcpy(&fd, CMSG_DATA(cmsg), sizeof(int));
    return fd;
}
```

Sent fd gets a new fd number in the receiving process (like `dup()`). Works across unrelated processes.

---

## Credential Passing (SCM_CREDENTIALS)

```c
// enable credential receiving on socket
int optval = 1;
setsockopt(fd, SOL_SOCKET, SO_PASSCRED, &optval, sizeof(optval));

// --- Sending credentials ---
struct ucred cred = {
    .pid = getpid(),
    .uid = getuid(),
    .gid = getgid(),
};

char dummy = 'x';
struct iovec iov = { .iov_base = &dummy, .iov_len = 1 };

union {
    char buf[CMSG_SPACE(sizeof(struct ucred))];
    struct cmsghdr align;
} u;

struct msghdr msg = {
    .msg_iov        = &iov,
    .msg_iovlen     = 1,
    .msg_control    = u.buf,
    .msg_controllen = sizeof(u.buf),
};

struct cmsghdr *cmsg = CMSG_FIRSTHDR(&msg);
cmsg->cmsg_level = SOL_SOCKET;
cmsg->cmsg_type  = SCM_CREDENTIALS;
cmsg->cmsg_len   = CMSG_LEN(sizeof(struct ucred));
memcpy(CMSG_DATA(cmsg), &cred, sizeof(cred));

sendmsg(fd, &msg, 0);

// --- Receiving ---
// same pattern as recv_fd, but extract struct ucred from CMSG_DATA
struct ucred rcred;
memcpy(&rcred, CMSG_DATA(cmsg), sizeof(rcred));
printf("peer: pid=%d uid=%d gid=%d\n", rcred.pid, rcred.uid, rcred.gid);
```

The kernel verifies the credentials — non-root can only send their own real UIDs. Root can forge.

Alternative: `getsockopt(fd, SOL_SOCKET, SO_PEERCRED, &cred, &len)` gets peer creds without ancillary messages.

---

## eventfd

Lightweight inter-process/thread event counter. Single fd, 8-byte (uint64_t) read/write.

```c
#include <sys/eventfd.h>

int efd = eventfd(0, EFD_CLOEXEC | EFD_NONBLOCK);
// initial value = 0

// signal event (add to counter)
uint64_t val = 1;
write(efd, &val, sizeof(val));

// wait for event (reads and resets counter to 0)
uint64_t count;
read(efd, &count, sizeof(count));
// count = accumulated value since last read

// with EFD_SEMAPHORE: read returns 1 and decrements by 1
int efd = eventfd(0, EFD_SEMAPHORE | EFD_CLOEXEC);
```

Integrates with `epoll`, `poll`, `select`. Commonly used for thread pool wake-up or cross-thread signaling.

---

## signalfd

Receive signals via a file descriptor instead of signal handlers.

```c
#include <sys/signalfd.h>
#include <signal.h>

sigset_t mask;
sigemptyset(&mask);
sigaddset(&mask, SIGINT);
sigaddset(&mask, SIGTERM);
sigaddset(&mask, SIGHUP);

// block these signals from default handling
sigprocmask(SIG_BLOCK, &mask, NULL);

int sfd = signalfd(-1, &mask, SFD_CLOEXEC | SFD_NONBLOCK);

// read signal info
struct signalfd_siginfo si;
ssize_t n = read(sfd, &si, sizeof(si));
if (n == sizeof(si)) {
    printf("signal %d from pid %d\n", si.ssi_signo, si.ssi_pid);
}

// add to epoll for event-driven signal handling
```

---

## timerfd

Timer events delivered as fd readability.

```c
#include <sys/timerfd.h>

int tfd = timerfd_create(CLOCK_MONOTONIC, TFD_CLOEXEC | TFD_NONBLOCK);

struct itimerspec ts = {
    .it_value    = { .tv_sec = 1, .tv_nsec = 0 },  // initial expiration
    .it_interval = { .tv_sec = 1, .tv_nsec = 0 },  // periodic interval (0 = one-shot)
};
timerfd_settime(tfd, 0, &ts, NULL);
// flags: 0 = relative, TFD_TIMER_ABSTIME = absolute

// read returns number of expirations since last read
uint64_t expirations;
read(tfd, &expirations, sizeof(expirations));

// get remaining time
struct itimerspec cur;
timerfd_gettime(tfd, &cur);

// disarm
struct itimerspec zero = {0};
timerfd_settime(tfd, 0, &zero, NULL);
```

---

## userfaultfd

Handle page faults in userspace. Useful for lazy loading, live migration, memory snapshotting.

```c
#include <linux/userfaultfd.h>
#include <sys/ioctl.h>
#include <sys/syscall.h>

// create userfaultfd
int uffd = syscall(SYS_userfaultfd, O_CLOEXEC | O_NONBLOCK);

// configure
struct uffdio_api api = { .api = UFFD_API };
ioctl(uffd, UFFDIO_API, &api);

// register memory range for fault handling
void *region = mmap(NULL, 4096 * 100, PROT_READ | PROT_WRITE,
                    MAP_PRIVATE | MAP_ANONYMOUS, -1, 0);

struct uffdio_register reg = {
    .range = { .start = (unsigned long)region, .len = 4096 * 100 },
    .mode  = UFFDIO_REGISTER_MODE_MISSING,
};
ioctl(uffd, UFFDIO_REGISTER, &reg);

// fault handler thread reads from uffd
struct uffd_msg msg;
read(uffd, &msg, sizeof(msg));
if (msg.event == UFFD_EVENT_PAGEFAULT) {
    unsigned long fault_addr = msg.arg.pagefault.address;

    // resolve the fault by copying data into the page
    char page[4096];
    memset(page, 0, sizeof(page));  // or load from backing store
    struct uffdio_copy copy = {
        .dst  = fault_addr & ~0xFFFUL,
        .src  = (unsigned long)page,
        .len  = 4096,
    };
    ioctl(uffd, UFFDIO_COPY, &copy);
}
```

---

## pidfd

Race-free process management (Linux 5.3+). No PID recycling problem.

```c
#define _GNU_SOURCE
#include <sys/syscall.h>
#include <sys/wait.h>
#include <signal.h>

// get pidfd for existing process
int pidfd = syscall(SYS_pidfd_open, target_pid, 0);

// send signal via pidfd — guaranteed to reach the right process
syscall(SYS_pidfd_send_signal, pidfd, SIGTERM, NULL, 0);

// wait on pidfd with poll/epoll — becomes readable when process exits
struct pollfd pfd = { .fd = pidfd, .events = POLLIN };
poll(&pfd, 1, -1);

// or waitid with P_PIDFD
siginfo_t info;
waitid(P_PIDFD, pidfd, &info, WEXITED);

// clone3 can return pidfd directly
// fork() equivalent that gives you a pidfd:
struct clone_args args = {
    .flags    = CLONE_PIDFD,
    .pidfd    = (uint64_t)&pidfd,
    .exit_signal = SIGCHLD,
};
pid_t pid = syscall(SYS_clone3, &args, sizeof(args));

close(pidfd);
```

---

## Comparison Table

| Mechanism | Scope | Persistence | Ordering | Capacity | Speed | Use Case |
|-----------|-------|-------------|----------|----------|-------|----------|
| **Pipe** | Parent/child | Process lifetime | FIFO | 64KB default | Fast | Simple parent-child streaming |
| **FIFO** | Any (via path) | Until unlinked | FIFO | 64KB default | Fast | Unrelated process streaming |
| **POSIX shm** | Any (via name) | Until shm_unlink | N/A | Arbitrary | Fastest | High-throughput data sharing |
| **SysV shm** | Any (via key) | Until shmctl RMID | N/A | Arbitrary | Fastest | Legacy, avoid in new code |
| **POSIX mq** | Any (via name) | Until mq_unlink | Priority | Configurable | Good | Structured messages with priority |
| **SysV mq** | Any (via key) | Until msgctl RMID | Type-based | System limit | Good | Legacy, type-based dispatch |
| **Unix socket** | Any (via path/abstract) | Process lifetime | FIFO/message | Kernel buffers | Fast | Bidirectional, fd passing, creds |
| **eventfd** | fork/threads | Process lifetime | Counter | 8 bytes | Fastest | Wake-up signaling |
| **signalfd** | Same process | Process lifetime | FIFO | N/A | Fast | Signal handling in event loops |
| **timerfd** | Same process | Process lifetime | N/A | N/A | Fast | Timer events in event loops |
| **pidfd** | Any | Process lifetime | N/A | N/A | N/A | Race-free process management |

**Decision guide:**
- Need to share large data fast? **Shared memory** + semaphore
- Need structured messages? **POSIX message queue** or **Unix SOCK_SEQPACKET**
- Need fd passing or credential checks? **Unix domain socket**
- Need to integrate signals/timers with epoll? **signalfd/timerfd**
- Need simple parent-child data flow? **pipe**
- Need simple event wake-up? **eventfd**
- Need to avoid filesystem traces? **Abstract Unix socket** or **anonymous pipe** or **eventfd**
- Need to survive process restart? **POSIX mq** or **POSIX shm** (kernel-persistent until unlinked)
