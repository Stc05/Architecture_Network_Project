# Project 15 — Model C: OSPF without redundancy

Valentin Gempp — ESILV A4 CCC

## 1. Architecture overview

The enterprise network connects three sites, HQ, PROD and LOG. Model C uses dynamic routing with OSPF in a hub-and-spoke topology. HQ is the central router and the only Internet exit. There is no direct link between PROD and LOG and no backup WAN path.

```
            SRV-PUBLIC — R-ISP
                          |
              203.0.113.0/30 (serial)
                          |
                        R-HQ
                 G0/1 /      \ G0/2
       10.255.0.0/30 /        \ 10.255.0.4/30
                    /          \
                R-PROD         R-LOG
```

| Site | Router | VLANs and networks |
|---|---|---|
| HQ | R-HQ | 10 Employees: 10.10.10.0/24; 20 Admin: 10.10.20.0/24; 30 Servers: 10.10.30.0/24 |
| PROD | R-PROD | 10 Employees: 10.20.10.0/24; 40 OT: 10.20.40.0/24 |
| LOG | R-LOG | 10 Employees: 10.30.10.0/24; 50 Logistics: 10.30.50.0/24 |

| Link | HQ address | Remote address |
|---|---|---|
| HQ–PROD | G0/1 10.255.0.1/30 | PROD G0/1 10.255.0.2/30 |
| HQ–LOG | G0/2 10.255.0.5/30 | LOG G0/1 10.255.0.6/30 |
| HQ–ISP | S0/0/0 203.0.113.1/30 | ISP 203.0.113.2/30 |

The three sites retain local DHCP and centralized DNS (10.10.30.10). The intranet server is 10.10.30.20, and the simulated public server is 198.51.100.10. NAT/PAT takes place at HQ, and the existing VLAN segmentation and HQ ACLs are retained.

OSPF process 1 runs in area 0. Routers exchange link-state information and compute routes automatically. Unlike a redundant topology, this design cannot find another physical path when an inter-site link fails.

## 2. Changes made to the base file

- Configure OSPF on R-HQ, R-PROD and R-LOG, with unique router IDs.
- Advertise local VLANs and WAN subnets; make LAN interfaces passive.
- Configure the inter-router Ethernet interfaces as OSPF point-to-point links.
- Originate the Internet default route from HQ; use a fully specified static default route on S0/0/0.
- Correct the PROD OT ACL to permit internal traffic and DHCP while denying Internet access.
- Keep the original star topology, without adding a redundancy link.

## 3. Cisco commands used

The following blocks describe the final routing configuration, not a complete replacement for the shared base configuration. Remove any conflicting inter-site static routes if present.

### R-HQ

```cisco
enable
configure terminal
no ip route 0.0.0.0 0.0.0.0 203.0.113.2
ip route 0.0.0.0 0.0.0.0 Serial0/0/0 203.0.113.2
interface GigabitEthernet0/1
 ip ospf network point-to-point
exit
interface GigabitEthernet0/2
 ip ospf network point-to-point
exit
router ospf 1
 router-id 1.1.1.1
 passive-interface default
 no passive-interface GigabitEthernet0/1
 no passive-interface GigabitEthernet0/2
 network 10.10.10.0 0.0.0.255 area 0
 network 10.10.20.0 0.0.0.255 area 0
 network 10.10.30.0 0.0.0.255 area 0
 network 10.255.0.0 0.0.0.3 area 0
 network 10.255.0.4 0.0.0.3 area 0
 default-information originate
end
write memory
```

### R-PROD

```cisco
enable
configure terminal
ip access-list extended OT_RESTRICTION
 permit udp any eq 68 any eq 67
 permit ip 10.20.40.0 0.0.0.255 10.0.0.0 0.255.255.255
 deny ip 10.20.40.0 0.0.0.255 any
exit
interface GigabitEthernet0/0.40
 ip access-group OT_RESTRICTION in
exit
interface GigabitEthernet0/1
 ip ospf network point-to-point
exit
router ospf 1
 router-id 2.2.2.2
 passive-interface default
 no passive-interface GigabitEthernet0/1
 network 10.20.10.0 0.0.0.255 area 0
 network 10.20.40.0 0.0.0.255 area 0
 network 10.255.0.0 0.0.0.3 area 0
end
write memory
```

