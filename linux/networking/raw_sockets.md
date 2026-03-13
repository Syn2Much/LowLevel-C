# Raw Sockets & Packet Crafting — Linux C Reference

## Raw Socket Creation

```c
#include <sys/socket.h>
#include <netinet/ip.h>
#include <netinet/tcp.h>
#include <netinet/udp.h>
#include <netinet/ip_icmp.h>
#include <netinet/if_ether.h>
#include <net/if.h>
#include <linux/if_packet.h>
#include <arpa/inet.h>
#include <unistd.h>
#include <string.h>
#include <stdio.h>

// Layer 3 raw sockets (AF_INET)
// Kernel handles ethernet framing, you craft from IP layer up

// Receive all TCP packets destined for this host
int fd = socket(AF_INET, SOCK_RAW, IPPROTO_TCP);

// Receive all ICMP packets
int fd = socket(AF_INET, SOCK_RAW, IPPROTO_ICMP);

// IPPROTO_RAW — send only, you provide the full IP header
int fd = socket(AF_INET, SOCK_RAW, IPPROTO_RAW);
// IP_HDRINCL is automatically set for IPPROTO_RAW

// Manually set IP_HDRINCL (craft your own IP header)
int one = 1;
setsockopt(fd, IPPROTO_IP, IP_HDRINCL, &one, sizeof(one));
// With IP_HDRINCL:
//   - You fill in the entire IP header
//   - Kernel fills ip_id and ip_check if you set them to 0
//   - Kernel fills ip_src if you set it to 0 (but you usually want to spoof it)

// Requires CAP_NET_RAW or root
```

---

## AF_PACKET — Layer 2 Access

```c
#include <linux/if_packet.h>
#include <net/ethernet.h>
#include <net/if.h>
#include <sys/ioctl.h>

// SOCK_RAW — includes ethernet header in received frames
int fd = socket(AF_PACKET, SOCK_RAW, htons(ETH_P_ALL));
// ETH_P_ALL  — all protocols
// ETH_P_IP   — IPv4 only
// ETH_P_ARP  — ARP only
// ETH_P_IPV6 — IPv6 only
// ETH_P_8021Q — VLAN tagged

// SOCK_DGRAM — ethernet header is stripped (cooked capture)
int fd = socket(AF_PACKET, SOCK_DGRAM, htons(ETH_P_ALL));
// Received data starts at network layer (IP header)
// struct sockaddr_ll provides link-layer info

// Bind to specific interface
struct sockaddr_ll sll = {0};
sll.sll_family   = AF_PACKET;
sll.sll_protocol = htons(ETH_P_ALL);
sll.sll_ifindex  = if_nametoindex("eth0");
bind(fd, (struct sockaddr *)&sll, sizeof(sll));
```

### struct sockaddr_ll

```c
struct sockaddr_ll {
    unsigned short sll_family;    // AF_PACKET
    unsigned short sll_protocol;  // ETH_P_* in network byte order
    int            sll_ifindex;   // interface index
    unsigned short sll_hatype;    // ARP hardware type (ARPHRD_ETHER = 1)
    unsigned char  sll_pkttype;   // PACKET_HOST, PACKET_BROADCAST, PACKET_MULTICAST,
                                  // PACKET_OTHERHOST, PACKET_OUTGOING
    unsigned char  sll_halen;     // MAC address length (6)
    unsigned char  sll_addr[8];   // MAC address
};

// Get interface index
unsigned int ifindex = if_nametoindex("eth0");

// Or via ioctl
struct ifreq ifr;
strncpy(ifr.ifr_name, "eth0", IFNAMSIZ - 1);
ioctl(fd, SIOCGIFINDEX, &ifr);
int ifindex = ifr.ifr_ifindex;

// Get interface MAC address
ioctl(fd, SIOCGIFHWADDR, &ifr);
unsigned char *mac = (unsigned char *)ifr.ifr_hwaddr.sa_data;
```

---

## Protocol Headers

### Ethernet Header

