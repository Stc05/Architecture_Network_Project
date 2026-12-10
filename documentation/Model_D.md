# Project 15 — Model D: OSPF routing with redundancy

> Working report based on the experimental evidence. Review and rewrite the analytical sections in your own words before submission, in accordance with the course's authorship requirements.

## 1. Architecture overview

Model D connects three sites (HQ, PROD and LOG) using OSPFv2 in a single backbone area (area 0). It retains the common VLANs, local DHCP, central DNS and intranet services, access control and centralised NAT/PAT. A third inter-site link creates a triangular WAN topology and provides an alternative route when either link to HQ fails.

```text
                  SRV-PUBLIC (198.51.100.10)
                            |
                          R-ISP
                            | 203.0.113.0/30
                            | S0/0/0 (.1 on HQ)
                           R-HQ
             G0/1 .1      /    \      G0/2 .5
            10.255.0.0/30      10.255.0.4/30
             G0/1 .2    /        \    G0/1 .6
                    R-PROD ------ R-LOG
                    G0/2 .9      G0/2 .10
                        10.255.0.8/30
```

| Site | Addressing block | Router | VLANs and actual LAN prefixes |
|---|---|---|---|
| HQ | 10.10.0.0/16 | R-HQ | 10 Employees: 10.10.10.0/24; 20 Admin: 10.10.20.0/24; 30 Servers: 10.10.30.0/24 |
| PROD | 10.20.0.0/16 | R-PROD | 10 Employees: 10.20.10.0/24; 40 Production/OT: 10.20.40.0/24 |
| LOG | 10.30.0.0/16 | R-LOG | 10 Employees: 10.30.10.0/24; 50 Logistics: 10.30.50.0/24 |

The /16 blocks describe the addressing plan; OSPF advertises the individual /24 LANs rather than these aggregate blocks. All inter-site Ethernet interfaces have cost 1. A direct path to a remote LAN therefore has cost 2, whereas the path through the third router has cost 3. Internet traffic still exits through R-HQ, which has a static default route to R-ISP and originates an OSPF external type 2 default route conditionally.

## 2. Changes made to the base file

1. Retain the common addressing plan, VLAN trunks and router-on-a-stick configuration, DHCP pools, DNS, intranet server, HQ segmentation ACL and NAT/PAT.
2. Apply the shared OT ACL correction on R-PROD: permit DHCP client requests and internal IPv4 traffic, deny other traffic from the OT VLAN.
3. Add the R-PROD G0/2–R-LOG G0/2 link using 10.255.0.8/30.
4. Configure OSPF process 1 on all three enterprise routers, with explicit router IDs, LAN interfaces passive and inter-site interfaces active.
5. Retain the existing static default route on R-HQ and advertise it through OSPF. Do not configure OSPF on R-ISP or on the external serial link.

No static inter-site routes or floating static backup routes are required in Model D.

## 3. Cisco commands used

The following blocks reproduce the relevant configuration additions and retained default route. They are configuration extracts, not complete router backups.

### R-HQ

```cisco
enable
configure terminal
router ospf 1
 router-id 1.1.1.1
 log-adjacency-changes
 passive-interface default
 no passive-interface GigabitEthernet0/1
 no passive-interface GigabitEthernet0/2
 network 10.10.10.0 0.0.0.255 area 0
 network 10.10.20.0 0.0.0.255 area 0
 network 10.10.30.0 0.0.0.255 area 0
 network 10.255.0.0 0.0.0.3 area 0
 network 10.255.0.4 0.0.0.3 area 0
 default-information originate
exit
ip route 0.0.0.0 0.0.0.0 203.0.113.2
end
copy running-config startup-config
```

The static default route is inherited from the base file. NAT inside remains enabled on the HQ LAN subinterfaces and both inter-site interfaces, and NAT outside on Serial0/0/0.

### R-PROD

```cisco
enable
configure terminal
interface GigabitEthernet0/2
 description WAN_REDUNDANCY_TO_R-LOG
 ip address 10.255.0.9 255.255.255.252
 no shutdown
exit
router ospf 1
 router-id 2.2.2.2
 log-adjacency-changes
 passive-interface default
 no passive-interface GigabitEthernet0/1
 no passive-interface GigabitEthernet0/2
 network 10.20.10.0 0.0.0.255 area 0
 network 10.20.40.0 0.0.0.255 area 0
 network 10.255.0.0 0.0.0.3 area 0
 network 10.255.0.8 0.0.0.3 area 0
exit
end
copy running-config startup-config
```

Final OT ACL configuration extract (not commands to append to an existing ACL):

