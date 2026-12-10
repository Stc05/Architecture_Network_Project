# Project 15 — Model B: static routing with redundancy (floating static routes)

## 1. Architecture overview

The network connects three sites (HQ, PROD, LOG). The VLANs, local DHCP, centralised DNS and intranet, NAT/PAT and the HQ ACLs come from the shared base file. Model B adds **inter-site routing** with **static routes**, and a **redundancy link** between R-PROD and R-LOG.

```
                 Internet (R-ISP / SRV-PUBLIC)
                          │ S0/0/0 203.0.113.0/30
                        R-HQ
             G0/1 .1   /    \   G0/2 .5
      10.255.0.0/30   /      \   10.255.0.4/30
             G0/1 .2 /        \ G0/1 .6
                R-PROD ─────── R-LOG
                 G0/2 .9   10.255.0.8/30   G0/2 .10
                     (redundancy link)
```

| Site | Network | Router | VLANs |
|---|---|---|---|
| HQ | 10.10.0.0/16 | R-HQ | 10 Employees, 20 Admin, 30 Servers |
| PROD | 10.20.0.0/16 | R-PROD | 10 Employees, 40 Production (OT) |
| LOG | 10.30.0.0/16 | R-LOG | 10 Employees, 50 Logistics |

**How it works.** Each destination has two static routes:

- a **primary route**, with the default administrative distance (1), which uses the shortest path;
- a **floating backup route**, with an administrative distance of 10, which uses the other side of the triangle.

The router only installs the route with the lowest administrative distance in its routing table. When the exit interface of the primary route goes *down*, this route is removed and the floating route is installed automatically. When the interface comes back up, the primary route takes its place again.

## 2. Changes made to the base file

1. **Fix to the OT_RESTRICTION ACL on R-PROD** (requested by the group): VLAN 40 (Production/OT) keeps access to the internal network 10.0.0.0/8, but no longer has access to the Internet.
2. **New link R-PROD G0/2 ↔ R-LOG G0/2** (copper cross-over cable), addressed in 10.255.0.8/30.
3. **New static routes**, primary and floating, on R-HQ, R-PROD and R-LOG.

No other shared configuration (VLANs, DHCP, DNS, NAT, HQ ACLs) was changed.

## 3. Cisco commands used

### R-HQ
```cisco
enable
configure terminal
ip route 10.20.0.0 255.255.0.0 10.255.0.2
ip route 10.20.0.0 255.255.0.0 10.255.0.6 10
ip route 10.30.0.0 255.255.0.0 10.255.0.6
ip route 10.30.0.0 255.255.0.0 10.255.0.2 10
end
write memory
```
The default route to the Internet (`0.0.0.0/0 via 203.0.113.2`) was already in the base file.

### R-PROD
```cisco
enable
configure terminal
! OT fix
ip access-list extended OT_RESTRICTION
 permit udp any eq 68 any eq 67
 permit ip 10.20.40.0 0.0.0.255 10.0.0.0 0.255.255.255
 deny ip 10.20.40.0 0.0.0.255 any
exit
interface GigabitEthernet0/0.40
 ip access-group OT_RESTRICTION in
exit
! Redundancy link
interface GigabitEthernet0/2
 ip address 10.255.0.9 255.255.255.252
 no shutdown
exit
! Routing
ip route 0.0.0.0 0.0.0.0 10.255.0.1
ip route 0.0.0.0 0.0.0.0 10.255.0.10 10
ip route 10.30.0.0 255.255.0.0 10.255.0.10
ip route 10.30.0.0 255.255.0.0 10.255.0.1 10
end
write memory
```

### R-LOG
```cisco
enable
configure terminal
interface GigabitEthernet0/2
 ip address 10.255.0.10 255.255.255.252
 no shutdown
exit
ip route 0.0.0.0 0.0.0.0 10.255.0.5
ip route 0.0.0.0 0.0.0.0 10.255.0.9 10
ip route 10.20.0.0 255.255.0.0 10.255.0.9
ip route 10.20.0.0 255.255.0.0 10.255.0.5 10
end
write memory
```

### Route summary

| Router | Destination | Primary route (AD 1) | Floating route (AD 10) |
|---|---|---|---|
| R-HQ | PROD 10.20.0.0/16 | via 10.255.0.2 (direct) | via 10.255.0.6 (through LOG) |
| R-HQ | LOG 10.30.0.0/16 | via 10.255.0.6 (direct) | via 10.255.0.2 (through PROD) |
| R-PROD | Default 0.0.0.0/0 (HQ + Internet) | via 10.255.0.1 (HQ) | via 10.255.0.10 (through LOG) |
| R-PROD | LOG 10.30.0.0/16 | via 10.255.0.10 (direct) | via 10.255.0.1 (through HQ) |
| R-LOG | Default 0.0.0.0/0 (HQ + Internet) | via 10.255.0.5 (HQ) | via 10.255.0.9 (through PROD) |
| R-LOG | PROD 10.20.0.0/16 | via 10.255.0.9 (direct) | via 10.255.0.5 (through HQ) |

### Verification commands

| Command | Purpose |
|---|---|
| `show ip route` | Active routes (only the primary routes appear when there is no failure) |
| `show running-config \| include ip route` | All configured routes, including floating ones |
| `show ip interface brief` | Interface status and addresses |
| `ping`, `tracert` (on the PCs) | Connectivity and path taken |
| `shutdown` / `no shutdown` (on the interface) | Starting and ending link failures |

## 4. Justification of the technical choices

