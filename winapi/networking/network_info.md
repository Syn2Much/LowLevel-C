# Network Information APIs Reference

Link with: `iphlpapi.lib` (most APIs), `ws2_32.lib` (DNS), `dnsapi.lib` (DnsQuery)

```c
#pragma comment(lib, "iphlpapi.lib")
#pragma comment(lib, "ws2_32.lib")
#pragma comment(lib, "dnsapi.lib") // for DnsQuery
```

Headers: `<iphlpapi.h>`, `<winsock2.h>`, `<ws2tcpip.h>`, `<windns.h>`, `<tcpmib.h>`

---

## GetAdaptersInfo (Legacy, IPv4 only)

Returns a linked list of `IP_ADAPTER_INFO` structures. IPv4 only. Use `GetAdaptersAddresses` for new code.

```c
#include <iphlpapi.h>
#include <stdio.h>
#pragma comment(lib, "iphlpapi.lib")

void list_adapters_legacy(void) {
    ULONG buf_len = 0;
    GetAdaptersInfo(NULL, &buf_len); // get required size

    IP_ADAPTER_INFO *adapters = (IP_ADAPTER_INFO *)malloc(buf_len);
    if (GetAdaptersInfo(adapters, &buf_len) != ERROR_SUCCESS) {
        free(adapters);
        return;
    }

    for (IP_ADAPTER_INFO *a = adapters; a != NULL; a = a->Next) {
        printf("Adapter: %s\n", a->Description);
        printf("  Name:    %s\n", a->AdapterName); // GUID
        printf("  MAC:     ");
        for (UINT i = 0; i < a->AddressLength; i++)
            printf("%02X%s", a->Address[i], i < a->AddressLength - 1 ? ":" : "");
        printf("\n");

        // IP addresses (linked list — adapter can have multiple)
        for (IP_ADDR_STRING *ip = &a->IpAddressList; ip != NULL; ip = ip->Next) {
            printf("  IP:      %s\n", ip->IpAddress.String);
            printf("  Mask:    %s\n", ip->IpMask.String);
        }

        // Gateway
        printf("  Gateway: %s\n", a->GatewayList.IpAddress.String);

        // DHCP
        if (a->DhcpEnabled) {
            printf("  DHCP:    %s\n", a->DhcpServer.IpAddress.String);
        }

        // Type
        switch (a->Type) {
        case MIB_IF_TYPE_ETHERNET:  printf("  Type:    Ethernet\n"); break;
        case IF_TYPE_IEEE80211:     printf("  Type:    WiFi\n"); break;
        case MIB_IF_TYPE_LOOPBACK: printf("  Type:    Loopback\n"); break;
        case IF_TYPE_TUNNEL:       printf("  Type:    Tunnel\n"); break;
        default:                    printf("  Type:    %lu\n", a->Type); break;
        }
        printf("\n");
    }
    free(adapters);
}
```

---

## GetAdaptersAddresses (Preferred, IPv4 + IPv6)

The modern replacement. Supports IPv6, DNS suffixes, multicast addresses, and more.