```c
#include <netinet/if_ether.h>

struct ethhdr {
    unsigned char  h_dest[ETH_ALEN];    // destination MAC (6 bytes)
    unsigned char  h_source[ETH_ALEN];  // source MAC (6 bytes)
    __be16         h_proto;             // ETH_P_IP, ETH_P_ARP, etc.
};
// Total: 14 bytes
// ETH_ALEN = 6
```

### IP Header

```c
#include <netinet/ip.h>

struct iphdr {
#if __BYTE_ORDER == __LITTLE_ENDIAN
    unsigned int ihl:4;       // header length in 32-bit words (usually 5 = 20 bytes)
    unsigned int version:4;   // 4
#elif __BYTE_ORDER == __BIG_ENDIAN
    unsigned int version:4;
    unsigned int ihl:4;
#endif
    uint8_t  tos;             // type of service / DSCP
    uint16_t tot_len;         // total length (header + payload), network order
    uint16_t id;              // identification (fragmentation)
    uint16_t frag_off;        // fragment offset + flags (DF=0x4000, MF=0x2000)
    uint8_t  ttl;             // time to live
    uint8_t  protocol;        // IPPROTO_TCP(6), IPPROTO_UDP(17), IPPROTO_ICMP(1)
    uint16_t check;           // header checksum
    uint32_t saddr;           // source IP (network order)
    uint32_t daddr;           // destination IP (network order)
};
// Minimum size: 20 bytes (ihl=5)
```

### TCP Header

```c
#include <netinet/tcp.h>

struct tcphdr {
    uint16_t source;     // source port (network order)
    uint16_t dest;       // destination port (network order)
    uint32_t seq;        // sequence number
    uint32_t ack_seq;    // acknowledgment number
#if __BYTE_ORDER == __LITTLE_ENDIAN
    uint16_t res1:4;     // reserved
    uint16_t doff:4;     // data offset (header length in 32-bit words, usually 5)
    uint16_t fin:1;
    uint16_t syn:1;
    uint16_t rst:1;
    uint16_t psh:1;
    uint16_t ack:1;
    uint16_t urg:1;
    uint16_t res2:2;
#elif __BYTE_ORDER == __BIG_ENDIAN
    uint16_t doff:4;
    uint16_t res1:4;
    uint16_t res2:2;
    uint16_t urg:1;
    uint16_t ack:1;
    uint16_t psh:1;
    uint16_t rst:1;
    uint16_t syn:1;
    uint16_t fin:1;
#endif
    uint16_t window;     // window size
    uint16_t check;      // checksum (includes pseudo-header)
    uint16_t urg_ptr;    // urgent pointer
};
// Minimum size: 20 bytes (doff=5)
```

### UDP Header

```c
#include <netinet/udp.h>

struct udphdr {
    uint16_t source;  // source port
    uint16_t dest;    // destination port
    uint16_t len;     // length (header + payload, min 8)
    uint16_t check;   // checksum (optional for IPv4, mandatory IPv6)
};
// Size: 8 bytes
```

### ICMP Header

```c
#include <netinet/ip_icmp.h>

struct icmphdr {
    uint8_t  type;      // message type
    uint8_t  code;      // type-specific code
    uint16_t checksum;
    union {
        struct { uint16_t id; uint16_t sequence; } echo;  // ECHO_REQUEST/REPLY
        uint32_t gateway;                                  // REDIRECT
        struct { uint16_t __unused; uint16_t mtu; } frag;  // DEST_UNREACH/NEED_FRAG
    } un;
};

// Common types
// 0  — Echo Reply
// 3  — Destination Unreachable (codes: 0=net, 1=host, 3=port, 4=frag needed)
// 5  — Redirect
// 8  — Echo Request
// 11 — Time Exceeded (code 0=TTL expired)
```

---

## Checksum Calculation

