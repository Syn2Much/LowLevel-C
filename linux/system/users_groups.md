# Users and Groups — Linux Systems Programming Reference

## Core Data Structures

### struct passwd (`<pwd.h>`)

```c
struct passwd {
    char   *pw_name;    // username
    char   *pw_passwd;  // password (usually "x", actual hash in shadow)
    uid_t   pw_uid;     // user ID
    gid_t   pw_gid;     // primary group ID
    char   *pw_gecos;   // real name / comment field
    char   *pw_dir;     // home directory
    char   *pw_shell;   // login shell
};
```

### struct group (`<grp.h>`)

```c
struct group {
    char   *gr_name;    // group name
    char   *gr_passwd;  // group password (rarely used)
    gid_t   gr_gid;     // group ID
    char  **gr_mem;     // NULL-terminated array of member usernames
};
```

### struct spwd (`<shadow.h>`)

```c
struct spwd {
    char *sp_namp;      // username
    char *sp_pwdp;      // encrypted password hash
    long  sp_lstchg;    // days since epoch of last password change
    long  sp_min;       // min days between password changes
    long  sp_max;       // max days before password must change
    long  sp_warn;      // days before expiry to warn user
    long  sp_inact;     // days after expiry until account disabled
    long  sp_expire;    // days since epoch when account expires
    unsigned long sp_flag; // reserved
};
```

---

## User Lookup

### getpwnam / getpwuid

```c
#include <pwd.h>

// lookup by name — returns pointer to static buffer (NOT thread-safe)
struct passwd *getpwnam(const char *name);

// lookup by UID
struct passwd *getpwuid(uid_t uid);

// returns NULL on failure/not found, check errno
```

**Thread-safe variants** (reentrant):

```c
int getpwnam_r(const char *name, struct passwd *pwd,
               char *buf, size_t buflen, struct passwd **result);
int getpwuid_r(uid_t uid, struct passwd *pwd,
               char *buf, size_t buflen, struct passwd **result);
// returns 0 on success, *result == NULL if not found
```

Usage pattern:

```c
struct passwd pwd;
char buf[4096];
struct passwd *result;

if (getpwnam_r("root", &pwd, buf, sizeof(buf), &result) == 0 && result) {
    printf("uid=%d home=%s shell=%s\n", pwd.pw_uid, pwd.pw_dir, pwd.pw_shell);
}
```

### Iterating All Users

```c
#include <pwd.h>

struct passwd *pw;
setpwent();                    // rewind to beginning of passwd database
while ((pw = getpwent()) != NULL) {
    printf("%s:%d:%d:%s\n", pw->pw_name, pw->pw_uid, pw->pw_gid, pw->pw_shell);
}
endpwent();                    // close the database
```

- `setpwent()` — rewind to start
- `getpwent()` — get next entry (returns NULL at end)
- `endpwent()` — release resources

---

## Group Lookup

### getgrnam / getgrgid

```c
#include <grp.h>

struct group *getgrnam(const char *name);
struct group *getgrgid(gid_t gid);

// reentrant:
int getgrnam_r(const char *name, struct group *grp,
               char *buf, size_t buflen, struct group **result);
int getgrgid_r(gid_t gid, struct group *grp,
               char *buf, size_t buflen, struct group **result);
```

### Iterating All Groups

```c
#include <grp.h>

struct group *gr;
setgrent();
while ((gr = getgrent()) != NULL) {
    printf("%s (gid=%d): ", gr->gr_name, gr->gr_gid);
    for (char **mem = gr->gr_mem; *mem; mem++)
        printf("%s ", *mem);
    putchar('\n');
}
endgrent();
```

### Getting Supplementary Groups for a User

```c
#include <grp.h>

// get all groups a user belongs to
int ngroups = 64;
gid_t groups[64];
if (getgrouplist("username", primary_gid, groups, &ngroups) == -1) {
    // ngroups now contains required size, retry with larger array
}

// get groups of CURRENT process
gid_t glist[128];
int n = getgroups(128, glist);  // returns count, -1 on error
```

---

## Shadow Password Database

Requires root or `shadow` group membership to read.

```c
#include <shadow.h>

struct spwd *getspnam(const char *name);

// reentrant
int getspnam_r(const char *name, struct spwd *spbuf,
               char *buf, size_t buflen, struct spwd **spbufp);

// iteration
struct spwd *sp;
setspent();
while ((sp = getspent()) != NULL) {
    printf("%s: %s\n", sp->sp_namp, sp->sp_pwdp);
}
endspent();
```

Password hash format in `sp_pwdp`: `$id$salt$hash`

| ID | Algorithm |
|----|-----------|
| `$1$` | MD5 |
| `$5$` | SHA-256 |
| `$6$` | SHA-512 |
| `$y$` | yescrypt (modern default) |