- **Summarised /16 routes per site.** Thanks to the `10.<site>.<vlan>.x` addressing plan, one route is enough for each remote site, whatever the number of VLANs. The table stays short and easy to read.
- **Default route on R-PROD and R-LOG.** These two sites have only one normal exit (HQ). A default route covers both HQ and the Internet, since Internet access is centralised at HQ (NAT/PAT).
- **Specific PROD ↔ LOG route over the direct link.** Without it, inter-site traffic would follow the default route, so it would go through HQ. With it, traffic uses the direct link: one router less, and this traffic no longer depends on R-HQ.
- **Administrative distance of 10 for floating routes.** Any value above 1 keeps the route inactive as long as the primary route exists. The value 10 is still lower than the distances of dynamic protocols (OSPF = 110), which leaves room if one were added later.
- **Floating routes in both directions.** Both outgoing and return traffic must be able to get around the failure. For example, in EXP-02, R-PROD switches to LOG for outgoing traffic, and R-HQ switches to LOG for return traffic.

## 5. Routing tables

### 5.1 Normal operation

**R-HQ**
```
Gateway of last resort is 203.0.113.2 to network 0.0.0.0
C       10.10.10.0/24 is directly connected, GigabitEthernet0/0.10
C       10.10.20.0/24 is directly connected, GigabitEthernet0/0.20
C       10.10.30.0/24 is directly connected, GigabitEthernet0/0.30
S       10.20.0.0/16 [1/0] via 10.255.0.2
S       10.30.0.0/16 [1/0] via 10.255.0.6
C       10.255.0.0/30 is directly connected, GigabitEthernet0/1
C       10.255.0.4/30 is directly connected, GigabitEthernet0/2
S*   0.0.0.0/0 [1/0] via 203.0.113.2
```

**R-PROD**
```
Gateway of last resort is 10.255.0.1 to network 0.0.0.0
C       10.20.10.0/24 is directly connected, GigabitEthernet0/0.10
C       10.20.40.0/24 is directly connected, GigabitEthernet0/0.40
S       10.30.0.0/16 [1/0] via 10.255.0.10
C       10.255.0.0/30 is directly connected, GigabitEthernet0/1
C       10.255.0.8/30 is directly connected, GigabitEthernet0/2
S*   0.0.0.0/0 [1/0] via 10.255.0.1
```

**R-LOG**
```
Gateway of last resort is 10.255.0.5 to network 0.0.0.0
S       10.20.0.0/16 [1/0] via 10.255.0.9
C       10.30.10.0/24 is directly connected, GigabitEthernet0/0.10
C       10.30.50.0/24 is directly connected, GigabitEthernet0/0.50
C       10.255.0.4/30 is directly connected, GigabitEthernet0/1
C       10.255.0.8/30 is directly connected, GigabitEthernet0/2
S*   0.0.0.0/0 [1/0] via 10.255.0.5
```
*(The L lines, for local addresses, are not shown.)*

### 5.2 During the HQ–PROD link failure (EXP-02)

**R-PROD**: the floating route (AD 10) has replaced the primary route.
```
Gateway of last resort is 10.255.0.10 to network 0.0.0.0
C       10.20.10.0/24 is directly connected, GigabitEthernet0/0.10
C       10.20.40.0/24 is directly connected, GigabitEthernet0/0.40
S       10.30.0.0/16 [1/0] via 10.255.0.10
C       10.255.0.8/30 is directly connected, GigabitEthernet0/2
S*   0.0.0.0/0 [10/0] via 10.255.0.10
```
The 10.255.0.0/30 network has disappeared, because G0/1 is *down*. The default route changes from `[1/0] via 10.255.0.1` to `[10/0] via 10.255.0.10`.

**R-HQ**: for return traffic to PROD, the floating route through R-LOG takes over.
```
Gateway of last resort is 203.0.113.2 to network 0.0.0.0
C       10.10.10.0/24 is directly connected, GigabitEthernet0/0.10
C       10.10.20.0/24 is directly connected, GigabitEthernet0/0.20
C       10.10.30.0/24 is directly connected, GigabitEthernet0/0.30
S       10.20.0.0/16 [10/0] via 10.255.0.6
S       10.30.0.0/16 [1/0] via 10.255.0.6
C       10.255.0.4/30 is directly connected, GigabitEthernet0/2
S*   0.0.0.0/0 [1/0] via 203.0.113.2
```
The route to PROD changes from `[1/0] via 10.255.0.2` to `[10/0] via 10.255.0.6`, and the 10.255.0.0/30 network disappears.

### 5.3 During the other failures

**R-HQ during the HQ–LOG link failure (EXP-03)**: the mirror image of EXP-02.
```
Gateway of last resort is 203.0.113.2 to network 0.0.0.0
C       10.10.10.0/24 is directly connected, GigabitEthernet0/0.10
C       10.10.20.0/24 is directly connected, GigabitEthernet0/0.20
C       10.10.30.0/24 is directly connected, GigabitEthernet0/0.30
S       10.20.0.0/16 [1/0] via 10.255.0.2
S       10.30.0.0/16 [10/0] via 10.255.0.2
C       10.255.0.0/30 is directly connected, GigabitEthernet0/1
C       203.0.113.0/30 is directly connected, Serial0/0/0
S*   0.0.0.0/0 [1/0] via 203.0.113.2
```
The route to LOG goes through PROD (`[10/0] via 10.255.0.2`), and the 10.255.0.4/30 network disappears.

**R-HQ during the HQ–ISP link failure (EXP-05)**
```
Gateway of last resort is not set
C       10.10.10.0/24 is directly connected, GigabitEthernet0/0.10
C       10.10.20.0/24 is directly connected, GigabitEthernet0/0.20
C       10.10.30.0/24 is directly connected, GigabitEthernet0/0.30
S       10.20.0.0/16 [1/0] via 10.255.0.2
S       10.30.0.0/16 [1/0] via 10.255.0.6
C       10.255.0.0/30 is directly connected, GigabitEthernet0/1
C       10.255.0.4/30 is directly connected, GigabitEthernet0/2
```
The default route to the Internet disappears completely. As there is only one Internet exit, no floating route can replace it. The internal routes do not change.