```c
// Standard internet checksum (RFC 1071)
// Used for IP header, ICMP, and as base for TCP/UDP
uint16_t checksum(const void *data, size_t len) {
    const uint16_t *ptr = data;
    uint32_t sum = 0;

    while (len > 1) {
        sum += *ptr++;
        len -= 2;
    }
    if (len == 1) {
        sum += *(const uint8_t *)ptr;
    }

    sum = (sum >> 16) + (sum & 0xFFFF);
    sum += (sum >> 16);
    return (uint16_t)(~sum);
}

// TCP/UDP pseudo-header for checksum (IPv4)
struct pseudo_header {
    uint32_t src_addr;
    uint32_t dst_addr;
    uint8_t  zero;
    uint8_t  protocol;   // IPPROTO_TCP=6 or IPPROTO_UDP=17
    uint16_t length;     // TCP/UDP header + payload length
};

uint16_t tcp_checksum(struct iphdr *ip, struct tcphdr *tcp, size_t tcp_len) {
    struct pseudo_header ph = {0};
    ph.src_addr = ip->saddr;
    ph.dst_addr = ip->daddr;
    ph.protocol = IPPROTO_TCP;
    ph.length   = htons(tcp_len);

    // Concatenate pseudo-header + TCP segment for checksum
    size_t total = sizeof(ph) + tcp_len;
    uint8_t *buf = calloc(1, total);
    memcpy(buf, &ph, sizeof(ph));
    memcpy(buf + sizeof(ph), tcp, tcp_len);

    tcp->check = 0;
    memcpy(buf + sizeof(ph), tcp, tcp_len);  // re-copy with check=0

    uint16_t ck = checksum(buf, total);
    free(buf);
    return ck;
}
```

---

## Full SYN Packet Crafter

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include <sys/socket.h>
#include <netinet/ip.h>
#include <netinet/tcp.h>
#include <arpa/inet.h>

struct pseudo_header {
    uint32_t src_addr;
    uint32_t dst_addr;
    uint8_t  zero;
    uint8_t  protocol;
    uint16_t length;
};

uint16_t checksum(const void *data, size_t len) {
    const uint16_t *ptr = data;
    uint32_t sum = 0;
    while (len > 1) { sum += *ptr++; len -= 2; }
    if (len == 1) sum += *(const uint8_t *)ptr;
    sum = (sum >> 16) + (sum & 0xFFFF);
    sum += (sum >> 16);
    return (uint16_t)(~sum);
}

int send_syn(const char *src_ip, const char *dst_ip, uint16_t src_port, uint16_t dst_port) {
    char packet[sizeof(struct iphdr) + sizeof(struct tcphdr)];
    memset(packet, 0, sizeof(packet));

    struct iphdr *ip   = (struct iphdr *)packet;
    struct tcphdr *tcp = (struct tcphdr *)(packet + sizeof(struct iphdr));

    // IP header
    ip->version  = 4;
    ip->ihl      = 5;
    ip->tos      = 0;
    ip->tot_len  = htons(sizeof(packet));
    ip->id       = htons(54321);
    ip->frag_off = htons(0x4000);  // DF flag
    ip->ttl      = 64;
    ip->protocol = IPPROTO_TCP;
    ip->check    = 0;
    inet_pton(AF_INET, src_ip, &ip->saddr);
    inet_pton(AF_INET, dst_ip, &ip->daddr);
    ip->check = checksum(ip, sizeof(struct iphdr));

    // TCP header
    tcp->source  = htons(src_port);
    tcp->dest    = htons(dst_port);
    tcp->seq     = htonl(0x12345678);
    tcp->ack_seq = 0;
    tcp->doff    = 5;
    tcp->syn     = 1;
    tcp->window  = htons(65535);
    tcp->check   = 0;
    tcp->urg_ptr = 0;

    // TCP checksum with pseudo-header
    struct pseudo_header ph = {0};
    ph.src_addr = ip->saddr;
    ph.dst_addr = ip->daddr;
    ph.protocol = IPPROTO_TCP;
    ph.length   = htons(sizeof(struct tcphdr));

    size_t psize = sizeof(ph) + sizeof(struct tcphdr);
    uint8_t *csbuf = calloc(1, psize);
    memcpy(csbuf, &ph, sizeof(ph));
    memcpy(csbuf + sizeof(ph), tcp, sizeof(struct tcphdr));
    tcp->check = checksum(csbuf, psize);
    free(csbuf);

    // Send
    int fd = socket(AF_INET, SOCK_RAW, IPPROTO_RAW);
    if (fd < 0) { perror("socket"); return -1; }

    struct sockaddr_in dst = {0};
    dst.sin_family = AF_INET;
    dst.sin_addr.s_addr = ip->daddr;

    ssize_t n = sendto(fd, packet, sizeof(packet), 0,
                       (struct sockaddr *)&dst, sizeof(dst));
    close(fd);
    return (n > 0) ? 0 : -1;
}