```c
#include <winsock2.h>
#include <iphlpapi.h>
#include <ws2tcpip.h>
#include <stdio.h>
#pragma comment(lib, "iphlpapi.lib")
#pragma comment(lib, "ws2_32.lib")

void list_adapters(void) {
    ULONG flags = GAA_FLAG_INCLUDE_PREFIX |
                  GAA_FLAG_INCLUDE_GATEWAYS;
    ULONG family = AF_UNSPEC; // both IPv4 and IPv6

    ULONG buf_len = 0;
    GetAdaptersAddresses(family, flags, NULL, NULL, &buf_len);

    IP_ADAPTER_ADDRESSES *adapters = (IP_ADAPTER_ADDRESSES *)malloc(buf_len);
    ULONG ret = GetAdaptersAddresses(family, flags, NULL, adapters, &buf_len);
    if (ret != ERROR_SUCCESS) {
        printf("GetAdaptersAddresses failed: %lu\n", ret);
        free(adapters);
        return;
    }

    for (IP_ADAPTER_ADDRESSES *a = adapters; a != NULL; a = a->Next) {
        wprintf(L"Adapter: %s\n", a->FriendlyName);
        printf("  Name:    %s\n", a->AdapterName); // GUID

        // Oper status
        switch (a->OperStatus) {
        case IfOperStatusUp:    printf("  Status:  UP\n"); break;
        case IfOperStatusDown:  printf("  Status:  DOWN\n"); break;
        default:                printf("  Status:  %d\n", a->OperStatus); break;
        }

        // MAC address
        if (a->PhysicalAddressLength > 0) {
            printf("  MAC:     ");
            for (ULONG i = 0; i < a->PhysicalAddressLength; i++)
                printf("%02X%s", a->PhysicalAddress[i],
                       i < a->PhysicalAddressLength - 1 ? ":" : "");
            printf("\n");
        }

        // MTU
        printf("  MTU:     %lu\n", a->Mtu);

        // Speed
        printf("  Speed:   %llu bps\n", a->TransmitLinkSpeed);

        // Unicast addresses
        for (IP_ADAPTER_UNICAST_ADDRESS *ua = a->FirstUnicastAddress;
             ua != NULL; ua = ua->Next) {
            char addr[INET6_ADDRSTRLEN];
            DWORD addr_len = sizeof(addr);
            // Use WSAAddressToStringA to convert
            struct sockaddr *sa = ua->Address.lpSockaddr;
            if (sa->sa_family == AF_INET) {
                struct sockaddr_in *s4 = (struct sockaddr_in *)sa;
                inet_ntop(AF_INET, &s4->sin_addr, addr, sizeof(addr));
                printf("  IPv4:    %s/%u\n", addr, ua->OnLinkPrefixLength);
            } else if (sa->sa_family == AF_INET6) {
                struct sockaddr_in6 *s6 = (struct sockaddr_in6 *)sa;
                inet_ntop(AF_INET6, &s6->sin6_addr, addr, sizeof(addr));
                printf("  IPv6:    %s/%u\n", addr, ua->OnLinkPrefixLength);
            }
        }

        // DNS servers
        for (IP_ADAPTER_DNS_SERVER_ADDRESS *dns = a->FirstDnsServerAddress;
             dns != NULL; dns = dns->Next) {
            char addr[INET6_ADDRSTRLEN];
            struct sockaddr *sa = dns->Address.lpSockaddr;
            if (sa->sa_family == AF_INET) {
                struct sockaddr_in *s4 = (struct sockaddr_in *)sa;
                inet_ntop(AF_INET, &s4->sin_addr, addr, sizeof(addr));
                printf("  DNS:     %s\n", addr);
            } else if (sa->sa_family == AF_INET6) {
                struct sockaddr_in6 *s6 = (struct sockaddr_in6 *)sa;
                inet_ntop(AF_INET6, &s6->sin6_addr, addr, sizeof(addr));
                printf("  DNS:     %s\n", addr);
            }
        }

        // Gateway addresses
        for (IP_ADAPTER_GATEWAY_ADDRESS *gw = a->FirstGatewayAddress;
             gw != NULL; gw = gw->Next) {
            char addr[INET6_ADDRSTRLEN];
            struct sockaddr *sa = gw->Address.lpSockaddr;
            if (sa->sa_family == AF_INET) {
                struct sockaddr_in *s4 = (struct sockaddr_in *)sa;
                inet_ntop(AF_INET, &s4->sin_addr, addr, sizeof(addr));
                printf("  Gateway: %s\n", addr);
            }
        }

        // DNS suffix
        wprintf(L"  Suffix:  %s\n", a->DnsSuffix);

        printf("\n");
    }

    free(adapters);
}
```

### GAA flags

| Flag | Meaning |
|------|---------|
| `GAA_FLAG_INCLUDE_PREFIX` | Include address prefix lengths |
| `GAA_FLAG_INCLUDE_GATEWAYS` | Include gateway addresses |
| `GAA_FLAG_INCLUDE_ALL_INTERFACES` | Include hidden/disabled interfaces |
| `GAA_FLAG_INCLUDE_WINS_INFO` | Include WINS server info |
| `GAA_FLAG_SKIP_UNICAST` | Skip unicast addresses |
| `GAA_FLAG_SKIP_ANYCAST` | Skip anycast addresses |
| `GAA_FLAG_SKIP_MULTICAST` | Skip multicast addresses |
| `GAA_FLAG_SKIP_DNS_SERVER` | Skip DNS server addresses |
| `GAA_FLAG_SKIP_FRIENDLY_NAME` | Skip friendly name |

### OperStatus values

| Value | Constant | Meaning |
|-------|----------|---------|
| 1 | `IfOperStatusUp` | Interface is up |
| 2 | `IfOperStatusDown` | Interface is down |
| 3 | `IfOperStatusTesting` | In testing mode |
| 4 | `IfOperStatusUnknown` | Unknown state |
| 5 | `IfOperStatusDormant` | Not in a condition to pass packets but not down |
| 6 | `IfOperStatusNotPresent` | Component not present |
| 7 | `IfOperStatusLowerLayerDown` | Depends on lower layer that is down |

---

## GetIfTable / GetIfEntry — Interface Statistics

```c
#include <iphlpapi.h>
#include <stdio.h>
#pragma comment(lib, "iphlpapi.lib")

void print_if_stats(void) {
    ULONG buf_len = 0;
    GetIfTable(NULL, &buf_len, FALSE);

    MIB_IFTABLE *table = (MIB_IFTABLE *)malloc(buf_len);
    if (GetIfTable(table, &buf_len, TRUE) != NO_ERROR) {
        free(table);
        return;
    }

    for (DWORD i = 0; i < table->dwNumEntries; i++) {
        MIB_IFROW *row = &table->table[i];
        wprintf(L"Interface: %s\n", row->wszName);
        printf("  Index:      %lu\n", row->dwIndex);
        printf("  Speed:      %lu bps\n", row->dwSpeed);
        printf("  In bytes:   %lu\n", row->dwInOctets);
        printf("  Out bytes:  %lu\n", row->dwOutOctets);
        printf("  In packets: %lu\n", row->dwInUcastPkts + row->dwInNUcastPkts);
        printf("  Out packets:%lu\n", row->dwOutUcastPkts + row->dwOutNUcastPkts);
        printf("  In errors:  %lu\n", row->dwInErrors);
        printf("  Out errors: %lu\n", row->dwOutErrors);
        printf("  In discards:%lu\n", row->dwInDiscards);
        printf("\n");
    }
    free(table);
}
```