**During the R-HQ failure (EXP-04)**: R-HQ has no routing table any more, because the router is switched off. The tables of R-PROD and R-LOG were recorded during the failure:

R-PROD
```
Gateway of last resort is 10.255.0.10 to network 0.0.0.0
C       10.20.10.0/24 is directly connected, GigabitEthernet0/0.10
C       10.20.40.0/24 is directly connected, GigabitEthernet0/0.40
S       10.30.0.0/16 [1/0] via 10.255.0.10
C       10.255.0.8/30 is directly connected, GigabitEthernet0/2
S*   0.0.0.0/0 [10/0] via 10.255.0.10
```

R-LOG
```
Gateway of last resort is 10.255.0.9 to network 0.0.0.0
S       10.20.0.0/16 [1/0] via 10.255.0.9
C       10.30.10.0/24 is directly connected, GigabitEthernet0/0.10
C       10.30.50.0/24 is directly connected, GigabitEthernet0/0.50
C       10.255.0.8/30 is directly connected, GigabitEthernet0/2
S*   0.0.0.0/0 [10/0] via 10.255.0.9
```
The links to HQ have disappeared from both tables, and each router has installed its floating default route **towards the other one**: R-PROD sends to R-LOG (10.255.0.10), and R-LOG sends back to R-PROD (10.255.0.9). This is a **routing loop** for all traffic going to HQ or to the Internet (see section 9).

## 6. Paths taken by the packets

In the whole report, the **number of hops** means the number of routers crossed. It is checked with `tracert` and with the TTL of the replies (128 − number of routers).

### 6.1 `tracert` results (PROD-EMP-01 → Intranet)

**Before the failure**
```
1   10.20.10.1     (R-PROD)
2   10.255.0.1     (R-HQ)
3   10.10.30.20    (Intranet)
```

**During the HQ–PROD link failure**
```
1   10.20.10.1     (R-PROD)
2   10.255.0.10    (R-LOG)    ← detour over the redundancy link
3   10.255.0.5     (R-HQ)
4   10.10.30.20    (Intranet)
```
The TTL of the replies goes from 126 to 125, which means one more router.

### 6.2 Paths per flow and per scenario

| Flow | Normal (EXP-01) | HQ–PROD down (EXP-02) | HQ–LOG down (EXP-03) | R-HQ off (EXP-04) | HQ–ISP down (EXP-05) |
|---|---|---|---|---|---|
| F1 PROD → Intranet | PROD → HQ | PROD → LOG → HQ | PROD → HQ | unreachable | PROD → HQ |
| F2 LOG → Intranet | LOG → HQ | LOG → HQ | LOG → PROD → HQ | unreachable | LOG → HQ |
| F3 PROD → Internet | PROD → HQ → ISP | PROD → LOG → HQ → ISP | PROD → HQ → ISP | unreachable | unreachable |
| F4 LOG → Internet | LOG → HQ → ISP | LOG → HQ → ISP | LOG → PROD → HQ → ISP | unreachable | unreachable |
| F5 LOG → PROD | LOG → PROD (direct) | LOG → PROD | LOG → PROD | LOG → PROD | LOG → PROD |
| F6 HQ → Intranet | HQ | HQ | HQ | unreachable | HQ |

*(Paths deduced from the recorded routing tables. They are confirmed by the TTL of the ping replies: 126 for F1, F2 and F5, i.e. 2 routers; 125 for F3 and F4, i.e. 3 routers; 127 for F6, i.e. 1 router. F1 was seen changing to TTL 125 during EXP-02, which confirms the detour through R-LOG. F1 in EXP-01 and EXP-02 is also checked with `tracert`.)*

## 7. Measurement method

| Parameter | Value |
|---|---|
| Mode | Realtime |
| Measurement | `ping -n 180 <destination>` run in the command prompt (Desktop → Command Prompt) of each source PC; Packet Tracer shows the packets sent and received, the loss % and the min/avg/max RTT |
| Visual traffic | 6 Complex PDUs (PING, Periodic, 1 s interval, TTL 128, 64 bytes) kept in the file to show the flows in Simulation mode |
| Duration | 180 pings, so about 180 s per flow (more if some pings time out) |
| Flow F5 | Measured in the LOG-01 → PROD-EMP-01 (10.20.10.102) direction, because PROD-EMP-01 already runs F1 and a PC can only run one ping at a time. The path (direct PROD–LOG link) is the same in both directions |
| Repetitions | 3 per scenario |
| Failure timeline | T = 0 s start · T = 30 s failure · T = 120 s restore · T = 180 s end |

Link failures are started with `shutdown` / `no shutdown` on the relevant R-HQ interface. The R-HQ failure is created by switching the router off and on again (Physical tab). Before each experiment, connectivity is checked and the ARP and routing tables are given time to settle.

## 8. Results

Measurements that are not available in Packet Tracer are marked **N/A**. A flow that does not recover during the failure is marked **"not recovered during the failure"**.

### EXP-01 — Normal operation (no failure)