int main(void) {
    send_syn("192.168.1.100", "192.168.1.1", 12345, 80);
    return 0;
}
```

---

## Full ICMP Ping

```c
#include <stdio.h>
#include <string.h>
#include <unistd.h>
#include <sys/socket.h>
#include <netinet/ip.h>
#include <netinet/ip_icmp.h>
#include <arpa/inet.h>
#include <sys/time.h>
#include <errno.h>

uint16_t checksum(const void *data, size_t len) {
    const uint16_t *ptr = data;
    uint32_t sum = 0;
    while (len > 1) { sum += *ptr++; len -= 2; }
    if (len == 1) sum += *(const uint8_t *)ptr;
    sum = (sum >> 16) + (sum & 0xFFFF);
    sum += (sum >> 16);
    return (uint16_t)(~sum);
}

int ping(const char *target) {
    int fd = socket(AF_INET, SOCK_RAW, IPPROTO_ICMP);
    if (fd < 0) { perror("socket"); return -1; }

    struct sockaddr_in dst = {0};
    dst.sin_family = AF_INET;
    inet_pton(AF_INET, target, &dst.sin_addr);

    // Set receive timeout
    struct timeval tv = { .tv_sec = 2, .tv_usec = 0 };
    setsockopt(fd, SOL_SOCKET, SO_RCVTIMEO, &tv, sizeof(tv));

    for (int seq = 0; seq < 4; seq++) {
        // Build ICMP echo request
        struct {
            struct icmphdr hdr;
            char data[56];  // total = 64 bytes (like standard ping)
        } pkt;
        memset(&pkt, 0, sizeof(pkt));

        pkt.hdr.type             = ICMP_ECHO;    // 8
        pkt.hdr.code             = 0;
        pkt.hdr.un.echo.id       = htons(getpid() & 0xFFFF);
        pkt.hdr.un.echo.sequence = htons(seq);
        pkt.hdr.checksum         = 0;
        pkt.hdr.checksum         = checksum(&pkt, sizeof(pkt));

        struct timeval t_send;
        gettimeofday(&t_send, NULL);

        sendto(fd, &pkt, sizeof(pkt), 0, (struct sockaddr *)&dst, sizeof(dst));

        // Receive reply
        char rbuf[1024];
        struct sockaddr_in from;
        socklen_t fromlen = sizeof(from);
        ssize_t n = recvfrom(fd, rbuf, sizeof(rbuf), 0,
                             (struct sockaddr *)&from, &fromlen);
        if (n < 0) {
            if (errno == EAGAIN || errno == EWOULDBLOCK) {
                printf("timeout\n");
                continue;
            }
            break;
        }

        struct timeval t_recv;
        gettimeofday(&t_recv, NULL);

        // Parse IP header + ICMP reply
        struct iphdr *ip = (struct iphdr *)rbuf;
        size_t ip_hdr_len = ip->ihl * 4;
        struct icmphdr *reply = (struct icmphdr *)(rbuf + ip_hdr_len);

        if (reply->type == ICMP_ECHOREPLY) {
            double ms = (t_recv.tv_sec - t_send.tv_sec) * 1000.0 +
                        (t_recv.tv_usec - t_send.tv_usec) / 1000.0;

            char src[INET_ADDRSTRLEN];
            inet_ntop(AF_INET, &from.sin_addr, src, sizeof(src));
            printf("%zd bytes from %s: seq=%d ttl=%d time=%.1f ms\n",
                   n - ip_hdr_len, src, seq, ip->ttl, ms);
        }

        sleep(1);
    }

    close(fd);
    return 0;
}

