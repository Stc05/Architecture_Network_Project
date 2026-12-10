# Raw results: model D (OSPF with redundancy)

Recorded in Cisco Packet Tracer, Realtime mode, using `ping -n 180 <destination>` (32-byte ICMP payload). Three repetitions per experiment, six flows per repetition. RTT values are in milliseconds, as displayed by Packet Tracer; 0 ms denotes simulator reporting granularity, not zero physical latency. Loss percentages are recalculated from exact counts. Reply TTL refers to the return path; assuming an initial TTL of 128, the number of routed hops is 128 − reply TTL.

## Experimental protocol

| Experiment | Fault injection | Restoration |
|---|---|---|
| EXP-01 | None | Not applicable |
| EXP-02 | R-HQ G0/1 shutdown | no shutdown |
| EXP-03 | R-HQ G0/2 shutdown | no shutdown |
| EXP-04 | R-HQ powered off | Power on |
| EXP-05 | R-HQ S0/0/0 shutdown | no shutdown |

Target times: fault at T+30 s, restoration at T+120 s. Start the six pings as close together as possible after OSPF stabilization. Actual event times were not consistently recorded. A run contains 180 requests per flow, not necessarily 180 seconds. No OSPF timer changes. The earlier Simulation-mode PDU trial is excluded.

| Flow | Source | Destination | Nominal reply TTL |
|---|---|---|---|
| F1 | PROD-EMP-01 | 10.10.30.20 | 126 |
| F2 | LOG-EMP-01 | 10.10.30.20 | 126 |
| F3 | PROD-EMP-02 | 198.51.100.10 | 125 |
| F4 | LOG-EMP-02 | 198.51.100.10 | 125 |
| F5 | LOG-01 | 10.20.10.102 | 126 |
| F6 | HQ-EMP-01 | 10.10.30.20 | 127 |

F5 is measured LOG → PROD, using the actual destination IP. The addressing plan identifies .102 as PROD-EMP-02; peer documentation may name the endpoint differently. F1–F6 correspond to F01–F06 in the working journal.

## Raw measurements

### EXP-01

| Exp | Rep | Flow | Sent | Received | Lost | Loss % | RTT min | RTT avg | RTT max | Reply TTL | Remarks |
|---|---|---|---|---|---|---|---|---|---|---|---|
| EXP-01 | 1 | F1 | 180 | 180 | 0 | 0.000 | 0 | 1 | 22 | 126 |  |
| EXP-01 | 1 | F2 | 180 | 180 | 0 | 0.000 | 0 | 1 | 13 | 126 |  |
| EXP-01 | 1 | F3 | 180 | 180 | 0 | 0.000 | 1 | 13 | 40 | 125 |  |
| EXP-01 | 1 | F4 | 180 | 180 | 0 | 0.000 | 1 | 13 | 39 | 125 |  |
| EXP-01 | 1 | F5 | 180 | 180 | 0 | 0.000 | 0 | 0 | 30 | 126 |  |
| EXP-01 | 1 | F6 | 180 | 180 | 0 | 0.000 | 0 | 0 | 19 | 127 |  |
| EXP-01 | 2 | F1 | 180 | 180 | 0 | 0.000 | 0 | 0 | 23 | 126 |  |
| EXP-01 | 2 | F2 | 180 | 180 | 0 | 0.000 | 0 | 0 | 18 | 126 |  |
| EXP-01 | 2 | F3 | 180 | 180 | 0 | 0.000 | 1 | 15 | 34 | 125 |  |
| EXP-01 | 2 | F4 | 180 | 180 | 0 | 0.000 | 1 | 13 | 40 | 125 | Maximum corrected from journal after screenshot recheck |
| EXP-01 | 2 | F5 | 180 | 180 | 0 | 0.000 | 0 | 0 | 22 | 126 |  |
| EXP-01 | 2 | F6 | 180 | 180 | 0 | 0.000 | 0 | 0 | 25 | 127 |  |
| EXP-01 | 3 | F1 | 180 | 180 | 0 | 0.000 | 0 | 0 | 20 | 126 |  |
| EXP-01 | 3 | F2 | 180 | 180 | 0 | 0.000 | 0 | 0 | 18 | 126 |  |
| EXP-01 | 3 | F3 | 180 | 180 | 0 | 0.000 | 1 | 13 | 35 | 125 |  |
| EXP-01 | 3 | F4 | 180 | 180 | 0 | 0.000 | 1 | 12 | 37 | 125 |  |
| EXP-01 | 3 | F5 | 180 | 180 | 0 | 0.000 | 0 | 0 | 13 | 126 |  |
| EXP-01 | 3 | F6 | 180 | 180 | 0 | 0.000 | 0 | 0 | 9 | 127 |  |

### EXP-02

