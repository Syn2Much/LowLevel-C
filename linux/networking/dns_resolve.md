# DNS & Name Resolution — Linux C Reference

## getaddrinfo / getnameinfo (High-Level)

```c
#include <sys/types.h>
#include <sys/socket.h>
#include <netdb.h>
#include <arpa/inet.h>

struct addrinfo {
    int              ai_flags;      // AI_* flags
    int              ai_family;     // AF_INET, AF_INET6, AF_UNSPEC
    int              ai_socktype;   // SOCK_STREAM, SOCK_DGRAM
    int              ai_protocol;   // IPPROTO_TCP, IPPROTO_UDP, 0
    socklen_t        ai_addrlen;    // size of ai_addr
    struct sockaddr *ai_addr;       // resolved address
    char            *ai_canonname;  // canonical name (if AI_CANONNAME)
    struct addrinfo *ai_next;       // next result
};

// Flags (ai_flags):
// AI_PASSIVE      — for server sockets; if node=NULL, returns wildcard (0.0.0.0 / ::)
// AI_CANONNAME    — fill ai_canonname with canonical hostname
// AI_NUMERICHOST  — node must be numeric IP, don't resolve
// AI_NUMERICSERV  — service must be numeric port
// AI_ADDRCONFIG   — only return IPv4 if host has IPv4 addr, same for IPv6
// AI_V4MAPPED     — if family=AF_INET6 and no AAAA records, return IPv4-mapped IPv6
// AI_ALL          — with AI_V4MAPPED, return both AAAA and v4-mapped

// Resolve hostname
struct addrinfo hints = {0}, *res;
hints.ai_family   = AF_UNSPEC;     // both IPv4 and IPv6
hints.ai_socktype = SOCK_STREAM;

int err = getaddrinfo("example.com", "https", &hints, &res);
if (err != 0) {
    fprintf(stderr, "getaddrinfo: %s\n", gai_strerror(err));
    // EAI_AGAIN, EAI_FAIL, EAI_NONAME, EAI_SYSTEM, etc.
}

// Iterate results
for (struct addrinfo *rp = res; rp; rp = rp->ai_next) {
    char addr[INET6_ADDRSTRLEN];
    void *src;
    if (rp->ai_family == AF_INET)
        src = &((struct sockaddr_in *)rp->ai_addr)->sin_addr;
    else
        src = &((struct sockaddr_in6 *)rp->ai_addr)->sin6_addr;
    inet_ntop(rp->ai_family, src, addr, sizeof(addr));
    printf("%s\n", addr);
}
freeaddrinfo(res);

// Reverse DNS
char host[NI_MAXHOST], serv[NI_MAXSERV];
struct sockaddr_in sa = { .sin_family = AF_INET, .sin_port = htons(80) };
inet_pton(AF_INET, "93.184.216.34", &sa.sin_addr);

getnameinfo((struct sockaddr *)&sa, sizeof(sa),
            host, sizeof(host), serv, sizeof(serv), 0);
// Flags: NI_NUMERICHOST, NI_NUMERICSERV, NI_NAMEREQD, NI_DGRAM, NI_NOFQDN
printf("host=%s service=%s\n", host, serv);
```

---

## Low-Level: res_query / res_search (libresolv)

```c
#include <resolv.h>
#include <arpa/nameser.h>
#include <netinet/in.h>

// res_query — query specific domain + type, no search path applied
// res_search — applies search domains from /etc/resolv.conf

unsigned char answer[4096];
int len;

// Query A record
len = res_query("example.com", C_IN, T_A, answer, sizeof(answer));
// ns_c_in = C_IN = 1 (Internet class)

// Query types (T_* or ns_t_*)
// T_A      (1)  — IPv4 address
// T_AAAA   (28) — IPv6 address
// T_CNAME  (5)  — canonical name
// T_MX     (15) — mail exchange
// T_NS     (2)  — nameserver
// T_PTR    (12) — pointer (reverse DNS)
// T_SOA    (6)  — start of authority
// T_TXT    (16) — text record
// T_SRV    (33) — service locator
// T_ANY    (255) — all records

// res_search applies /etc/resolv.conf search domains
len = res_search("myhost", C_IN, T_A, answer, sizeof(answer));

// Build a query without sending (for manual socket use)
unsigned char qbuf[512];
int qlen = res_mkquery(QUERY, "example.com", C_IN, T_A,
                       NULL, 0, NULL, qbuf, sizeof(qbuf));
// QUERY = 0 (standard query)
```

### Thread-Safe Resolver State