int main(int argc, char *argv[]) {
    if (argc < 2) { fprintf(stderr, "usage: %s <ip>\n", argv[0]); return 1; }
    return ping(argv[1]);
}
```

---

## Full Packet Sniffer (AF_PACKET)

```c
#include <stdio.h>
#include <string.h>
#include <unistd.h>
#include <sys/socket.h>
#include <linux/if_packet.h>
#include <net/ethernet.h>
#include <netinet/ip.h>
#include <netinet/tcp.h>
#include <netinet/udp.h>
#include <arpa/inet.h>
#include <net/if.h>

int main(void) {
    int fd = socket(AF_PACKET, SOCK_RAW, htons(ETH_P_ALL));
    if (fd < 0) { perror("socket"); return 1; }

    // Optionally bind to interface
    struct sockaddr_ll sll = {0};
    sll.sll_family   = AF_PACKET;
    sll.sll_protocol = htons(ETH_P_ALL);
    sll.sll_ifindex  = if_nametoindex("eth0");
    if (sll.sll_ifindex > 0)
        bind(fd, (struct sockaddr *)&sll, sizeof(sll));

    uint8_t buf[65536];
    for (;;) {
        ssize_t n = recvfrom(fd, buf, sizeof(buf), 0, NULL, NULL);
        if (n < (ssize_t)sizeof(struct ethhdr)) continue;

        struct ethhdr *eth = (struct ethhdr *)buf;
        printf("ETH: %02x:%02x:%02x:%02x:%02x:%02x -> %02x:%02x:%02x:%02x:%02x:%02x proto=0x%04x\n",
               eth->h_source[0], eth->h_source[1], eth->h_source[2],
               eth->h_source[3], eth->h_source[4], eth->h_source[5],
               eth->h_dest[0], eth->h_dest[1], eth->h_dest[2],
               eth->h_dest[3], eth->h_dest[4], eth->h_dest[5],
               ntohs(eth->h_proto));

        if (ntohs(eth->h_proto) != ETH_P_IP) continue;

        struct iphdr *ip = (struct iphdr *)(buf + sizeof(struct ethhdr));
        char src[INET_ADDRSTRLEN], dst[INET_ADDRSTRLEN];
        inet_ntop(AF_INET, &ip->saddr, src, sizeof(src));
        inet_ntop(AF_INET, &ip->daddr, dst, sizeof(dst));

        printf("  IP: %s -> %s proto=%d ttl=%d len=%d\n",
               src, dst, ip->protocol, ip->ttl, ntohs(ip->tot_len));

        size_t ip_hdr_len = ip->ihl * 4;
        uint8_t *transport = buf + sizeof(struct ethhdr) + ip_hdr_len;

        if (ip->protocol == IPPROTO_TCP) {
            struct tcphdr *tcp = (struct tcphdr *)transport;
            printf("  TCP: %d -> %d [%s%s%s%s%s%s] seq=%u ack=%u\n",
                   ntohs(tcp->source), ntohs(tcp->dest),
                   tcp->syn ? "S" : "", tcp->ack ? "A" : "",
                   tcp->fin ? "F" : "", tcp->rst ? "R" : "",
                   tcp->psh ? "P" : "", tcp->urg ? "U" : "",
                   ntohl(tcp->seq), ntohl(tcp->ack_seq));
        } else if (ip->protocol == IPPROTO_UDP) {
            struct udphdr *udp = (struct udphdr *)transport;
            printf("  UDP: %d -> %d len=%d\n",
                   ntohs(udp->source), ntohs(udp->dest), ntohs(udp->len));
        }
    }

    close(fd);
    return 0;
}
```

---

## ARP Packet Crafting

```c
#include <net/if_arp.h>
#include <netinet/if_ether.h>  // struct ether_arp