| Exp | Rep | Flow | Sent | Received | Lost | Loss % | RTT min | RTT avg | RTT max | Reply TTL | Remarks |
|---|---|---|---|---|---|---|---|---|---|---|---|
| EXP-02 | 1 | F1 | 180 | 179 | 1 | 0.556 | 0 | 1 | 21 | 126 → 125 → 126 | One timeout at failover; original TTL restored |
| EXP-02 | 1 | F2 | 180 | 180 | 0 | 0.000 | 0 | 0 | 19 | 126 |  |
| EXP-02 | 1 | F3 | 180 | 179 | 1 | 0.556 | 1 | 14 | 44 | 125 → 124 → 125 | One timeout at failover; original TTL restored |
| EXP-02 | 1 | F4 | 180 | 180 | 0 | 0.000 | 1 | 15 | 38 | 125 |  |
| EXP-02 | 1 | F5 | 180 | 180 | 0 | 0.000 | 0 | 0 | 14 | 126 |  |
| EXP-02 | 1 | F6 | 180 | 180 | 0 | 0.000 | 0 | 0 | 11 | 127 |  |
| EXP-02 | 2 | F1 | 180 | 179 | 1 | 0.556 | 0 | 1 | 44 | 126 → 125 → 126 | One timeout at failover; original TTL restored |
| EXP-02 | 2 | F2 | 180 | 180 | 0 | 0.000 | 0 | 1 | 19 | 126 |  |
| EXP-02 | 2 | F3 | 180 | 179 | 1 | 0.556 | 1 | 13 | 36 | 125 → 124 → 125 | One timeout at failover; original TTL restored |
| EXP-02 | 2 | F4 | 180 | 180 | 0 | 0.000 | 1 | 15 | 41 | 125 |  |
| EXP-02 | 2 | F5 | 180 | 180 | 0 | 0.000 | 0 | 0 | 19 | 126 |  |
| EXP-02 | 2 | F6 | 180 | 180 | 0 | 0.000 | 0 | 0 | 14 | 127 |  |
| EXP-02 | 3 | F1 | 180 | 179 | 1 | 0.556 | 0 | 0 | 18 | 126 → 125 → 126 | One timeout at failover; original TTL restored |
| EXP-02 | 3 | F2 | 180 | 180 | 0 | 0.000 | 0 | 0 | 12 | 126 |  |
| EXP-02 | 3 | F3 | 180 | 179 | 1 | 0.556 | 1 | 13 | 38 | 125 → 124 → 125 | One timeout at failover; original TTL restored |
| EXP-02 | 3 | F4 | 180 | 180 | 0 | 0.000 | 1 | 14 | 38 | 125 |  |
| EXP-02 | 3 | F5 | 180 | 180 | 0 | 0.000 | 0 | 0 | 9 | 126 |  |
| EXP-02 | 3 | F6 | 180 | 180 | 0 | 0.000 | 0 | 1 | 22 | 127 |  |

### EXP-03

| Exp | Rep | Flow | Sent | Received | Lost | Loss % | RTT min | RTT avg | RTT max | Reply TTL | Remarks |
|---|---|---|---|---|---|---|---|---|---|---|---|
| EXP-03 | 1 | F1 | 180 | 180 | 0 | 0.000 | 0 | 0 | 16 | 126 |  |
| EXP-03 | 1 | F2 | 180 | 179 | 1 | 0.556 | 0 | 0 | 15 | 126 → 125 → 126 | One timeout at failover; original TTL restored |
| EXP-03 | 1 | F3 | 180 | 180 | 0 | 0.000 | 1 | 14 | 41 | 125 |  |
| EXP-03 | 1 | F4 | 180 | 179 | 1 | 0.556 | 1 | 12 | 39 | 125 → 124 → 125 | One timeout at failover; original TTL restored |
| EXP-03 | 1 | F5 | 180 | 180 | 0 | 0.000 | 0 | 0 | 20 | 126 |  |
| EXP-03 | 1 | F6 | 180 | 180 | 0 | 0.000 | 0 | 0 | 17 | 127 |  |
| EXP-03 | 2 | F1 | 180 | 180 | 0 | 0.000 | 0 | 0 | 13 | 126 |  |
| EXP-03 | 2 | F2 | 180 | 179 | 1 | 0.556 | 0 | 1 | 19 | 126 → 125 → 126 | One timeout at failover; original TTL restored |
| EXP-03 | 2 | F3 | 180 | 180 | 0 | 0.000 | 1 | 12 | 36 | 125 |  |
| EXP-03 | 2 | F4 | 180 | 179 | 1 | 0.556 | 1 | 14 | 44 | 125 → 124 → 125 | One timeout at failover; original TTL restored |
| EXP-03 | 2 | F5 | 180 | 180 | 0 | 0.000 | 0 | 1 | 29 | 126 |  |
| EXP-03 | 2 | F6 | 180 | 180 | 0 | 0.000 | 0 | 0 | 26 | 127 |  |
| EXP-03 | 3 | F1 | 180 | 180 | 0 | 0.000 | 0 | 0 | 24 | 126 |  |
| EXP-03 | 3 | F2 | 180 | 179 | 1 | 0.556 | 0 | 0 | 23 | 126 → 125 → 126 | One timeout at failover; original TTL restored |
| EXP-03 | 3 | F3 | 180 | 180 | 0 | 0.000 | 1 | 12 | 38 | 125 |  |
| EXP-03 | 3 | F4 | 180 | 179 | 1 | 0.556 | 1 | 14 | 35 | 125 → 124 → 125 | One timeout at failover; original TTL restored |
| EXP-03 | 3 | F5 | 180 | 180 | 0 | 0.000 | 0 | 0 | 13 | 126 |  |
| EXP-03 | 3 | F6 | 180 | 180 | 0 | 0.000 | 0 | 0 | 11 | 127 |  |

### EXP-04

| Exp | Rep | Flow | Sent | Received | Lost | Loss % | RTT min | RTT avg | RTT max | Reply TTL | Remarks |
|---|---|---|---|---|---|---|---|---|---|---|---|
| EXP-04 | 1 | F1 | 180 | 146 | 34 | 18.889 | 0 | 1 | 42 | 126 | Connectivity restored before end of ping run |
| EXP-04 | 1 | F2 | 180 | 155 | 25 | 13.889 | 0 | 0 | 18 | 126 | Connectivity restored before end of ping run |
| EXP-04 | 1 | F3 | 180 | 159 | 21 | 11.667 | 0 | 14 | 37 | 125 | Connectivity restored before end of ping run |
| EXP-04 | 1 | F4 | 180 | 143 | 37 | 20.556 | 0 | 15 | 53 | 125 | Connectivity restored before end of ping run |
| EXP-04 | 1 | F5 | 180 | 180 | 0 | 0.000 | 0 | 1 | 22 | 126 |  |
| EXP-04 | 1 | F6 | 180 | 163 | 17 | 9.444 | 0 | 0 | 19 | 127 | Connectivity restored before end of ping run |
| EXP-04 | 2 | F1 | 180 | 143 | 37 | 20.556 | 0 | 1 | 20 | 126 | Connectivity restored before end of ping run |
| EXP-04 | 2 | F2 | 180 | 153 | 27 | 15.000 | 0 | 1 | 20 | 126 | Connectivity restored before end of ping run |
| EXP-04 | 2 | F3 | 180 | 154 | 26 | 14.444 | 0 | 14 | 36 | 125 | Connectivity restored before end of ping run |
| EXP-04 | 2 | F4 | 180 | 142 | 38 | 21.111 | 0 | 14 | 35 | 125 | Connectivity restored before end of ping run |
| EXP-04 | 2 | F5 | 180 | 180 | 0 | 0.000 | 0 | 1 | 29 | 126 |  |
| EXP-04 | 2 | F6 | 180 | 163 | 17 | 9.444 | 0 | 1 | 31 | 127 | Connectivity restored before end of ping run |
| EXP-04 | 3 | F1 | 180 | 150 | 30 | 16.667 | 0 | 1 | 21 | 126 | Connectivity restored before end of ping run |
| EXP-04 | 3 | F2 | 180 | 151 | 29 | 16.111 | 0 | 0 | 21 | 126 | Connectivity restored before end of ping run |
| EXP-04 | 3 | F3 | 180 | 149 | 31 | 17.222 | 0 | 15 | 36 | 125 | Connectivity restored before end of ping run |
| EXP-04 | 3 | F4 | 180 | 148 | 32 | 17.778 | 0 | 16 | 74 | 125 | Connectivity restored before end of ping run |
| EXP-04 | 3 | F5 | 180 | 180 | 0 | 0.000 | 0 | 1 | 26 | 126 |  |
| EXP-04 | 3 | F6 | 180 | 163 | 17 | 9.444 | 0 | 1 | 21 | 127 | Connectivity restored before end of ping run |