| Rep. | Flow | Source → Destination | Sent | Received | Loss (%) | RTT min (ms) | RTT avg (ms) | RTT max (ms) | Recovery after failure | Recovery after restore | Hops before | Hops during failure | Observations |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | F1 | PROD-EMP-01 → Intranet (10.10.30.20) | 180 | 180 | 0 | 0 | 0 | 19 | N/A | N/A | 2 | — |  |
| 1 | F2 | LOG-EMP-01 → Intranet (10.10.30.20) | 180 | 180 | 0 | 0 | 0 | 20 | N/A | N/A | 2 | — |  |
| 1 | F3 | PROD-EMP-02 → SRV-PUBLIC (198.51.100.10) | 180 | 180 | 0 | 1 | 13 | 33 | N/A | N/A | 3 | — |  |
| 1 | F4 | LOG-EMP-02 → SRV-PUBLIC (198.51.100.10) | 180 | 180 | 0 | 1 | 13 | 35 | N/A | N/A | 3 | — |  |
| 1 | F5 | LOG-01 → PROD-EMP-01 (10.20.10.102) | 180 | 180 | 0 | 0 | 0 | 11 | N/A | N/A | 2 | — |  |
| 1 | F6 | HQ-EMP-01 → Intranet (10.10.30.20) | 180 | 180 | 0 | 0 | 1 | 14 | N/A | N/A | 1 | — |  |
| 2 | F1 | PROD-EMP-01 → Intranet (10.10.30.20) | 180 | 180 | 0 | 0 | 0 | 7 | N/A | N/A | 2 | — |  |
| 2 | F2 | LOG-EMP-01 → Intranet (10.10.30.20) | 180 | 180 | 0 | 0 | 0 | 7 | N/A | N/A | 2 | — |  |
| 2 | F3 | PROD-EMP-02 → SRV-PUBLIC (198.51.100.10) | 180 | 180 | 0 | 1 | 3 | 23 | N/A | N/A | 3 | — |  |
| 2 | F4 | LOG-EMP-02 → SRV-PUBLIC (198.51.100.10) | 180 | 180 | 0 | 1 | 4 | 33 | N/A | N/A | 3 | — |  |
| 2 | F5 | LOG-01 → PROD-EMP-01 (10.20.10.102) | 180 | 180 | 0 | 0 | 0 | 20 | N/A | N/A | 2 | — |  |
| 2 | F6 | HQ-EMP-01 → Intranet (10.10.30.20) | 180 | 180 | 0 | 0 | 0 | 14 | N/A | N/A | 1 | — |  |
| 3 | F1 | PROD-EMP-01 → Intranet (10.10.30.20) | 180 | 180 | 0 | 0 | 1 | 14 | N/A | N/A | 2 | — |  |
| 3 | F2 | LOG-EMP-01 → Intranet (10.10.30.20) | 180 | 180 | 0 | 0 | 1 | 20 | N/A | N/A | 2 | — |  |
| 3 | F3 | PROD-EMP-02 → SRV-PUBLIC (198.51.100.10) | 180 | 180 | 0 | 1 | 17 | 41 | N/A | N/A | 3 | — |  |
| 3 | F4 | LOG-EMP-02 → SRV-PUBLIC (198.51.100.10) | 180 | 180 | 0 | 1 | 17 | 45 | N/A | N/A | 3 | — |  |
| 3 | F5 | LOG-01 → PROD-EMP-01 (10.20.10.102) | 180 | 180 | 0 | 0 | 0 | 14 | N/A | N/A | 2 | — |  |
| 3 | F6 | HQ-EMP-01 → Intranet (10.10.30.20) | 180 | 180 | 0 | 0 | 1 | 16 | N/A | N/A | 1 | — |  |

### EXP-02 — HQ–PROD link failure (R-HQ G0/1)

| Rep. | Flow | Source → Destination | Sent | Received | Loss (%) | RTT min (ms) | RTT avg (ms) | RTT max (ms) | Recovery after failure | Recovery after restore | Hops before | Hops during failure | Observations |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | F1 | PROD-EMP-01 → Intranet (10.10.30.20) | 180 | 180 | 0 | 0 | 1 | 17 | 0 s (no loss) | < 1 s | 2 | 3 | G0/1 shut down at ~T+30 s, restored at ~T+120 s; no loss |
| 1 | F2 | LOG-EMP-01 → Intranet (10.10.30.20) | 180 | 180 | 0 | 0 | 1 | 17 | 0 s (no loss) | < 1 s | 2 | 2 |  |
| 1 | F3 | PROD-EMP-02 → SRV-PUBLIC (198.51.100.10) | 180 | 180 | 0 | 0 | 16 | 58 | 0 s (no loss) | < 1 s | 3 | 4 | no loss |
| 1 | F4 | LOG-EMP-02 → SRV-PUBLIC (198.51.100.10) | 180 | 180 | 0 | 1 | 16 | 39 | 0 s (no loss) | < 1 s | 3 | 3 |  |
| 1 | F5 | LOG-01 → PROD-EMP-01 (10.20.10.102) | 180 | 180 | 0 | 0 | 1 | 21 | 0 s (no loss) | < 1 s | 2 | 2 |  |
| 1 | F6 | HQ-EMP-01 → Intranet (10.10.30.20) | 180 | 180 | 0 | 0 | 0 | 23 | 0 s (no loss) | < 1 s | 1 | 1 |  |
| 2 | F1 | PROD-EMP-01 → Intranet (10.10.30.20) | 180 | 180 | 0 | 0 | 1 | 19 | 0 s (no loss) | < 1 s | 2 | 3 | TTL 125 observed during the failure (detour through R-LOG) |
| 2 | F2 | LOG-EMP-01 → Intranet (10.10.30.20) | 180 | 180 | 0 | 0 | 1 | 63 | 0 s (no loss) | < 1 s | 2 | 2 |  |
| 2 | F3 | PROD-EMP-02 → SRV-PUBLIC (198.51.100.10) | 180 | 179 | 1 | 0 | 16 | 37 | < 1 s (immediate failover) | < 1 s | 3 | 4 | 1 packet lost during the failover |
| 2 | F4 | LOG-EMP-02 → SRV-PUBLIC (198.51.100.10) | 180 | 180 | 0 | 1 | 15 | 53 | 0 s (no loss) | < 1 s | 3 | 3 |  |
| 2 | F5 | LOG-01 → PROD-EMP-01 (10.20.10.102) | 180 | 180 | 0 | 0 | 0 | 22 | 0 s (no loss) | < 1 s | 2 | 2 |  |
| 2 | F6 | HQ-EMP-01 → Intranet (10.10.30.20) | 180 | 180 | 0 | 0 | 1 | 20 | 0 s (no loss) | < 1 s | 1 | 1 |  |
| 3 | F1 | PROD-EMP-01 → Intranet (10.10.30.20) | 180 | 180 | 0 | 0 | 1 | 19 | 0 s (no loss) | < 1 s | 2 | 3 |  |
| 3 | F2 | LOG-EMP-01 → Intranet (10.10.30.20) | 180 | 180 | 0 | 0 | 0 | 15 | 0 s (no loss) | < 1 s | 2 | 2 |  |
| 3 | F3 | PROD-EMP-02 → SRV-PUBLIC (198.51.100.10) | 180 | 179 | 1 | 1 | 16 | 40 | < 1 s (immediate failover) | < 1 s | 3 | 4 | 1 packet lost during the failover |
| 3 | F4 | LOG-EMP-02 → SRV-PUBLIC (198.51.100.10) | 180 | 180 | 0 | 1 | 15 | 37 | 0 s (no loss) | < 1 s | 3 | 3 |  |
| 3 | F5 | LOG-01 → PROD-EMP-01 (10.20.10.102) | 180 | 180 | 0 | 0 | 1 | 20 | 0 s (no loss) | < 1 s | 2 | 2 |  |
| 3 | F6 | HQ-EMP-01 → Intranet (10.10.30.20) | 180 | 180 | 0 | 0 | 0 | 19 | 0 s (no loss) | < 1 s | 1 | 1 |  |

