# Netlink Sockets — Linux C Reference

Kernel-userspace communication interface. Used by `ip`, `iproute2`, `NetworkManager`, etc.

## Socket Creation

```c
#include <linux/netlink.h>
#include <linux/rtnetlink.h>
#include <linux/if.h>
#include <sys/socket.h>
#include <string.h>
#include <unistd.h>
#include <stdio.h>

// Protocols
// NETLINK_ROUTE        — routing tables, link info, addresses, neighbors, traffic control
// NETLINK_NETFILTER    — netfilter (iptables/nftables) interaction
// NETLINK_KOBJECT_UEVENT — kernel device events (udev)
// NETLINK_AUDIT        — audit subsystem
// NETLINK_CONNECTOR    — kernel connector
// NETLINK_GENERIC      — generic netlink (extensible, for custom kernel modules)
// NETLINK_SOCK_DIAG    — socket diagnostics (ss uses this)
// NETLINK_XFRM         — IPsec/XFRM policy and state
// NETLINK_CRYPTO       — kernel crypto API

int fd = socket(AF_NETLINK, SOCK_DGRAM, NETLINK_ROUTE);
// SOCK_RAW also works (identical for netlink)
```

---

## Binding

```c
struct sockaddr_nl sa = {0};
sa.nl_family = AF_NETLINK;
sa.nl_pid    = 0;      // 0 = kernel assigns (usually getpid(), but kernel picks unique)
sa.nl_groups = 0;      // multicast groups to subscribe to (0 = none)

bind(fd, (struct sockaddr *)&sa, sizeof(sa));

// For monitoring events (multicast):
sa.nl_groups = RTMGRP_LINK | RTMGRP_IPV4_IFADDR | RTMGRP_IPV4_ROUTE;
// RTMGRP_LINK          — link up/down, new interface
// RTMGRP_IPV4_IFADDR   — IPv4 address changes
// RTMGRP_IPV4_ROUTE    — IPv4 route changes
// RTMGRP_IPV6_IFADDR   — IPv6 address changes
// RTMGRP_IPV6_ROUTE    — IPv6 route changes
// RTMGRP_NEIGH         — neighbor (ARP) changes
```

---

## Message Structure

```c
// Every netlink message starts with nlmsghdr
struct nlmsghdr {
    uint32_t nlmsg_len;    // total message length (header + payload + padding)
    uint16_t nlmsg_type;   // message type (RTM_*, NLMSG_*)
    uint16_t nlmsg_flags;  // flags
    uint32_t nlmsg_seq;    // sequence number (for matching requests/replies)
    uint32_t nlmsg_pid;    // sender port ID (0 = kernel)
};

// --- Message types (NETLINK_ROUTE) ---
// Links (interfaces)
// RTM_NEWLINK    — new link / link info response
// RTM_DELLINK    — link removed
// RTM_GETLINK    — request link info
// RTM_SETLINK    — modify link

// Addresses
// RTM_NEWADDR    — new address / address info response
// RTM_DELADDR    — address removed
// RTM_GETADDR    — request address info

// Routes
// RTM_NEWROUTE   — new route / route info response
// RTM_DELROUTE   — route removed
// RTM_GETROUTE   — request route info

// Neighbors (ARP/NDP)
// RTM_NEWNEIGH   — new neighbor
// RTM_DELNEIGH   — neighbor removed
// RTM_GETNEIGH   — request neighbor info

// Generic
// NLMSG_NOOP     — no-op
// NLMSG_ERROR    — error response (struct nlmsgerr follows)
// NLMSG_DONE     — end of multipart message
// NLMSG_OVERRUN  — data lost

// --- Flags ---
// Request flags (in requests):
// NLM_F_REQUEST  — must be set in all requests
// NLM_F_DUMP     — return all entries (used with RTM_GET*)
// NLM_F_ACK      — request acknowledgment
// NLM_F_MULTI    — response is multipart (more messages follow)

// Modifier flags (for RTM_NEW*):
// NLM_F_CREATE   — create if doesn't exist
// NLM_F_REPLACE  — replace if exists
// NLM_F_EXCL     — fail if exists
// NLM_F_APPEND   — append to end of list
```