### EXP-05

| Exp | Rep | Flow | Sent | Received | Lost | Loss % | RTT min | RTT avg | RTT max | Reply TTL | Remarks |
|---|---|---|---|---|---|---|---|---|---|---|---|
| EXP-05 | 1 | F1 | 180 | 180 | 0 | 0.000 | 0 | 0 | 22 | 126 | Provisional source attribution; identical destination and TTL |
| EXP-05 | 1 | F2 | 180 | 180 | 0 | 0.000 | 0 | 0 | 23 | 126 | Provisional source attribution; identical destination and TTL |
| EXP-05 | 1 | F3 | 180 | 157 | 23 | 12.778 | 0 | 14 | 40 | 125 | Connectivity restored before end of ping run |
| EXP-05 | 1 | F4 | 180 | 155 | 25 | 13.889 | 0 | 13 | 49 | 125 | Connectivity restored before end of ping run |
| EXP-05 | 1 | F5 | 180 | 180 | 0 | 0.000 | 0 | 0 | 22 | 126 |  |
| EXP-05 | 1 | F6 | 180 | 180 | 0 | 0.000 | 0 | 1 | 19 | 127 |  |
| EXP-05 | 2 | F1 | 180 | 180 | 0 | 0.000 | 0 | 0 | 13 | 126 |  |
| EXP-05 | 2 | F2 | 180 | 180 | 0 | 0.000 | 0 | 1 | 23 | 126 |  |
| EXP-05 | 2 | F3 | 180 | 155 | 25 | 13.889 | 0 | 12 | 40 | 125 | Connectivity restored before end of ping run |
| EXP-05 | 2 | F4 | 180 | 151 | 29 | 16.111 | 0 | 12 | 33 | 125 | Connectivity restored before end of ping run |
| EXP-05 | 2 | F5 | 180 | 180 | 0 | 0.000 | 0 | 0 | 17 | 126 |  |
| EXP-05 | 2 | F6 | 180 | 180 | 0 | 0.000 | 0 | 0 | 17 | 127 |  |
| EXP-05 | 3 | F1 | 180 | 180 | 0 | 0.000 | 0 | 1 | 19 | 126 |  |
| EXP-05 | 3 | F2 | 180 | 180 | 0 | 0.000 | 0 | 0 | 9 | 126 |  |
| EXP-05 | 3 | F3 | 180 | 164 | 16 | 8.889 | 0 | 12 | 36 | 125 | Connectivity restored before end of ping run |
| EXP-05 | 3 | F4 | 180 | 161 | 19 | 10.556 | 0 | 12 | 65 | 125 | Connectivity restored before end of ping run |
| EXP-05 | 3 | F5 | 180 | 180 | 0 | 0.000 | 0 | 0 | 18 | 126 |  |
| EXP-05 | 3 | F6 | 180 | 180 | 0 | 0.000 | 0 | 1 | 63 | 127 |  |

## ICMP sequences and failure types

Only affected flows are listed. Each sequence comprises 180 requests. Numbers are request counts, not seconds. Timeout and destination-host-unreachable messages both count as failed echo requests. Unaffected flows have 180 successful replies and constant nominal TTL.