```c
// Per-thread resolver state (avoids global _res)
struct __res_state state;
memset(&state, 0, sizeof(state));
res_ninit(&state);

// Override nameserver
state.nscount = 1;
state.nsaddr_list[0].sin_family = AF_INET;
state.nsaddr_list[0].sin_port   = htons(53);
inet_pton(AF_INET, "8.8.8.8", &state.nsaddr_list[0].sin_addr);

unsigned char answer[4096];
int len = res_nquery(&state, "example.com", C_IN, T_A, answer, sizeof(answer));

res_nclose(&state);
```

---

## DNS Wire Format

```
+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+
|                      ID                         |  2 bytes — transaction ID
+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+
|QR|   Opcode  |AA|TC|RD|RA|   Z    |   RCODE    |  2 bytes — flags
+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+
|                    QDCOUNT                      |  2 bytes — question count
+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+
|                    ANCOUNT                      |  2 bytes — answer count
+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+
|                    NSCOUNT                      |  2 bytes — authority count
+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+
|                    ARCOUNT                      |  2 bytes — additional count
+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+

Flags:
  QR     (1 bit)  — 0=query, 1=response
  Opcode (4 bits) — 0=QUERY, 1=IQUERY, 2=STATUS
  AA     (1 bit)  — authoritative answer
  TC     (1 bit)  — truncated (switch to TCP)
  RD     (1 bit)  — recursion desired
  RA     (1 bit)  — recursion available
  Z      (3 bits) — reserved
  RCODE  (4 bits) — 0=NOERROR, 1=FORMERR, 2=SERVFAIL, 3=NXDOMAIN, 5=REFUSED

Question section (per entry):
  QNAME  — domain name (length-prefixed labels, terminated by 0x00)
           example.com → 0x07 "example" 0x03 "com" 0x00
  QTYPE  — 2 bytes (A=1, AAAA=28, etc.)
  QCLASS — 2 bytes (IN=1)

Answer/Authority/Additional sections (per entry):
  NAME     — domain name (may use compression pointers: 0xC0xx)
  TYPE     — 2 bytes
  CLASS    — 2 bytes
  TTL      — 4 bytes (seconds)
  RDLENGTH — 2 bytes (length of RDATA)
  RDATA    — variable (4 bytes for A, 16 for AAAA, name for CNAME, etc.)
```

### Name Compression

```
If the top 2 bits of a label byte are 11 (0xC0), the remaining 14 bits
are an offset into the message where the name continues.
Example: 0xC0 0x0C → pointer to offset 12 (typically the query name)
```

---

## Parsing DNS Responses with ns_msg / ns_rr

```c
#include <resolv.h>
#include <arpa/nameser.h>
#include <arpa/inet.h>

void parse_dns_response(const unsigned char *answer, int len) {
    ns_msg msg;
    if (ns_initparse(answer, len, &msg) < 0) {
        perror("ns_initparse");
        return;
    }

    printf("ID: %d, flags: 0x%x\n", ns_msg_id(msg), ns_msg_getflag(msg, ns_f_qr));
    printf("Questions: %d, Answers: %d\n",
           ns_msg_count(msg, ns_s_qd), ns_msg_count(msg, ns_s_an));

    // Parse answers
    int count = ns_msg_count(msg, ns_s_an);
    for (int i = 0; i < count; i++) {
        ns_rr rr;
        if (ns_parserr(&msg, ns_s_an, i, &rr) < 0) continue;

        char name[NS_MAXDNAME];
        dn_expand(ns_msg_base(msg), ns_msg_end(msg), ns_rr_name(rr),
                  name, sizeof(name));

        printf("  %s type=%d class=%d ttl=%d rdlen=%d",
               name, ns_rr_type(rr), ns_rr_class(rr),
               ns_rr_ttl(rr), ns_rr_rdlen(rr));

        switch (ns_rr_type(rr)) {
            case ns_t_a: {  // A record
                char ip[INET_ADDRSTRLEN];
                inet_ntop(AF_INET, ns_rr_rdata(rr), ip, sizeof(ip));
                printf(" → %s", ip);
                break;
            }
            case ns_t_aaaa: {  // AAAA record
                char ip[INET6_ADDRSTRLEN];
                inet_ntop(AF_INET6, ns_rr_rdata(rr), ip, sizeof(ip));
                printf(" → %s", ip);
                break;
            }
            case ns_t_cname:
            case ns_t_ns:
            case ns_t_ptr: {
                char target[NS_MAXDNAME];
                dn_expand(ns_msg_base(msg), ns_msg_end(msg),
                          ns_rr_rdata(rr), target, sizeof(target));
                printf(" → %s", target);
                break;
            }
            case ns_t_mx: {
                uint16_t pref = ns_get16(ns_rr_rdata(rr));
                char mx[NS_MAXDNAME];
                dn_expand(ns_msg_base(msg), ns_msg_end(msg),
                          ns_rr_rdata(rr) + 2, mx, sizeof(mx));
                printf(" → pref=%d %s", pref, mx);
                break;
            }
            case ns_t_txt: {
                // First byte is length
                int txtlen = ns_rr_rdata(rr)[0];
                printf(" → \"%.*s\"", txtlen, ns_rr_rdata(rr) + 1);
                break;
            }
            case ns_t_srv: {
                uint16_t priority = ns_get16(ns_rr_rdata(rr));
                uint16_t weight   = ns_get16(ns_rr_rdata(rr) + 2);
                uint16_t port     = ns_get16(ns_rr_rdata(rr) + 4);
                char target[NS_MAXDNAME];
                dn_expand(ns_msg_base(msg), ns_msg_end(msg),
                          ns_rr_rdata(rr) + 6, target, sizeof(target));
                printf(" → pri=%d w=%d port=%d %s", priority, weight, port, target);
                break;
            }
        }
        printf("\n");
    }
}

// Usage:
// unsigned char answer[4096];
// int len = res_query("example.com", C_IN, T_A, answer, sizeof(answer));
// parse_dns_response(answer, len);
```