---

## NLMSG Macros

```c
// Alignment and traversal macros
NLMSG_ALIGN(len)       // align length to 4-byte boundary
NLMSG_LENGTH(payload)  // nlmsghdr size + payload (aligned)
NLMSG_SPACE(payload)   // total space including padding
NLMSG_DATA(nlh)        // pointer to payload after nlmsghdr
NLMSG_NEXT(nlh, len)   // advance to next message, decrement len
NLMSG_OK(nlh, len)     // check if message fits in remaining len
NLMSG_PAYLOAD(nlh, len) // payload length
```

---

## Attribute (rtattr) Parsing

```c
// Attributes follow the protocol-specific header (ifinfomsg, ifaddrmsg, etc.)
struct rtattr {
    unsigned short rta_len;   // total length (header + data)
    unsigned short rta_type;  // attribute type (IFLA_*, IFA_*, RTA_*, etc.)
};

// Traversal macros
RTA_OK(rta, len)       // check if attribute fits
RTA_NEXT(rta, len)     // advance to next attribute, decrement len
RTA_DATA(rta)          // pointer to attribute data
RTA_PAYLOAD(rta)       // data length (rta_len - header)
RTA_LENGTH(datalen)    // compute rta_len for given data size

// Usage pattern:
struct rtattr *rta = /* first attribute after protocol header */;
int rta_len = /* remaining length */;

for (; RTA_OK(rta, rta_len); rta = RTA_NEXT(rta, rta_len)) {
    switch (rta->rta_type) {
        case IFLA_IFNAME:
            printf("name: %s\n", (char *)RTA_DATA(rta));
            break;
        case IFLA_MTU:
            printf("mtu: %u\n", *(unsigned int *)RTA_DATA(rta));
            break;
        case IFLA_ADDRESS:
            // MAC address, RTA_PAYLOAD(rta) = 6
            break;
    }
}
```

---

## Protocol-Specific Headers

```c
#include <linux/if.h>
#include <linux/if_link.h>
#include <linux/if_addr.h>

// Follows nlmsghdr for RTM_*LINK messages
struct ifinfomsg {
    unsigned char  ifi_family;  // AF_UNSPEC
    unsigned short ifi_type;    // ARPHRD_ETHER, ARPHRD_LOOPBACK, etc.
    int            ifi_index;   // interface index
    unsigned int   ifi_flags;   // IFF_UP, IFF_RUNNING, IFF_LOOPBACK, etc.
    unsigned int   ifi_change;  // change mask (0xFFFFFFFF for all)
};
// Attributes: IFLA_IFNAME, IFLA_ADDRESS(MAC), IFLA_MTU, IFLA_LINK, IFLA_OPERSTATE, etc.

// Follows nlmsghdr for RTM_*ADDR messages
struct ifaddrmsg {
    uint8_t  ifa_family;     // AF_INET or AF_INET6
    uint8_t  ifa_prefixlen;  // prefix length (e.g., 24 for /24)
    uint8_t  ifa_flags;      // IFA_F_PERMANENT, IFA_F_TEMPORARY, etc.
    uint8_t  ifa_scope;      // RT_SCOPE_UNIVERSE, RT_SCOPE_LINK, etc.
    uint32_t ifa_index;      // interface index
};
// Attributes: IFA_ADDRESS, IFA_LOCAL, IFA_LABEL, IFA_BROADCAST, etc.

// Follows nlmsghdr for RTM_*ROUTE messages
struct rtmsg {
    unsigned char rtm_family;    // AF_INET, AF_INET6
    unsigned char rtm_dst_len;   // destination prefix length
    unsigned char rtm_src_len;   // source prefix length
    unsigned char rtm_tos;       // TOS filter
    unsigned char rtm_table;     // routing table (RT_TABLE_MAIN=254, RT_TABLE_LOCAL=255)
    unsigned char rtm_protocol;  // RTPROT_KERNEL, RTPROT_BOOT, RTPROT_STATIC, etc.
    unsigned char rtm_scope;     // RT_SCOPE_UNIVERSE, RT_SCOPE_LINK, etc.
    unsigned char rtm_type;      // RTN_UNICAST, RTN_LOCAL, RTN_BROADCAST, etc.
    unsigned int  rtm_flags;     // RTM_F_NOTIFY, RTM_F_CLONED, etc.
};
// Attributes: RTA_DST, RTA_SRC, RTA_GATEWAY, RTA_OIF(output iface), RTA_PREFSRC, RTA_METRICS, etc.
```