### R-LOG

```cisco
enable
configure terminal
interface GigabitEthernet0/1
 ip ospf network point-to-point
exit
router ospf 1
 router-id 3.3.3.3
 passive-interface default
 no passive-interface GigabitEthernet0/1
 network 10.30.10.0 0.0.0.255 area 0
 network 10.30.50.0 0.0.0.255 area 0
 network 10.255.0.4 0.0.0.3 area 0
end
write memory
```

### Route summary

| Router | Destination networks | Next hop | Type / metric |
|---|---|---|---|
| HQ | 10.20.10.0/24, 10.20.40.0/24 | 10.255.0.2 | O [110/2] |
| HQ | 10.30.10.0/24, 10.30.50.0/24 | 10.255.0.6 | O [110/2] |
| HQ | 0.0.0.0/0 | 203.0.113.2 | S* [1/0] |
| PROD | HQ VLANs | 10.255.0.1 | O [110/2] |
| PROD | LOG VLANs | 10.255.0.1 | O [110/3] |
| PROD | 0.0.0.0/0 | 10.255.0.1 | O*E2 [110/1] |
| LOG | HQ VLANs | 10.255.0.5 | O [110/2] |
| LOG | PROD VLANs | 10.255.0.5 | O [110/3] |
| LOG | 0.0.0.0/0 | 10.255.0.5 | O*E2 [110/1] |

### Verification commands

```cisco
show ip interface brief
show ip ospf neighbor
show ip route
show ip ospf database
show access-lists
show ip nat translations
```

The two HQ adjacencies were verified in FULL state. The default route was confirmed on both branches as O*E2. The PROD OT policy was checked with four successful intranet pings and four unsuccessful public-server pings. DNS names intranet.entreprise.test and www.public.test were also verified.

## 4. Justification of the technical choices

OSPF is suitable for a network that can grow beyond three sites. It automatically distributes subnet routes and reacts to topology changes, rather than requiring a manually entered static route for every remote network. Area 0 is sufficient for this small network. Passive interfaces advertise the VLANs without forming unnecessary neighbor relationships with end hosts.

Point-to-point network type matches the two-router WAN links and avoids DR/BDR election. During setup, the HQ–LOG adjacency reached FULL but routing was inconsistent with the broadcast network type. The point-to-point configuration resolved the observed problem. The fully specified HQ static default allowed the default route to be originated successfully. The default advertisement is conditional on the presence of the static default rather than forced with the always option.

The star topology was deliberately retained to evaluate dynamic routing without redundancy. The protocol can remove unavailable routes and relearn them after restoration, but it cannot create an alternative link.

## 5. Routing tables

### 5.1 Normal operation and final verification

The following HQ table was captured after the last experiment. Route ages are omitted for clarity.

```
Gateway of last resort is 203.0.113.2 to network 0.0.0.0
C  10.10.10.0/24 is directly connected, GigabitEthernet0/0.10
L  10.10.10.1/32 is directly connected, GigabitEthernet0/0.10
C  10.10.20.0/24 is directly connected, GigabitEthernet0/0.20
L  10.10.20.1/32 is directly connected, GigabitEthernet0/0.20
C  10.10.30.0/24 is directly connected, GigabitEthernet0/0.30
L  10.10.30.1/32 is directly connected, GigabitEthernet0/0.30
O  10.20.10.0/24 [110/2] via 10.255.0.2, GigabitEthernet0/1
O  10.20.40.0/24 [110/2] via 10.255.0.2, GigabitEthernet0/1
O  10.30.10.0/24 [110/2] via 10.255.0.6, GigabitEthernet0/2
O  10.30.50.0/24 [110/2] via 10.255.0.6, GigabitEthernet0/2
C  10.255.0.0/30 is directly connected, GigabitEthernet0/1
L  10.255.0.1/32 is directly connected, GigabitEthernet0/1
C  10.255.0.4/30 is directly connected, GigabitEthernet0/2
L  10.255.0.5/32 is directly connected, GigabitEthernet0/2
C  203.0.113.0/30 is directly connected, Serial0/0/0
L  203.0.113.1/32 is directly connected, Serial0/0/0
S* 0.0.0.0/0 [1/0] via 203.0.113.2
```