struct ether_arp {
    struct arphdr ea_hdr;        // fixed header
    uint8_t arp_sha[ETH_ALEN];  // sender hardware address (MAC)
    uint8_t arp_spa[4];         // sender protocol address (IP)
    uint8_t arp_tha[ETH_ALEN];  // target hardware address
    uint8_t arp_tpa[4];         // target protocol address
};

struct arphdr {
    uint16_t ar_hrd;  // hardware type (ARPHRD_ETHER = 1)
    uint16_t ar_pro;  // protocol type (ETH_P_IP = 0x0800)
    uint8_t  ar_hln;  // hardware addr length (6)
    uint8_t  ar_pln;  // protocol addr length (4)
    uint16_t ar_op;   // operation: ARPOP_REQUEST=1, ARPOP_REPLY=2
};

// Send ARP request
void send_arp_request(int fd, int ifindex, const uint8_t *src_mac,
                      uint32_t src_ip, uint32_t target_ip) {
    uint8_t frame[sizeof(struct ethhdr) + sizeof(struct ether_arp)];
    memset(frame, 0, sizeof(frame));

    struct ethhdr *eth = (struct ethhdr *)frame;
    memset(eth->h_dest, 0xFF, ETH_ALEN);       // broadcast
    memcpy(eth->h_source, src_mac, ETH_ALEN);
    eth->h_proto = htons(ETH_P_ARP);

    struct ether_arp *arp = (struct ether_arp *)(frame + sizeof(struct ethhdr));
    arp->ea_hdr.ar_hrd = htons(ARPHRD_ETHER);
    arp->ea_hdr.ar_pro = htons(ETH_P_IP);
    arp->ea_hdr.ar_hln = ETH_ALEN;
    arp->ea_hdr.ar_pln = 4;
    arp->ea_hdr.ar_op  = htons(ARPOP_REQUEST);

    memcpy(arp->arp_sha, src_mac, ETH_ALEN);
    memcpy(arp->arp_spa, &src_ip, 4);
    memset(arp->arp_tha, 0, ETH_ALEN);           // unknown
    memcpy(arp->arp_tpa, &target_ip, 4);

    struct sockaddr_ll sll = {0};
    sll.sll_family   = AF_PACKET;
    sll.sll_protocol = htons(ETH_P_ARP);
    sll.sll_ifindex  = ifindex;
    sll.sll_halen    = ETH_ALEN;
    memset(sll.sll_addr, 0xFF, ETH_ALEN);

    sendto(fd, frame, sizeof(frame), 0, (struct sockaddr *)&sll, sizeof(sll));
}

// For ARP spoofing: send ARPOP_REPLY with your MAC + victim's IP
// Same structure, ar_op = htons(ARPOP_REPLY), fill arp_tha with target MAC
```

---

## Promiscuous Mode

```c
#include <linux/if_packet.h>

// Method 1: PACKET_ADD_MEMBERSHIP (preferred for AF_PACKET)
struct packet_mreq mr = {0};
mr.mr_ifindex = if_nametoindex("eth0");
mr.mr_type    = PACKET_MR_PROMISC;
setsockopt(fd, SOL_PACKET, PACKET_ADD_MEMBERSHIP, &mr, sizeof(mr));

// Remove:
setsockopt(fd, SOL_PACKET, PACKET_DROP_MEMBERSHIP, &mr, sizeof(mr));

// Method 2: ioctl (sets on the interface itself, affects all sockets)
struct ifreq ifr;
strncpy(ifr.ifr_name, "eth0", IFNAMSIZ - 1);
ioctl(fd, SIOCGIFFLAGS, &ifr);
ifr.ifr_flags |= IFF_PROMISC;
ioctl(fd, SIOCSIFFLAGS, &ifr);
```

---

## BPF Filters (Socket-level packet filtering)

```c
#include <linux/filter.h>