---

## Sending a Netlink Request

```c
// Helper: send a netlink request
int nl_request(int fd, uint16_t type, uint16_t flags, void *payload, size_t plen) {
    struct {
        struct nlmsghdr hdr;
        char data[8192];
    } req;
    memset(&req, 0, sizeof(req));

    req.hdr.nlmsg_len   = NLMSG_LENGTH(plen);
    req.hdr.nlmsg_type  = type;
    req.hdr.nlmsg_flags = flags;
    req.hdr.nlmsg_seq   = 1;
    req.hdr.nlmsg_pid   = getpid();

    if (payload && plen > 0)
        memcpy(NLMSG_DATA(&req.hdr), payload, plen);

    struct sockaddr_nl dst = {0};
    dst.nl_family = AF_NETLINK;
    dst.nl_pid    = 0;  // kernel

    return sendto(fd, &req, req.hdr.nlmsg_len, 0,
                  (struct sockaddr *)&dst, sizeof(dst));
}

// Helper: receive and process netlink response
int nl_recv(int fd, void (*handler)(struct nlmsghdr *)) {
    char buf[32768];
    struct sockaddr_nl from;
    socklen_t fromlen = sizeof(from);

    for (;;) {
        ssize_t n = recvfrom(fd, buf, sizeof(buf), 0,
                             (struct sockaddr *)&from, &fromlen);
        if (n < 0) return -1;

        struct nlmsghdr *nlh = (struct nlmsghdr *)buf;
        for (; NLMSG_OK(nlh, n); nlh = NLMSG_NEXT(nlh, n)) {
            if (nlh->nlmsg_type == NLMSG_DONE) return 0;
            if (nlh->nlmsg_type == NLMSG_ERROR) {
                struct nlmsgerr *err = NLMSG_DATA(nlh);
                if (err->error == 0) return 0;  // ACK
                fprintf(stderr, "netlink error: %d\n", err->error);
                return err->error;
            }
            handler(nlh);
        }
    }
}
```

---

## Full Example: List Network Interfaces with Addresses