```cisco
ip access-list extended OT_RESTRICTION
 permit udp any eq bootpc any eq bootps
 permit ip 10.20.40.0 0.0.0.255 10.0.0.0 0.255.255.255
 deny ip any any
interface GigabitEthernet0/0.40
 ip access-group OT_RESTRICTION in
```

### R-LOG

```cisco
enable
configure terminal
interface GigabitEthernet0/2
 description WAN_REDUNDANCY_TO_R-PROD
 ip address 10.255.0.10 255.255.255.252
 no shutdown
exit
router ospf 1
 router-id 3.3.3.3
 log-adjacency-changes
 passive-interface default
 no passive-interface GigabitEthernet0/1
 no passive-interface GigabitEthernet0/2
 network 10.30.10.0 0.0.0.255 area 0
 network 10.30.50.0 0.0.0.255 area 0
 network 10.255.0.4 0.0.0.3 area 0
 network 10.255.0.8 0.0.0.3 area 0
exit
end
copy running-config startup-config
```

### Route summary

| Router | Destination | Normal next hop | Alternative next hop if direct WAN fails |
|---|---|---|---|
| R-HQ | PROD LANs | 10.255.0.2 | 10.255.0.6 |
| R-HQ | LOG LANs | 10.255.0.6 | 10.255.0.2 |
| R-PROD | HQ LANs and default | 10.255.0.1 | 10.255.0.10 |
| R-PROD | LOG LANs | 10.255.0.10 | 10.255.0.1 (topological alternative; not fault-tested) |
| R-LOG | HQ LANs and default | 10.255.0.5 | 10.255.0.9 |
| R-LOG | PROD LANs | 10.255.0.9 | 10.255.0.5 (topological alternative; not fault-tested) |

Default-route alternatives require HQ and its ISP connection to remain operational. The LAN routes are OSPF intra-area routes (administrative distance 110); the default on remote routers is OSPF E2, external metric 1.

### Verification commands

| Command | Purpose |
|---|---|
| `show ip route` | Installed routes, next hops and metrics |
| `show ip ospf neighbor` | Adjacency states |
| `show ip ospf interface` | Interface cost, network type and timers |
| `show ip interface brief` | Interface status and addressing |
| `show running-config` | Configuration verification |
| `show ip nat translations` | NAT/PAT entries on HQ |
| `ping`, `tracert` | End-to-end reachability and path inspection |
| `shutdown` / `no shutdown` | Link-failure injection and restoration |

## 4. Justification of the technical choices

- **Single OSPF area:** three routers form a small network; a single area avoids unnecessary area-boundary complexity. Each router computes routes from the shared link-state information.
- **Triangular WAN:** the direct PROD–LOG connection reduces the normal path between the remote sites and provides a detour for either HQ inter-site link failure.
- **Default Ethernet costs and timers:** keeping the original costs and Hello/Dead intervals (10/40 seconds) avoids introducing timer tuning as an additional experimental variable. An interface-down event can trigger an adjacency change without waiting for the Dead timer; silent failures were not tested.
- **Passive LAN interfaces:** local prefixes are advertised without forming OSPF adjacencies with end hosts.
- **Conditional default origination:** remote sites receive a default route while HQ has a default route in its routing table. The `always` option is deliberately absent. This avoids continuing to advertise a default when the locally connected ISP link is administratively disabled. It does not detect every possible upstream Internet failure.
- **Central NAT and common security configuration:** unchanged to isolate routing/topology effects when comparing models.

## 5. Routing tables

The following tables are condensed summaries of the routing evidence, not verbatim console transcripts. Original fault-state console output is available in [raw_results_D.md](../results/raw_results_D.md).

### 5.1 Normal operation

| Router | Remote LAN prefixes | Next hop | Route metric |
|---|---|---|---|
| HQ | 10.20.10.0/24, 10.20.40.0/24 | 10.255.0.2 | O [110/2] |
| HQ | 10.30.10.0/24, 10.30.50.0/24 | 10.255.0.6 | O [110/2] |
| PROD | 10.10.10.0/24, 10.10.20.0/24, 10.10.30.0/24 | 10.255.0.1 | O [110/2] |
| PROD | 10.30.10.0/24, 10.30.50.0/24 | 10.255.0.10 | O [110/2] |
| LOG | 10.10.10.0/24, 10.10.20.0/24, 10.10.30.0/24 | 10.255.0.5 | O [110/2] |
| LOG | 10.20.10.0/24, 10.20.40.0/24 | 10.255.0.9 | O [110/2] |

| Router | Default route | Next hop |
|---|---|---|
| HQ | S* [1/0] | 203.0.113.2 |
| PROD | O*E2 [110/1] | 10.255.0.1 |
| LOG | O*E2 [110/1] | 10.255.0.5 |