### Single interface by index

```c
MIB_IFROW row = {0};
row.dwIndex = interface_index;
if (GetIfEntry(&row) == NO_ERROR) {
    printf("In bytes: %lu\n", row.dwInOctets);
}
```

---

## GetExtendedTcpTable — TCP Connections with PIDs

Like `netstat -anop tcp`.

```c
#include <iphlpapi.h>
#include <tcpmib.h>
#include <stdio.h>
#pragma comment(lib, "iphlpapi.lib")
#pragma comment(lib, "ws2_32.lib")

void list_tcp_connections(void) {
    ULONG buf_len = 0;
    GetExtendedTcpTable(NULL, &buf_len, FALSE, AF_INET,
                        TCP_TABLE_OWNER_PID_ALL, 0);

    MIB_TCPTABLE_OWNER_PID *table = (MIB_TCPTABLE_OWNER_PID *)malloc(buf_len);
    if (GetExtendedTcpTable(table, &buf_len, TRUE, AF_INET,
                            TCP_TABLE_OWNER_PID_ALL, 0) != NO_ERROR) {
        free(table);
        return;
    }

    printf("%-6s %-22s %-22s %-15s %s\n",
           "Proto", "Local", "Remote", "State", "PID");

    for (DWORD i = 0; i < table->dwNumEntries; i++) {
        MIB_TCPROW_OWNER_PID *row = &table->table[i];

        char local_addr[INET_ADDRSTRLEN], remote_addr[INET_ADDRSTRLEN];
        struct in_addr la, ra;
        la.s_addr = row->dwLocalAddr;
        ra.s_addr = row->dwRemoteAddr;
        inet_ntop(AF_INET, &la, local_addr, sizeof(local_addr));
        inet_ntop(AF_INET, &ra, remote_addr, sizeof(remote_addr));

        const char *state = "";
        switch (row->dwState) {
        case MIB_TCP_STATE_CLOSED:      state = "CLOSED"; break;
        case MIB_TCP_STATE_LISTEN:      state = "LISTEN"; break;
        case MIB_TCP_STATE_SYN_SENT:    state = "SYN_SENT"; break;
        case MIB_TCP_STATE_SYN_RCVD:    state = "SYN_RCVD"; break;
        case MIB_TCP_STATE_ESTAB:       state = "ESTABLISHED"; break;
        case MIB_TCP_STATE_FIN_WAIT1:   state = "FIN_WAIT1"; break;
        case MIB_TCP_STATE_FIN_WAIT2:   state = "FIN_WAIT2"; break;
        case MIB_TCP_STATE_CLOSE_WAIT:  state = "CLOSE_WAIT"; break;
        case MIB_TCP_STATE_CLOSING:     state = "CLOSING"; break;
        case MIB_TCP_STATE_LAST_ACK:    state = "LAST_ACK"; break;
        case MIB_TCP_STATE_TIME_WAIT:   state = "TIME_WAIT"; break;
        case MIB_TCP_STATE_DELETE_TCB:  state = "DELETE_TCB"; break;
        default:                        state = "UNKNOWN"; break;
        }

        char local[32], remote[32];
        snprintf(local, sizeof(local), "%s:%u", local_addr, ntohs((u_short)row->dwLocalPort));
        snprintf(remote, sizeof(remote), "%s:%u", remote_addr, ntohs((u_short)row->dwRemotePort));

        printf("%-6s %-22s %-22s %-15s %lu\n",
               "TCP", local, remote, state, row->dwOwningPid);
    }
    free(table);
}
```

### IPv6 variant

```c
ULONG buf_len = 0;
GetExtendedTcpTable(NULL, &buf_len, FALSE, AF_INET6,
                    TCP_TABLE_OWNER_PID_ALL, 0);

MIB_TCP6TABLE_OWNER_PID *table = (MIB_TCP6TABLE_OWNER_PID *)malloc(buf_len);
GetExtendedTcpTable(table, &buf_len, TRUE, AF_INET6,
                    TCP_TABLE_OWNER_PID_ALL, 0);

for (DWORD i = 0; i < table->dwNumEntries; i++) {
    MIB_TCP6ROW_OWNER_PID *row = &table->table[i];
    char addr[INET6_ADDRSTRLEN];
    inet_ntop(AF_INET6, &row->ucLocalAddr, addr, sizeof(addr));
    printf("%s:%u -> PID %lu\n", addr, ntohs((u_short)row->dwLocalPort),
           row->dwOwningPid);
}
free(table);
```

### TCP_TABLE_CLASS values

| Constant | Meaning |
|----------|---------|
| `TCP_TABLE_BASIC_LISTENER` | Listeners only, no PID |
| `TCP_TABLE_BASIC_CONNECTIONS` | Connections only, no PID |
| `TCP_TABLE_BASIC_ALL` | All entries, no PID |
| `TCP_TABLE_OWNER_PID_LISTENER` | Listeners with PID |
| `TCP_TABLE_OWNER_PID_CONNECTIONS` | Connections with PID |
| `TCP_TABLE_OWNER_PID_ALL` | All entries with PID |
| `TCP_TABLE_OWNER_MODULE_LISTENER` | Listeners with module info |
| `TCP_TABLE_OWNER_MODULE_CONNECTIONS` | Connections with module info |
| `TCP_TABLE_OWNER_MODULE_ALL` | All with module info |