Special values:
- `!` or `!!` — account locked
- `*` — no password login (service account)
- empty string — no password required

### Password Verification (crypt)

```c
#define _XOPEN_SOURCE
#include <unistd.h>

// hash a password with the same salt as the stored hash
char *result = crypt(plaintext_password, stored_hash);
if (result && strcmp(result, stored_hash) == 0) {
    // password matches
}
```

Link with `-lcrypt`.

---

## File Formats

### /etc/passwd

```
username:x:uid:gid:gecos:homedir:shell
```

```
root:x:0:0:root:/root:/bin/bash
nobody:x:65534:65534:Nobody:/nonexistent:/usr/sbin/nologin
www-data:x:33:33:www-data:/var/www:/usr/sbin/nologin
```

- `x` in password field means hash is in `/etc/shadow`
- World-readable. UIDs 0-999 are typically system accounts.

### /etc/shadow

```
username:hash:lstchg:min:max:warn:inact:expire:reserved
```

```
root:$6$salt$hash:19000:0:99999:7:::
daemon:*:18858:0:99999:7:::
```

- Readable only by root / shadow group (mode 0640)
- `lstchg` = days since Jan 1, 1970

### /etc/group

```
groupname:password:gid:user1,user2,user3
```

```
root:x:0:
sudo:x:27:alice,bob
docker:x:999:alice
```

---

## PAM (Pluggable Authentication Modules)

Link with `-lpam`.

```c
#include <security/pam_appl.h>

// conversation function — PAM calls this to get username/password
static int pam_conv_func(int num_msg, const struct pam_message **msg,
                         struct pam_response **resp, void *appdata_ptr)
{
    struct pam_response *reply = calloc(num_msg, sizeof(struct pam_response));
    if (!reply) return PAM_BUF_ERR;

    for (int i = 0; i < num_msg; i++) {
        switch (msg[i]->msg_style) {
        case PAM_PROMPT_ECHO_OFF:  // password prompt
            reply[i].resp = strdup((const char *)appdata_ptr);
            break;
        case PAM_PROMPT_ECHO_ON:   // username prompt (rare in this flow)
            reply[i].resp = strdup("");
            break;
        default:
            break;
        }
    }
    *resp = reply;
    return PAM_SUCCESS;
}

int authenticate_user(const char *username, const char *password)
{
    pam_handle_t *pamh = NULL;
    struct pam_conv conv = {
        .conv = pam_conv_func,
        .appdata_ptr = (void *)password,
    };

    int rc = pam_start("login", username, &conv, &pamh);
    if (rc != PAM_SUCCESS) return -1;

    rc = pam_authenticate(pamh, 0);           // check credentials
    if (rc == PAM_SUCCESS)
        rc = pam_acct_mgmt(pamh, 0);          // check account validity

    pam_end(pamh, rc);
    return (rc == PAM_SUCCESS) ? 0 : -1;
}
```

Key PAM functions:

| Function | Purpose |
|----------|---------|
| `pam_start(service, user, conv, &handle)` | Initialize PAM session |
| `pam_authenticate(handle, flags)` | Verify credentials |
| `pam_acct_mgmt(handle, flags)` | Check account status (expired, etc.) |
| `pam_setcred(handle, flags)` | Establish/delete credentials |
| `pam_open_session(handle, flags)` | Open user session |
| `pam_close_session(handle, flags)` | Close user session |
| `pam_end(handle, status)` | Cleanup |
| `pam_strerror(handle, errnum)` | Error string |

PAM service configs live in `/etc/pam.d/` — one file per service name.

---

## Login Records — utmp/wtmp

### struct utmpx (`<utmpx.h>`)

```c
struct utmpx {
    short   ut_type;              // type of entry
    pid_t   ut_pid;               // PID of login process
    char    ut_line[UT_LINESIZE]; // device name (tty)
    char    ut_id[4];             // terminal name suffix
    char    ut_user[UT_NAMESIZE]; // username
    char    ut_host[UT_HOSTSIZE]; // hostname for remote login
    struct exit_status ut_exit;   // exit status
    long    ut_session;           // session ID
    struct timeval ut_tv;         // time entry was made
    int32_t ut_addr_v6[4];       // IP address of remote host
    char    __unused[20];
};
```

`ut_type` values:

| Constant | Value | Meaning |
|----------|-------|---------|
| `EMPTY` | 0 | Empty record |
| `RUN_LVL` | 1 | Runlevel change |
| `BOOT_TIME` | 2 | System boot time |
| `NEW_TIME` | 3 | Time after clock change |
| `OLD_TIME` | 4 | Time before clock change |
| `INIT_PROCESS` | 5 | Process spawned by init |
| `LOGIN_PROCESS` | 6 | Session leader for user login |
| `USER_PROCESS` | 7 | Normal user process |
| `DEAD_PROCESS` | 8 | Terminated process |