Both neighbors (2.2.2.2 and 3.3.3.3) were FULL, and all used interfaces were up/up. On PROD and LOG the internal VLAN routes use HQ as next hop; the public network is reached through the OSPF external default.

### 5.2 During the HQ–PROD link failure (EXP-02)

Expected routing behavior: the PROD adjacency is lost and the 10.20.10.0/24 and 10.20.40.0/24 routes disappear from HQ and LOG once the topology change is processed. PROD loses remote reachability and its OSPF default. HQ and LOG remain connected. Restoration re-establishes the adjacency and routes.

### 5.3 During the other failures

| Experiment | Expected routing change |
|---|---|
| EXP-03 | HQ and PROD lose the LOG VLAN routes. LOG loses remote routes and its default. HQ–PROD remains available. |
| EXP-04 | HQ is powered off; both branch adjacencies are lost. Each branch retains its locally connected networks but cannot reach the other sites or Internet. |
| EXP-05 | HQ loses its serial connected route and static default. The conditional external default should be withdrawn from the branches; internal OSPF routes remain. |

These are expected control-plane changes based on the configured topology. The recorded ping results confirm the corresponding reachability impact. Full during-failure routing tables were not retained.

## 6. Paths taken by the packets

### 6.1 Normal paths

| Flow | Source | Destination | Routers crossed | Reply TTL |
|---|---|---|---:|---:|
| F1 | PROD-EMP-01 (10.20.10.102) | Intranet (10.10.30.20) | 2 | 126 |
| F2 | LOG-EMP-01 (10.30.10.101) | Intranet (10.10.30.20) | 2 | 126 |
| F3 | PROD-EMP-02 (10.20.10.101) | Public server (198.51.100.10) | 3 | 125 |
| F4 | LOG-EMP-02 (10.30.10.102) | Public server (198.51.100.10) | 3 | 125 |
| F5 | PROD-EMP-01 (10.20.10.102) | LOG-EMP-01 (10.30.10.101) | 3 | 125 |
| F6 | HQ-EMP-01 (10.10.10.102) | Intranet (10.10.30.20) | 1 | 127 |

The reply TTL is consistent with an initial TTL of 128 and the number of routers crossed. F5 traceroute comprises R-PROD, R-HQ, R-LOG and the destination (four displayed hops, three routers). The final successful replies retain the normal TTL values; no alternative path is available in this topology.

### 6.2 Paths per flow and per scenario

The table describes the expected paths during the failure, after routing has settled. Before failure and after recovery the normal path applies.

| Flow | Normal | HQ–PROD down | HQ–LOG down | R-HQ off | HQ–ISP down |
|---|---|---|---|---|---|
| F1 | PROD → HQ | Unreachable | PROD → HQ | Unreachable | PROD → HQ |
| F2 | LOG → HQ | LOG → HQ | Unreachable | Unreachable | LOG → HQ |
| F3 | PROD → HQ → ISP | Unreachable | PROD → HQ → ISP | Unreachable | Unreachable |
| F4 | LOG → HQ → ISP | LOG → HQ → ISP | Unreachable | Unreachable | Unreachable |
| F5 | PROD → HQ → LOG | Unreachable | Unreachable | Unreachable | PROD → HQ → LOG |
| F6 | HQ | HQ | HQ | Unreachable | HQ |

## 7. Measurement method