| Exp | Rep | Flow | Observed sequence | Timeouts | Host unreachable |
|---|---|---|---|---:|---:|
| EXP-02 | 1 | F1 | TTL 126 × 23 → failure × 1 → TTL 125 × 99 → TTL 126 × 57 | 1 | 0 |
| EXP-02 | 1 | F3 | TTL 125 × 25 → failure × 1 → TTL 124 × 98 → TTL 125 × 56 | 1 | 0 |
| EXP-02 | 2 | F1 | TTL 126 × 22 → failure × 1 → TTL 125 × 87 → TTL 126 × 70 | 1 | 0 |
| EXP-02 | 2 | F3 | TTL 125 × 26 → failure × 1 → TTL 124 × 86 → TTL 125 × 67 | 1 | 0 |
| EXP-02 | 3 | F1 | TTL 126 × 27 → failure × 1 → TTL 125 × 93 → TTL 126 × 59 | 1 | 0 |
| EXP-02 | 3 | F3 | TTL 125 × 25 → failure × 1 → TTL 124 × 92 → TTL 125 × 62 | 1 | 0 |
| EXP-03 | 1 | F2 | TTL 126 × 27 → failure × 1 → TTL 125 × 122 → TTL 126 × 30 | 1 | 0 |
| EXP-03 | 1 | F4 | TTL 125 × 24 → failure × 1 → TTL 124 × 120 → TTL 125 × 35 | 1 | 0 |
| EXP-03 | 2 | F2 | TTL 126 × 33 → failure × 1 → TTL 125 × 115 → TTL 126 × 31 | 1 | 0 |
| EXP-03 | 2 | F4 | TTL 125 × 32 → failure × 1 → TTL 124 × 113 → TTL 125 × 34 | 1 | 0 |
| EXP-03 | 3 | F2 | TTL 126 × 25 → failure × 1 → TTL 125 × 96 → TTL 126 × 58 | 1 | 0 |
| EXP-03 | 3 | F4 | TTL 125 × 24 → failure × 1 → TTL 124 × 95 → TTL 125 × 60 | 1 | 0 |
| EXP-04 | 1 | F1 | TTL 126 × 21 → failure × 34 → TTL 126 × 125 | 17 | 17 |
| EXP-04 | 1 | F2 | TTL 126 × 24 → failure × 25 → TTL 126 × 131 | 19 | 6 |
| EXP-04 | 1 | F3 | TTL 125 × 25 → failure × 21 → TTL 125 × 134 | 19 | 2 |
| EXP-04 | 1 | F4 | TTL 125 × 23 → failure × 37 → TTL 125 × 120 | 16 | 21 |
| EXP-04 | 1 | F6 | TTL 127 × 22 → failure × 17 → TTL 127 × 141 | 17 | 0 |
| EXP-04 | 2 | F1 | TTL 126 × 23 → failure × 37 → TTL 126 × 120 | 17 | 20 |
| EXP-04 | 2 | F2 | TTL 126 × 26 → failure × 27 → TTL 126 × 127 | 19 | 8 |
| EXP-04 | 2 | F3 | TTL 125 × 27 → failure × 26 → TTL 125 × 127 | 19 | 7 |
| EXP-04 | 2 | F4 | TTL 125 × 25 → failure × 38 → TTL 125 × 117 | 16 | 22 |
| EXP-04 | 2 | F6 | TTL 127 × 24 → failure × 17 → TTL 127 × 139 | 17 | 0 |
| EXP-04 | 3 | F1 | TTL 126 × 21 → failure × 30 → TTL 126 × 129 | 18 | 12 |
| EXP-04 | 3 | F2 | TTL 126 × 24 → failure × 29 → TTL 126 × 127 | 18 | 11 |
| EXP-04 | 3 | F3 | TTL 125 × 27 → failure × 31 → TTL 125 × 122 | 17 | 14 |
| EXP-04 | 3 | F4 | TTL 125 × 23 → failure × 32 → TTL 125 × 125 | 17 | 15 |
| EXP-04 | 3 | F6 | TTL 127 × 22 → failure × 17 → TTL 127 × 141 | 17 | 0 |
| EXP-05 | 1 | F3 | TTL 125 × 26 → failure × 23 → TTL 125 × 131 | 9 | 14 |
| EXP-05 | 1 | F4 | TTL 125 × 24 → failure × 25 → TTL 125 × 131 | 9 | 16 |
| EXP-05 | 2 | F3 | TTL 125 × 29 → failure × 25 → TTL 125 × 126 | 9 | 16 |
| EXP-05 | 2 | F4 | TTL 125 × 27 → failure × 29 → TTL 125 × 124 | 8 | 21 |
| EXP-05 | 3 | F3 | TTL 125 × 26 → failure × 16 → TTL 125 × 138 | 12 | 4 |
| EXP-05 | 3 | F4 | TTL 125 × 24 → failure × 19 → TTL 125 × 137 | 12 | 7 |

## Aggregate results

| Experiment | Sent | Received | Lost | Loss % |
|---|---:|---:|---:|---:|
| EXP-01 | 3240 | 3240 | 0 | 0.000 |
| EXP-02 | 3240 | 3234 | 6 | 0.185 |
| EXP-03 | 3240 | 3234 | 6 | 0.185 |
| EXP-04 | 3240 | 2822 | 418 | 12.901 |
| EXP-05 | 3240 | 3103 | 137 | 4.228 |
| Total | 16200 | 15633 | 567 | 3.500 |

### Loss counts per flow (three repetitions, 540 requests per cell)

| Experiment | F1 | F2 | F3 | F4 | F5 | F6 |
|---|---:|---:|---:|---:|---:|---:|
| EXP-01 | 0 | 0 | 0 | 0 | 0 | 0 |
| EXP-02 | 3 | 0 | 3 | 0 | 0 | 0 |
| EXP-03 | 0 | 3 | 0 | 3 | 0 | 0 |
| EXP-04 | 101 | 81 | 78 | 107 | 0 | 51 |
| EXP-05 | 0 | 0 | 64 | 73 | 0 | 0 |

## Recorded routing tables and neighbor outputs

Selected original console output, before the first ping block in each file where available. Console blocks are not synchronized timestamps.

### EXP-02, repetition 2
Source: `Pasted markdown(10).md`.