```c
#include <stdio.h>
#include <string.h>
#include <unistd.h>
#include <sys/socket.h>
#include <linux/netlink.h>
#include <linux/rtnetlink.h>
#include <linux/if.h>
#include <arpa/inet.h>
#include <net/if.h>

void print_link(struct nlmsghdr *nlh) {
    struct ifinfomsg *ifi = NLMSG_DATA(nlh);
    struct rtattr *rta = (struct rtattr *)((char *)ifi + NLMSG_ALIGN(sizeof(*ifi)));
    int rta_len = nlh->nlmsg_len - NLMSG_LENGTH(sizeof(*ifi));

    char name[IF_NAMESIZE] = "?";
    unsigned char mac[6] = {0};
    int mtu = 0;
    int has_mac = 0;

    for (; RTA_OK(rta, rta_len); rta = RTA_NEXT(rta, rta_len)) {
        switch (rta->rta_type) {
            case IFLA_IFNAME:
                strncpy(name, RTA_DATA(rta), sizeof(name) - 1);
                break;
            case IFLA_ADDRESS:
                if (RTA_PAYLOAD(rta) == 6) {
                    memcpy(mac, RTA_DATA(rta), 6);
                    has_mac = 1;
                }
                break;
            case IFLA_MTU:
                mtu = *(int *)RTA_DATA(rta);
                break;
        }
    }

    printf("%-16s idx=%d mtu=%d flags=0x%x %s%s",
           name, ifi->ifi_index, mtu, ifi->ifi_flags,
           (ifi->ifi_flags & IFF_UP) ? "UP " : "DOWN ",
           (ifi->ifi_flags & IFF_RUNNING) ? "RUNNING" : "");
    if (has_mac)
        printf(" mac=%02x:%02x:%02x:%02x:%02x:%02x",
               mac[0], mac[1], mac[2], mac[3], mac[4], mac[5]);
    printf("\n");
}

void print_addr(struct nlmsghdr *nlh) {
    struct ifaddrmsg *ifa = NLMSG_DATA(nlh);
    struct rtattr *rta = (struct rtattr *)((char *)ifa + NLMSG_ALIGN(sizeof(*ifa)));
    int rta_len = nlh->nlmsg_len - NLMSG_LENGTH(sizeof(*ifa));

    char ifname[IF_NAMESIZE];
    if_indextoname(ifa->ifa_index, ifname);

    for (; RTA_OK(rta, rta_len); rta = RTA_NEXT(rta, rta_len)) {
        if (rta->rta_type == IFA_ADDRESS) {
            char addr[INET6_ADDRSTRLEN];
            inet_ntop(ifa->ifa_family, RTA_DATA(rta), addr, sizeof(addr));
            printf("  %-16s %s/%d\n", ifname, addr, ifa->ifa_prefixlen);
        }
    }
}

int main(void) {
    int fd = socket(AF_NETLINK, SOCK_DGRAM, NETLINK_ROUTE);
    if (fd < 0) { perror("socket"); return 1; }

    struct sockaddr_nl sa = { .nl_family = AF_NETLINK };
    bind(fd, (struct sockaddr *)&sa, sizeof(sa));

    // Request all links
    struct ifinfomsg ifi = { .ifi_family = AF_UNSPEC };
    struct {
        struct nlmsghdr hdr;
        struct ifinfomsg ifi;
    } link_req = {0};
    link_req.hdr.nlmsg_len   = NLMSG_LENGTH(sizeof(struct ifinfomsg));
    link_req.hdr.nlmsg_type  = RTM_GETLINK;
    link_req.hdr.nlmsg_flags = NLM_F_REQUEST | NLM_F_DUMP;
    link_req.hdr.nlmsg_seq   = 1;
    link_req.ifi.ifi_family  = AF_UNSPEC;

    send(fd, &link_req, link_req.hdr.nlmsg_len, 0);

    // Receive links
    char buf[32768];
    int done = 0;
    while (!done) {
        ssize_t n = recv(fd, buf, sizeof(buf), 0);
        struct nlmsghdr *nlh = (struct nlmsghdr *)buf;
        for (; NLMSG_OK(nlh, n); nlh = NLMSG_NEXT(nlh, n)) {
            if (nlh->nlmsg_type == NLMSG_DONE) { done = 1; break; }
            if (nlh->nlmsg_type == RTM_NEWLINK) print_link(nlh);
        }
    }

    // Request all addresses
    struct {
        struct nlmsghdr hdr;
        struct ifaddrmsg ifa;
    } addr_req = {0};
    addr_req.hdr.nlmsg_len   = NLMSG_LENGTH(sizeof(struct ifaddrmsg));
    addr_req.hdr.nlmsg_type  = RTM_GETADDR;
    addr_req.hdr.nlmsg_flags = NLM_F_REQUEST | NLM_F_DUMP;
    addr_req.hdr.nlmsg_seq   = 2;
    addr_req.ifa.ifa_family  = AF_UNSPEC;

    send(fd, &addr_req, addr_req.hdr.nlmsg_len, 0);

    done = 0;
    while (!done) {
        ssize_t n = recv(fd, buf, sizeof(buf), 0);
        struct nlmsghdr *nlh = (struct nlmsghdr *)buf;
        for (; NLMSG_OK(nlh, n); nlh = NLMSG_NEXT(nlh, n)) {
            if (nlh->nlmsg_type == NLMSG_DONE) { done = 1; break; }
            if (nlh->nlmsg_type == RTM_NEWADDR) print_addr(nlh);
        }
    }

    close(fd);
    return 0;
}
```

---

## Full Example: Add/Delete IP Address