Measurements were taken in Cisco Packet Tracer Realtime mode using `ping -n 180 <destination>` (32-byte ICMP payload). Each scenario was repeated three times for all six flows. For failure scenarios the target was interrupted approximately 30 seconds after launch and restored approximately 120 seconds after launch. Each ping ran until its 180 attempts ended. Flows were measured in two series to avoid overlapping commands on PROD-EMP-01: F1–F4 and F5–F6 for EXP-01/02; F1/F2/F4 and F3/F5/F6 for EXP-03/04/05. Timeouts change the effective probe rate, so 180 attempts are not equivalent to a fixed 180-second capture. Exact convergence and post-restoration times were not measured; recovery is recorded qualitatively. RTT statistics are those displayed by the simulator for replies, in milliseconds. Loss percentages here are calculated from packet counts, not the rounded console percentage.

The failure was introduced by shutdown/no shutdown on G0/1 (EXP-02), G0/2 (EXP-03) and S0/0/0 (EXP-05) of R-HQ. For EXP-04 the physical power switch of R-HQ was used. No failure was introduced in EXP-01. The results are comparable in terms of affected flows, but exact packet-loss percentages and recovery times should not be treated as fixed-interval timing measurements.

## 8. Results

### EXP-01 — Normal operation

| Exp | Rep | Flow | Sent | Received | Lost | Loss % | RTT min | RTT avg | RTT max | Reply TTL | Remarks |
|---|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| EXP-01 | 1 | F1 | 180 | 180 | 0 | 0.00 | 0 | 0 | 6 | 126 | No loss |
| EXP-01 | 1 | F2 | 180 | 180 | 0 | 0.00 | 0 | 0 | 47 | 126 | No loss |
| EXP-01 | 1 | F3 | 180 | 180 | 0 | 0.00 | 1 | 4 | 35 | 125 | No loss |
| EXP-01 | 1 | F4 | 180 | 180 | 0 | 0.00 | 1 | 3 | 35 | 125 | No loss |
| EXP-01 | 1 | F5 | 180 | 180 | 0 | 0.00 | 0 | 0 | 24 | 125 | No loss |
| EXP-01 | 1 | F6 | 180 | 180 | 0 | 0.00 | 0 | 0 | 19 | 127 | No loss |
| EXP-01 | 2 | F1 | 180 | 180 | 0 | 0.00 | 0 | 0 | 11 | 126 | No loss |
| EXP-01 | 2 | F2 | 180 | 180 | 0 | 0.00 | 0 | 0 | 20 | 126 | No loss |
| EXP-01 | 2 | F3 | 180 | 180 | 0 | 0.00 | 1 | 3 | 34 | 125 | No loss |
| EXP-01 | 2 | F4 | 180 | 180 | 0 | 0.00 | 1 | 3 | 30 | 125 | No loss |
| EXP-01 | 2 | F5 | 180 | 180 | 0 | 0.00 | 0 | 1 | 150 | 125 | No loss |
| EXP-01 | 2 | F6 | 180 | 180 | 0 | 0.00 | 0 | 0 | 16 | 127 | No loss |
| EXP-01 | 3 | F1 | 180 | 180 | 0 | 0.00 | 0 | 0 | 20 | 126 | No loss |
| EXP-01 | 3 | F2 | 180 | 180 | 0 | 0.00 | 0 | 0 | 27 | 126 | No loss |
| EXP-01 | 3 | F3 | 180 | 180 | 0 | 0.00 | 1 | 3 | 33 | 125 | No loss |
| EXP-01 | 3 | F4 | 180 | 180 | 0 | 0.00 | 1 | 3 | 35 | 125 | No loss |
| EXP-01 | 3 | F5 | 180 | 180 | 0 | 0.00 | 0 | 1 | 20 | 125 | No loss |
| EXP-01 | 3 | F6 | 180 | 180 | 0 | 0.00 | 0 | 0 | 25 | 127 | No loss |

Total loss: 0/3240 (0.00%).

### EXP-02 — HQ–PROD link failure