All three inter-site adjacencies are FULL in the stable state. Local connected routes are omitted. Equal-cost paths to remote transit subnets may exist, without changing the direct paths to remote LANs.

### 5.2 During the HQ–PROD link failure (EXP-02)

| Router | Affected routes | During failure |
|---|---|---|
| HQ | PROD LANs | O [110/3] via 10.255.0.6, G0/2 |
| PROD | HQ LANs | O [110/3] via 10.255.0.10, G0/2 |
| PROD | Default | O*E2 [110/1] via 10.255.0.10, G0/2 |

HQ and PROD each retain their FULL adjacency with LOG; their mutual adjacency is lost. The direct HQ–PROD transit network is no longer connected. The cost of reaching affected LANs rises from 2 to 3; the external E2 metric remains 1 even though its next hop changes. The route back to PROD also changes, allowing bidirectional connectivity. The nominal TTL returns after the interface is restored.

### 5.3 During the HQ–LOG link failure (EXP-03)

| Router | Affected routes | During failure |
|---|---|---|
| HQ | LOG LANs | O [110/3] via 10.255.0.2, G0/1 |
| LOG | HQ LANs | O [110/3] via 10.255.0.9, G0/2 |
| LOG | Default | O*E2 [110/1] via 10.255.0.9, G0/2 |

The symmetrical detour through PROD is installed automatically. HQ and LOG each retain their FULL adjacency with PROD. Unaffected LAN paths keep cost 2.

### 5.4 During the R-HQ failure (EXP-04)

| Router | Remaining remote LAN routes | Default |
|---|---|---|
| PROD | LOG LANs: O [110/2] via 10.255.0.10 | Absent |
| LOG | PROD LANs: O [110/2] via 10.255.0.9 | Absent |

Both routers report `Gateway of last resort is not set`. Routes to HQ disappear, but the PROD–LOG adjacency stays FULL. Following power restoration, HQ was observed with its necessary interfaces up/up and its static default route restored, while both neighbors were still `2WAY/DROTHER`. The subsequent successful pings show that end-to-end forwarding recovered. The intermediate capture does not establish an exact adjacency convergence time.

### 5.5 During the HQ–ISP link failure (EXP-05)

Serial0/0/0 on HQ is administratively down/down. All three routing tables show no gateway of last resort. The internal LAN routes and their cost 2 remain intact, and all three OSPF adjacencies remain FULL. This is consistent with the conditional withdrawal of the external default route. Successful Internet replies after `no shutdown` demonstrate forwarding recovery; a separate post-convergence routing-table capture of the reinstalled O*E2 route was not supplied.

## 6. Paths taken by the packets

### 6.1 Path verification

A router hop is a router crossed, excluding the destination host. In the baseline, reply TTLs are 126 for F1, F2 and F5, 125 for F3 and F4, and 127 for F6. Assuming an initial TTL of 128, these correspond to 2, 3 and 1 return-path router hops respectively. The observed one-unit TTL decrease for affected flows during EXP-02 and EXP-03 corroborates the extra router on the return path. The path table below combines TTL observations with routing tables; it is not presented as a set of independently recorded traceroutes for every scenario.

### 6.2 Paths per flow and per scenario

| Flow | Normal | HQ–PROD down | HQ–LOG down | HQ off | HQ–ISP down |
|---|---|---|---|---|---|
| F1 PROD → Intranet | PROD → HQ | PROD → LOG → HQ | PROD → HQ | Unreachable | PROD → HQ |
| F2 LOG → Intranet | LOG → HQ | LOG → HQ | LOG → PROD → HQ | Unreachable | LOG → HQ |
| F3 PROD → Internet | PROD → HQ → ISP | PROD → LOG → HQ → ISP | PROD → HQ → ISP | Unreachable | Unreachable |
| F4 LOG → Internet | LOG → HQ → ISP | LOG → HQ → ISP | LOG → PROD → HQ → ISP | Unreachable | Unreachable |
| F5 LOG → PROD | LOG → PROD | LOG → PROD | LOG → PROD | LOG → PROD | LOG → PROD |
| F6 HQ → Intranet | HQ | HQ | HQ | Unreachable | HQ |

The failure columns refer to the fault state after routing settles, not to the transient packets immediately after injection. After restoration, the successful reply TTLs return to their nominal values.

## 7. Measurement method