### EXP-03 — HQ–LOG link failure (R-HQ G0/2)

| Rep. | Flow | Source → Destination | Sent | Received | Loss (%) | RTT min (ms) | RTT avg (ms) | RTT max (ms) | Recovery after failure | Recovery after restore | Hops before | Hops during failure | Observations |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | F1 | PROD-EMP-01 → Intranet (10.10.30.20) | 180 | 180 | 0 | 0 | 1 | 19 | 0 s (no loss) | < 1 s | 2 | 2 | G0/2 shut down at ~T+30 s, restored at ~T+120 s |
| 1 | F2 | LOG-EMP-01 → Intranet (10.10.30.20) | 180 | 180 | 0 | 0 | 1 | 25 | 0 s (no loss) | < 1 s | 2 | 3 |  |
| 1 | F3 | PROD-EMP-02 → SRV-PUBLIC (198.51.100.10) | 180 | 180 | 0 | 1 | 17 | 43 | 0 s (no loss) | < 1 s | 3 | 3 |  |
| 1 | F4 | LOG-EMP-02 → SRV-PUBLIC (198.51.100.10) | 180 | 179 | 1 | 1 | 15 | 37 | < 1 s (immediate failover) | < 1 s | 3 | 4 | 1 packet lost during the failover |
| 1 | F5 | LOG-01 → PROD-EMP-01 (10.20.10.102) | 180 | 180 | 0 | 0 | 1 | 21 | 0 s (no loss) | < 1 s | 2 | 2 |  |
| 1 | F6 | HQ-EMP-01 → Intranet (10.10.30.20) | 180 | 180 | 0 | 0 | 1 | 24 | 0 s (no loss) | < 1 s | 1 | 1 |  |
| 2 | F1 | PROD-EMP-01 → Intranet (10.10.30.20) | 180 | 180 | 0 | 0 | 1 | 21 | 0 s (no loss) | < 1 s | 2 | 2 |  |
| 2 | F2 | LOG-EMP-01 → Intranet (10.10.30.20) | 180 | 180 | 0 | 0 | 1 | 21 | 0 s (no loss) | < 1 s | 2 | 3 |  |
| 2 | F3 | PROD-EMP-02 → SRV-PUBLIC (198.51.100.10) | 180 | 180 | 0 | 1 | 16 | 47 | 0 s (no loss) | < 1 s | 3 | 3 |  |
| 2 | F4 | LOG-EMP-02 → SRV-PUBLIC (198.51.100.10) | 180 | 180 | 0 | 1 | 16 | 50 | 0 s (no loss) | < 1 s | 3 | 4 |  |
| 2 | F5 | LOG-01 → PROD-EMP-01 (10.20.10.102) | 180 | 180 | 0 | 0 | 1 | 39 | 0 s (no loss) | < 1 s | 2 | 2 |  |
| 2 | F6 | HQ-EMP-01 → Intranet (10.10.30.20) | 180 | 180 | 0 | 0 | 1 | 21 | 0 s (no loss) | < 1 s | 1 | 1 |  |
| 3 | F1 | PROD-EMP-01 → Intranet (10.10.30.20) | 180 | 180 | 0 | 0 | 0 | 21 | 0 s (no loss) | < 1 s | 2 | 2 |  |
| 3 | F2 | LOG-EMP-01 → Intranet (10.10.30.20) | 180 | 180 | 0 | 0 | 1 | 24 | 0 s (no loss) | < 1 s | 2 | 3 |  |
| 3 | F3 | PROD-EMP-02 → SRV-PUBLIC (198.51.100.10) | 180 | 180 | 0 | 1 | 17 | 43 | 0 s (no loss) | < 1 s | 3 | 3 |  |
| 3 | F4 | LOG-EMP-02 → SRV-PUBLIC (198.51.100.10) | 180 | 180 | 0 | 1 | 16 | 42 | 0 s (no loss) | < 1 s | 3 | 4 |  |
| 3 | F5 | LOG-01 → PROD-EMP-01 (10.20.10.102) | 180 | 180 | 0 | 0 | 1 | 14 | 0 s (no loss) | < 1 s | 2 | 2 |  |
| 3 | F6 | HQ-EMP-01 → Intranet (10.10.30.20) | 180 | 180 | 0 | 0 | 1 | 22 | 0 s (no loss) | < 1 s | 1 | 1 |  |