| Exp | Rep | Flow | Sent | Received | Lost | Loss % | RTT min | RTT avg | RTT max | Reply TTL | Remarks |
|---|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| EXP-02 | 1 | F1 | 180 | 152 | 28 | 15.56 | 0 | 0 | 27 | 126 | Loss; replies resumed |
| EXP-02 | 1 | F2 | 180 | 180 | 0 | 0.00 | 0 | 0 | 34 | 126 | No loss |
| EXP-02 | 1 | F3 | 180 | 156 | 24 | 13.33 | 0 | 12 | 113 | 125 | Loss; replies resumed |
| EXP-02 | 1 | F4 | 180 | 180 | 0 | 0.00 | 1 | 12 | 98 | 125 | No loss |
| EXP-02 | 1 | F5 | 180 | 162 | 18 | 10.00 | 0 | 1 | 35 | 125 | Loss; replies resumed |
| EXP-02 | 1 | F6 | 180 | 180 | 0 | 0.00 | 0 | 1 | 33 | 127 | No loss |
| EXP-02 | 2 | F1 | 180 | 162 | 18 | 10.00 | 0 | 1 | 58 | 126 | Loss; replies resumed |
| EXP-02 | 2 | F2 | 180 | 180 | 0 | 0.00 | 0 | 0 | 18 | 126 | No loss |
| EXP-02 | 2 | F3 | 180 | 164 | 16 | 8.89 | 1 | 11 | 41 | 125 | Loss; replies resumed |
| EXP-02 | 2 | F4 | 180 | 180 | 0 | 0.00 | 1 | 12 | 43 | 125 | No loss |
| EXP-02 | 2 | F5 | 180 | 149 | 31 | 17.22 | 0 | 0 | 11 | 125 | Loss; replies resumed |
| EXP-02 | 2 | F6 | 180 | 180 | 0 | 0.00 | 0 | 0 | 23 | 127 | No loss |
| EXP-02 | 3 | F1 | 180 | 150 | 30 | 16.67 | 0 | 1 | 52 | 126 | Loss; replies resumed |
| EXP-02 | 3 | F2 | 180 | 180 | 0 | 0.00 | 0 | 0 | 19 | 126 | No loss |
| EXP-02 | 3 | F3 | 180 | 157 | 23 | 12.78 | 0 | 6 | 36 | 125 | Loss; replies resumed |
| EXP-02 | 3 | F4 | 180 | 180 | 0 | 0.00 | 0 | 10 | 37 | 125 | No loss |
| EXP-02 | 3 | F5 | 180 | 153 | 27 | 15.00 | 0 | 0 | 22 | 125 | Loss; replies resumed |
| EXP-02 | 3 | F6 | 180 | 180 | 0 | 0.00 | 0 | 0 | 26 | 127 | No loss |

Total loss: 215/3240 (6.64%).

### EXP-03 — HQ–LOG link failure