```text
R-PROD#show ip ospf neighbor
Neighbor ID     Pri   State           Dead Time   Address         Interface
3.3.3.3           1   FULL/DR         00:00:36    10.255.0.10     GigabitEthernet0/2
R-PROD#show ip route
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
       i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
       * - candidate default, U - per-user static route, o - ODR
       P - periodic downloaded static route
Gateway of last resort is 10.255.0.10 to network 0.0.0.0
     10.0.0.0/8 is variably subnetted, 12 subnets, 3 masks
O       10.10.10.0/24 [110/3] via 10.255.0.10, 00:00:25, GigabitEthernet0/2
O       10.10.20.0/24 [110/3] via 10.255.0.10, 00:00:25, GigabitEthernet0/2
O       10.10.30.0/24 [110/3] via 10.255.0.10, 00:00:25, GigabitEthernet0/2
C       10.20.10.0/24 is directly connected, GigabitEthernet0/0.10
L       10.20.10.1/32 is directly connected, GigabitEthernet0/0.10
C       10.20.40.0/24 is directly connected, GigabitEthernet0/0.40
L       10.20.40.1/32 is directly connected, GigabitEthernet0/0.40
O       10.30.10.0/24 [110/2] via 10.255.0.10, 00:12:22, GigabitEthernet0/2
O       10.30.50.0/24 [110/2] via 10.255.0.10, 00:12:22, GigabitEthernet0/2
O       10.255.0.4/30 [110/2] via 10.255.0.10, 00:00:25, GigabitEthernet0/2
C       10.255.0.8/30 is directly connected, GigabitEthernet0/2
L       10.255.0.9/32 is directly connected, GigabitEthernet0/2
O*E2 0.0.0.0/0 [110/1] via 10.255.0.10, 00:00:25, GigabitEthernet0/2
R-PROD#
R-PROD#
R-PROD#
R-PROD#
%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/1, changed state to up
R-PROD#
R-HQ(config-if)#do show ip ospf neighbor
Neighbor ID     Pri   State           Dead Time   Address         Interface
3.3.3.3           1   FULL/DR         00:00:30    10.255.0.6      GigabitEthernet0/2
R-HQ(config-if)#do show ip ospf neighbor
Neighbor ID     Pri   State           Dead Time   Address         Interface
3.3.3.3           1   FULL/DR         00:00:36    10.255.0.6      GigabitEthernet0/2
R-HQ(config-if)#do show ip route
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
       i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
       * - candidate default, U - per-user static route, o - ODR
       P - periodic downloaded static route
Gateway of last resort is 203.0.113.2 to network 0.0.0.0
     10.0.0.0/8 is variably subnetted, 13 subnets, 3 masks
C       10.10.10.0/24 is directly connected, GigabitEthernet0/0.10
L       10.10.10.1/32 is directly connected, GigabitEthernet0/0.10
C       10.10.20.0/24 is directly connected, GigabitEthernet0/0.20
L       10.10.20.1/32 is directly connected, GigabitEthernet0/0.20
C       10.10.30.0/24 is directly connected, GigabitEthernet0/0.30
L       10.10.30.1/32 is directly connected, GigabitEthernet0/0.30
O       10.20.10.0/24 [110/3] via 10.255.0.6, 00:00:17, GigabitEthernet0/2
O       10.20.40.0/24 [110/3] via 10.255.0.6, 00:00:17, GigabitEthernet0/2
O       10.30.10.0/24 [110/2] via 10.255.0.6, 00:19:30, GigabitEthernet0/2
O       10.30.50.0/24 [110/2] via 10.255.0.6, 00:19:30, GigabitEthernet0/2
C       10.255.0.4/30 is directly connected, GigabitEthernet0/2
L       10.255.0.5/32 is directly connected, GigabitEthernet0/2
O       10.255.0.8/30 [110/2] via 10.255.0.6, 00:00:17, GigabitEthernet0/2
     203.0.113.0/24 is variably subnetted, 2 subnets, 2 masks
C       203.0.113.0/30 is directly connected, Serial0/0/0
L       203.0.113.1/32 is directly connected, Serial0/0/0
S*   0.0.0.0/0 [1/0] via 203.0.113.2
R-HQ(config-if)#
R-HQ(config-if)#
R-HQ(config-if)#
R-HQ(config-if)#
R-HQ(config-if)#
R-HQ(config-if)#
R-HQ(config-if)#
R-HQ(config-if)#
R-HQ(config-if)#no shutdown
R-HQ(config-if)#
%LINK-5-CHANGED: Interface GigabitEthernet0/1, changed state to up
%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/1, changed state to up
R-HQ(config-if)#
```

### EXP-03, repetition 1
Source: `Pasted markdown(20261209-204319).md`.

```text
R-LOG#show ip route
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
       i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
       * - candidate default, U - per-user static route, o - ODR
       P - periodic downloaded static route
Gateway of last resort is 10.255.0.9 to network 0.0.0.0
     10.0.0.0/8 is variably subnetted, 12 subnets, 3 masks
O       10.10.10.0/24 [110/3] via 10.255.0.9, 00:00:40, GigabitEthernet0/2
O       10.10.20.0/24 [110/3] via 10.255.0.9, 00:00:40, GigabitEthernet0/2
O       10.10.30.0/24 [110/3] via 10.255.0.9, 00:00:40, GigabitEthernet0/2
O       10.20.10.0/24 [110/2] via 10.255.0.9, 01:22:23, GigabitEthernet0/2
O       10.20.40.0/24 [110/2] via 10.255.0.9, 01:22:23, GigabitEthernet0/2
C       10.30.10.0/24 is directly connected, GigabitEthernet0/0.10
L       10.30.10.1/32 is directly connected, GigabitEthernet0/0.10
C       10.30.50.0/24 is directly connected, GigabitEthernet0/0.50
L       10.30.50.1/32 is directly connected, GigabitEthernet0/0.50
O       10.255.0.0/30 [110/2] via 10.255.0.9, 00:00:40, GigabitEthernet0/2
C       10.255.0.8/30 is directly connected, GigabitEthernet0/2
L       10.255.0.10/32 is directly connected, GigabitEthernet0/2
O*E2 0.0.0.0/0 [110/1] via 10.255.0.9, 00:00:40, GigabitEthernet0/2
R-LOG#
R-LOG#
R-LOG#
R-LOG#show ip ospf neighbor
Neighbor ID     Pri   State           Dead Time   Address         Interface
2.2.2.2           1   FULL/BDR        00:00:35    10.255.0.9      GigabitEthernet0/2
R-LOG#
%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/1, changed state to up
R-HQ(config-if)#do show ip route
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
       i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
       * - candidate default, U - per-user static route, o - ODR
       P - periodic downloaded static route
Gateway of last resort is 203.0.113.2 to network 0.0.0.0
     10.0.0.0/8 is variably subnetted, 13 subnets, 3 masks
C       10.10.10.0/24 is directly connected, GigabitEthernet0/0.10
L       10.10.10.1/32 is directly connected, GigabitEthernet0/0.10
C       10.10.20.0/24 is directly connected, GigabitEthernet0/0.20
L       10.10.20.1/32 is directly connected, GigabitEthernet0/0.20
C       10.10.30.0/24 is directly connected, GigabitEthernet0/0.30
L       10.10.30.1/32 is directly connected, GigabitEthernet0/0.30
O       10.20.10.0/24 [110/2] via 10.255.0.2, 00:09:55, GigabitEthernet0/1
O       10.20.40.0/24 [110/2] via 10.255.0.2, 00:09:55, GigabitEthernet0/1
O       10.30.10.0/24 [110/3] via 10.255.0.2, 00:00:11, GigabitEthernet0/1
O       10.30.50.0/24 [110/3] via 10.255.0.2, 00:00:11, GigabitEthernet0/1
C       10.255.0.0/30 is directly connected, GigabitEthernet0/1
L       10.255.0.1/32 is directly connected, GigabitEthernet0/1
O       10.255.0.8/30 [110/2] via 10.255.0.2, 00:00:11, GigabitEthernet0/1
     203.0.113.0/24 is variably subnetted, 2 subnets, 2 masks
C       203.0.113.0/30 is directly connected, Serial0/0/0
L       203.0.113.1/32 is directly connected, Serial0/0/0
S*   0.0.0.0/0 [1/0] via 203.0.113.2
R-HQ(config-if)#
R-HQ(config-if)#
R-HQ(config-if)#
R-HQ(config-if)#o show ip ospf neighbor
                ^
% Invalid input detected at '^' marker.
R-HQ(config-if)#do show ip ospf neighbor
Neighbor ID     Pri   State           Dead Time   Address         Interface
2.2.2.2           1   FULL/DR         00:00:32    10.255.0.2      GigabitEthernet0/1
R-HQ(config-if)#no shutdown
R-HQ(config-if)#
%LINK-5-CHANGED: Interface GigabitEthernet0/2, changed state to up
%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/2, changed state to up
```