### EXP-04 — Complete failure of router R-HQ

| Rep. | Flow | Source → Destination | Sent | Received | Loss (%) | RTT min (ms) | RTT avg (ms) | RTT max (ms) | Recovery after failure | Recovery after restore | Hops before | Hops during failure | Observations |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | F1 | PROD-EMP-01 → Intranet (10.10.30.20) | 180 | 159 | 12 | 0 | 0 | 25 | not recovered during the failure | recovered after R-HQ restarted (exact time N/A) | 2 | unreachable | R-HQ switched off at ~T+30 s, switched on at ~T+120 s; during the failure each ping waits for its timeout, so fewer pings are sent during the outage |
| 1 | F2 | LOG-EMP-01 → Intranet (10.10.30.20) | 180 | 159 | 12 | 0 | 0 | 19 | not recovered during the failure | recovered after R-HQ restarted (exact time N/A) | 2 | unreachable |  |
| 1 | F3 | PROD-EMP-02 → SRV-PUBLIC (198.51.100.10) | 180 | 161 | 11 | 0 | 19 | 44 | not recovered during the failure | recovered after R-HQ restarted (exact time N/A) | 3 | unreachable |  |
| 1 | F4 | LOG-EMP-02 → SRV-PUBLIC (198.51.100.10) | 180 | 162 | 10 | 1 | 16 | 39 | not recovered during the failure | recovered after R-HQ restarted (exact time N/A) | 3 | unreachable |  |
| 1 | F5 | LOG-01 → PROD-EMP-01 (10.20.10.102) | 180 | 180 | 0 | 0 | 1 | 19 | 0 s (not affected) | 0 s | 2 | 2 | direct PROD–LOG link: no loss |
| 1 | F6 | HQ-EMP-01 → Intranet (10.10.30.20) | 180 | 158 | 13 | 0 | 0 | 17 | not recovered during the failure | recovered after R-HQ restarted (exact time N/A) | 1 | unreachable | HQ inter-VLAN routing also goes through R-HQ |
| 2 | F1 | PROD-EMP-01 → Intranet (10.10.30.20) | 180 | 160 | 12 | 0 | 1 | 26 | not recovered during the failure | recovered after R-HQ restarted (exact time N/A) | 2 | unreachable | "Request timed out" during the failure (no "TTL expired") |
| 2 | F2 | LOG-EMP-01 → Intranet (10.10.30.20) | 180 | 160 | 12 | 0 | 0 | 31 | not recovered during the failure | recovered after R-HQ restarted (exact time N/A) | 2 | unreachable |  |
| 2 | F3 | PROD-EMP-02 → SRV-PUBLIC (198.51.100.10) | 180 | 164 | 9 | 1 | 16 | 42 | not recovered during the failure | recovered after R-HQ restarted (exact time N/A) | 3 | unreachable |  |
| 2 | F4 | LOG-EMP-02 → SRV-PUBLIC (198.51.100.10) | 180 | 164 | 9 | 1 | 17 | 56 | not recovered during the failure | recovered after R-HQ restarted (exact time N/A) | 3 | unreachable |  |
| 2 | F5 | LOG-01 → PROD-EMP-01 (10.20.10.102) | 180 | 180 | 0 | 0 | 3 | 414 | 0 s (not affected) | 0 s | 2 | 2 | no loss; one spike at 414 ms when the failure started |
| 2 | F6 | HQ-EMP-01 → Intranet (10.10.30.20) | 180 | 160 | 12 | 0 | 0 | 14 | not recovered during the failure | recovered after R-HQ restarted (exact time N/A) | 1 | unreachable |  |
| 3 | F1 | PROD-EMP-01 → Intranet (10.10.30.20) | 180 | 159 | 12 | 0 | 0 | 22 | not recovered during the failure | recovered after R-HQ restarted (exact time N/A) | 2 | unreachable |  |
| 3 | F2 | LOG-EMP-01 → Intranet (10.10.30.20) | 180 | 159 | 12 | 0 | 0 | 23 | not recovered during the failure | recovered after R-HQ restarted (exact time N/A) | 2 | unreachable |  |
| 3 | F3 | PROD-EMP-02 → SRV-PUBLIC (198.51.100.10) | 180 | 163 | 10 | 1 | 19 | 47 | not recovered during the failure | recovered after R-HQ restarted (exact time N/A) | 3 | unreachable |  |
| 3 | F4 | LOG-EMP-02 → SRV-PUBLIC (198.51.100.10) | 180 | 163 | 10 | 1 | 18 | 43 | not recovered during the failure | recovered after R-HQ restarted (exact time N/A) | 3 | unreachable |  |
| 3 | F5 | LOG-01 → PROD-EMP-01 (10.20.10.102) | 180 | 180 | 0 | 0 | 1 | 21 | 0 s (not affected) | 0 s | 2 | 2 | no loss |
| 3 | F6 | HQ-EMP-01 → Intranet (10.10.30.20) | 180 | 159 | 12 | 0 | 0 | 16 | not recovered during the failure | recovered after R-HQ restarted (exact time N/A) | 1 | unreachable |  |