| Exp | Rep | Flow | Sent | Received | Lost | Loss % | RTT min | RTT avg | RTT max | Reply TTL | Remarks |
|---|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| EXP-03 | 1 | F1 | 180 | 180 | 0 | 0.00 | 0 | 0 | 26 | 126 | No loss |
| EXP-03 | 1 | F2 | 180 | 163 | 17 | 9.44 | 0 | 0 | 19 | 126 | Loss; replies resumed |
| EXP-03 | 1 | F3 | 180 | 180 | 0 | 0.00 | 1 | 11 | 38 | 125 | No loss |
| EXP-03 | 1 | F4 | 180 | 163 | 17 | 9.44 | 1 | 6 | 75 | 125 | Loss; replies resumed |
| EXP-03 | 1 | F5 | 180 | 111 | 69 | 38.33 | 0 | 6 | 39 | 125 | Loss; replies resumed |
| EXP-03 | 1 | F6 | 180 | 180 | 0 | 0.00 | 0 | 0 | 17 | 127 | No loss |
| EXP-03 | 2 | F1 | 180 | 180 | 0 | 0.00 | 0 | 0 | 30 | 126 | No loss |
| EXP-03 | 2 | F2 | 180 | 154 | 26 | 14.44 | 0 | 0 | 10 | 126 | Loss; replies resumed |
| EXP-03 | 2 | F3 | 180 | 180 | 0 | 0.00 | 1 | 10 | 39 | 125 | No loss |
| EXP-03 | 2 | F4 | 180 | 146 | 34 | 18.89 | 0 | 4 | 36 | 125 | Loss; replies resumed |
| EXP-03 | 2 | F5 | 180 | 104 | 76 | 42.22 | 0 | 9 | 37 | 125 | Loss; replies resumed |
| EXP-03 | 2 | F6 | 180 | 180 | 0 | 0.00 | 0 | 0 | 34 | 127 | No loss |
| EXP-03 | 3 | F1 | 180 | 180 | 0 | 0.00 | 0 | 0 | 21 | 126 | No loss |
| EXP-03 | 3 | F2 | 180 | 153 | 27 | 15.00 | 0 | 0 | 14 | 126 | Loss; replies resumed |
| EXP-03 | 3 | F3 | 180 | 180 | 0 | 0.00 | 1 | 9 | 51 | 125 | No loss |
| EXP-03 | 3 | F4 | 180 | 160 | 20 | 11.11 | 0 | 12 | 45 | 125 | Loss; replies resumed |
| EXP-03 | 3 | F5 | 180 | 95 | 85 | 47.22 | 0 | 10 | 47 | 125 | Loss; replies resumed |
| EXP-03 | 3 | F6 | 180 | 180 | 0 | 0.00 | 0 | 0 | 17 | 127 | No loss |

Total loss: 371/3240 (11.45%).

### EXP-04 — Complete R-HQ failure

| Exp | Rep | Flow | Sent | Received | Lost | Loss % | RTT min | RTT avg | RTT max | Reply TTL | Remarks |
|---|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| EXP-04 | 1 | F1 | 180 | 127 | 53 | 29.44 | 0 | 1 | 23 | 126 | Loss; replies resumed |
| EXP-04 | 1 | F2 | 180 | 137 | 43 | 23.89 | 0 | 1 | 25 | 126 | Loss; replies resumed |
| EXP-04 | 1 | F3 | 180 | 140 | 40 | 22.22 | 0 | 11 | 39 | 125 | Loss; replies resumed |
| EXP-04 | 1 | F4 | 180 | 142 | 38 | 21.11 | 0 | 15 | 77 | 125 | Loss; replies resumed |
| EXP-04 | 1 | F5 | 180 | 119 | 61 | 33.89 | 0 | 0 | 34 | 125 | Loss; replies resumed |
| EXP-04 | 1 | F6 | 180 | 154 | 26 | 14.44 | 0 | 0 | 21 | 127 | Loss; replies resumed |
| EXP-04 | 2 | F1 | 180 | 123 | 57 | 31.67 | 0 | 1 | 30 | 126 | Loss; replies resumed |
| EXP-04 | 2 | F2 | 180 | 138 | 42 | 23.33 | 0 | 1 | 47 | 126 | Loss; replies resumed |
| EXP-04 | 2 | F3 | 180 | 125 | 55 | 30.56 | 0 | 9 | 59 | 125 | Loss; replies resumed |
| EXP-04 | 2 | F4 | 180 | 119 | 61 | 33.89 | 0 | 14 | 47 | 125 | Loss; replies resumed |
| EXP-04 | 2 | F5 | 180 | 122 | 58 | 32.22 | 0 | 0 | 22 | 125 | Loss; replies resumed |
| EXP-04 | 2 | F6 | 180 | 155 | 25 | 13.89 | 0 | 0 | 8 | 127 | Loss; replies resumed |
| EXP-04 | 3 | F1 | 180 | 112 | 68 | 37.78 | 0 | 0 | 19 | 126 | Loss; replies resumed |
| EXP-04 | 3 | F2 | 180 | 136 | 44 | 24.44 | 0 | 0 | 13 | 126 | Loss; replies resumed |
| EXP-04 | 3 | F3 | 180 | 141 | 39 | 21.67 | 0 | 5 | 41 | 125 | Loss; replies resumed |
| EXP-04 | 3 | F4 | 180 | 142 | 38 | 21.11 | 0 | 15 | 43 | 125 | Loss; replies resumed |
| EXP-04 | 3 | F5 | 180 | 136 | 44 | 24.44 | 0 | 0 | 26 | 125 | Loss; replies resumed |
| EXP-04 | 3 | F6 | 180 | 156 | 24 | 13.33 | 0 | 0 | 31 | 127 | Loss; replies resumed |