### dn_expand

```c
// Decompress a DNS name from wire format
// Handles compression pointers (0xC0xx)
char name[NS_MAXDNAME];  // 1025
int consumed = dn_expand(
    msg_start,   // start of the DNS message
    msg_end,     // end of the DNS message
    compressed,  // pointer to the compressed name
    name,        // output buffer
    sizeof(name) // output buffer size
);
// Returns bytes consumed from compressed, or -1 on error
```

---

## Raw DNS Resolver (Bypass libc)

```c
#include <stdio.h>
#include <string.h>
#include <unistd.h>
#include <sys/socket.h>
#include <netinet/in.h>
#include <arpa/inet.h>
#include <stdlib.h>
#include <time.h>

// DNS header (12 bytes)
struct dns_header {
    uint16_t id;
    uint16_t flags;
    uint16_t qdcount;
    uint16_t ancount;
    uint16_t nscount;
    uint16_t arcount;
};

// Encode domain name into DNS wire format
// "example.com" → "\x07example\x03com\x00"
size_t encode_name(const char *domain, uint8_t *buf) {
    uint8_t *p = buf;
    const char *start = domain;

    while (*start) {
        const char *dot = strchr(start, '.');
        size_t label_len = dot ? (size_t)(dot - start) : strlen(start);
        *p++ = (uint8_t)label_len;
        memcpy(p, start, label_len);
        p += label_len;
        start = dot ? dot + 1 : start + label_len;
    }
    *p++ = 0;  // root label
    return p - buf;
}

// Build and send DNS query, return parsed A records
int dns_resolve(const char *nameserver, const char *domain, uint16_t qtype) {
    int fd = socket(AF_INET, SOCK_DGRAM, 0);
    if (fd < 0) return -1;

    struct sockaddr_in dst = {0};
    dst.sin_family = AF_INET;
    dst.sin_port   = htons(53);
    inet_pton(AF_INET, nameserver, &dst.sin_addr);

    // Set timeout
    struct timeval tv = { .tv_sec = 5 };
    setsockopt(fd, SOL_SOCKET, SO_RCVTIMEO, &tv, sizeof(tv));

    // Build query
    uint8_t query[512];
    memset(query, 0, sizeof(query));

    struct dns_header *hdr = (struct dns_header *)query;
    hdr->id      = htons((uint16_t)(rand() & 0xFFFF));
    hdr->flags   = htons(0x0100);  // QR=0, RD=1 (recursion desired)
    hdr->qdcount = htons(1);

    uint8_t *qptr = query + sizeof(struct dns_header);
    size_t name_len = encode_name(domain, qptr);
    qptr += name_len;

    // QTYPE + QCLASS
    *(uint16_t *)qptr = htons(qtype);  qptr += 2;
    *(uint16_t *)qptr = htons(1);      qptr += 2;  // IN class

    size_t query_len = qptr - query;

    // Send
    sendto(fd, query, query_len, 0, (struct sockaddr *)&dst, sizeof(dst));

    // Receive
    uint8_t answer[4096];
    ssize_t n = recvfrom(fd, answer, sizeof(answer), 0, NULL, NULL);
    close(fd);

    if (n < (ssize_t)sizeof(struct dns_header)) return -1;

    struct dns_header *rhdr = (struct dns_header *)answer;

    // Check response
    if (ntohs(rhdr->id) != ntohs(hdr->id)) return -1;
    uint16_t flags = ntohs(rhdr->flags);
    if (!(flags & 0x8000)) return -1;  // not a response
    int rcode = flags & 0x000F;
    if (rcode != 0) {
        fprintf(stderr, "DNS error: rcode=%d\n", rcode);
        return -1;
    }

    int ancount = ntohs(rhdr->ancount);
    printf("answers: %d\n", ancount);

    // Skip question section
    uint8_t *ptr = answer + sizeof(struct dns_header);
    uint8_t *end = answer + n;

    // Skip QNAME
    while (ptr < end && *ptr != 0) {
        if ((*ptr & 0xC0) == 0xC0) { ptr += 2; goto skip_done; }
        ptr += *ptr + 1;
    }
    ptr++;  // skip null terminator
skip_done:
    ptr += 4;  // skip QTYPE + QCLASS

    // Parse answers
    for (int i = 0; i < ancount && ptr < end; i++) {
        // Skip NAME (may be compressed)
        if ((*ptr & 0xC0) == 0xC0) {
            ptr += 2;
        } else {
            while (ptr < end && *ptr != 0) ptr += *ptr + 1;
            ptr++;
        }

        if (ptr + 10 > end) break;

        uint16_t atype    = ntohs(*(uint16_t *)ptr); ptr += 2;
        uint16_t aclass   = ntohs(*(uint16_t *)ptr); ptr += 2;
        uint32_t ttl      = ntohl(*(uint32_t *)ptr); ptr += 4;
        uint16_t rdlength = ntohs(*(uint16_t *)ptr); ptr += 2;
        (void)aclass;

        if (ptr + rdlength > end) break;

        if (atype == 1 && rdlength == 4) {  // A record
            char ip[INET_ADDRSTRLEN];
            inet_ntop(AF_INET, ptr, ip, sizeof(ip));
            printf("  A: %s (ttl=%u)\n", ip, ttl);
        } else if (atype == 28 && rdlength == 16) {  // AAAA
            char ip[INET6_ADDRSTRLEN];
            inet_ntop(AF_INET6, ptr, ip, sizeof(ip));
            printf("  AAAA: %s (ttl=%u)\n", ip, ttl);
        } else if (atype == 5) {  // CNAME
            char cname[256];
            dn_expand(answer, end, ptr, cname, sizeof(cname));
            printf("  CNAME: %s (ttl=%u)\n", cname, ttl);
        } else if (atype == 16) {  // TXT
            int txtlen = ptr[0];
            printf("  TXT: \"%.*s\" (ttl=%u)\n", txtlen, ptr + 1, ttl);
        }

        ptr += rdlength;
    }

    return 0;
}

int main(void) {
    srand(time(NULL));
    dns_resolve("8.8.8.8", "example.com", 1);   // A
    dns_resolve("8.8.8.8", "example.com", 28);   // AAAA
    dns_resolve("8.8.8.8", "example.com", 16);   // TXT
    return 0;
}
```