| Parameter | Value |
|---|---|
| Simulator and mode | Cisco Packet Tracer, Realtime |
| Command | `ping -n 180 <destination>` on each source PC |
| ICMP payload | 32 bytes, as reported by the PC console |
| Traffic | Six flows launched as close together as possible |
| Repetitions | Three valid runs per scenario |
| Target intervention times | T+30 s failure; T+120 s restoration |
| Run termination | Completion of all 180 requests per flow, not a fixed 180-second duration |
| Initial state | Connectivity checked, ARP and OSPF stabilized |
| Link faults | Administrative shutdown and no shutdown on HQ |
| Router fault | Physical power off/on of HQ, after configuration backup |
| Measurements | Sent, successful replies, failed requests, loss percentage, displayed min/avg/max RTT and reply TTL |

| Flow | Source | Destination |
|---|---|---|
| F1 | PROD-EMP-01 | Intranet (10.10.30.20) |
| F2 | LOG-EMP-01 | Intranet (10.10.30.20) |
| F3 | PROD-EMP-02 | SRV-PUBLIC (198.51.100.10) |
| F4 | LOG-EMP-02 | SRV-PUBLIC (198.51.100.10) |
| F5 | LOG-01 | 10.20.10.102 (PROD-EMP-02 according to the addressing plan) |
| F6 | HQ-EMP-01 | Intranet (10.10.30.20) |

F5 is measured in the LOG-to-PROD direction. Peer reports may use a different PC label for the same destination IP; the IP is the reference for comparison. The earlier Simulation-mode PDU trial is excluded. Two EXP-03 attempts are excluded: one omitted restoration, the other started before OSPF had stabilized. Actual event timestamps were not consistently recorded. A timeout and a destination-host-unreachable error both count as failed echo requests. The two error types can have different waiting times, so packet counts cannot be converted directly into downtime or convergence seconds.

## 8. Results

The 90 measurement rows below are taken from the corrected raw results file. RTT values are the simulator's reported values in milliseconds. A displayed RTT of 0 ms does not indicate zero physical latency. Recovery time in seconds is not measured; qualitative recovery is reported instead. Hops are return-path estimates from successful reply TTLs, assuming initial TTL 128. No hop count is assigned to an unreachable destination.

### EXP-01 — Normal operation (no failure)

| Rep. | Flow | Sent | Received | Lost | Loss (%) | RTT min | RTT avg | RTT max | Hops before | Hops during | Recovery during fault / after restoration |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---|---|
| 1 | F1 | 180 | 180 | 0 | 0.000 | 0 | 1 | 22 | 2 | — | N/A |
| 1 | F2 | 180 | 180 | 0 | 0.000 | 0 | 1 | 13 | 2 | — | N/A |
| 1 | F3 | 180 | 180 | 0 | 0.000 | 1 | 13 | 40 | 3 | — | N/A |
| 1 | F4 | 180 | 180 | 0 | 0.000 | 1 | 13 | 39 | 3 | — | N/A |
| 1 | F5 | 180 | 180 | 0 | 0.000 | 0 | 0 | 30 | 2 | — | N/A |
| 1 | F6 | 180 | 180 | 0 | 0.000 | 0 | 0 | 19 | 1 | — | N/A |
| 2 | F1 | 180 | 180 | 0 | 0.000 | 0 | 0 | 23 | 2 | — | N/A |
| 2 | F2 | 180 | 180 | 0 | 0.000 | 0 | 0 | 18 | 2 | — | N/A |
| 2 | F3 | 180 | 180 | 0 | 0.000 | 1 | 15 | 34 | 3 | — | N/A |
| 2 | F4 | 180 | 180 | 0 | 0.000 | 1 | 13 | 40 | 3 | — | N/A |
| 2 | F5 | 180 | 180 | 0 | 0.000 | 0 | 0 | 22 | 2 | — | N/A |
| 2 | F6 | 180 | 180 | 0 | 0.000 | 0 | 0 | 25 | 1 | — | N/A |
| 3 | F1 | 180 | 180 | 0 | 0.000 | 0 | 0 | 20 | 2 | — | N/A |
| 3 | F2 | 180 | 180 | 0 | 0.000 | 0 | 0 | 18 | 2 | — | N/A |
| 3 | F3 | 180 | 180 | 0 | 0.000 | 1 | 13 | 35 | 3 | — | N/A |
| 3 | F4 | 180 | 180 | 0 | 0.000 | 1 | 12 | 37 | 3 | — | N/A |
| 3 | F5 | 180 | 180 | 0 | 0.000 | 0 | 0 | 13 | 2 | — | N/A |
| 3 | F6 | 180 | 180 | 0 | 0.000 | 0 | 0 | 9 | 1 | — | N/A |

All 3,240 requests succeeded. The mean of the three displayed average RTTs is 13.67 ms for F3 and 12.67 ms for F4, versus 0–0.33 ms for internal flows. These are averages of rounded simulator values, not precise physical latency estimates.