### EXP-05 — HQ–ISP link failure (R-HQ S0/0/0)

| Rep. | Flow | Source → Destination | Sent | Received | Loss (%) | RTT min (ms) | RTT avg (ms) | RTT max (ms) | Recovery after failure | Recovery after restore | Hops before | Hops during failure | Observations |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | F1 | PROD-EMP-01 → Intranet (10.10.30.20) | 180 | 180 | 0 | 0 | 1 | 21 | 0 s (not affected) | 0 s | 2 | 2 | S0/0/0 shut down at ~T+30 s, restored at ~T+120 s; internal traffic not affected |
| 1 | F2 | LOG-EMP-01 → Intranet (10.10.30.20) | 180 | 180 | 0 | 0 | 1 | 18 | 0 s (not affected) | 0 s | 2 | 2 |  |
| 1 | F3 | PROD-EMP-02 → SRV-PUBLIC (198.51.100.10) | 180 | 153 | 15 | 0 | 16 | 54 | not recovered during the failure | < 1 s after `no shutdown` | 3 | unreachable | Internet lost during the failure (no second ISP) |
| 1 | F4 | LOG-EMP-02 → SRV-PUBLIC (198.51.100.10) | 180 | 164 | 9 | 0 | 17 | 42 | not recovered during the failure | < 1 s after `no shutdown` | 3 | unreachable | Internet lost during the failure |
| 1 | F5 | LOG-01 → PROD-EMP-01 (10.20.10.102) | 180 | 180 | 0 | 0 | 0 | 21 | 0 s (not affected) | 0 s | 2 | 2 |  |
| 1 | F6 | HQ-EMP-01 → Intranet (10.10.30.20) | 180 | 180 | 0 | 0 | 1 | 21 | 0 s (not affected) | 0 s | 1 | 1 |  |
| 2 | F1 | PROD-EMP-01 → Intranet (10.10.30.20) | 180 | 180 | 0 | 0 | 1 | 17 | 0 s (not affected) | 0 s | 2 | 2 |  |
| 2 | F2 | LOG-EMP-01 → Intranet (10.10.30.20) | 180 | 180 | 0 | 0 | 1 | 16 | 0 s (not affected) | 0 s | 2 | 2 |  |
| 2 | F3 | PROD-EMP-02 → SRV-PUBLIC (198.51.100.10) | 180 | 151 | 17 | 0 | 17 | 43 | not recovered during the failure | < 1 s after `no shutdown` | 3 | unreachable | Internet lost during the failure |
| 2 | F4 | LOG-EMP-02 → SRV-PUBLIC (198.51.100.10) | 180 | 155 | 14 | 0 | 18 | 49 | not recovered during the failure | < 1 s after `no shutdown` | 3 | unreachable | Internet lost during the failure |
| 2 | F5 | LOG-01 → PROD-EMP-01 (10.20.10.102) | 180 | 180 | 0 | 0 | 1 | 15 | 0 s (not affected) | 0 s | 2 | 2 |  |
| 2 | F6 | HQ-EMP-01 → Intranet (10.10.30.20) | 180 | 180 | 0 | 0 | 1 | 20 | 0 s (not affected) | 0 s | 1 | 1 |  |
| 3 | F1 | PROD-EMP-01 → Intranet (10.10.30.20) | 180 | 180 | 0 | 0 | 0 | 22 | 0 s (not affected) | 0 s | 2 | 2 |  |
| 3 | F2 | LOG-EMP-01 → Intranet (10.10.30.20) | 180 | 180 | 0 | 0 | 0 | 25 | 0 s (not affected) | 0 s | 2 | 2 |  |
| 3 | F3 | PROD-EMP-02 → SRV-PUBLIC (198.51.100.10) | 180 | 160 | 12 | 0 | 18 | 52 | not recovered during the failure | < 1 s after `no shutdown` | 3 | unreachable | Internet lost during the failure |
| 3 | F4 | LOG-EMP-02 → SRV-PUBLIC (198.51.100.10) | 180 | 164 | 9 | 0 | 17 | 37 | not recovered during the failure | < 1 s after `no shutdown` | 3 | unreachable | Internet lost during the failure |
| 3 | F5 | LOG-01 → PROD-EMP-01 (10.20.10.102) | 180 | 180 | 0 | 0 | 1 | 22 | 0 s (not affected) | 0 s | 2 | 2 |  |
| 3 | F6 | HQ-EMP-01 → Intranet (10.10.30.20) | 180 | 180 | 0 | 0 | 1 | 21 | 0 s (not affected) | 0 s | 1 | 1 |  |

### Summary (average of the 3 repetitions)

| Scenario | F1 loss (%) | F2 loss (%) | F3 loss (%) | F4 loss (%) | F5 loss (%) | F6 loss (%) | Recovery after the failure |
|---|---|---|---|---|---|---|---|
| EXP-01 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | N/A |
| EXP-02 | 0.0 | 0.0 | 0.4 | 0.0 | 0.0 | 0.0 | immediate (< 1 s), 0 to 1 packet lost |
| EXP-03 | 0.0 | 0.0 | 0.0 | 0.2 | 0.0 | 0.0 | immediate (< 1 s), 0 to 1 packet lost |
| EXP-04 | 11.5 | 11.5 | 9.6 | 9.4 | 0.0 | 11.7 | none during the failure (except F5) |
| EXP-05 | 0.0 | 0.0 | 14.1 | 10.6 | 0.0 | 0.0 | none during the failure for F3/F4 |