### EXP-04, repetition 1
Source: `Pasted markdown(20261209-212232).md`.

```text
R-PROD#show ip route
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
       i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
       * - candidate default, U - per-user static route, o - ODR
       P - periodic downloaded static route
Gateway of last resort is not set
     10.0.0.0/8 is variably subnetted, 8 subnets, 3 masks
C       10.20.10.0/24 is directly connected, GigabitEthernet0/0.10
L       10.20.10.1/32 is directly connected, GigabitEthernet0/0.10
C       10.20.40.0/24 is directly connected, GigabitEthernet0/0.40
L       10.20.40.1/32 is directly connected, GigabitEthernet0/0.40
O       10.30.10.0/24 [110/2] via 10.255.0.10, 01:02:49, GigabitEthernet0/2
O       10.30.50.0/24 [110/2] via 10.255.0.10, 01:02:49, GigabitEthernet0/2
C       10.255.0.8/30 is directly connected, GigabitEthernet0/2
L       10.255.0.9/32 is directly connected, GigabitEthernet0/2
R-PROD#
R-PROD#
R-PROD#
R-PROD#
R-PROD#show ip ospf neighbor
Neighbor ID     Pri   State           Dead Time   Address         Interface
3.3.3.3           1   FULL/DR         00:00:36    10.255.0.10     GigabitEthernet0/2
R-LOG#show ip route
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
       i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
       * - candidate default, U - per-user static route, o - ODR
       P - periodic downloaded static route
Gateway of last resort is not set
     10.0.0.0/8 is variably subnetted, 8 subnets, 3 masks
O       10.20.10.0/24 [110/2] via 10.255.0.9, 01:54:28, GigabitEthernet0/2
O       10.20.40.0/24 [110/2] via 10.255.0.9, 01:54:28, GigabitEthernet0/2
C       10.30.10.0/24 is directly connected, GigabitEthernet0/0.10
L       10.30.10.1/32 is directly connected, GigabitEthernet0/0.10
C       10.30.50.0/24 is directly connected, GigabitEthernet0/0.50
L       10.30.50.1/32 is directly connected, GigabitEthernet0/0.50
C       10.255.0.8/30 is directly connected, GigabitEthernet0/2
L       10.255.0.10/32 is directly connected, GigabitEthernet0/2
R-LOG#show ip ospf neighbor
Neighbor ID     Pri   State           Dead Time   Address         Interface
2.2.2.2           1   FULL/BDR        00:00:38    10.255.0.9      GigabitEthernet0/2
LINEPROTO-5-UPDOWN: Line protocol on Interface Serial0/0/0, changed state to up
R-HQ>
R-HQ>
R-HQ>enable
R-HQ#show ip ospf neighbor
Neighbor ID     Pri   State           Dead Time   Address         Interface
2.2.2.2           1   2WAY/DROTHER    00:00:39    10.255.0.2      GigabitEthernet0/1
3.3.3.3           1   2WAY/DROTHER    00:00:39    10.255.0.6      GigabitEthernet0/2
R-HQ#show ip route
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
       i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
       * - candidate default, U - per-user static route, o - ODR
       P - periodic downloaded static route
Gateway of last resort is 203.0.113.2 to network 0.0.0.0
     10.0.0.0/8 is variably subnetted, 10 subnets, 3 masks
C       10.10.10.0/24 is directly connected, GigabitEthernet0/0.10
L       10.10.10.1/32 is directly connected, GigabitEthernet0/0.10
C       10.10.20.0/24 is directly connected, GigabitEthernet0/0.20
L       10.10.20.1/32 is directly connected, GigabitEthernet0/0.20
C       10.10.30.0/24 is directly connected, GigabitEthernet0/0.30
L       10.10.30.1/32 is directly connected, GigabitEthernet0/0.30
C       10.255.0.0/30 is directly connected, GigabitEthernet0/1
L       10.255.0.1/32 is directly connected, GigabitEthernet0/1
C       10.255.0.4/30 is directly connected, GigabitEthernet0/2
L       10.255.0.5/32 is directly connected, GigabitEthernet0/2
     203.0.113.0/24 is variably subnetted, 2 subnets, 2 masks
R-HQ#how ip interface brief
         ^
% Invalid input detected at '^' marker.
R-HQ#show ip ospf neighbor
Neighbor ID     Pri   State           Dead Time   Address         Interface
2.2.2.2           1   2WAY/DROTHER    00:00:35    10.255.0.2      GigabitEthernet0/1
3.3.3.3           1   2WAY/DROTHER    00:00:35    10.255.0.6      GigabitEthernet0/2
R-HQ#show ip route
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
       i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
       * - candidate default, U - per-user static route, o - ODR
       P - periodic downloaded static route
Gateway of last resort is 203.0.113.2 to network 0.0.0.0
     10.0.0.0/8 is variably subnetted, 10 subnets, 3 masks
C       10.10.10.0/24 is directly connected, GigabitEthernet0/0.10
L       10.10.10.1/32 is directly connected, GigabitEthernet0/0.10
C       10.10.20.0/24 is directly connected, GigabitEthernet0/0.20
L       10.10.20.1/32 is directly connected, GigabitEthernet0/0.20
C       10.10.30.0/24 is directly connected, GigabitEthernet0/0.30
L       10.10.30.1/32 is directly connected, GigabitEthernet0/0.30
C       10.255.0.0/30 is directly connected, GigabitEthernet0/1
L       10.255.0.1/32 is directly connected, GigabitEthernet0/1
C       10.255.0.4/30 is directly connected, GigabitEthernet0/2
L       10.255.0.5/32 is directly connected, GigabitEthernet0/2
     203.0.113.0/24 is variably subnetted, 2 subnets, 2 masks
C       203.0.113.0/30 is directly connected, Serial0/0/0
L       203.0.113.1/32 is directly connected, Serial0/0/0
S*   0.0.0.0/0 [1/0] via 203.0.113.2
R-HQ#
R-HQ#
R-HQ#show ip interface brief
Interface              IP-Address      OK? Method Status                Protocol 
GigabitEthernet0/0     unassigned      YES NVRAM  up                    up 
GigabitEthernet0/0.10  10.10.10.1      YES NVRAM  up                    up 
GigabitEthernet0/0.20  10.10.20.1      YES NVRAM  up                    up 
GigabitEthernet0/0.30  10.10.30.1      YES NVRAM  up                    up 
GigabitEthernet0/1     10.255.0.1      YES NVRAM  up                    up 
GigabitEthernet0/2     10.255.0.5      YES NVRAM  up                    up 
Serial0/0/0            203.0.113.1     YES NVRAM  up                    up 
Serial0/0/1            unassigned      YES NVRAM  administratively down down 
Vlan1                  unassigned      YES NVRAM  administratively down down
```