### EXP-02 — HQ–PROD link failure (R-HQ G0/1)

| Rep. | Flow | Sent | Received | Lost | Loss (%) | RTT min | RTT avg | RTT max | Hops before | Hops during | Recovery during fault / after restoration |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---|---|
| 1 | F1 | 180 | 179 | 1 | 0.556 | 0 | 1 | 21 | 2 | 3 | 1 timeout, then detour / nominal path restored |
| 1 | F2 | 180 | 180 | 0 | 0.000 | 0 | 0 | 19 | 2 | 2 | Uninterrupted |
| 1 | F3 | 180 | 179 | 1 | 0.556 | 1 | 14 | 44 | 3 | 4 | 1 timeout, then detour / nominal path restored |
| 1 | F4 | 180 | 180 | 0 | 0.000 | 1 | 15 | 38 | 3 | 3 | Uninterrupted |
| 1 | F5 | 180 | 180 | 0 | 0.000 | 0 | 0 | 14 | 2 | 2 | Uninterrupted |
| 1 | F6 | 180 | 180 | 0 | 0.000 | 0 | 0 | 11 | 1 | 1 | Uninterrupted |
| 2 | F1 | 180 | 179 | 1 | 0.556 | 0 | 1 | 44 | 2 | 3 | 1 timeout, then detour / nominal path restored |
| 2 | F2 | 180 | 180 | 0 | 0.000 | 0 | 1 | 19 | 2 | 2 | Uninterrupted |
| 2 | F3 | 180 | 179 | 1 | 0.556 | 1 | 13 | 36 | 3 | 4 | 1 timeout, then detour / nominal path restored |
| 2 | F4 | 180 | 180 | 0 | 0.000 | 1 | 15 | 41 | 3 | 3 | Uninterrupted |
| 2 | F5 | 180 | 180 | 0 | 0.000 | 0 | 0 | 19 | 2 | 2 | Uninterrupted |
| 2 | F6 | 180 | 180 | 0 | 0.000 | 0 | 0 | 14 | 1 | 1 | Uninterrupted |
| 3 | F1 | 180 | 179 | 1 | 0.556 | 0 | 0 | 18 | 2 | 3 | 1 timeout, then detour / nominal path restored |
| 3 | F2 | 180 | 180 | 0 | 0.000 | 0 | 0 | 12 | 2 | 2 | Uninterrupted |
| 3 | F3 | 180 | 179 | 1 | 0.556 | 1 | 13 | 38 | 3 | 4 | 1 timeout, then detour / nominal path restored |
| 3 | F4 | 180 | 180 | 0 | 0.000 | 1 | 14 | 38 | 3 | 3 | Uninterrupted |
| 3 | F5 | 180 | 180 | 0 | 0.000 | 0 | 0 | 9 | 2 | 2 | Uninterrupted |
| 3 | F6 | 180 | 180 | 0 | 0.000 | 0 | 1 | 22 | 1 | 1 | Uninterrupted |

Six requests failed across three repetitions, exactly one timeout for F1 and F3 in each run. Both affected flows recovered through LOG, with no additional failure observed on restoration.

### EXP-03 — HQ–LOG link failure (R-HQ G0/2)

| Rep. | Flow | Sent | Received | Lost | Loss (%) | RTT min | RTT avg | RTT max | Hops before | Hops during | Recovery during fault / after restoration |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---|---|
| 1 | F1 | 180 | 180 | 0 | 0.000 | 0 | 0 | 16 | 2 | 2 | Uninterrupted |
| 1 | F2 | 180 | 179 | 1 | 0.556 | 0 | 0 | 15 | 2 | 3 | 1 timeout, then detour / nominal path restored |
| 1 | F3 | 180 | 180 | 0 | 0.000 | 1 | 14 | 41 | 3 | 3 | Uninterrupted |
| 1 | F4 | 180 | 179 | 1 | 0.556 | 1 | 12 | 39 | 3 | 4 | 1 timeout, then detour / nominal path restored |
| 1 | F5 | 180 | 180 | 0 | 0.000 | 0 | 0 | 20 | 2 | 2 | Uninterrupted |
| 1 | F6 | 180 | 180 | 0 | 0.000 | 0 | 0 | 17 | 1 | 1 | Uninterrupted |
| 2 | F1 | 180 | 180 | 0 | 0.000 | 0 | 0 | 13 | 2 | 2 | Uninterrupted |
| 2 | F2 | 180 | 179 | 1 | 0.556 | 0 | 1 | 19 | 2 | 3 | 1 timeout, then detour / nominal path restored |
| 2 | F3 | 180 | 180 | 0 | 0.000 | 1 | 12 | 36 | 3 | 3 | Uninterrupted |
| 2 | F4 | 180 | 179 | 1 | 0.556 | 1 | 14 | 44 | 3 | 4 | 1 timeout, then detour / nominal path restored |
| 2 | F5 | 180 | 180 | 0 | 0.000 | 0 | 1 | 29 | 2 | 2 | Uninterrupted |
| 2 | F6 | 180 | 180 | 0 | 0.000 | 0 | 0 | 26 | 1 | 1 | Uninterrupted |
| 3 | F1 | 180 | 180 | 0 | 0.000 | 0 | 0 | 24 | 2 | 2 | Uninterrupted |
| 3 | F2 | 180 | 179 | 1 | 0.556 | 0 | 0 | 23 | 2 | 3 | 1 timeout, then detour / nominal path restored |
| 3 | F3 | 180 | 180 | 0 | 0.000 | 1 | 12 | 38 | 3 | 3 | Uninterrupted |
| 3 | F4 | 180 | 179 | 1 | 0.556 | 1 | 14 | 35 | 3 | 4 | 1 timeout, then detour / nominal path restored |
| 3 | F5 | 180 | 180 | 0 | 0.000 | 0 | 0 | 13 | 2 | 2 | Uninterrupted |
| 3 | F6 | 180 | 180 | 0 | 0.000 | 0 | 0 | 11 | 1 | 1 | Uninterrupted |