---

## GetExtendedUdpTable — UDP Listeners with PIDs

```c
void list_udp_listeners(void) {
    ULONG buf_len = 0;
    GetExtendedUdpTable(NULL, &buf_len, FALSE, AF_INET,
                        UDP_TABLE_OWNER_PID, 0);

    MIB_UDPTABLE_OWNER_PID *table = (MIB_UDPTABLE_OWNER_PID *)malloc(buf_len);
    if (GetExtendedUdpTable(table, &buf_len, TRUE, AF_INET,
                            UDP_TABLE_OWNER_PID, 0) != NO_ERROR) {
        free(table);
        return;
    }

    for (DWORD i = 0; i < table->dwNumEntries; i++) {
        MIB_UDPROW_OWNER_PID *row = &table->table[i];
        char addr[INET_ADDRSTRLEN];
        struct in_addr a;
        a.s_addr = row->dwLocalAddr;
        inet_ntop(AF_INET, &a, addr, sizeof(addr));
        printf("UDP  %s:%-5u  PID %lu\n", addr,
               ntohs((u_short)row->dwLocalPort), row->dwOwningPid);
    }
    free(table);
}
```

---

## GetTcpStatistics / GetUdpStatistics

```c
#include <iphlpapi.h>

void print_tcp_stats(void) {
    MIB_TCPSTATS stats;
    if (GetTcpStatistics(&stats) == NO_ERROR) {
        printf("TCP Statistics:\n");
        printf("  Active opens:       %lu\n", stats.dwActiveOpens);
        printf("  Passive opens:      %lu\n", stats.dwPassiveOpens);
        printf("  Failed attempts:    %lu\n", stats.dwAttemptFails);
        printf("  Reset connections:  %lu\n", stats.dwEstabResets);
        printf("  Current established:%lu\n", stats.dwCurrEstab);
        printf("  Segments received:  %lu\n", stats.dwInSegs);
        printf("  Segments sent:      %lu\n", stats.dwOutSegs);
        printf("  Segments retrans:   %lu\n", stats.dwRetransSegs);
        printf("  In errors:          %lu\n", stats.dwInErrs);
        printf("  Out resets:         %lu\n", stats.dwOutRsts);
    }
}

void print_udp_stats(void) {
    MIB_UDPSTATS stats;
    if (GetUdpStatistics(&stats) == NO_ERROR) {
        printf("UDP Statistics:\n");
        printf("  Datagrams in:       %lu\n", stats.dwInDatagrams);
        printf("  No ports:           %lu\n", stats.dwNoPorts);
        printf("  In errors:          %lu\n", stats.dwInErrors);
        printf("  Datagrams out:      %lu\n", stats.dwOutDatagrams);
        printf("  Listeners:          %lu\n", stats.dwNumAddrs);
    }
}
```

For IPv6 stats, use `GetTcpStatisticsEx` / `GetUdpStatisticsEx`:

```c
MIB_TCPSTATS stats;
GetTcpStatisticsEx(&stats, AF_INET6);
```

---

## GetBestRoute / GetBestInterface

### GetBestRoute

Find the route the OS would use to reach a destination.

```c
#include <iphlpapi.h>

void find_best_route(const char *dest_str) {
    struct in_addr dest;
    inet_pton(AF_INET, dest_str, &dest);

    MIB_IPFORWARDROW route;
    if (GetBestRoute(dest.s_addr, 0, &route) == NO_ERROR) {
        char nexthop[INET_ADDRSTRLEN], mask[INET_ADDRSTRLEN], dst[INET_ADDRSTRLEN];
        struct in_addr nh, m, d;
        nh.s_addr = route.dwForwardNextHop;
        m.s_addr  = route.dwForwardMask;
        d.s_addr  = route.dwForwardDest;
        inet_ntop(AF_INET, &d, dst, sizeof(dst));
        inet_ntop(AF_INET, &m, mask, sizeof(mask));
        inet_ntop(AF_INET, &nh, nexthop, sizeof(nexthop));
        printf("Route: %s/%s via %s (ifIndex %lu, metric %lu)\n",
               dst, mask, nexthop, route.dwForwardIfIndex, route.dwForwardMetric1);
    }
}
```

### GetBestInterface

Simpler — just gives you the interface index.

```c
struct in_addr dest;
inet_pton(AF_INET, "8.8.8.8", &dest);
DWORD if_index;
if (GetBestInterface(dest.s_addr, &if_index) == NO_ERROR) {
    printf("Best interface for 8.8.8.8: index %lu\n", if_index);
}

// IPv6 variant
struct sockaddr_in6 dest6 = {0};
dest6.sin6_family = AF_INET6;
inet_pton(AF_INET6, "2001:4860:4860::8888", &dest6.sin6_addr);
DWORD if_index6;
GetBestInterfaceEx((struct sockaddr *)&dest6, &if_index6);
```

---

## GetNetworkParams — DNS Servers and Domain Name