---

## DNS over TCP

```c
// DNS over TCP: used when response > 512 bytes, for zone transfers (AXFR), or to bypass UDP filtering
// Format: 2-byte length prefix (network order) + DNS message

int dns_tcp_query(const char *server, const uint8_t *query, size_t qlen,
                  uint8_t *answer, size_t answer_sz) {
    int fd = socket(AF_INET, SOCK_STREAM, 0);
    struct sockaddr_in dst = {0};
    dst.sin_family = AF_INET;
    dst.sin_port   = htons(53);
    inet_pton(AF_INET, server, &dst.sin_addr);

    if (connect(fd, (struct sockaddr *)&dst, sizeof(dst)) < 0) {
        close(fd);
        return -1;
    }

    // Send: 2-byte length + query
    uint16_t tcp_len = htons(qlen);
    send(fd, &tcp_len, 2, MSG_NOSIGNAL);
    send(fd, query, qlen, MSG_NOSIGNAL);

    // Receive: 2-byte length + response
    uint16_t resp_len;
    recv(fd, &resp_len, 2, MSG_WAITALL);
    resp_len = ntohs(resp_len);

    if (resp_len > answer_sz) { close(fd); return -1; }

    ssize_t total = 0;
    while (total < resp_len) {
        ssize_t n = recv(fd, answer + total, resp_len - total, 0);
        if (n <= 0) break;
        total += n;
    }

    close(fd);
    return (int)total;
}
```

---

## DNS Tunneling Concept