The symmetrical result was observed: one timeout each for F2 and F4 in each repetition. Both flows recovered through PROD and returned to their original TTL without additional loss.

### EXP-04 — Complete failure of router R-HQ

| Rep. | Flow | Sent | Received | Lost | Loss (%) | RTT min | RTT avg | RTT max | Hops before | Hops during | Recovery during fault / after restoration |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---|---|
| 1 | F1 | 180 | 146 | 34 | 18.889 | 0 | 1 | 42 | 2 | Unreachable | No recovery during fault / recovered after restoration |
| 1 | F2 | 180 | 155 | 25 | 13.889 | 0 | 0 | 18 | 2 | Unreachable | No recovery during fault / recovered after restoration |
| 1 | F3 | 180 | 159 | 21 | 11.667 | 0 | 14 | 37 | 3 | Unreachable | No recovery during fault / recovered after restoration |
| 1 | F4 | 180 | 143 | 37 | 20.556 | 0 | 15 | 53 | 3 | Unreachable | No recovery during fault / recovered after restoration |
| 1 | F5 | 180 | 180 | 0 | 0.000 | 0 | 1 | 22 | 2 | 2 | Uninterrupted |
| 1 | F6 | 180 | 163 | 17 | 9.444 | 0 | 0 | 19 | 1 | Unreachable | No recovery during fault / recovered after restoration |
| 2 | F1 | 180 | 143 | 37 | 20.556 | 0 | 1 | 20 | 2 | Unreachable | No recovery during fault / recovered after restoration |
| 2 | F2 | 180 | 153 | 27 | 15.000 | 0 | 1 | 20 | 2 | Unreachable | No recovery during fault / recovered after restoration |
| 2 | F3 | 180 | 154 | 26 | 14.444 | 0 | 14 | 36 | 3 | Unreachable | No recovery during fault / recovered after restoration |
| 2 | F4 | 180 | 142 | 38 | 21.111 | 0 | 14 | 35 | 3 | Unreachable | No recovery during fault / recovered after restoration |
| 2 | F5 | 180 | 180 | 0 | 0.000 | 0 | 1 | 29 | 2 | 2 | Uninterrupted |
| 2 | F6 | 180 | 163 | 17 | 9.444 | 0 | 1 | 31 | 1 | Unreachable | No recovery during fault / recovered after restoration |
| 3 | F1 | 180 | 150 | 30 | 16.667 | 0 | 1 | 21 | 2 | Unreachable | No recovery during fault / recovered after restoration |
| 3 | F2 | 180 | 151 | 29 | 16.111 | 0 | 0 | 21 | 2 | Unreachable | No recovery during fault / recovered after restoration |
| 3 | F3 | 180 | 149 | 31 | 17.222 | 0 | 15 | 36 | 3 | Unreachable | No recovery during fault / recovered after restoration |
| 3 | F4 | 180 | 148 | 32 | 17.778 | 0 | 16 | 74 | 3 | Unreachable | No recovery during fault / recovered after restoration |
| 3 | F5 | 180 | 180 | 0 | 0.000 | 0 | 1 | 26 | 2 | 2 | Uninterrupted |
| 3 | F6 | 180 | 163 | 17 | 9.444 | 0 | 1 | 21 | 1 | Unreachable | No recovery during fault / recovered after restoration |