```c
#include <iphlpapi.h>
#include <stdio.h>
#pragma comment(lib, "iphlpapi.lib")

void print_network_params(void) {
    ULONG buf_len = 0;
    GetNetworkParams(NULL, &buf_len);

    FIXED_INFO *info = (FIXED_INFO *)malloc(buf_len);
    if (GetNetworkParams(info, &buf_len) != ERROR_SUCCESS) {
        free(info);
        return;
    }

    printf("Host name:    %s\n", info->HostName);
    printf("Domain name:  %s\n", info->DomainName);
    printf("Node type:    ");
    switch (info->NodeType) {
    case BROADCAST_NODETYPE:   printf("Broadcast\n"); break;
    case PEER_TO_PEER_NODETYPE: printf("Peer-to-peer\n"); break;
    case MIXED_NODETYPE:       printf("Mixed\n"); break;
    case HYBRID_NODETYPE:      printf("Hybrid\n"); break;
    default:                   printf("%lu\n", info->NodeType); break;
    }
    printf("DHCP scope:   %s\n", info->ScopeId);
    printf("Routing:      %s\n", info->EnableRouting ? "Yes" : "No");
    printf("ARP proxy:    %s\n", info->EnableProxy ? "Yes" : "No");
    printf("DNS enabled:  %s\n", info->EnableDns ? "Yes" : "No");

    printf("DNS Servers:\n");
    for (IP_ADDR_STRING *dns = &info->DnsServerList; dns != NULL; dns = dns->Next) {
        printf("  %s\n", dns->IpAddress.String);
    }

    free(info);
}
```

**Gotcha:** `GetNetworkParams` only returns IPv4 DNS servers. Use `GetAdaptersAddresses` for IPv6 DNS servers.

---

## DNS Resolution: getaddrinfo / getnameinfo

### Forward lookup (name to address)

```c
#include <winsock2.h>
#include <ws2tcpip.h>

void resolve_host(const char *hostname) {
    struct addrinfo hints = {0};
    hints.ai_family = AF_UNSPEC;  // IPv4 and IPv6
    hints.ai_socktype = SOCK_STREAM;

    struct addrinfo *result = NULL;
    int err = getaddrinfo(hostname, NULL, &hints, &result);
    if (err != 0) {
        printf("getaddrinfo failed: %d (%s)\n", err, gai_strerrorA(err));
        return;
    }

    for (struct addrinfo *ptr = result; ptr != NULL; ptr = ptr->ai_next) {
        char addr[INET6_ADDRSTRLEN];
        if (ptr->ai_family == AF_INET) {
            struct sockaddr_in *s = (struct sockaddr_in *)ptr->ai_addr;
            inet_ntop(AF_INET, &s->sin_addr, addr, sizeof(addr));
            printf("  IPv4: %s\n", addr);
        } else if (ptr->ai_family == AF_INET6) {
            struct sockaddr_in6 *s = (struct sockaddr_in6 *)ptr->ai_addr;
            inet_ntop(AF_INET6, &s->sin6_addr, addr, sizeof(addr));
            printf("  IPv6: %s\n", addr);
        }
    }
    freeaddrinfo(result);
}
```

### Reverse lookup (address to name)

```c
void reverse_lookup(const char *ip_str) {
    struct sockaddr_in sa = {0};
    sa.sin_family = AF_INET;
    inet_pton(AF_INET, ip_str, &sa.sin_addr);

    char host[NI_MAXHOST];
    int err = getnameinfo((struct sockaddr *)&sa, sizeof(sa),
                          host, sizeof(host), NULL, 0, 0);
    if (err == 0) {
        printf("%s -> %s\n", ip_str, host);
    } else {
        printf("getnameinfo failed: %d\n", err);
    }
}
```

### getaddrinfo hints flags

| Flag | Meaning |
|------|---------|
| `AI_PASSIVE` | For binding (returns wildcard address) |
| `AI_CANONNAME` | Return canonical name |
| `AI_NUMERICHOST` | Don't resolve — input is a numeric address |
| `AI_NUMERICSERV` | Don't resolve — service is a port number |
| `AI_ALL` | With `AI_V4MAPPED`, return all addresses |
| `AI_V4MAPPED` | Return IPv4-mapped IPv6 if no IPv6 results |

---

## DnsQuery_A — Programmatic DNS Queries

Low-level DNS API. Lets you query specific record types (A, AAAA, MX, TXT, SRV, PTR, CNAME, etc.).

```c
#include <windns.h>
#include <stdio.h>
#pragma comment(lib, "dnsapi.lib")

void dns_query_a(const char *name) {
    DNS_RECORD *records = NULL;
    DNS_STATUS status = DnsQuery_A(
        name,
        DNS_TYPE_A,           // Record type
        DNS_QUERY_STANDARD,   // Options
        NULL,                 // DNS server (NULL = system default)
        &records,
        NULL
    );

    if (status != 0) {
        printf("DnsQuery_A failed: %lu\n", status);
        return;
    }

    for (DNS_RECORD *r = records; r != NULL; r = r->pNext) {
        if (r->wType == DNS_TYPE_A) {
            struct in_addr addr;
            addr.s_addr = r->Data.A.IpAddress;
            char str[INET_ADDRSTRLEN];
            inet_ntop(AF_INET, &addr, str, sizeof(str));
            printf("A:     %s (TTL %lu)\n", str, r->dwTtl);
        }
    }
    DnsRecordListFree(records, DnsFreeRecordList);
}
```

