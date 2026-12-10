# Project 15, Model A: static routing without redundancy (baseline)

## 1. Architecture overview

The network connects three sites (HQ, PROD, LOG). The VLANs, local DHCP, centralised DNS and intranet, NAT/PAT and the HQ ACLs come from the shared base file. Model A only adds the **inter-site routing**, with **static routes** and **no redundancy link**. It is the reference (baseline) against which models B, C and D are compared.

```
                 Internet (R-ISP / SRV-PUBLIC)
                          │ S0/0/0 203.0.113.0/30
                        R-HQ
             G0/1 .1   /    \   G0/2 .5
      10.255.0.0/30   /      \   10.255.0.4/30
             G0/1 .2 /        \ G0/1 .6
                R-PROD        R-LOG
          (G0/2 not used)  (G0/2 not used)
```

| Site | Network | Router | VLANs |
|---|---|---|---|
| HQ | 10.10.0.0/16 | R-HQ | 10 Employees, 20 Admin, 30 Servers |
| PROD | 10.20.0.0/16 | R-PROD | 10 Employees, 40 Production (OT) |
| LOG | 10.30.0.0/16 | R-LOG | 10 Employees, 50 Logistics |

**How it works.** The topology is a star centred on R-HQ. Each remote site has exactly one path to the rest of the network:

- R-HQ knows each remote site through one static route (one /16 per site), and reaches the Internet through the default route that was already in the base file;
- R-PROD and R-LOG only have a default route pointing to R-HQ. It covers HQ, the Internet and the other remote site.

All inter-site traffic therefore goes through R-HQ, including PROD ↔ LOG traffic. There is no backup route: if a link or R-HQ fails, the matching route disappears and nothing replaces it.

## 2. Changes made to the base file

1. **Fix to the OT_RESTRICTION ACL on R-PROD** (requested by the group): VLAN 40 (Production/OT) keeps access to the internal network 10.0.0.0/8, but no longer has access to the Internet.
2. **New static routes** on R-HQ, R-PROD and R-LOG.

No link was added (the G0/2 interfaces of R-PROD and R-LOG stay unused) and no other shared configuration (VLANs, DHCP, DNS, NAT, HQ ACLs) was changed.

## 3. Cisco commands used

### R-HQ
```cisco
enable
configure terminal
ip route 10.20.0.0 255.255.0.0 10.255.0.2
ip route 10.30.0.0 255.255.0.0 10.255.0.6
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
! Routing
ip route 0.0.0.0 0.0.0.0 10.255.0.1
end
write memory
```

### R-LOG
```cisco
enable
configure terminal
ip route 0.0.0.0 0.0.0.0 10.255.0.5
end
write memory
```

### Route summary

| Router | Destination | Next hop | Administrative distance |
|---|---|---|---|
| R-HQ | PROD 10.20.0.0/16 | 10.255.0.2 (R-PROD) | 1 |
| R-HQ | LOG 10.30.0.0/16 | 10.255.0.6 (R-LOG) | 1 |
| R-HQ | Default 0.0.0.0/0 (Internet) | 203.0.113.2 (R-ISP) | 1 (base file) |
| R-PROD | Default 0.0.0.0/0 (HQ, LOG, Internet) | 10.255.0.1 (R-HQ) | 1 |
| R-LOG | Default 0.0.0.0/0 (HQ, PROD, Internet) | 10.255.0.5 (R-HQ) | 1 |

In total, model A needs **4 static routes** (2 on R-HQ, 1 on each remote router), against 12 for model B.

### Verification commands

| Command | Purpose |
|---|---|
| `show ip route` | Active routes |
| `show ip interface brief` | Interface status and addresses |
| `ping`, `tracert` (on the PCs) | Connectivity and path taken |
| `shutdown` / `no shutdown` (on the interface) | Starting and ending link failures |
| `do show ip route` | Routing table without leaving interface configuration mode |

## 4. Justification of the technical choices