### EXP-05, repetition 1
Source: `Pasted markdown(20261209-215120).md`.

```text
R-HQ(config-if)#shutdown
R-HQ(config-if)#
%LINK-5-CHANGED: Interface Serial0/0/0, changed state to administratively down
%LINEPROTO-5-UPDOWN: Line protocol on Interface Serial0/0/0, changed state to down
R-HQ(config-if)#do show ip route
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
       i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
       * - candidate default, U - per-user static route, o - ODR
       P - periodic downloaded static route
Gateway of last resort is not set
     10.0.0.0/8 is variably subnetted, 15 subnets, 3 masks
C       10.10.10.0/24 is directly connected, GigabitEthernet0/0.10
L       10.10.10.1/32 is directly connected, GigabitEthernet0/0.10
C       10.10.20.0/24 is directly connected, GigabitEthernet0/0.20
L       10.10.20.1/32 is directly connected, GigabitEthernet0/0.20
C       10.10.30.0/24 is directly connected, GigabitEthernet0/0.30
L       10.10.30.1/32 is directly connected, GigabitEthernet0/0.30
O       10.20.10.0/24 [110/2] via 10.255.0.2, 00:09:31, GigabitEthernet0/1
O       10.20.40.0/24 [110/2] via 10.255.0.2, 00:09:31, GigabitEthernet0/1
O       10.30.10.0/24 [110/2] via 10.255.0.6, 00:09:31, GigabitEthernet0/2
O       10.30.50.0/24 [110/2] via 10.255.0.6, 00:09:31, GigabitEthernet0/2
C       10.255.0.0/30 is directly connected, GigabitEthernet0/1
L       10.255.0.1/32 is directly connected, GigabitEthernet0/1
C       10.255.0.4/30 is directly connected, GigabitEthernet0/2
L       10.255.0.5/32 is directly connected, GigabitEthernet0/2
O       10.255.0.8/30 [110/2] via 10.255.0.2, 00:09:31, GigabitEthernet0/1
                      [110/2] via 10.255.0.6, 00:09:31, GigabitEthernet0/2
R-HQ(config-if)#
R-HQ(config-if)#do show ip ospf neighbor
Neighbor ID     Pri   State           Dead Time   Address         Interface
2.2.2.2           1   FULL/DR         00:00:31    10.255.0.2      GigabitEthernet0/1
3.3.3.3           1   FULL/DR         00:00:31    10.255.0.6      GigabitEthernet0/2
R-HQ(config-if)#do show ip interface brief
Interface              IP-Address      OK? Method Status                Protocol 
GigabitEthernet0/0     unassigned      YES NVRAM  up                    up 
GigabitEthernet0/0.10  10.10.10.1      YES NVRAM  up                    up 
GigabitEthernet0/0.20  10.10.20.1      YES NVRAM  up                    up 
GigabitEthernet0/0.30  10.10.30.1      YES NVRAM  up                    up 
GigabitEthernet0/1     10.255.0.1      YES NVRAM  up                    up 
GigabitEthernet0/2     10.255.0.5      YES NVRAM  up                    up 
Serial0/0/0            203.0.113.1     YES NVRAM  administratively down down 
Serial0/0/1            unassigned      YES NVRAM  administratively down down 
Vlan1                  unassigned      YES NVRAM  administratively down down
R-HQ(config-if)#no shutdown
R-HQ(config-if)#
%LINK-5-CHANGED: Interface Serial0/0/0, changed state to up
%LINEPROTO-5-UPDOWN: Line protocol on Interface Serial0/0/0, changed state to up
R-PROD>show ip route
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
       i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
       * - candidate default, U - per-user static route, o - ODR
       P - periodic downloaded static route
Gateway of last resort is not set
     10.0.0.0/8 is variably subnetted, 14 subnets, 3 masks
O       10.10.10.0/24 [110/2] via 10.255.0.1, 00:09:55, GigabitEthernet0/1
O       10.10.20.0/24 [110/2] via 10.255.0.1, 00:09:55, GigabitEthernet0/1
O       10.10.30.0/24 [110/2] via 10.255.0.1, 00:09:55, GigabitEthernet0/1
C       10.20.10.0/24 is directly connected, GigabitEthernet0/0.10
L       10.20.10.1/32 is directly connected, GigabitEthernet0/0.10
C       10.20.40.0/24 is directly connected, GigabitEthernet0/0.40
L       10.20.40.1/32 is directly connected, GigabitEthernet0/0.40
O       10.30.10.0/24 [110/2] via 10.255.0.10, 01:29:45, GigabitEthernet0/2
O       10.30.50.0/24 [110/2] via 10.255.0.10, 01:29:45, GigabitEthernet0/2
C       10.255.0.0/30 is directly connected, GigabitEthernet0/1
L       10.255.0.2/32 is directly connected, GigabitEthernet0/1
O       10.255.0.4/30 [110/2] via 10.255.0.10, 00:09:55, GigabitEthernet0/2
                      [110/2] via 10.255.0.1, 00:09:55, GigabitEthernet0/1
C       10.255.0.8/30 is directly connected, GigabitEthernet0/2
L       10.255.0.9/32 is directly connected, GigabitEthernet0/2
R-PROD>
R-PROD>
R-PROD>show ip ospf neighbor
Neighbor ID     Pri   State           Dead Time   Address         Interface
1.1.1.1           1   FULL/BDR        00:00:31    10.255.0.1      GigabitEthernet0/1
3.3.3.3           1   FULL/DR         00:00:30    10.255.0.10     GigabitEthernet0/2
R-LOG>show ip route
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
       i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
       * - candidate default, U - per-user static route, o - ODR
       P - periodic downloaded static route
Gateway of last resort is not set
     10.0.0.0/8 is variably subnetted, 14 subnets, 3 masks
O       10.10.10.0/24 [110/2] via 10.255.0.5, 00:10:02, GigabitEthernet0/1
O       10.10.20.0/24 [110/2] via 10.255.0.5, 00:10:02, GigabitEthernet0/1
O       10.10.30.0/24 [110/2] via 10.255.0.5, 00:10:02, GigabitEthernet0/1
O       10.20.10.0/24 [110/2] via 10.255.0.9, 02:21:24, GigabitEthernet0/2
O       10.20.40.0/24 [110/2] via 10.255.0.9, 02:21:24, GigabitEthernet0/2
C       10.30.10.0/24 is directly connected, GigabitEthernet0/0.10
L       10.30.10.1/32 is directly connected, GigabitEthernet0/0.10
C       10.30.50.0/24 is directly connected, GigabitEthernet0/0.50
L       10.30.50.1/32 is directly connected, GigabitEthernet0/0.50
O       10.255.0.0/30 [110/2] via 10.255.0.9, 00:10:02, GigabitEthernet0/2
                      [110/2] via 10.255.0.5, 00:10:02, GigabitEthernet0/1
C       10.255.0.4/30 is directly connected, GigabitEthernet0/1
L       10.255.0.6/32 is directly connected, GigabitEthernet0/1
C       10.255.0.8/30 is directly connected, GigabitEthernet0/2
L       10.255.0.10/32 is directly connected, GigabitEthernet0/2
R-LOG>
R-LOG>show ip ospf neighbor
Neighbor ID     Pri   State           Dead Time   Address         Interface
2.2.2.2           1   FULL/BDR        00:00:35    10.255.0.9      GigabitEthernet0/2
1.1.1.1           1   FULL/BDR        00:00:39    10.255.0.5      GigabitEthernet0/1
```