```c
#include <stdio.h>
#include <string.h>
#include <unistd.h>
#include <sys/socket.h>
#include <linux/netlink.h>
#include <linux/rtnetlink.h>
#include <arpa/inet.h>
#include <net/if.h>

// Add address: type=RTM_NEWADDR, flags include NLM_F_CREATE|NLM_F_EXCL
// Delete address: type=RTM_DELADDR
int modify_addr(int type, const char *ifname, const char *ip, int prefix) {
    int fd = socket(AF_NETLINK, SOCK_DGRAM, NETLINK_ROUTE);
    if (fd < 0) return -1;

    struct sockaddr_nl sa = { .nl_family = AF_NETLINK };
    bind(fd, (struct sockaddr *)&sa, sizeof(sa));

    struct {
        struct nlmsghdr  hdr;
        struct ifaddrmsg ifa;
        char             attrs[256];
    } req;
    memset(&req, 0, sizeof(req));

    unsigned int ifindex = if_nametoindex(ifname);
    if (ifindex == 0) { close(fd); return -1; }

    // Determine address family
    int family;
    uint8_t addr_buf[16];
    int addr_len;

    if (inet_pton(AF_INET, ip, addr_buf) == 1) {
        family = AF_INET;
        addr_len = 4;
    } else if (inet_pton(AF_INET6, ip, addr_buf) == 1) {
        family = AF_INET6;
        addr_len = 16;
    } else {
        close(fd);
        return -1;
    }

    req.ifa.ifa_family    = family;
    req.ifa.ifa_prefixlen = prefix;
    req.ifa.ifa_index     = ifindex;
    req.ifa.ifa_scope     = 0;  // RT_SCOPE_UNIVERSE

    req.hdr.nlmsg_type  = type;
    req.hdr.nlmsg_flags = NLM_F_REQUEST | NLM_F_ACK;
    if (type == RTM_NEWADDR)
        req.hdr.nlmsg_flags |= NLM_F_CREATE | NLM_F_EXCL;
    req.hdr.nlmsg_seq = 1;

    // Add IFA_LOCAL attribute
    struct rtattr *rta = (struct rtattr *)req.attrs;
    rta->rta_type = IFA_LOCAL;
    rta->rta_len  = RTA_LENGTH(addr_len);
    memcpy(RTA_DATA(rta), addr_buf, addr_len);

    // Add IFA_ADDRESS attribute
    rta = (struct rtattr *)((char *)rta + RTA_ALIGN(rta->rta_len));
    rta->rta_type = IFA_ADDRESS;
    rta->rta_len  = RTA_LENGTH(addr_len);
    memcpy(RTA_DATA(rta), addr_buf, addr_len);

    req.hdr.nlmsg_len = NLMSG_LENGTH(sizeof(struct ifaddrmsg)) +
                        RTA_ALIGN(RTA_LENGTH(addr_len)) * 2;

    send(fd, &req, req.hdr.nlmsg_len, 0);

    // Check for ACK/error
    char buf[4096];
    recv(fd, buf, sizeof(buf), 0);
    struct nlmsghdr *nlh = (struct nlmsghdr *)buf;
    if (nlh->nlmsg_type == NLMSG_ERROR) {
        struct nlmsgerr *err = NLMSG_DATA(nlh);
        if (err->error != 0) {
            fprintf(stderr, "netlink error: %d\n", err->error);
            close(fd);
            return err->error;
        }
    }

    close(fd);
    return 0;
}

// Usage:
// modify_addr(RTM_NEWADDR, "eth0", "192.168.1.100", 24);
// modify_addr(RTM_DELADDR, "eth0", "192.168.1.100", 24);
```

---

## Full Example: Add/Delete Route