Total loss: 816/3240 (25.19%).

### EXP-05 — HQ–ISP link failure

| Exp | Rep | Flow | Sent | Received | Lost | Loss % | RTT min | RTT avg | RTT max | Reply TTL | Remarks |
|---|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| EXP-05 | 1 | F1 | 180 | 180 | 0 | 0.00 | 0 | 0 | 56 | 126 | No loss |
| EXP-05 | 1 | F2 | 180 | 180 | 0 | 0.00 | 0 | 0 | 40 | 126 | No loss |
| EXP-05 | 1 | F3 | 180 | 124 | 56 | 31.11 | 0 | 18 | 51 | 125 | Loss; replies resumed |
| EXP-05 | 1 | F4 | 180 | 125 | 55 | 30.56 | 0 | 18 | 85 | 125 | Loss; replies resumed |
| EXP-05 | 1 | F5 | 180 | 180 | 0 | 0.00 | 0 | 0 | 24 | 125 | No loss |
| EXP-05 | 1 | F6 | 180 | 180 | 0 | 0.00 | 0 | 1 | 33 | 127 | No loss |
| EXP-05 | 2 | F1 | 180 | 180 | 0 | 0.00 | 0 | 0 | 27 | 126 | No loss |
| EXP-05 | 2 | F2 | 180 | 180 | 0 | 0.00 | 0 | 0 | 27 | 126 | No loss |
| EXP-05 | 2 | F3 | 180 | 126 | 54 | 30.00 | 0 | 17 | 72 | 125 | Loss; replies resumed |
| EXP-05 | 2 | F4 | 180 | 122 | 58 | 32.22 | 0 | 15 | 88 | 125 | Loss; replies resumed |
| EXP-05 | 2 | F5 | 180 | 180 | 0 | 0.00 | 0 | 0 | 28 | 125 | No loss |
| EXP-05 | 2 | F6 | 180 | 180 | 0 | 0.00 | 0 | 1 | 31 | 127 | No loss |
| EXP-05 | 3 | F1 | 180 | 180 | 0 | 0.00 | 0 | 1 | 40 | 126 | No loss |
| EXP-05 | 3 | F2 | 180 | 180 | 0 | 0.00 | 0 | 0 | 25 | 126 | No loss |
| EXP-05 | 3 | F3 | 180 | 111 | 69 | 38.33 | 0 | 15 | 57 | 125 | Loss; replies resumed |
| EXP-05 | 3 | F4 | 180 | 129 | 51 | 28.33 | 0 | 16 | 65 | 125 | Loss; replies resumed |
| EXP-05 | 3 | F5 | 180 | 180 | 0 | 0.00 | 0 | 0 | 17 | 125 | No loss |
| EXP-05 | 3 | F6 | 180 | 180 | 0 | 0.00 | 0 | 0 | 68 | 127 | No loss |

Total loss: 343/3240 (10.59%).

### Summary (three repetitions)

| Scenario | Sent | Received | Lost | Loss % |
|---|---:|---:|---:|---:|
| EXP-01 – Normal operation | 3240 | 3240 | 0 | 0.00 |
| EXP-02 – HQ–PROD link failure | 3240 | 3025 | 215 | 6.64 |
| EXP-03 – HQ–LOG link failure | 3240 | 2869 | 371 | 11.45 |
| EXP-04 – Complete R-HQ failure | 3240 | 2424 | 816 | 25.19 |
| EXP-05 – HQ–ISP link failure | 3240 | 2897 | 343 | 10.59 |
| Total | 16200 | 14455 | 1745 | 10.77 |