Five flows lose connectivity while HQ is unavailable. F5 remains uninterrupted in all three repetitions (540/540 replies). All affected flows recover before the end of their ping runs. The differing loss counts do not measure differing outage lengths.

### EXP-05 — HQ–ISP link failure (R-HQ S0/0/0)

| Rep. | Flow | Sent | Received | Lost | Loss (%) | RTT min | RTT avg | RTT max | Hops before | Hops during | Recovery during fault / after restoration |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---|---|
| 1 | F1 | 180 | 180 | 0 | 0.000 | 0 | 0 | 22 | 2 | 2 | Uninterrupted |
| 1 | F2 | 180 | 180 | 0 | 0.000 | 0 | 0 | 23 | 2 | 2 | Uninterrupted |
| 1 | F3 | 180 | 157 | 23 | 12.778 | 0 | 14 | 40 | 3 | Unreachable | No recovery during fault / recovered after restoration |
| 1 | F4 | 180 | 155 | 25 | 13.889 | 0 | 13 | 49 | 3 | Unreachable | No recovery during fault / recovered after restoration |
| 1 | F5 | 180 | 180 | 0 | 0.000 | 0 | 0 | 22 | 2 | 2 | Uninterrupted |
| 1 | F6 | 180 | 180 | 0 | 0.000 | 0 | 1 | 19 | 1 | 1 | Uninterrupted |
| 2 | F1 | 180 | 180 | 0 | 0.000 | 0 | 0 | 13 | 2 | 2 | Uninterrupted |
| 2 | F2 | 180 | 180 | 0 | 0.000 | 0 | 1 | 23 | 2 | 2 | Uninterrupted |
| 2 | F3 | 180 | 155 | 25 | 13.889 | 0 | 12 | 40 | 3 | Unreachable | No recovery during fault / recovered after restoration |
| 2 | F4 | 180 | 151 | 29 | 16.111 | 0 | 12 | 33 | 3 | Unreachable | No recovery during fault / recovered after restoration |
| 2 | F5 | 180 | 180 | 0 | 0.000 | 0 | 0 | 17 | 2 | 2 | Uninterrupted |
| 2 | F6 | 180 | 180 | 0 | 0.000 | 0 | 0 | 17 | 1 | 1 | Uninterrupted |
| 3 | F1 | 180 | 180 | 0 | 0.000 | 0 | 1 | 19 | 2 | 2 | Uninterrupted |
| 3 | F2 | 180 | 180 | 0 | 0.000 | 0 | 0 | 9 | 2 | 2 | Uninterrupted |
| 3 | F3 | 180 | 164 | 16 | 8.889 | 0 | 12 | 36 | 3 | Unreachable | No recovery during fault / recovered after restoration |
| 3 | F4 | 180 | 161 | 19 | 10.556 | 0 | 12 | 65 | 3 | Unreachable | No recovery during fault / recovered after restoration |
| 3 | F5 | 180 | 180 | 0 | 0.000 | 0 | 0 | 18 | 2 | 2 | Uninterrupted |
| 3 | F6 | 180 | 180 | 0 | 0.000 | 0 | 1 | 63 | 1 | 1 | Uninterrupted |

Only F3 and F4 fail. All 2,160 internal requests succeed over three repetitions. Both Internet flows recover after restoration. F1/F2 attribution in R1 is provisional because the two intranet blocks have identical destination and TTL; the loss totals are unaffected.

### Summary (three repetitions per scenario)

| Scenario | F1 loss (%) | F2 loss (%) | F3 loss (%) | F4 loss (%) | F5 loss (%) | F6 loss (%) | Total lost / sent | Total loss (%) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| EXP-01 | 0.000 | 0.000 | 0.000 | 0.000 | 0.000 | 0.000 | 0 / 3240 | 0.000 |
| EXP-02 | 0.556 | 0.000 | 0.556 | 0.000 | 0.000 | 0.000 | 6 / 3240 | 0.185 |
| EXP-03 | 0.000 | 0.556 | 0.000 | 0.556 | 0.000 | 0.000 | 6 / 3240 | 0.185 |
| EXP-04 | 18.704 | 15.000 | 14.444 | 19.815 | 0.000 | 9.444 | 418 / 3240 | 12.901 |
| EXP-05 | 0.000 | 0.000 | 11.852 | 13.519 | 0.000 | 0.000 | 137 / 3240 | 4.228 |

Overall: 16,200 requests, 15,633 successful replies and 567 failures (3.500% loss). This overall ratio pools deliberately different fault scenarios and is not an estimate of operational availability.

## 9. Advantages, disadvantages and limits

### Advantages