## Source register

| Experiment | Rep | Original evidence |
|---|---|---|
| EXP-01 | 1 | `image(20261208-223619).png` |
| EXP-01 | 2 | `image(20261208-224142).png` |
| EXP-01 | 3 | `image(20261208-224742).png` |
| EXP-02 | 1 | `Pasted markdown(9).md` |
| EXP-02 | 2 | `Pasted markdown(10).md` |
| EXP-02 | 3 | `Pasted markdown(20261209-203030).md` |
| EXP-03 | 1 | `Pasted markdown(20261209-204319).md` |
| EXP-03 | 2 | `Pasted markdown(20261209-204927).md` |
| EXP-03 | 3 | `Pasted markdown(20261209-210909).md` |
| EXP-04 | 1 | `Pasted markdown(20261209-212232).md` |
| EXP-04 | 2 | `Pasted markdown(20261209-213148).md` |
| EXP-04 | 3 | `Pasted markdown(20261209-214021).md` |
| EXP-05 | 1 | `Pasted markdown(20261209-215120).md` |
| EXP-05 | 2 | `Pasted markdown(20261209-215905).md` |
| EXP-05 | 3 | `Pasted markdown(20261209-220545).md` |

## Appendix: excluded attempts and limitations

- EXP-03 attempt `Pasted markdown(20261209-205615).md`: restoration command omitted; 2 failed requests, no return to nominal path observed. Excluded because the prescribed intervention was incomplete.
- EXP-03 attempt `Pasted markdown(20261209-210236).md`: initial routing was not stabilized; alternate TTL observed at startup; 4 failed requests. Excluded because initial conditions differed.
- EXP-01 measurements are screenshot transcriptions. R2 maximum RTT values rechecked against the screenshot: F1 23 ms, F3 34 ms, F4 40 ms (corrected from 60 ms), F6 25 ms.
- EXP-05 R1 F1/F2 assignment remains provisional (the two intranet blocks have the same destination and TTL). This does not affect packet-loss totals. Internet flow assignment is confirmed by unreachable-message source addresses.
- EXP-05 restoration is demonstrated by successful Internet replies and serial interface up messages; a post-convergence routing-table capture confirming reinstallation of O*E2 is not supplied.
- Exact convergence and downtime in seconds were not measured. ICMP timeout and error handling affect request cadence. Aggregate loss is not a production availability estimate.
- EXP-02–05: all 72 measurement rows checked against original console summaries and all 12,960 request outcomes counted. EXP-01: 18 screenshot-derived rows.