```c
// Encode arbitrary data in DNS queries for covert exfiltration
// Subdomain labels: max 63 bytes each, max 253 total domain length
// Base32/Base64 encode data into subdomain labels

// Encoding data into query:
//   <encoded_chunk>.<encoded_chunk>.tunnel.example.com
//   Each label ≤ 63 chars, total ≤ 253 chars
//   ~180 bytes of payload per query with base32 (after overhead)

// Receiving data in response:
//   TXT records — up to ~255 bytes per string, multiple strings per record
//   CNAME — one name per response
//   NULL records — arbitrary binary (if resolver passes through)
//   A/AAAA — 4/16 bytes per record, multiple records

// Base32 is preferred over Base64 for subdomains (case-insensitive, DNS-safe charset)
// Base32 alphabet for DNS: "abcdefghijklmnopqrstuvwxyz234567"

// Upstream (client → server): data in query subdomains
// Downstream (server → client): data in TXT/CNAME/NULL response records

// Practical limits:
//   ~110 bytes upstream per query (after base32 + label overhead)
//   ~200 bytes downstream per TXT response
//   Latency: DNS RTT per chunk (slow, but stealthy)

// Detection evasion:
//   - Keep query rate low
//   - Vary query types
//   - Use legitimate-looking domain names
//   - Add jitter between queries
//   - Mimic normal DNS patterns (TTL, record counts)
```

---

## /etc/resolv.conf Parsing

```c
// Format:
//   nameserver 8.8.8.8
//   nameserver 8.8.4.4
//   search example.com local.lan
//   domain example.com
//   options ndots:1 timeout:5 attempts:3 rotate

#include <stdio.h>
#include <string.h>
#include <arpa/inet.h>

struct resolv_conf {
    struct in_addr nameservers[3];
    int ns_count;
    char search[6][256];
    int search_count;
};

int parse_resolv_conf(struct resolv_conf *rc) {
    memset(rc, 0, sizeof(*rc));

    FILE *f = fopen("/etc/resolv.conf", "r");
    if (!f) return -1;

    char line[512];
    while (fgets(line, sizeof(line), f)) {
        if (line[0] == '#' || line[0] == ';') continue;

        char *nl = strchr(line, '\n');
        if (nl) *nl = '\0';

        if (strncmp(line, "nameserver ", 11) == 0 && rc->ns_count < 3) {
            inet_pton(AF_INET, line + 11, &rc->nameservers[rc->ns_count++]);
        } else if (strncmp(line, "search ", 7) == 0) {
            char *tok = strtok(line + 7, " \t");
            while (tok && rc->search_count < 6) {
                strncpy(rc->search[rc->search_count++], tok, 255);
                tok = strtok(NULL, " \t");
            }
        }
    }

    fclose(f);
    return 0;
}
```

## /etc/hosts Parsing

```c
// Format:
//   127.0.0.1    localhost
//   192.168.1.1  router gateway.local
//   ::1          localhost ip6-localhost

int lookup_hosts_file(const char *hostname, char *ip_out, size_t ip_out_sz) {
    FILE *f = fopen("/etc/hosts", "r");
    if (!f) return -1;

    char line[512];
    while (fgets(line, sizeof(line), f)) {
        if (line[0] == '#' || line[0] == '\n') continue;

        char *nl = strchr(line, '\n');
        if (nl) *nl = '\0';

        char *ip = strtok(line, " \t");
        if (!ip) continue;

        char *name;
        while ((name = strtok(NULL, " \t")) != NULL) {
            if (strcasecmp(name, hostname) == 0) {
                strncpy(ip_out, ip, ip_out_sz - 1);
                fclose(f);
                return 0;
            }
        }
    }

    fclose(f);
    return -1;  // not found
}
```

---

## Record Type Quick Reference

| Type  | Value | RDATA                                    |
|-------|-------|------------------------------------------|
| A     | 1     | 4 bytes (IPv4 address)                   |
| NS    | 2     | Compressed domain name                   |
| CNAME | 5     | Compressed domain name                   |
| SOA   | 6     | MNAME, RNAME, serial, refresh, retry, expire, minimum |
| PTR   | 12    | Compressed domain name                   |
| MX    | 15    | 2-byte preference + compressed name      |
| TXT   | 16    | 1-byte length + string (can repeat)      |
| AAAA  | 28    | 16 bytes (IPv6 address)                  |
| SRV   | 33    | priority(2) + weight(2) + port(2) + name |
| OPT   | 41    | EDNS0 pseudo-record (in additional section) |
| ANY   | 255   | Request all types                        |

---

## Compile

```bash
gcc -o dns_resolve dns_resolve.c -lresolv    # for res_query, dn_expand, ns_*
gcc -o dns_raw dns_raw.c                      # raw UDP resolver needs no extra libs
```