| Flow | EXP-01 loss % | EXP-02 loss % | EXP-03 loss % | EXP-04 loss % | EXP-05 loss % |
|---|---:|---:|---:|---:|---:|
| F1 | 0.00 | 14.07 | 0.00 | 32.96 | 0.00 |
| F2 | 0.00 | 0.00 | 12.96 | 23.89 | 0.00 |
| F3 | 0.00 | 11.67 | 0.00 | 24.81 | 33.15 |
| F4 | 0.00 | 0.00 | 13.15 | 25.37 | 30.37 |
| F5 | 0.00 | 14.07 | 42.59 | 30.19 | 0.00 |
| F6 | 0.00 | 0.00 | 0.00 | 13.89 | 0.00 |

Average RTT, arithmetic mean of the three displayed run averages (ms):

| Flow | EXP-01 | EXP-02 | EXP-03 | EXP-04 | EXP-05 |
|---|---:|---:|---:|---:|---:|
| F1 | 0.00 | 0.67 | 0.00 | 0.67 | 0.33 |
| F2 | 0.00 | 0.00 | 0.00 | 0.67 | 0.00 |
| F3 | 3.33 | 9.67 | 10.00 | 8.33 | 16.67 |
| F4 | 3.00 | 11.33 | 7.33 | 14.67 | 16.33 |
| F5 | 0.67 | 0.33 | 8.33 | 0.00 | 0.00 |
| F6 | 0.00 | 0.33 | 0.00 | 0.00 | 0.67 |

## 9. Advantages, disadvantages and limits

### Advantages

- Automatic route learning and updates.
- Simple topology with few WAN interfaces and links.
- Clear separation between the internal routing domain and Internet access.
- Internal services remain reachable from unaffected sites during single-link failures.
- Routes are relearned automatically when connectivity is restored.

### Disadvantages

- No physical backup path for either branch.
- HQ is a single point of failure for inter-site traffic, inter-VLAN routing at HQ and Internet access.
- The Internet serial link is also a single point of failure for public access.
- OSPF adds configuration and control-plane complexity compared with simple static routing.
- Centralized DNS and intranet services depend on HQ reachability.

### Limits

The tests use simulated ICMP traffic and do not measure throughput or application availability under load. RTT values are simulator measurements and a displayed 0 ms represents limited measurement resolution. Exact restoration and convergence times are unavailable, and the probe interval is not fixed, so the loss fraction cannot be converted directly into downtime. No complete during-failure routing-table logs were retained.

## 10. Analysis and interpretation of the results

EXP-01 establishes the baseline: all 3,240 probes received replies, with low internal RTTs. In EXP-02, only F1, F3 and F5 lost packets because they depend on the HQ–PROD connection. LOG retains both intranet and Internet connectivity.

EXP-03 shows the corresponding isolation of LOG. F2, F4 and F5 experienced losses while F1, F3 and F6 had none. F5 had a higher measured loss fraction than the other affected flows. Differences in response timeouts and probe cadence can contribute to this result; it is not evidence that the physical link was down longer for F5 or that OSPF had a different convergence time for each flow.

EXP-04 affected all six monitored flows, including F6, which needs HQ to route between two local VLANs. This confirms the central router is a single point of failure. All flows resumed successful replies after power was restored. The different measured loss fractions do not imply different physical outage durations.

EXP-05 affected only F3 and F4, the flows towards the public server. The four internal flows had zero loss in every repetition, confirming that the internal routing domain continues to operate without the external connection.

In conclusion, Model C provides automatic routing and recovery after restoration, but no continuity of service for paths crossing a failed component. Adding a redundant branch link or duplicate central routing infrastructure would address different failure points; those changes belong to a separate architecture and were not applied here.