- Automatic route calculation and bidirectional failover without manually configured floating routes.
- Direct PROD–LOG connectivity remains available even when HQ is powered off.
- Conditional withdrawal of the Internet default route when the tested ISP link fails.
- Consistent return to the nominal paths after restoration of the tested links.
- Individual LAN advertisements simplify adding new networks without updating static routes on every remote router.

### Disadvantages

- OSPF adds protocol traffic, adjacency management and link-state database processing compared with static routing.
- Correct configuration of area, router IDs, passive interfaces and costs is necessary; troubleshooting requires additional protocol knowledge.
- The redundant WAN link adds infrastructure cost. No cost or bandwidth benchmark was performed.
- HQ, its central services and its unique ISP connection remain single points of failure.

### Limits

- Packet Tracer is a simulator; its RTTs and protocol behavior should not be treated as hardware performance guarantees.
- Only administrative link failures and one router power failure were tested. Silent failures, congestion, multiple simultaneous failures and loss of the PROD–LOG link were not measured.
- No synchronized timestamps were collected for individual requests and fault events. Exact convergence and outage durations therefore remain unavailable. A single timeout is evidence of a brief disruption in the request sequence, not proof of sub-second convergence.
- The six flows test ICMP reachability, not application availability, throughput, security policy coverage or realistic traffic loads.
- Baseline RTTs come from screenshots; the EXP-01 R2 F4 maximum was corrected to 40 ms after rechecking the screenshot. EXP-05 R1 F1/F2 source attribution remains provisional.
- The post-restoration OSPF default-route entry was not captured in EXP-05; recovery is confirmed by successful pings instead.

## 10. Analysis and interpretation of the results

**Nominal operation (EXP-01).** All permitted test flows reached their destination. The normal reply TTLs are consistent with direct inter-site routing and the central Internet exit. Higher displayed RTTs for Internet flows are consistent with their longer paths, but the simulator results alone do not quantify the contribution of any individual link or NAT operation.

**Single inter-site link failures (EXP-02 and EXP-03).** Each scenario produces six failed requests out of 3,240 (0.185%). Combined, the two scenarios have 12 losses out of 6,480 requests. The affected remote site's intranet and Internet flows each lose one request per run and then use the remaining side of the triangle. The route tables show the increase in LAN cost from 2 to 3 and the change of next hop in both directions. The reply TTL falls by one and returns to its nominal value after restoration. These independent observations support automatic failover and path restoration; they do not establish the convergence time in seconds.

**Central router failure (EXP-04).** The overall loss rises to 12.901%. This is not a failure of WAN redundancy: the service destinations and gateways dependent on HQ cannot be reached while HQ is unavailable. F5 remains operational with zero losses, proving that the direct remote-site path is independent of HQ for the tested traffic. The disappearance of remote HQ routes and the default route is consistent with the absence of a usable path to HQ or the ISP. In contrast, the recorded Model B failure-state tables show reciprocal floating default routes between PROD and LOG, which can create a forwarding loop for destinations without more specific routes. Model D's observed stable fault-state tables do not contain those reciprocal defaults. This is a qualitative control-plane distinction, not a measured comparison of convergence speed.

**ISP link failure (EXP-05).** The 137 failures (4.228% overall) are restricted to F3 and F4. Unlike a central router failure, the HQ LAN gateways and all internal OSPF adjacencies remain available. The conditional default origination allows the external route to be withdrawn without removing internal routes. The result supports isolation of the tested external-link fault from internal routing.

**Overall interpretation.** The tested topology protects connectivity against either individual HQ inter-site link failure, while dynamic routing recalculates paths and removes unreachable destinations. It does not provide redundancy for the central router or Internet exit. Potential improvements include a second HQ gateway, redundant server access and a second ISP path, with appropriate gateway and NAT redundancy. These improvements were not implemented or evaluated in this model.

The comparative study should distinguish routing protocol effects from topology effects: A versus C isolates the routing approach without a redundant link, B versus D compares routing approaches with redundancy, and A versus B or C versus D examines the added link. Comparing exact recovery times is not justified by these data. Compare measured loss counts, affected flows, route-state evidence and recovery behavior under equivalent scenarios instead.

## 11. Files and evidence

- [raw_results_D.md](../results/raw_results_D.md): authoritative measurement tables, ICMP sequences, original routing and neighbor output, source register and excluded trials.
- Model D Packet Tracer file: add the actual repository filename after saving the final topology.
- Demonstration video and screenshots: add actual repository paths if available.
- `Rapport_Modele_A_EN.md` and `Rapport_Modele_B_EN.md`: peer report structure; Model B routing-loop comparison is based on its EXP-04 table.

The complete original evidence register is in the raw results file. No unrecorded convergence timestamps or demonstration files are asserted here.