```c
int modify_route(int type, const char *dst, int prefix, const char *gateway, const char *ifname) {
    int fd = socket(AF_NETLINK, SOCK_DGRAM, NETLINK_ROUTE);
    if (fd < 0) return -1;

    struct sockaddr_nl sa = { .nl_family = AF_NETLINK };
    bind(fd, (struct sockaddr *)&sa, sizeof(sa));

    struct {
        struct nlmsghdr hdr;
        struct rtmsg    rt;
        char            attrs[512];
    } req;
    memset(&req, 0, sizeof(req));

    req.rt.rtm_family   = AF_INET;
    req.rt.rtm_dst_len  = prefix;
    req.rt.rtm_table    = RT_TABLE_MAIN;
    req.rt.rtm_protocol = RTPROT_BOOT;
    req.rt.rtm_scope    = RT_SCOPE_UNIVERSE;
    req.rt.rtm_type     = RTN_UNICAST;

    req.hdr.nlmsg_type  = type;
    req.hdr.nlmsg_flags = NLM_F_REQUEST | NLM_F_ACK;
    if (type == RTM_NEWROUTE)
        req.hdr.nlmsg_flags |= NLM_F_CREATE | NLM_F_EXCL;
    req.hdr.nlmsg_seq = 1;

    char *attr_ptr = req.attrs;

    // RTA_DST — destination network
    if (dst) {
        struct rtattr *rta = (struct rtattr *)attr_ptr;
        rta->rta_type = RTA_DST;
        rta->rta_len  = RTA_LENGTH(4);
        inet_pton(AF_INET, dst, RTA_DATA(rta));
        attr_ptr += RTA_ALIGN(rta->rta_len);
    }

    // RTA_GATEWAY
    if (gateway) {
        struct rtattr *rta = (struct rtattr *)attr_ptr;
        rta->rta_type = RTA_GATEWAY;
        rta->rta_len  = RTA_LENGTH(4);
        inet_pton(AF_INET, gateway, RTA_DATA(rta));
        attr_ptr += RTA_ALIGN(rta->rta_len);
    }

    // RTA_OIF — output interface
    if (ifname) {
        unsigned int ifindex = if_nametoindex(ifname);
        struct rtattr *rta = (struct rtattr *)attr_ptr;
        rta->rta_type = RTA_OIF;
        rta->rta_len  = RTA_LENGTH(sizeof(int));
        memcpy(RTA_DATA(rta), &ifindex, sizeof(int));
        attr_ptr += RTA_ALIGN(rta->rta_len);
    }

    req.hdr.nlmsg_len = (char *)attr_ptr - (char *)&req +
                         NLMSG_LENGTH(sizeof(struct rtmsg)) -
                         NLMSG_LENGTH(sizeof(struct rtmsg));
    // Simpler: compute from start
    req.hdr.nlmsg_len = attr_ptr - (char *)&req;

    send(fd, &req, req.hdr.nlmsg_len, 0);

    char buf[4096];
    recv(fd, buf, sizeof(buf), 0);
    struct nlmsghdr *nlh = (struct nlmsghdr *)buf;
    int ret = 0;
    if (nlh->nlmsg_type == NLMSG_ERROR) {
        struct nlmsgerr *err = NLMSG_DATA(nlh);
        ret = err->error;
    }

    close(fd);
    return ret;
}

// Usage:
// modify_route(RTM_NEWROUTE, "10.0.0.0", 8, "192.168.1.1", "eth0");
// modify_route(RTM_DELROUTE, "10.0.0.0", 8, "192.168.1.1", "eth0");
// Default route: modify_route(RTM_NEWROUTE, "0.0.0.0", 0, "192.168.1.1", "eth0");
```

---

## Full Example: Monitor Link Up/Down Events

