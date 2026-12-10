# Raw results: Model C — OSPF without redundancy

Valentin Gempp — Project 15

Measurements were taken in Cisco Packet Tracer Realtime mode using `ping -n 180 <destination>` (32-byte ICMP payload). Each scenario was repeated three times for all six flows. For failure scenarios the target was interrupted approximately 30 seconds after launch and restored approximately 120 seconds after launch. Each ping ran until its 180 attempts ended. Flows were measured in two series to avoid overlapping commands on PROD-EMP-01: F1–F4 and F5–F6 for EXP-01/02; F1/F2/F4 and F3/F5/F6 for EXP-03/04/05. Timeouts change the effective probe rate, so 180 attempts are not equivalent to a fixed 180-second capture. Exact convergence and post-restoration times were not measured; recovery is recorded qualitatively. RTT statistics are those displayed by the simulator for replies, in milliseconds. Loss percentages here are calculated from packet counts, not the rounded console percentage.

| Flow | Source | Destination | Routers crossed | Reply TTL |
|---|---|---|---:|---:|
| F1 | PROD-EMP-01 (10.20.10.102) | Intranet (10.10.30.20) | 2 | 126 |
| F2 | LOG-EMP-01 (10.30.10.101) | Intranet (10.10.30.20) | 2 | 126 |
| F3 | PROD-EMP-02 (10.20.10.101) | Public server (198.51.100.10) | 3 | 125 |
| F4 | LOG-EMP-02 (10.30.10.102) | Public server (198.51.100.10) | 3 | 125 |
| F5 | PROD-EMP-01 (10.20.10.102) | LOG-EMP-01 (10.30.10.101) | 3 | 125 |
| F6 | HQ-EMP-01 (10.10.10.102) | Intranet (10.10.30.20) | 1 | 127 |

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

## Totals

| Scenario | Sent | Received | Lost | Loss % |
|---|---:|---:|---:|---:|
| EXP-01 – Normal operation | 3240 | 3240 | 0 | 0.00 |
| EXP-02 – HQ–PROD link failure | 3240 | 3025 | 215 | 6.64 |
| EXP-03 – HQ–LOG link failure | 3240 | 2869 | 371 | 11.45 |
| EXP-04 – Complete R-HQ failure | 3240 | 2424 | 816 | 25.19 |
| EXP-05 – HQ–ISP link failure | 3240 | 2897 | 343 | 10.59 |
| Total | 16200 | 14455 | 1745 | 10.77 |

## Recorded verification after restoration (EXP-05)

R-HQ routing table (route ages omitted):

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

R-HQ OSPF neighbors:

```
Neighbor ID   Pri   State     Address       Interface
2.2.2.2       0     FULL/-    10.255.0.2    GigabitEthernet0/1
3.3.3.3       0     FULL/-    10.255.0.6    GigabitEthernet0/2
```

All active HQ interfaces (G0/0, G0/0.10, G0/0.20, G0/0.30, G0/1, G0/2, S0/0/0) were up/up. The unused S0/0/1 and VLAN1 were administratively down. The same HQ routes and FULL adjacencies were observed after EXP-03. No full routing-table captures during outages are included; expected changes are discussed in the report.