### Query MX records

```c
void dns_query_mx(const char *domain) {
    DNS_RECORD *records = NULL;
    DNS_STATUS status = DnsQuery_A(domain, DNS_TYPE_MX,
                                   DNS_QUERY_STANDARD, NULL, &records, NULL);
    if (status != 0) return;

    for (DNS_RECORD *r = records; r != NULL; r = r->pNext) {
        if (r->wType == DNS_TYPE_MX) {
            printf("MX:    %s (priority %u)\n",
                   r->Data.MX.pNameExchange, r->Data.MX.wPreference);
        }
    }
    DnsRecordListFree(records, DnsFreeRecordList);
}
```

### Query TXT records

```c
void dns_query_txt(const char *name) {
    DNS_RECORD *records = NULL;
    DNS_STATUS status = DnsQuery_A(name, DNS_TYPE_TEXT,
                                   DNS_QUERY_STANDARD, NULL, &records, NULL);
    if (status != 0) return;

    for (DNS_RECORD *r = records; r != NULL; r = r->pNext) {
        if (r->wType == DNS_TYPE_TEXT) {
            for (DWORD i = 0; i < r->Data.TXT.dwStringCount; i++) {
                printf("TXT:   %s\n", r->Data.TXT.pStringArray[i]);
            }
        }
    }
    DnsRecordListFree(records, DnsFreeRecordList);
}
```

### Query SRV records

```c
void dns_query_srv(const char *name) {
    // e.g., "_ldap._tcp.dc._msdcs.domain.local"
    DNS_RECORD *records = NULL;
    DNS_STATUS status = DnsQuery_A(name, DNS_TYPE_SRV,
                                   DNS_QUERY_STANDARD, NULL, &records, NULL);
    if (status != 0) return;

    for (DNS_RECORD *r = records; r != NULL; r = r->pNext) {
        if (r->wType == DNS_TYPE_SRV) {
            printf("SRV:   %s:%u (priority %u, weight %u)\n",
                   r->Data.SRV.pNameTarget,
                   r->Data.SRV.wPort,
                   r->Data.SRV.wPriority,
                   r->Data.SRV.wWeight);
        }
    }
    DnsRecordListFree(records, DnsFreeRecordList);
}
```

### Common DNS_TYPE constants

| Constant | Value | Meaning |
|----------|-------|---------|
| `DNS_TYPE_A` | 1 | IPv4 address |
| `DNS_TYPE_NS` | 2 | Name server |
| `DNS_TYPE_CNAME` | 5 | Canonical name |
| `DNS_TYPE_SOA` | 6 | Start of authority |
| `DNS_TYPE_PTR` | 12 | Pointer (reverse DNS) |
| `DNS_TYPE_MX` | 15 | Mail exchange |
| `DNS_TYPE_TEXT` | 16 | Text record |
| `DNS_TYPE_AAAA` | 28 | IPv6 address |
| `DNS_TYPE_SRV` | 33 | Service location |
| `DNS_TYPE_ANY` | 255 | Any type |

### DnsQuery options

| Flag | Meaning |
|------|---------|
| `DNS_QUERY_STANDARD` | Standard query |
| `DNS_QUERY_BYPASS_CACHE` | Don't use cached results |
| `DNS_QUERY_NO_HOSTS_FILE` | Don't check hosts file |
| `DNS_QUERY_NO_WIRE_QUERY` | Only return cached results |
| `DNS_QUERY_WIRE_ONLY` | Only use wire query (no cache, no hosts file) |
| `DNS_QUERY_NO_RECURSION` | Don't set recursion desired flag |
| `DNS_QUERY_TREAT_AS_FQDN` | Treat name as fully qualified |

---

## ARP Table: GetIpNetTable

```c
#include <iphlpapi.h>
#include <stdio.h>
#pragma comment(lib, "iphlpapi.lib")

void print_arp_table(void) {
    ULONG buf_len = 0;
    GetIpNetTable(NULL, &buf_len, FALSE);

    MIB_IPNETTABLE *table = (MIB_IPNETTABLE *)malloc(buf_len);
    if (GetIpNetTable(table, &buf_len, TRUE) != NO_ERROR) {
        free(table);
        return;
    }

    printf("%-18s %-20s %-10s %s\n", "IP Address", "MAC Address", "Type", "IfIndex");
    for (DWORD i = 0; i < table->dwNumEntries; i++) {
        MIB_IPNETROW *row = &table->table[i];

        char addr[INET_ADDRSTRLEN];
        struct in_addr ip;
        ip.s_addr = row->dwAddr;
        inet_ntop(AF_INET, &ip, addr, sizeof(addr));

        char mac[18] = "";
        if (row->dwPhysAddrLen > 0) {
            snprintf(mac, sizeof(mac), "%02X:%02X:%02X:%02X:%02X:%02X",
                     row->bPhysAddr[0], row->bPhysAddr[1], row->bPhysAddr[2],
                     row->bPhysAddr[3], row->bPhysAddr[4], row->bPhysAddr[5]);
        }

        const char *type = "";
        switch (row->dwType) {
        case MIB_IPNET_TYPE_OTHER:   type = "Other"; break;
        case MIB_IPNET_TYPE_INVALID: type = "Invalid"; break;
        case MIB_IPNET_TYPE_DYNAMIC: type = "Dynamic"; break;
        case MIB_IPNET_TYPE_STATIC:  type = "Static"; break;
        }

        printf("%-18s %-20s %-10s %lu\n", addr, mac, type, row->dwIndex);
    }
    free(table);
}
```