```c
#include <stdio.h>
#include <string.h>
#include <unistd.h>
#include <sys/socket.h>
#include <linux/netlink.h>
#include <linux/rtnetlink.h>
#include <linux/if.h>
#include <arpa/inet.h>
#include <net/if.h>

int main(void) {
    int fd = socket(AF_NETLINK, SOCK_DGRAM, NETLINK_ROUTE);
    if (fd < 0) { perror("socket"); return 1; }

    struct sockaddr_nl sa = {0};
    sa.nl_family = AF_NETLINK;
    sa.nl_groups = RTMGRP_LINK | RTMGRP_IPV4_IFADDR | RTMGRP_IPV6_IFADDR;
    // Subscribe to link changes and address changes

    if (bind(fd, (struct sockaddr *)&sa, sizeof(sa)) < 0) {
        perror("bind");
        return 1;
    }

    printf("monitoring network events...\n");

    char buf[32768];
    for (;;) {
        ssize_t n = recv(fd, buf, sizeof(buf), 0);
        if (n < 0) { perror("recv"); break; }

        struct nlmsghdr *nlh = (struct nlmsghdr *)buf;
        for (; NLMSG_OK(nlh, n); nlh = NLMSG_NEXT(nlh, n)) {
            switch (nlh->nlmsg_type) {
                case RTM_NEWLINK:
                case RTM_DELLINK: {
                    struct ifinfomsg *ifi = NLMSG_DATA(nlh);
                    char ifname[IF_NAMESIZE] = "?";

                    struct rtattr *rta = (struct rtattr *)
                        ((char *)ifi + NLMSG_ALIGN(sizeof(*ifi)));
                    int rta_len = nlh->nlmsg_len - NLMSG_LENGTH(sizeof(*ifi));

                    for (; RTA_OK(rta, rta_len); rta = RTA_NEXT(rta, rta_len)) {
                        if (rta->rta_type == IFLA_IFNAME)
                            strncpy(ifname, RTA_DATA(rta), sizeof(ifname) - 1);
                    }

                    printf("[%s] %s flags=0x%x %s %s\n",
                           nlh->nlmsg_type == RTM_NEWLINK ? "NEWLINK" : "DELLINK",
                           ifname, ifi->ifi_flags,
                           (ifi->ifi_flags & IFF_UP) ? "UP" : "DOWN",
                           (ifi->ifi_flags & IFF_RUNNING) ? "RUNNING" : "");
                    break;
                }

                case RTM_NEWADDR:
                case RTM_DELADDR: {
                    struct ifaddrmsg *ifa = NLMSG_DATA(nlh);
                    char ifname[IF_NAMESIZE];
                    if_indextoname(ifa->ifa_index, ifname);

                    struct rtattr *rta = (struct rtattr *)
                        ((char *)ifa + NLMSG_ALIGN(sizeof(*ifa)));
                    int rta_len = nlh->nlmsg_len - NLMSG_LENGTH(sizeof(*ifa));

                    for (; RTA_OK(rta, rta_len); rta = RTA_NEXT(rta, rta_len)) {
                        if (rta->rta_type == IFA_ADDRESS) {
                            char addr[INET6_ADDRSTRLEN];
                            inet_ntop(ifa->ifa_family, RTA_DATA(rta),
                                      addr, sizeof(addr));
                            printf("[%s] %s %s/%d\n",
                                   nlh->nlmsg_type == RTM_NEWADDR ? "NEWADDR" : "DELADDR",
                                   ifname, addr, ifa->ifa_prefixlen);
                        }
                    }
                    break;
                }
            }
        }
    }

    close(fd);
    return 0;
}
```

---

## libnl (Higher-Level Alternative)

```c
// libnl wraps netlink with a cleaner API
// Install: apt install libnl-3-dev libnl-route-3-dev

#include <netlink/netlink.h>
#include <netlink/route/link.h>
#include <netlink/route/addr.h>
#include <netlink/route/route.h>

// List interfaces
struct nl_sock *sk = nl_socket_alloc();
nl_connect(sk, NETLINK_ROUTE);

struct nl_cache *link_cache;
rtnl_link_alloc_cache(sk, AF_UNSPEC, &link_cache);

struct rtnl_link *link;
for (link = (struct rtnl_link *)nl_cache_get_first(link_cache);
     link; link = (struct rtnl_link *)nl_cache_get_next((struct nl_object *)link)) {
    printf("%s: %s\n", rtnl_link_get_name(link),
           rtnl_link_get_flags(link) & IFF_UP ? "UP" : "DOWN");
}

nl_cache_free(link_cache);
nl_socket_free(sk);

// Compile: gcc -o nltest nltest.c $(pkg-config --cflags --libs libnl-3.0 libnl-route-3.0)
```

---

## Compile

```bash
gcc -o nl_list nl_list.c        # no extra libs for raw netlink
gcc -o nl_monitor nl_monitor.c  # no extra libs

# With libnl:
gcc -o nl_libnl nl_libnl.c $(pkg-config --cflags --libs libnl-3.0 libnl-route-3.0)
```