// BPF bytecode — generated by `tcpdump -dd "tcp port 80"`
// Each instruction: { opcode, jt, jf, k }
struct sock_filter code[] = {
    { 0x28, 0, 0, 0x0000000c },  // ldh [12]  — ethertype
    { 0x15, 0, 6, 0x000086dd },  // jeq #0x86dd (IPv6) -> skip
    { 0x15, 0, 4, 0x00000800 },  // jeq #0x800 (IPv4)
    { 0x30, 0, 0, 0x00000017 },  // ldb [23]  — IP protocol
    { 0x15, 0, 2, 0x00000006 },  // jeq #6 (TCP)
    { 0x28, 0, 0, 0x00000014 },  // ldh [20]  — dest port (simplified)
    { 0x15, 0, 0, 0x00000050 },  // jeq #80
    { 0x06, 0, 0, 0x00040000 },  // ret #262144 (accept)
    { 0x06, 0, 0, 0x00000000 },  // ret #0 (reject)
};

struct sock_fprog bpf = {
    .len    = sizeof(code) / sizeof(code[0]),
    .filter = code,
};

// Attach to socket
setsockopt(fd, SOL_SOCKET, SO_ATTACH_FILTER, &bpf, sizeof(bpf));

// Detach
int dummy = 0;
setsockopt(fd, SOL_SOCKET, SO_DETACH_FILTER, &dummy, sizeof(dummy));

// Generate BPF bytecode from tcpdump:
//   tcpdump -dd "tcp port 80"           → C array
//   tcpdump -d  "tcp port 80"           → human-readable
//   tcpdump -ddd "tcp port 80"          → raw numbers
```

---

## PACKET_MMAP — High-Speed Ring Buffer Capture

```c
#include <sys/mman.h>
#include <linux/if_packet.h>

// PACKET_MMAP uses shared memory ring buffer between kernel and userspace
// Avoids per-packet syscall overhead

// 1. Create AF_PACKET socket
int fd = socket(AF_PACKET, SOCK_RAW, htons(ETH_P_ALL));

// 2. Configure ring buffer
struct tpacket_req req = {0};
req.tp_block_size = 4096 * 16;     // 64K per block
req.tp_block_nr   = 64;            // 64 blocks = 4MB total
req.tp_frame_size = 4096;          // frame size
req.tp_frame_nr   = (req.tp_block_size / req.tp_frame_size) * req.tp_block_nr;

setsockopt(fd, SOL_PACKET, PACKET_RX_RING, &req, sizeof(req));

// 3. mmap the ring buffer
size_t ring_size = req.tp_block_size * req.tp_block_nr;
void *ring = mmap(NULL, ring_size, PROT_READ | PROT_WRITE,
                  MAP_SHARED, fd, 0);

// 4. Read frames from ring
struct tpacket_hdr *hdr;
size_t frame_idx = 0;

for (;;) {
    hdr = (struct tpacket_hdr *)((uint8_t *)ring +
           frame_idx * req.tp_frame_size);

    // Spin until frame is ready
    while ((hdr->tp_status & TP_STATUS_USER) == 0) {
        // Could use poll() here instead of spinning
        struct pollfd pfd = { .fd = fd, .events = POLLIN };
        poll(&pfd, 1, -1);
    }

    // Frame is ready — data starts at hdr + hdr->tp_mac
    uint8_t *data = (uint8_t *)hdr + hdr->tp_mac;
    size_t len = hdr->tp_len;

    // Process packet...

    // Release frame back to kernel
    hdr->tp_status = TP_STATUS_KERNEL;

    frame_idx = (frame_idx + 1) % req.tp_frame_nr;
}

munmap(ring, ring_size);
```

---

## Capabilities

```bash
# Give binary raw socket capability (instead of running as root)
sudo setcap cap_net_raw+ep ./my_sniffer

# Check capabilities
getcap ./my_sniffer

# In code, check if capable:
#include <sys/capability.h>
# Link with -lcap
```

## Compile

```bash
gcc -o syn_send syn_send.c
gcc -o sniffer sniffer.c
gcc -o ping ping.c
# All require root or CAP_NET_RAW to run
```