- **Summarised /16 routes per site.** Thanks to the `10.<site>.<vlan>.x` addressing plan, one route is enough for each remote site, whatever the number of VLANs.
- **Default route only on R-PROD and R-LOG.** These sites have a single exit (R-HQ). One default route covers HQ, the other remote site and the Internet, since Internet access is centralised at HQ (NAT/PAT). It keeps the configuration minimal.
- **No route between PROD and LOG.** Without a direct link, PROD ↔ LOG traffic has no choice but to go through R-HQ, which already knows both sites. No extra route is needed.
- **No redundancy, on purpose.** Model A is the baseline. It shows what a failure costs when nothing is planned for it, so that the gain brought by redundancy (B, D) and by dynamic routing (C, D) can be measured.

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
C       203.0.113.0/30 is directly connected, Serial0/0/0
S*   0.0.0.0/0 [1/0] via 203.0.113.2
```

**R-PROD**
```
Gateway of last resort is 10.255.0.1 to network 0.0.0.0
C       10.20.10.0/24 is directly connected, GigabitEthernet0/0.10
C       10.20.40.0/24 is directly connected, GigabitEthernet0/0.40
C       10.255.0.0/30 is directly connected, GigabitEthernet0/1
S*   0.0.0.0/0 [1/0] via 10.255.0.1
```

**R-LOG**
```
Gateway of last resort is 10.255.0.5 to network 0.0.0.0
C       10.30.10.0/24 is directly connected, GigabitEthernet0/0.10
C       10.30.50.0/24 is directly connected, GigabitEthernet0/0.50
C       10.255.0.4/30 is directly connected, GigabitEthernet0/1
S*   0.0.0.0/0 [1/0] via 10.255.0.5
```
*(The L lines, for local addresses, are not shown.)*

### 5.2 During the HQ–PROD link failure (EXP-02)

**R-HQ**
```
Gateway of last resort is 203.0.113.2 to network 0.0.0.0
C       10.10.10.0/24 is directly connected, GigabitEthernet0/0.10
C       10.10.20.0/24 is directly connected, GigabitEthernet0/0.20
C       10.10.30.0/24 is directly connected, GigabitEthernet0/0.30
S       10.30.0.0/16 [1/0] via 10.255.0.6
C       10.255.0.4/30 is directly connected, GigabitEthernet0/2
C       203.0.113.0/30 is directly connected, Serial0/0/0
S*   0.0.0.0/0 [1/0] via 203.0.113.2
```
The 10.255.0.0/30 network and the static route to PROD (10.20.0.0/16) have disappeared. Nothing replaces them. A side effect is visible in this table: traffic sent to 10.20.x.x now matches the default route, so R-HQ forwards it **towards the ISP** instead of dropping it (see section 9).

### 5.3 During the HQ–LOG link failure (EXP-03)

**R-HQ**
```
Gateway of last resort is 203.0.113.2 to network 0.0.0.0
C       10.10.10.0/24 is directly connected, GigabitEthernet0/0.10
C       10.10.20.0/24 is directly connected, GigabitEthernet0/0.20
C       10.10.30.0/24 is directly connected, GigabitEthernet0/0.30
S       10.20.0.0/16 [1/0] via 10.255.0.2
C       10.255.0.0/30 is directly connected, GigabitEthernet0/1
C       203.0.113.0/30 is directly connected, Serial0/0/0
S*   0.0.0.0/0 [1/0] via 203.0.113.2
```
The mirror image of EXP-02: the route to LOG (10.30.0.0/16) and the 10.255.0.4/30 network have disappeared.

### 5.4 During the R-HQ failure (EXP-04)

R-HQ is switched off, so it has no routing table. The tables of R-PROD and R-LOG were recorded during the failure (identical in the 3 repetitions):

**R-PROD**
```
Gateway of last resort is not set
C       10.20.10.0/24 is directly connected, GigabitEthernet0/0.10
C       10.20.40.0/24 is directly connected, GigabitEthernet0/0.40
```

**R-LOG**
```
Gateway of last resort is not set
C       10.30.10.0/24 is directly connected, GigabitEthernet0/0.10
C       10.30.50.0/24 is directly connected, GigabitEthernet0/0.50
```
When R-HQ is off, the G0/1 link of both routers goes *down*, so their only static route (the default route) is removed. Each site only knows its own VLANs. Unlike model B, **there is no routing loop**: there is no backup route that could point one remote router at the other.

### 5.5 During the HQ–ISP link failure (EXP-05)

**R-HQ**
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
The default route to the Internet disappears and the serial network with it. The internal routes do not change.

## 6. Paths taken by the packets

The **number of hops** means the number of routers crossed. It is checked with `tracert` and with the TTL of the replies (128 − number of routers).

### 6.1 `tracert` results from PROD-EMP-01 (normal operation)

**To the intranet (10.10.30.20)**
```
1   10.20.10.1     (R-PROD)
2   10.255.0.1     (R-HQ)
3   10.10.30.20    (Intranet)
```

**To LOG-EMP-01 (10.30.10.101)**
```
1   10.20.10.1     (R-PROD)
2   10.255.0.1     (R-HQ)
3   10.255.0.6     (R-LOG)
4   10.30.10.101   (LOG-EMP-01)
```
PROD ↔ LOG traffic goes through R-HQ: 3 routers, against 2 in model B where it uses the direct link.

### 6.2 Paths per flow and per scenario

| Flow | Normal (EXP-01) | HQ–PROD down (EXP-02) | HQ–LOG down (EXP-03) | R-HQ off (EXP-04) | HQ–ISP down (EXP-05) |
|---|---|---|---|---|---|
| F1 PROD → Intranet | PROD → HQ | unreachable | PROD → HQ | unreachable | PROD → HQ |
| F2 LOG → Intranet | LOG → HQ | LOG → HQ | unreachable | unreachable | LOG → HQ |
| F3 PROD → Internet | PROD → HQ → ISP | unreachable | PROD → HQ → ISP | unreachable | unreachable |
| F4 LOG → Internet | LOG → HQ → ISP | LOG → HQ → ISP | unreachable | unreachable | unreachable |
| F5 LOG → PROD | LOG → HQ → PROD | unreachable | unreachable | unreachable | LOG → HQ → PROD |
| F6 HQ → Intranet | HQ | HQ | HQ | unreachable | HQ |

*(Paths deduced from the recorded routing tables and confirmed by the TTL of the ping replies: 127 for F6 (1 router), 126 for F1 and F2 (2 routers), 125 for F3, F4 and F5 (3 routers). The TTL never changed during a failure: a flow either kept its normal path or was cut, since no alternative path exists.)*

## 7. Measurement method

The method is the same as for model B, so that the results can be compared directly.

| Parameter | Value |
|---|---|
| Mode | Realtime |
| Measurement | `ping -n 180 <destination>` run in the command prompt of each source PC; Packet Tracer shows the packets sent and received, the loss % and the min/avg/max RTT |
| Duration | 180 pings, so about 180 s per flow (more when some pings wait for a timeout) |
| Flow F5 | Measured in the LOG-01 → PROD-EMP-01 (10.20.10.102) direction, because PROD-EMP-01 already runs F1. The path is the same in both directions |
| Repetitions | 3 per scenario, 15 runs in total |
| Failure timeline | T = 0 s when the last of the 6 pings is started · T = 30 s failure · T = 120 s restore · end when all pings are finished |
| Preparation | After each opening of the file, one short ping per flow to fill the ARP tables before measuring |

Link failures are started with `shutdown` / `no shutdown` on the relevant R-HQ interface (G0/1, G0/2 or S0/0/0). The R-HQ failure is created by switching the router off and on again (Physical tab), after a `write memory` so that it restarts with its configuration. T = 0 is taken when the last ping is launched, so that every flow sees the whole 90 s failure.

A first series of EXP-02 was discarded, because the link was restored at T + 80 s instead of T + 120 s (failure of about 50 s). The three repetitions were done again with the correct timing. The discarded values are kept in the raw results file for transparency.

## 8. Results

Measurements that are not available in Packet Tracer are marked **N/A**. A flow that does not recover during the failure is marked **"not recovered during the failure"**. The exact recovery time after the restore was not measured; in every run the affected flows were answering again well before the end of the ping.

### EXP-01: Normal operation (no failure)

| Rep. | Flow | Source → Destination | Sent | Received | Loss (%) | RTT min (ms) | RTT avg (ms) | RTT max (ms) | Recovery after failure | Recovery after restore | Hops before | Hops during failure | Observations |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | F1 | PROD-EMP-01 → Intranet (10.10.30.20) | 180 | 180 | 0 | 0 | 0 | 5 | N/A | N/A | 2 | — |  |
| 1 | F2 | LOG-EMP-01 → Intranet (10.10.30.20) | 180 | 180 | 0 | 0 | 0 | 10 | N/A | N/A | 2 | — |  |
| 1 | F3 | PROD-EMP-02 → SRV-PUBLIC (198.51.100.10) | 180 | 180 | 0 | 1 | 6 | 17 | N/A | N/A | 3 | — |  |
| 1 | F4 | LOG-EMP-02 → SRV-PUBLIC (198.51.100.10) | 180 | 180 | 0 | 1 | 5 | 26 | N/A | N/A | 3 | — |  |
| 1 | F5 | LOG-01 → PROD-EMP-01 (10.20.10.102) | 180 | 180 | 0 | 0 | 0 | 6 | N/A | N/A | 3 | — | via R-HQ (3 routers) |
| 1 | F6 | HQ-EMP-01 → Intranet (10.10.30.20) | 180 | 180 | 0 | 0 | 0 | 6 | N/A | N/A | 1 | — |  |
| 2 | F1 | PROD-EMP-01 → Intranet (10.10.30.20) | 180 | 180 | 0 | 0 | 0 | 5 | N/A | N/A | 2 | — |  |
| 2 | F2 | LOG-EMP-01 → Intranet (10.10.30.20) | 180 | 180 | 0 | 0 | 0 | 7 | N/A | N/A | 2 | — |  |
| 2 | F3 | PROD-EMP-02 → SRV-PUBLIC (198.51.100.10) | 180 | 180 | 0 | 1 | 3 | 13 | N/A | N/A | 3 | — |  |
| 2 | F4 | LOG-EMP-02 → SRV-PUBLIC (198.51.100.10) | 180 | 180 | 0 | 1 | 3 | 15 | N/A | N/A | 3 | — |  |
| 2 | F5 | LOG-01 → PROD-EMP-01 (10.20.10.102) | 180 | 180 | 0 | 0 | 0 | 9 | N/A | N/A | 3 | — |  |
| 2 | F6 | HQ-EMP-01 → Intranet (10.10.30.20) | 180 | 180 | 0 | 0 | 0 | 7 | N/A | N/A | 1 | — |  |
| 3 | F1 | PROD-EMP-01 → Intranet (10.10.30.20) | 180 | 180 | 0 | 0 | 0 | 15 | N/A | N/A | 2 | — |  |
| 3 | F2 | LOG-EMP-01 → Intranet (10.10.30.20) | 180 | 180 | 0 | 0 | 0 | 31 | N/A | N/A | 2 | — |  |
| 3 | F3 | PROD-EMP-02 → SRV-PUBLIC (198.51.100.10) | 180 | 180 | 0 | 1 | 7 | 95 | N/A | N/A | 3 | — |  |
| 3 | F4 | LOG-EMP-02 → SRV-PUBLIC (198.51.100.10) | 180 | 180 | 0 | 1 | 6 | 90 | N/A | N/A | 3 | — |  |
| 3 | F5 | LOG-01 → PROD-EMP-01 (10.20.10.102) | 180 | 180 | 0 | 0 | 1 | 60 | N/A | N/A | 3 | — |  |
| 3 | F6 | HQ-EMP-01 → Intranet (10.10.30.20) | 180 | 180 | 0 | 0 | 0 | 15 | N/A | N/A | 1 | — |  |

### EXP-02: HQ–PROD link failure (R-HQ G0/1)

| Rep. | Flow | Source → Destination | Sent | Received | Loss (%) | RTT min (ms) | RTT avg (ms) | RTT max (ms) | Recovery after failure | Recovery after restore | Hops before | Hops during failure | Observations |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | F1 | PROD-EMP-01 → Intranet (10.10.30.20) | 180 | 145 | 19 | 0 | 0 | 24 | not recovered during the failure | recovered after `no shutdown` (exact time N/A) | 2 | unreachable | cut during the whole failure |
| 1 | F2 | LOG-EMP-01 → Intranet (10.10.30.20) | 180 | 180 | 0 | 0 | 0 | 16 | 0 s (not affected) | 0 s | 2 | 2 | not affected |
| 1 | F3 | PROD-EMP-02 → SRV-PUBLIC (198.51.100.10) | 180 | 142 | 21 | 0 | 3 | 25 | not recovered during the failure | recovered after `no shutdown` (exact time N/A) | 3 | unreachable | cut during the whole failure |
| 1 | F4 | LOG-EMP-02 → SRV-PUBLIC (198.51.100.10) | 180 | 180 | 0 | 1 | 2 | 21 | 0 s (not affected) | 0 s | 3 | 3 | not affected |
| 1 | F5 | LOG-01 → PROD-EMP-01 (10.20.10.102) | 180 | 122 | 32 | 0 | 1 | 15 | not recovered during the failure | recovered after `no shutdown` (exact time N/A) | 3 | unreachable | cut during the whole failure |
| 1 | F6 | HQ-EMP-01 → Intranet (10.10.30.20) | 180 | 180 | 0 | 0 | 0 | 18 | 0 s (not affected) | 0 s | 1 | 1 | not affected |
| 2 | F1 | PROD-EMP-01 → Intranet (10.10.30.20) | 180 | 152 | 16 | 0 | 0 | 39 | not recovered during the failure | recovered after `no shutdown` (exact time N/A) | 2 | unreachable | cut during the whole failure |
| 2 | F2 | LOG-EMP-01 → Intranet (10.10.30.20) | 180 | 180 | 0 | 0 | 0 | 15 | 0 s (not affected) | 0 s | 2 | 2 | not affected |
| 2 | F3 | PROD-EMP-02 → SRV-PUBLIC (198.51.100.10) | 180 | 141 | 22 | 0 | 2 | 21 | not recovered during the failure | recovered after `no shutdown` (exact time N/A) | 3 | unreachable | cut during the whole failure |
| 2 | F4 | LOG-EMP-02 → SRV-PUBLIC (198.51.100.10) | 180 | 180 | 0 | 1 | 2 | 40 | 0 s (not affected) | 0 s | 3 | 3 | not affected |
| 2 | F5 | LOG-01 → PROD-EMP-01 (10.20.10.102) | 180 | 116 | 36 | 0 | 1 | 15 | not recovered during the failure | recovered after `no shutdown` (exact time N/A) | 3 | unreachable | cut during the whole failure |
| 2 | F6 | HQ-EMP-01 → Intranet (10.10.30.20) | 180 | 180 | 0 | 0 | 0 | 5 | 0 s (not affected) | 0 s | 1 | 1 | not affected |
| 3 | F1 | PROD-EMP-01 → Intranet (10.10.30.20) | 180 | 157 | 13 | 0 | 0 | 6 | not recovered during the failure | recovered after `no shutdown` (exact time N/A) | 2 | unreachable | cut during the whole failure |
| 3 | F2 | LOG-EMP-01 → Intranet (10.10.30.20) | 180 | 180 | 0 | 0 | 0 | 15 | 0 s (not affected) | 0 s | 2 | 2 | not affected |
| 3 | F3 | PROD-EMP-02 → SRV-PUBLIC (198.51.100.10) | 180 | 131 | 27 | 0 | 2 | 17 | not recovered during the failure | recovered after `no shutdown` (exact time N/A) | 3 | unreachable | cut during the whole failure |
| 3 | F4 | LOG-EMP-02 → SRV-PUBLIC (198.51.100.10) | 180 | 180 | 0 | 1 | 2 | 25 | 0 s (not affected) | 0 s | 3 | 3 | not affected |
| 3 | F5 | LOG-01 → PROD-EMP-01 (10.20.10.102) | 180 | 121 | 33 | 0 | 0 | 10 | not recovered during the failure | recovered after `no shutdown` (exact time N/A) | 3 | unreachable | cut during the whole failure |
| 3 | F6 | HQ-EMP-01 → Intranet (10.10.30.20) | 180 | 180 | 0 | 0 | 0 | 15 | 0 s (not affected) | 0 s | 1 | 1 | not affected |

### EXP-03: HQ–LOG link failure (R-HQ G0/2)

| Rep. | Flow | Source → Destination | Sent | Received | Loss (%) | RTT min (ms) | RTT avg (ms) | RTT max (ms) | Recovery after failure | Recovery after restore | Hops before | Hops during failure | Observations |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | F1 | PROD-EMP-01 → Intranet (10.10.30.20) | 180 | 180 | 0 | 0 | 0 | 13 | 0 s (not affected) | 0 s | 2 | 2 | R-HQ G0/2 shut down T+30 s, restored T+120 s; not affected |
| 1 | F2 | LOG-EMP-01 → Intranet (10.10.30.20) | 180 | 141 | 22 | 0 | 0 | 13 | not recovered during the failure | recovered after `no shutdown` (exact time N/A) | 2 | unreachable | cut during the whole failure |
| 1 | F3 | PROD-EMP-02 → SRV-PUBLIC (198.51.100.10) | 180 | 180 | 0 | 1 | 2 | 27 | 0 s (not affected) | 0 s | 3 | 3 | not affected |
| 1 | F4 | LOG-EMP-02 → SRV-PUBLIC (198.51.100.10) | 180 | 153 | 15 | 0 | 2 | 24 | not recovered during the failure | recovered after `no shutdown` (exact time N/A) | 3 | unreachable | cut during the whole failure |
| 1 | F5 | LOG-01 → PROD-EMP-01 (10.20.10.102) | 180 | 153 | 15 | 0 | 0 | 19 | not recovered during the failure | recovered after `no shutdown` (exact time N/A) | 3 | unreachable | cut during the whole failure; fewer losses than in EXP-02 (asymmetry to explain) |
| 1 | F6 | HQ-EMP-01 → Intranet (10.10.30.20) | 180 | 180 | 0 | 0 | 0 | 18 | 0 s (not affected) | 0 s | 1 | 1 | not affected |
| 2 | F1 | PROD-EMP-01 → Intranet (10.10.30.20) | 180 | 180 | 0 | 0 | 0 | 14 | 0 s (not affected) | 0 s | 2 | 2 | not affected |
| 2 | F2 | LOG-EMP-01 → Intranet (10.10.30.20) | 180 | 146 | 19 | 0 | 0 | 13 | not recovered during the failure | recovered after `no shutdown` (exact time N/A) | 2 | unreachable | cut during the whole failure |
| 2 | F3 | PROD-EMP-02 → SRV-PUBLIC (198.51.100.10) | 180 | 180 | 0 | 1 | 1 | 27 | 0 s (not affected) | 0 s | 3 | 3 | not affected |
| 2 | F4 | LOG-EMP-02 → SRV-PUBLIC (198.51.100.10) | 180 | 149 | 17 | 0 | 2 | 26 | not recovered during the failure | recovered after `no shutdown` (exact time N/A) | 3 | unreachable | cut during the whole failure |
| 2 | F5 | LOG-01 → PROD-EMP-01 (10.20.10.102) | 180 | 149 | 17 | 0 | 0 | 16 | not recovered during the failure | recovered after `no shutdown` (exact time N/A) | 3 | unreachable | cut during the whole failure |
| 2 | F6 | HQ-EMP-01 → Intranet (10.10.30.20) | 180 | 180 | 0 | 0 | 0 | 13 | 0 s (not affected) | 0 s | 1 | 1 | not affected |
| 3 | F1 | PROD-EMP-01 → Intranet (10.10.30.20) | 180 | 180 | 0 | 0 | 0 | 25 | 0 s (not affected) | 0 s | 2 | 2 | not affected |
| 3 | F2 | LOG-EMP-01 → Intranet (10.10.30.20) | 180 | 150 | 17 | 0 | 0 | 14 | not recovered during the failure | recovered after `no shutdown` (exact time N/A) | 2 | unreachable | cut during the whole failure |
| 3 | F3 | PROD-EMP-02 → SRV-PUBLIC (198.51.100.10) | 180 | 180 | 0 | 1 | 1 | 21 | 0 s (not affected) | 0 s | 3 | 3 | not affected |
| 3 | F4 | LOG-EMP-02 → SRV-PUBLIC (198.51.100.10) | 180 | 154 | 14 | 0 | 1 | 16 | not recovered during the failure | recovered after `no shutdown` (exact time N/A) | 3 | unreachable | cut during the whole failure |
| 3 | F5 | LOG-01 → PROD-EMP-01 (10.20.10.102) | 180 | 149 | 17 | 0 | 0 | 14 | not recovered during the failure | recovered after `no shutdown` (exact time N/A) | 3 | unreachable | cut during the whole failure |
| 3 | F6 | HQ-EMP-01 → Intranet (10.10.30.20) | 180 | 180 | 0 | 0 | 0 | 20 | 0 s (not affected) | 0 s | 1 | 1 | not affected |

### EXP-04: Complete failure of router R-HQ

| Rep. | Flow | Source → Destination | Sent | Received | Loss (%) | RTT min (ms) | RTT avg (ms) | RTT max (ms) | Recovery after failure | Recovery after restore | Hops before | Hops during failure | Observations |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | F1 | PROD-EMP-01 → Intranet (10.10.30.20) | 180 | 124 | 31 | 0 | 0 | 22 | not recovered during the failure | recovered after R-HQ restarted (exact time N/A) | 2 | unreachable | R-HQ switched off T+30 s, switched on T+120 s; cut during the whole failure |
| 1 | F2 | LOG-EMP-01 → Intranet (10.10.30.20) | 180 | 135 | 25 | 0 | 0 | 17 | not recovered during the failure | recovered after R-HQ restarted (exact time N/A) | 2 | unreachable | cut during the whole failure |
| 1 | F3 | PROD-EMP-02 → SRV-PUBLIC (198.51.100.10) | 180 | 148 | 18 | 0 | 2 | 25 | not recovered during the failure | recovered after R-HQ restarted (exact time N/A) | 3 | unreachable | cut during the whole failure |
| 1 | F4 | LOG-EMP-02 → SRV-PUBLIC (198.51.100.10) | 180 | 151 | 16 | 0 | 2 | 18 | not recovered during the failure | recovered after R-HQ restarted (exact time N/A) | 3 | unreachable | cut during the whole failure |
| 1 | F5 | LOG-01 → PROD-EMP-01 (10.20.10.102) | 180 | 146 | 19 | 0 | 0 | 4 | not recovered during the failure | recovered after R-HQ restarted (exact time N/A) | 3 | unreachable | cut during the whole failure (goes through R-HQ in model A) |
| 1 | F6 | HQ-EMP-01 → Intranet (10.10.30.20) | 180 | 156 | 13 | 0 | 0 | 14 | not recovered during the failure | recovered after R-HQ restarted (exact time N/A) | 1 | unreachable | cut: HQ inter-VLAN routing also goes through R-HQ |
| 2 | F1 | PROD-EMP-01 → Intranet (10.10.30.20) | 180 | 130 | 28 | 0 | 0 | 26 | not recovered during the failure | recovered after R-HQ restarted (exact time N/A) | 2 | unreachable | cut during the whole failure |
| 2 | F2 | LOG-EMP-01 → Intranet (10.10.30.20) | 180 | 143 | 21 | 0 | 0 | 14 | not recovered during the failure | recovered after R-HQ restarted (exact time N/A) | 2 | unreachable | cut during the whole failure |
| 2 | F3 | PROD-EMP-02 → SRV-PUBLIC (198.51.100.10) | 180 | 137 | 24 | 0 | 1 | 14 | not recovered during the failure | recovered after R-HQ restarted (exact time N/A) | 3 | unreachable | cut during the whole failure |
| 2 | F4 | LOG-EMP-02 → SRV-PUBLIC (198.51.100.10) | 180 | 151 | 16 | 0 | 2 | 18 | not recovered during the failure | recovered after R-HQ restarted (exact time N/A) | 3 | unreachable | cut during the whole failure (same figures as rep. 1, to check) |
| 2 | F5 | LOG-01 → PROD-EMP-01 (10.20.10.102) | 180 | 135 | 25 | 0 | 0 | 15 | not recovered during the failure | recovered after R-HQ restarted (exact time N/A) | 3 | unreachable | cut during the whole failure |
| 2 | F6 | HQ-EMP-01 → Intranet (10.10.30.20) | 180 | 158 | 12 | 0 | 0 | 15 | not recovered during the failure | recovered after R-HQ restarted (exact time N/A) | 1 | unreachable | cut during the whole failure |
| 3 | F1 | PROD-EMP-01 → Intranet (10.10.30.20) | 180 | 134 | 26 | 0 | 1 | 95 | not recovered during the failure | recovered after R-HQ restarted (exact time N/A) | 2 | unreachable | cut during the whole failure |
| 3 | F2 | LOG-EMP-01 → Intranet (10.10.30.20) | 180 | 133 | 26 | 0 | 0 | 14 | not recovered during the failure | recovered after R-HQ restarted (exact time N/A) | 2 | unreachable | cut during the whole failure |
| 3 | F3 | PROD-EMP-02 → SRV-PUBLIC (198.51.100.10) | 180 | 147 | 18 | 0 | 2 | 26 | not recovered during the failure | recovered after R-HQ restarted (exact time N/A) | 3 | unreachable | cut during the whole failure |
| 3 | F4 | LOG-EMP-02 → SRV-PUBLIC (198.51.100.10) | 180 | 128 | 29 | 0 | 3 | 33 | not recovered during the failure | recovered after R-HQ restarted (exact time N/A) | 3 | unreachable | cut during the whole failure |
| 3 | F5 | LOG-01 → PROD-EMP-01 (10.20.10.102) | 180 | 155 | 14 | 0 | 0 | 16 | not recovered during the failure | recovered after R-HQ restarted (exact time N/A) | 3 | unreachable | cut during the whole failure |
| 3 | F6 | HQ-EMP-01 → Intranet (10.10.30.20) | 180 | 158 | 12 | 0 | 0 | 7 | not recovered during the failure | recovered after R-HQ restarted (exact time N/A) | 1 | unreachable | cut during the whole failure |

### EXP-05: HQ–ISP link failure (R-HQ S0/0/0)

| Rep. | Flow | Source → Destination | Sent | Received | Loss (%) | RTT min (ms) | RTT avg (ms) | RTT max (ms) | Recovery after failure | Recovery after restore | Hops before | Hops during failure | Observations |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | F1 | PROD-EMP-01 → Intranet (10.10.30.20) | 180 | 180 | 0 | 0 | 0 | 15 | 0 s (not affected) | 0 s | 2 | 2 | R-HQ S0/0/0 shut down T+30 s, restored T+120 s; not affected |
| 1 | F2 | LOG-EMP-01 → Intranet (10.10.30.20) | 180 | 180 | 0 | 0 | 0 | 16 | 0 s (not affected) | 0 s | 2 | 2 | not affected |
| 1 | F3 | PROD-EMP-02 → SRV-PUBLIC (198.51.100.10) | 180 | 133 | 26 | 0 | 4 | 199 | not recovered during the failure | recovered after `no shutdown` (exact time N/A) | 3 | unreachable | Internet lost during the whole failure |
| 1 | F4 | LOG-EMP-02 → SRV-PUBLIC (198.51.100.10) | 180 | 151 | 16 | 0 | 3 | 40 | not recovered during the failure | recovered after `no shutdown` (exact time N/A) | 3 | unreachable | Internet lost during the whole failure |
| 1 | F5 | LOG-01 → PROD-EMP-01 (10.20.10.102) | 180 | 180 | 0 | 0 | 0 | 7 | 0 s (not affected) | 0 s | 3 | 3 | not affected |
| 1 | F6 | HQ-EMP-01 → Intranet (10.10.30.20) | 180 | 180 | 0 | 0 | 0 | 16 | 0 s (not affected) | 0 s | 1 | 1 | not affected |
| 2 | F1 | PROD-EMP-01 → Intranet (10.10.30.20) | 180 | 180 | 0 | 0 | 0 | 24 | 0 s (not affected) | 0 s | 2 | 2 | not affected |
| 2 | F2 | LOG-EMP-01 → Intranet (10.10.30.20) | 180 | 180 | 0 | 0 | 0 | 16 | 0 s (not affected) | 0 s | 2 | 2 | not affected |
| 2 | F3 | PROD-EMP-02 → SRV-PUBLIC (198.51.100.10) | 180 | 134 | 26 | 0 | 2 | 32 | not recovered during the failure | recovered after `no shutdown` (exact time N/A) | 3 | unreachable | Internet lost during the whole failure |
| 2 | F4 | LOG-EMP-02 → SRV-PUBLIC (198.51.100.10) | 180 | 151 | 16 | 0 | 3 | 33 | not recovered during the failure | recovered after `no shutdown` (exact time N/A) | 3 | unreachable | Internet lost during the whole failure |
| 2 | F5 | LOG-01 → PROD-EMP-01 (10.20.10.102) | 180 | 180 | 0 | 0 | 0 | 11 | 0 s (not affected) | 0 s | 3 | 3 | not affected |
| 2 | F6 | HQ-EMP-01 → Intranet (10.10.30.20) | 180 | 180 | 0 | 0 | 0 | 16 | 0 s (not affected) | 0 s | 1 | 1 | not affected |
| 3 | F1 | PROD-EMP-01 → Intranet (10.10.30.20) | 180 | 180 | 0 | 0 | 0 | 8 | 0 s (not affected) | 0 s | 2 | 2 | not affected |
| 3 | F2 | LOG-EMP-01 → Intranet (10.10.30.20) | 180 | 180 | 0 | 0 | 1 | 215 | 0 s (not affected) | 0 s | 2 | 2 | not affected; one isolated spike at 215 ms |
| 3 | F3 | PROD-EMP-02 → SRV-PUBLIC (198.51.100.10) | 180 | 142 | 21 | 0 | 1 | 16 | not recovered during the failure | recovered after `no shutdown` (exact time N/A) | 3 | unreachable | Internet lost during the whole failure |
| 3 | F4 | LOG-EMP-02 → SRV-PUBLIC (198.51.100.10) | 180 | 141 | 22 | 0 | 3 | 31 | not recovered during the failure | recovered after `no shutdown` (exact time N/A) | 3 | unreachable | Internet lost during the whole failure |
| 3 | F5 | LOG-01 → PROD-EMP-01 (10.20.10.102) | 180 | 180 | 0 | 0 | 0 | 17 | 0 s (not affected) | 0 s | 3 | 3 | not affected |
| 3 | F6 | HQ-EMP-01 → Intranet (10.10.30.20) | 180 | 180 | 0 | 0 | 0 | 8 | 0 s (not affected) | 0 s | 1 | 1 | not affected |

### Summary (average of the 3 repetitions)

| Scenario | F1 loss (%) | F2 loss (%) | F3 loss (%) | F4 loss (%) | F5 loss (%) | F6 loss (%) | Flows cut during the failure |
|---|---|---|---|---|---|---|---|
| EXP-01 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | none |
| EXP-02 | 15.9 | 0.0 | 23.3 | 0.0 | 33.5 | 0.0 | F1, F3, F5 (whole failure) |
| EXP-03 | 0.0 | 19.1 | 0.0 | 15.6 | 16.5 | 0.0 | F2, F4, F5 (whole failure) |
| EXP-04 | 28.1 | 23.9 | 20.0 | 20.4 | 19.3 | 12.6 | all six (whole failure) |
| EXP-05 | 0.0 | 0.0 | 24.3 | 18.0 | 0.0 | 0.0 | F3, F4 (whole failure) |

**How to read the percentages.** In every run, a flow affected by a failure received **no reply at all** between the failure and the restore: it was cut for the whole 90 s. The loss percentage does not measure this duration directly. During a failure, each ping without a reply waits for a timeout or an error message before the next one is sent, so only 22 to 64 pings were sent during the 90 s, instead of about 90 in normal operation. The percentage therefore depends on how quickly each failed ping comes back, which changes from one flow to another (see section 10). The useful information is: affected or not, and cut for the whole failure or not.

## 9. Advantages, disadvantages and limits

### Advantages
- **Simplest possible configuration**: 4 static routes in total. Easy to read, to check and to explain.
- **No protocol overhead**: no hello messages, no SPF calculation, no CPU or bandwidth used by routing.
- **Fully predictable behaviour**: every path is written explicitly, and the paths never change.
- **No routing loop possible**: in EXP-04, the remote routers simply lose their default route. Model B, by contrast, creates a loop between R-PROD and R-LOG in the same scenario.
- **Fast return to normal**: as soon as the interface or the router comes back, the static route is installed again. There is no convergence time.

### Disadvantages
- **No fault tolerance at all**: the failure of one WAN link isolates a whole site (HQ, Internet and the other site) for the full length of the failure.
- **PROD ↔ LOG traffic depends on R-HQ**: it crosses 3 routers instead of 2, and it is lost as soon as either WAN link or R-HQ fails, even though both sites are still working.
- **Manual configuration**: every new site means new static routes on R-HQ, and nothing adapts on its own.

### Limits
- **Single point of failure at R-HQ**: DNS, intranet, NAT, the Internet exit, HQ inter-VLAN routing and all inter-site routing depend on it. EXP-04 cuts all six flows, including F6, which stays inside HQ.
- **Single Internet exit**: EXP-05 cuts Internet access for every site. This limit is shared by the four models.
- **Internal traffic leaks towards the ISP**. During EXP-02 and EXP-03, the route to the cut site disappears from R-HQ, and the traffic sent to it then matches the default route. R-HQ forwards it to R-ISP (and translates it with PAT if the NAT ACL matches the source) instead of dropping it. It does not reach its destination, but internal addresses are sent to an external network, which is a bad practice from a security point of view. A simple fix would be a summary route to Null0 on R-HQ (`ip route 10.0.0.0 255.0.0.0 Null0`): it is more specific than the default route and less specific than the /16 routes, so traffic to a site with no active route would be dropped locally.
- **Failure detection limited to the local interface**, as for any static route: here it does not matter, because there is no backup route to activate anyway.

## 10. Analysis and interpretation of the results

**EXP-01: normal operation.** All 6 flows have 0 % loss over the 3 repetitions. The average RTTs are very low: 0 to 1 ms for internal traffic, 3 to 7 ms for the Internet because of the serial link to the ISP. A few isolated spikes (up to 95 ms) appear in the third repetition; they are punctual Packet Tracer delays and do not change the averages. The TTLs confirm the paths: F6 crosses 1 router, F1 and F2 cross 2, and F3, F4 and F5 cross 3. F5 (PROD ↔ LOG) crosses one router more than in model B, because it has to go through R-HQ. In normal operation, this extra hop costs almost nothing (average RTT still around 0 ms).

**EXP-02 and EXP-03: failure of a WAN link to HQ.** Model A has no answer to this failure:
- the flows that use the cut link (F1, F3, F5 in EXP-02; F2, F4, F5 in EXP-03) are cut for the **whole** failure, in all repetitions; average loss is 16 to 34 %;
- the flows of the other site and of HQ are not affected at all (0 % loss), because their routes do not use the cut link;
- F5 is affected in both scenarios: PROD ↔ LOG traffic depends on both WAN links at the same time, which makes it the most fragile flow of model A;
- the routing tables show that the route to the cut site disappears from R-HQ with no replacement, while the remote router loses its default route;
- when the interface comes back (`no shutdown`), the static routes return immediately and the flows recover without any intervention.

The loss percentages are not the same for every affected flow, even though all of them are cut for the same 90 s. The clearest case is F5: about 60 pings are lost in EXP-02, against about 30 in EXP-03. In EXP-02, the packet reaches R-HQ, which no longer knows PROD and sends it towards the ISP through the default route; in EXP-03, the packet is stopped right away by R-LOG, which has no route left. The way the packet is lost changes the time each failed ping takes to come back, so the number of pings sent during the failure changes too. The error messages shown by the PCs during the failure were not recorded, so this explanation is a hypothesis; it would be worth checking in a later run.

**EXP-04: complete failure of R-HQ.** This is the worst case of the model:
- **all six flows** are cut for the whole failure (12.6 to 28.1 % average loss);
- F6 is cut even though it stays inside HQ, because HQ inter-VLAN routing goes through R-HQ (router-on-a-stick);
- F5 is cut too, unlike in model B, because PROD ↔ LOG traffic has no path that avoids R-HQ;
- the tables of R-PROD and R-LOG show "Gateway of last resort is not set": each site is isolated and only knows its own VLANs;
- the flows come back on their own once R-HQ has restarted and loaded its saved configuration. The restart adds a few seconds of outage after T + 120 s.

**EXP-05: failure of the Internet exit.** Only F3 and F4 are affected (24.3 % and 18.0 %), and they are cut for the whole failure. The internal flows F1, F2, F5 and F6 keep 0 % loss. The R-HQ table shows that the default route disappears with no replacement, while the internal routes stay in place. The result is the same as in model B: internal redundancy cannot help when there is only one Internet access.

**Model A overview.**

| Failure | Does model A protect? | Flows cut |
|---|---|---|
| HQ–PROD link | No | PROD → HQ, PROD → Internet, PROD ↔ LOG |
| HQ–LOG link | No | LOG → HQ, LOG → Internet, PROD ↔ LOG |
| R-HQ router | No | All flows, including local HQ traffic |
| Internet link | No | Internet access from all sites |

**Comparison with model B.**

| Scenario | Model A (this model) | Model B |
|---|---|---|
| EXP-01 | 0 % loss, F5 crosses 3 routers | 0 % loss, F5 crosses 2 routers (direct link) |
| EXP-02 | F1, F3, F5 cut for the whole failure | ≤ 1 packet lost per flow, immediate failover |
| EXP-03 | F2, F4, F5 cut for the whole failure | ≤ 1 packet lost per flow, immediate failover |
| EXP-04 | All 6 flows cut, no routing loop | 5 flows cut, F5 survives, routing loop between R-PROD and R-LOG |
| EXP-05 | F3, F4 cut | F3, F4 cut |
| Static routes to configure | 4 | 12 |

- **What redundancy adds (A → B)**: a WAN link failure goes from "the site is isolated for the whole failure" to "at most one packet lost". PROD ↔ LOG traffic also becomes independent of R-HQ. The price is three times more static routes, and a routing loop when R-HQ fails.
- **Loss percentages between models must be compared with care**: for flows cut during the whole failure, model B shows about 10 to 14 % and model A about 16 to 34 %. Both describe the same situation (no reply for 90 s); the difference comes from how fast each failed ping returns, not from a longer outage.
- **What dynamic routing would add (A → C)**: on this topology, without any alternative path, OSPF cannot do better than static routes: a cut link still isolates the site. Its advantages (automatic adaptation, detection of failures that do not put the interface down) only show when there is a second path, as in model D.
- **EXP-04 and EXP-05**: no model can protect against these failures without adding equipment (a second central router, a second ISP).

**Model A in short.** Model A works perfectly as long as nothing fails, with the lightest possible configuration. As a baseline, it shows clearly that each component of the star (each WAN link, R-HQ, the Internet link) is a single point of failure: every failure tested cuts at least one flow for its whole duration. This is what models B, C and D try to improve.

## 11. Files

- `modele-A.pkt`: Packet Tracer file of model A (shared base + OT fix + static routes)
- `raw_results_A.md`: all measured values for the 15 runs, the routing tables recorded during the failures, and the discarded EXP-02 runs