### ARP entry types

| Constant | Value | Meaning |
|----------|-------|---------|
| `MIB_IPNET_TYPE_OTHER` | 1 | Other |
| `MIB_IPNET_TYPE_INVALID` | 2 | Invalid/incomplete |
| `MIB_IPNET_TYPE_DYNAMIC` | 3 | Dynamic (learned via ARP) |
| `MIB_IPNET_TYPE_STATIC` | 4 | Static (manually configured) |

---

## Route Table: GetIpForwardTable

```c
#include <iphlpapi.h>
#include <stdio.h>
#pragma comment(lib, "iphlpapi.lib")

void print_route_table(void) {
    ULONG buf_len = 0;
    GetIpForwardTable(NULL, &buf_len, FALSE);

    MIB_IPFORWARDTABLE *table = (MIB_IPFORWARDTABLE *)malloc(buf_len);
    if (GetIpForwardTable(table, &buf_len, TRUE) != NO_ERROR) {
        free(table);
        return;
    }

    printf("%-18s %-18s %-18s %-8s %s\n",
           "Destination", "Mask", "Gateway", "Metric", "IfIndex");

    for (DWORD i = 0; i < table->dwNumEntries; i++) {
        MIB_IPFORWARDROW *row = &table->table[i];

        char dest[INET_ADDRSTRLEN], mask[INET_ADDRSTRLEN], gw[INET_ADDRSTRLEN];
        struct in_addr d, m, g;
        d.s_addr = row->dwForwardDest;
        m.s_addr = row->dwForwardMask;
        g.s_addr = row->dwForwardNextHop;
        inet_ntop(AF_INET, &d, dest, sizeof(dest));
        inet_ntop(AF_INET, &m, mask, sizeof(mask));
        inet_ntop(AF_INET, &g, gw, sizeof(gw));

        printf("%-18s %-18s %-18s %-8lu %lu\n",
               dest, mask, gw, row->dwForwardMetric1, row->dwForwardIfIndex);
    }
    free(table);
}
```

### Route types

| `dwForwardType` | Meaning |
|-----------------|---------|
| 1 | Other |
| 2 | Invalid |
| 3 | Direct (local subnet) |
| 4 | Indirect (via gateway) |

### Route protocols

| `dwForwardProto` | Meaning |
|------------------|---------|
| 2 | Local |
| 3 | Netmgmt (static route) |
| 4 | ICMP |
| 8 | RIP |
| 9 | OSPF |
| 13 | BGP |
| 14 | NT autostatic |

---

## Network Change Notifications

### NotifyAddrChange — IP address changes

```c
#include <iphlpapi.h>
#include <stdio.h>
#pragma comment(lib, "iphlpapi.lib")

// Synchronous (blocking)
void watch_addr_changes_sync(void) {
    while (1) {
        HANDLE h;
        OVERLAPPED ol = {0};
        NotifyAddrChange(&h, NULL); // blocks until change
        printf("IP address changed!\n");
        // Re-enumerate adapters here
    }
}

// Asynchronous (non-blocking)
void watch_addr_changes_async(void) {
    HANDLE h;
    OVERLAPPED ol = {0};
    ol.hEvent = CreateEvent(NULL, TRUE, FALSE, NULL);

    if (NotifyAddrChange(&h, &ol) != ERROR_IO_PENDING) {
        printf("NotifyAddrChange failed: %lu\n", GetLastError());
        return;
    }

    printf("Waiting for IP address change...\n");
    while (1) {
        DWORD ret = WaitForSingleObject(ol.hEvent, 5000);
        if (ret == WAIT_OBJECT_0) {
            printf("IP address changed!\n");
            // Re-register for next notification
            ResetEvent(ol.hEvent);
            NotifyAddrChange(&h, &ol);
        } else if (ret == WAIT_TIMEOUT) {
            // No change, keep waiting
        }
    }

    CloseHandle(ol.hEvent);
}
```

### NotifyRouteChange — Route table changes

```c
// Same pattern as NotifyAddrChange
HANDLE h;
OVERLAPPED ol = {0};
ol.hEvent = CreateEvent(NULL, TRUE, FALSE, NULL);

if (NotifyRouteChange(&h, &ol) != ERROR_IO_PENDING) {
    printf("NotifyRouteChange failed: %lu\n", GetLastError());
    return;
}

WaitForSingleObject(ol.hEvent, INFINITE);
printf("Route table changed!\n");
CloseHandle(ol.hEvent);
```

### Modern alternative: NotifyIpInterfaceChange (Vista+)

More granular, callback-based:

```c
#include <netioapi.h>

void WINAPI interface_change_callback(
    PVOID CallerContext,
    PMIB_IPINTERFACE_ROW Row,
    MIB_NOTIFICATION_TYPE NotificationType)
{
    switch (NotificationType) {
    case MibParameterNotification: printf("Interface changed\n"); break;
    case MibAddInstance:           printf("Interface added\n"); break;
    case MibDeleteInstance:        printf("Interface removed\n"); break;
    }
}

void watch_interface_changes(void) {
    HANDLE h;
    NotifyIpInterfaceChange(AF_UNSPEC, interface_change_callback,
                            NULL, FALSE, &h);
    // Keep running...
    // CancelMibChangeNotify2(h) to stop
}
```

---

## MIB_TCP_STATE Values

The TCP connection state machine as exposed by `GetExtendedTcpTable`.

| Value | Constant | Description |
|-------|----------|-------------|
| 1 | `MIB_TCP_STATE_CLOSED` | No connection |
| 2 | `MIB_TCP_STATE_LISTEN` | Waiting for incoming connection (server) |
| 3 | `MIB_TCP_STATE_SYN_SENT` | SYN sent, waiting for SYN-ACK (client connecting) |
| 4 | `MIB_TCP_STATE_SYN_RCVD` | SYN received, SYN-ACK sent (server accepting) |
| 5 | `MIB_TCP_STATE_ESTAB` | Connection established (data can flow) |
| 6 | `MIB_TCP_STATE_FIN_WAIT1` | FIN sent, waiting for ACK (initiating close) |
| 7 | `MIB_TCP_STATE_FIN_WAIT2` | FIN-ACK received, waiting for peer's FIN |
| 8 | `MIB_TCP_STATE_CLOSE_WAIT` | Peer sent FIN, waiting for local close |
| 9 | `MIB_TCP_STATE_CLOSING` | Both sides sent FIN simultaneously |
| 10 | `MIB_TCP_STATE_LAST_ACK` | FIN sent after receiving FIN, waiting for final ACK |
| 11 | `MIB_TCP_STATE_TIME_WAIT` | Waiting for stale packets to expire (2*MSL) |
| 12 | `MIB_TCP_STATE_DELETE_TCB` | TCB being deleted |

### State diagram (simplified)

```
CLOSED ─── (active open) ──→ SYN_SENT ──→ ESTAB
CLOSED ←── (passive open) ── LISTEN ──→ SYN_RCVD ──→ ESTAB

Closing (active closer):
  ESTAB → FIN_WAIT1 → FIN_WAIT2 → TIME_WAIT → CLOSED

Closing (passive closer):
  ESTAB → CLOSE_WAIT → LAST_ACK → CLOSED

Simultaneous close:
  ESTAB → FIN_WAIT1 → CLOSING → TIME_WAIT → CLOSED
```

### States of interest for security research

- **LISTEN**: Services/backdoors exposing ports.
- **ESTABLISHED**: Active connections — data exfiltration, C2 channels.
- **SYN_SENT**: Outbound connection attempts — scanning activity.
- **CLOSE_WAIT**: Application not properly closing connections — possible leak.
- **TIME_WAIT**: Recently closed connections — forensic trail.

### Killing a connection

You can terminate a TCP connection by setting its state to `MIB_TCP_STATE_DELETE_TCB`:

```c
MIB_TCPROW row;
row.dwState      = MIB_TCP_STATE_DELETE_TCB;
row.dwLocalAddr  = local_addr;
row.dwLocalPort  = htons(local_port);
row.dwRemoteAddr = remote_addr;
row.dwRemotePort = htons(remote_port);

DWORD ret = SetTcpEntry(&row);
// Requires administrator privileges
// Returns ERROR_ACCESS_DENIED without elevation
```

**Gotcha:** `SetTcpEntry` only works with `MIB_TCP_STATE_DELETE_TCB` — you can't transition connections to other states. Requires elevation.

---

## Common Pattern: Buffer Size Dance

Most IP Helper APIs follow this pattern:

```c
ULONG buf_len = 0;
// First call with NULL to get required size
DWORD ret = SomeGetFunction(NULL, &buf_len, ...);
// ret == ERROR_BUFFER_OVERFLOW or ERROR_INSUFFICIENT_BUFFER

void *buffer = malloc(buf_len);
// Second call with properly sized buffer
ret = SomeGetFunction(buffer, &buf_len, ...);
if (ret != NO_ERROR && ret != ERROR_SUCCESS) {
    // handle error
}
// ... use buffer ...
free(buffer);
```

Some APIs (like `GetAdaptersAddresses`) may return `ERROR_BUFFER_OVERFLOW` if the network config changed between calls. Retry in a loop:

```c
ULONG buf_len = 15000; // reasonable initial guess
IP_ADAPTER_ADDRESSES *addrs = NULL;
ULONG ret;
int tries = 0;

do {
    addrs = (IP_ADAPTER_ADDRESSES *)realloc(addrs, buf_len);
    ret = GetAdaptersAddresses(AF_UNSPEC, flags, NULL, addrs, &buf_len);
} while (ret == ERROR_BUFFER_OVERFLOW && ++tries < 3);

if (ret != NO_ERROR) {
    free(addrs);
    return;
}
// use addrs
free(addrs);
```