### Reading utmp (who's logged in now)

```c
#include <utmpx.h>

struct utmpx *ut;
setutxent();                              // open/rewind utmp
while ((ut = getutxent()) != NULL) {
    if (ut->ut_type == USER_PROCESS) {
        printf("%-8s %-12s %-16s %s",
               ut->ut_user, ut->ut_line, ut->ut_host,
               ctime(&ut->ut_tv.tv_sec));
    }
}
endutxent();                              // close utmp
```

### File Locations

| File | Purpose | Path |
|------|---------|------|
| utmp | Current logins | `/var/run/utmp` |
| wtmp | Login history | `/var/log/wtmp` |
| btmp | Failed logins | `/var/log/btmp` |
| lastlog | Last login per user | `/var/log/lastlog` |

### Reading wtmp (login history)

```c
#include <utmpx.h>

// set the file to read before calling getutxent
utmpxname("/var/log/wtmp");  // glibc extension
setutxent();
struct utmpx *ut;
while ((ut = getutxent()) != NULL) {
    // process entries
}
endutxent();
```

### Direct Binary Access to wtmp/btmp

For tools that need to manipulate records directly:

```c
#include <utmp.h>
#include <fcntl.h>

int fd = open("/var/log/wtmp", O_RDONLY);
struct utmp entry;
while (read(fd, &entry, sizeof(entry)) == sizeof(entry)) {
    // each entry is a fixed-size struct
    // to REMOVE an entry: overwrite with zeroed struct at same offset
    // to MODIFY: lseek back and write
}
close(fd);
```

### lastlog

```c
#include <lastlog.h>
#include <fcntl.h>

// lastlog is indexed by UID — seek to uid * sizeof(struct lastlog)
struct lastlog {
    time_t ll_time;               // time of last login
    char   ll_line[UT_LINESIZE];  // tty
    char   ll_host[UT_HOSTSIZE];  // remote host
};

int fd = open("/var/log/lastlog", O_RDONLY);
struct lastlog ll;
off_t offset = (off_t)target_uid * sizeof(struct lastlog);
pread(fd, &ll, sizeof(ll), offset);
close(fd);
```

To clear a user's lastlog entry, write a zeroed struct at that offset.

---

## Practical: Enumerating System for Recon

```c
#include <pwd.h>
#include <grp.h>
#include <shadow.h>
#include <stdio.h>

void enum_login_shells(void)
{
    struct passwd *pw;
    setpwent();
    while ((pw = getpwent()) != NULL) {
        // skip nologin/false shells — these are service accounts
        if (strstr(pw->pw_shell, "nologin") || strstr(pw->pw_shell, "/false"))
            continue;
        // real user with a login shell
        printf("uid=%-5d %-16s %s\n", pw->pw_uid, pw->pw_name, pw->pw_shell);
    }
    endpwent();
}

void enum_privileged_groups(void)
{
    const char *interesting[] = {"sudo", "wheel", "docker", "lxd", "adm",
                                  "shadow", "disk", "video", NULL};
    for (const char **g = interesting; *g; g++) {
        struct group *gr = getgrnam(*g);
        if (!gr) continue;
        printf("%s (gid=%d): ", gr->gr_name, gr->gr_gid);
        for (char **m = gr->gr_mem; *m; m++)
            printf("%s ", *m);
        putchar('\n');
    }
}
```

---

## UID/GID Manipulation

```c
#include <unistd.h>
#include <sys/types.h>

uid_t getuid(void);    // real UID
uid_t geteuid(void);   // effective UID
gid_t getgid(void);    // real GID
gid_t getegid(void);   // effective GID

int setuid(uid_t uid);    // set real+effective+saved (if root), or just effective
int seteuid(uid_t euid);  // set effective only
int setreuid(uid_t ruid, uid_t euid);  // set real and effective
int setresuid(uid_t ruid, uid_t euid, uid_t suid);  // set all three (Linux-specific)

// same pattern for gid: setgid, setegid, setregid, setresgid

// set supplementary groups (must be root)
int setgroups(size_t size, const gid_t *list);

// initgroups reads /etc/group and sets supplementary groups for user
int initgroups(const char *user, gid_t group);
```

**Privilege drop order** (critical — get this wrong and you can re-escalate):

```c
// 1. set supplementary groups FIRST
setgroups(0, NULL);           // clear supplementary groups
// or: initgroups(username, target_gid);

// 2. set GID before UID (once UID is non-root, you can't change GID)
setresgid(target_gid, target_gid, target_gid);

// 3. set UID last
setresuid(target_uid, target_uid, target_uid);

// 4. verify the drop stuck
if (getuid() != target_uid || geteuid() != target_uid ||
    getgid() != target_gid || getegid() != target_gid) {
    _exit(1);  // privilege drop failed — abort hard
}
```