**How to read the percentages.** During a failure, each ping without a reply waits for its timeout (several seconds) before the next one is sent. Over 90 s of failure, only 16 to 29 pings are sent, instead of about 75 in normal operation. So the loss percentage underestimates the real length of the outage: in EXP-04 and EXP-05, the affected flows are cut for the **whole** failure (about 90 s).

## 9. Advantages, disadvantages and limits

### Advantages
- **Survives the failure of one WAN link.** The PROD and LOG sites keep access to HQ and to the Internet by going through the other site.
- **Immediate failover** when the local interface goes *down*: no protocol needs to reconverge.
- **Direct PROD ↔ LOG traffic.** It crosses one router less than in model A, and it does not depend on R-HQ.
- **No protocol overhead**: no hello messages, no SPF calculation, no CPU or bandwidth used by routing.
- **Fully predictable behaviour**, because the paths are written explicitly.

### Disadvantages
- **Heavy manual configuration**: 4 routes per router for 3 sites. The number of routes grows quickly with the number of sites.
- **Risk of human error**: both directions (outgoing and return) must be configured, and a missing route only shows up when a failure happens.
- **Longer backup path**: one more router, so slightly higher latency.

### Limits
- **Failure detection limited to the local interface.** The floating route is only activated if the exit interface goes *down*. A failure further along the path (for example an intermediate device between two routers, or a router that is up but no longer routes) is not detected, and the traffic is lost.
- **Routing loop when R-HQ fails** (EXP-04), **confirmed**. The tables recorded during the failure (section 5.3) show that R-PROD sends default traffic to R-LOG, and R-LOG sends it back to R-PROD. Packets go back and forth until their TTL expires. A `traceroute` from R-PROD shows R-LOG at the first hop, then no more replies. The PCs show "Request timed out" and not "TTL expired in transit": Packet Tracer does not send back the TTL expiry message in this loop. This is not serious here, because there is no path to HQ anyway. But the loop loads the PROD–LOG link for nothing. A solution would be not to point the floating default routes at each other, or to use a dynamic protocol such as OSPF.
- **Single points of failure not covered.** The redundancy does not protect against an R-HQ failure (DNS, intranet, NAT and HQ inter-VLAN routing are all centralised there), nor against the loss of the only Internet exit.

## 10. Analysis and interpretation of the results

**EXP-01: normal operation.** All 6 flows have 0 % loss over the 3 repetitions. The average RTTs are very low (0 to 1 ms) for internal traffic. They rise to 3 to 17 ms for the Internet, because of the serial link to the ISP. The PROD ↔ LOG flow (F5) crosses only **2 routers** (TTL 126), thanks to the direct link. In model A, it would go through R-HQ, so 3 routers.

**EXP-02 and EXP-03: failure of a WAN link to HQ.** This is the case model B was designed for, and the redundancy works:
- average loss stays below 0.5 %; at most **1 packet lost** per flow, at the moment of the failover;
- the failover is **immediate**: as soon as the interface goes *down*, the primary route disappears and the floating route (AD 10) is installed (see the tables in section 5);
- the flows of the cut-off site take a detour through the other site: one more router, with the TTL going from 126 to 125 for F1 in EXP-02;
- when the link comes back (`no shutdown`), the primary route returns, with no measurable loss.

The RTT hardly changes, because one more Ethernet hop only costs a few milliseconds in Packet Tracer.

**EXP-04: complete failure of R-HQ.** This is the main limit of the model:
- F1, F2, F3, F4 and F6 are cut for the **whole** failure, about 90 s. This gives about 10 to 12 % loss: only the pings sent during the failure are counted, and each one waits for its timeout;
- F6, which stays inside HQ, is also cut, because HQ inter-VLAN routing goes through R-HQ;
- only **F5 (PROD ↔ LOG) survives, with 0 % loss** over the 3 repetitions, thanks to the direct link;
- the flows come back on their own once R-HQ has restarted and loaded its saved configuration.

The R-PROD and R-LOG tables recorded during the failure also show a **routing loop**: each router sends default traffic to the other one (section 5.3).

So link redundancy does not protect against the loss of the central router. DNS, intranet, NAT and the Internet exit are all centralised at HQ.

**EXP-05: failure of the Internet exit.** Only F3 and F4 are affected (9 to 17 % loss, i.e. the whole length of the failure). The internal flows F1, F2, F5 and F6 keep 0 % loss. The R-HQ table shows that the default route disappears with no replacement. Internal redundancy does not help here, because there is only one Internet access. A second ISP would be needed, with a floating default route to that ISP.

**Model B overview.**

| Failure | Does model B protect? | Why |
|---|---|---|
| HQ–PROD or HQ–LOG link | Yes (≤ 1 packet lost) | Floating routes through the other site |
| R-HQ router | No, except for PROD ↔ LOG traffic | Services and Internet exit centralised at HQ |
| Internet link | No | Only one Internet exit |

**Comparison with the other models.**
- **A → B (what redundancy adds)**: in A, a WAN link failure isolates the site for the whole failure. In B, it costs at most one packet. B also makes PROD ↔ LOG traffic independent of R-HQ.
- **B → D (what dynamic routing adds)**: OSPF would give the same protection, with automatic configuration that adapts better when sites are added. OSPF also detects a failure that is not visible on the local interface, thanks to hello messages. On the other hand, reconvergence is not instant (40 s *dead* interval by default if the interface stays *up*). In Packet Tracer, where a failure always puts the interface *down*, the static failover of model B is at least as fast.
- **EXP-04 and EXP-05**: none of the four models can protect against these failures without adding hardware (a second central router, a second ISP).
