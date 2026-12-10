# Raw results: model A (recorded in Packet Tracer, Realtime mode, `ping -n 180`)

F5 is measured in the LOG-01 → PROD-EMP-01 (10.20.10.102) direction, because PROD-EMP-01 already runs F1.
The TTL of the replies shows the number of routers crossed (128 − TTL).

| Exp | Rep | Flow | Sent | Received | Lost | Loss % | RTT min | RTT avg | RTT max | Reply TTL | Remarks |
|---|---|---|---|---|---|---|---|---|---|---|---|
| EXP-01 | 1 | F1 | 180 | 180 | 0 | 0 | 0 | 0 | 5 | 126 | |
| EXP-01 | 1 | F2 | 180 | 180 | 0 | 0 | 0 | 0 | 10 | 126 | |
| EXP-01 | 1 | F3 | 180 | 180 | 0 | 0 | 1 | 6 | 17 | 125 | |
| EXP-01 | 1 | F4 | 180 | 180 | 0 | 0 | 1 | 5 | 26 | 125 | |
| EXP-01 | 1 | F5 | 180 | 180 | 0 | 0 | 0 | 0 | 6 | 125 | via R-HQ (3 routers) |
| EXP-01 | 1 | F6 | 180 | 180 | 0 | 0 | 0 | 0 | 6 | 127 | |
| EXP-01 | 2 | F1 | 180 | 180 | 0 | 0 | 0 | 0 | 5 | 126 | |
| EXP-01 | 2 | F2 | 180 | 180 | 0 | 0 | 0 | 0 | 7 | 126 | |
| EXP-01 | 2 | F3 | 180 | 180 | 0 | 0 | 1 | 3 | 13 | 125 | |
| EXP-01 | 2 | F4 | 180 | 180 | 0 | 0 | 1 | 3 | 15 | 125 | |
| EXP-01 | 2 | F5 | 180 | 180 | 0 | 0 | 0 | 0 | 9 | 125 | |
| EXP-01 | 2 | F6 | 180 | 180 | 0 | 0 | 0 | 0 | 7 | 127 | |
| EXP-01 | 3 | F1 | 180 | 180 | 0 | 0 | 0 | 0 | 15 | 126 | |
| EXP-01 | 3 | F2 | 180 | 180 | 0 | 0 | 0 | 0 | 31 | 126 | |
| EXP-01 | 3 | F3 | 180 | 180 | 0 | 0 | 1 | 7 | 95 | 125 | |
| EXP-01 | 3 | F4 | 180 | 180 | 0 | 0 | 1 | 6 | 90 | 125 | |
| EXP-01 | 3 | F5 | 180 | 180 | 0 | 0 | 0 | 1 | 60 | 125 | |
| EXP-01 | 3 | F6 | 180 | 180 | 0 | 0 | 0 | 0 | 15 | 127 | |
| EXP-02 | 1 | F1 | 180 | 145 | 35 | 19 | 0 | 0 | 24 | 126 | cut during the whole failure |
| EXP-02 | 1 | F2 | 180 | 180 | 0 | 0 | 0 | 0 | 16 | 126 | not affected |
| EXP-02 | 1 | F3 | 180 | 142 | 38 | 21 | 0 | 3 | 25 | 125 | cut during the whole failure |
| EXP-02 | 1 | F4 | 180 | 180 | 0 | 0 | 1 | 2 | 21 | 125 | not affected |
| EXP-02 | 1 | F5 | 180 | 122 | 58 | 32 | 0 | 1 | 15 | 125 | cut during the whole failure |
| EXP-02 | 1 | F6 | 180 | 180 | 0 | 0 | 0 | 0 | 18 | 127 | not affected |
| EXP-02 | 2 | F1 | 180 | 152 | 28 | 16 | 0 | 0 | 39 | 126 | cut during the whole failure |
| EXP-02 | 2 | F2 | 180 | 180 | 0 | 0 | 0 | 0 | 15 | 126 | not affected |
| EXP-02 | 2 | F3 | 180 | 141 | 39 | 22 | 0 | 2 | 21 | 125 | cut during the whole failure |
| EXP-02 | 2 | F4 | 180 | 180 | 0 | 0 | 1 | 2 | 40 | 125 | not affected |
| EXP-02 | 2 | F5 | 180 | 116 | 64 | 36 | 0 | 1 | 15 | 125 | cut during the whole failure |
| EXP-02 | 2 | F6 | 180 | 180 | 0 | 0 | 0 | 0 | 5 | 127 | not affected |
| EXP-02 | 3 | F1 | 180 | 157 | 23 | 13 | 0 | 0 | 6 | 126 | cut during the whole failure |
| EXP-02 | 3 | F2 | 180 | 180 | 0 | 0 | 0 | 0 | 15 | 126 | not affected |
| EXP-02 | 3 | F3 | 180 | 131 | 49 | 27 | 0 | 2 | 17 | 125 | cut during the whole failure |
| EXP-02 | 3 | F4 | 180 | 180 | 0 | 0 | 1 | 2 | 25 | 125 | not affected |
| EXP-02 | 3 | F5 | 180 | 121 | 59 | 33 | 0 | 0 | 10 | 125 | cut during the whole failure |
| EXP-02 | 3 | F6 | 180 | 180 | 0 | 0 | 0 | 0 | 15 | 127 | not affected |
| EXP-03 | 1 | F1 | 180 | 180 | 0 | 0 | 0 | 0 | 13 | 126 | R-HQ G0/2 shut down T+30 s, restored T+120 s; not affected |
| EXP-03 | 1 | F2 | 180 | 141 | 39 | 22 | 0 | 0 | 13 | 126 | cut during the whole failure |
| EXP-03 | 1 | F3 | 180 | 180 | 0 | 0 | 1 | 2 | 27 | 125 | not affected |
| EXP-03 | 1 | F4 | 180 | 153 | 27 | 15 | 0 | 2 | 24 | 125 | cut during the whole failure |
| EXP-03 | 1 | F5 | 180 | 153 | 27 | 15 | 0 | 0 | 19 | 125 | cut during the whole failure; fewer losses than in EXP-02 (asymmetry to explain) |
| EXP-03 | 1 | F6 | 180 | 180 | 0 | 0 | 0 | 0 | 18 | 127 | not affected |
| EXP-03 | 2 | F1 | 180 | 180 | 0 | 0 | 0 | 0 | 14 | 126 | not affected |
| EXP-03 | 2 | F2 | 180 | 146 | 34 | 19 | 0 | 0 | 13 | 126 | cut during the whole failure |
| EXP-03 | 2 | F3 | 180 | 180 | 0 | 0 | 1 | 1 | 27 | 125 | not affected |
| EXP-03 | 2 | F4 | 180 | 149 | 31 | 17 | 0 | 2 | 26 | 125 | cut during the whole failure |
| EXP-03 | 2 | F5 | 180 | 149 | 31 | 17 | 0 | 0 | 16 | 125 | cut during the whole failure |
| EXP-03 | 2 | F6 | 180 | 180 | 0 | 0 | 0 | 0 | 13 | 127 | not affected |
| EXP-03 | 3 | F1 | 180 | 180 | 0 | 0 | 0 | 0 | 25 | 126 | not affected |
| EXP-03 | 3 | F2 | 180 | 150 | 30 | 17 | 0 | 0 | 14 | 126 | cut during the whole failure |
| EXP-03 | 3 | F3 | 180 | 180 | 0 | 0 | 1 | 1 | 21 | 125 | not affected |
| EXP-03 | 3 | F4 | 180 | 154 | 26 | 14 | 0 | 1 | 16 | 125 | cut during the whole failure |
| EXP-03 | 3 | F5 | 180 | 149 | 31 | 17 | 0 | 0 | 14 | 125 | cut during the whole failure |
| EXP-03 | 3 | F6 | 180 | 180 | 0 | 0 | 0 | 0 | 20 | 127 | not affected |
| EXP-04 | 1 | F1 | 180 | 124 | 56 | 31 | 0 | 0 | 22 | 126 | R-HQ switched off T+30 s, switched on T+120 s; cut during the whole failure |
| EXP-04 | 1 | F2 | 180 | 135 | 45 | 25 | 0 | 0 | 17 | 126 | cut during the whole failure |
| EXP-04 | 1 | F3 | 180 | 148 | 32 | 18 | 0 | 2 | 25 | 125 | cut during the whole failure |
| EXP-04 | 1 | F4 | 180 | 151 | 29 | 16 | 0 | 2 | 18 | 125 | cut during the whole failure |
| EXP-04 | 1 | F5 | 180 | 146 | 34 | 19 | 0 | 0 | 4 | 125 | cut during the whole failure (goes through R-HQ in model A) |
| EXP-04 | 1 | F6 | 180 | 156 | 24 | 13 | 0 | 0 | 14 | 127 | cut: HQ inter-VLAN routing also goes through R-HQ |
| EXP-04 | 2 | F1 | 180 | 130 | 50 | 28 | 0 | 0 | 26 | 126 | cut during the whole failure |
| EXP-04 | 2 | F2 | 180 | 143 | 37 | 21 | 0 | 0 | 14 | 126 | cut during the whole failure |
| EXP-04 | 2 | F3 | 180 | 137 | 43 | 24 | 0 | 1 | 14 | 125 | cut during the whole failure |
| EXP-04 | 2 | F4 | 180 | 151 | 29 | 16 | 0 | 2 | 18 | 125 | cut during the whole failure (same figures as rep. 1, to check) |
| EXP-04 | 2 | F5 | 180 | 135 | 45 | 25 | 0 | 0 | 15 | 125 | cut during the whole failure |
| EXP-04 | 2 | F6 | 180 | 158 | 22 | 12 | 0 | 0 | 15 | 127 | cut during the whole failure |
| EXP-04 | 3 | F1 | 180 | 134 | 46 | 26 | 0 | 1 | 95 | 126 | cut during the whole failure |
| EXP-04 | 3 | F2 | 180 | 133 | 47 | 26 | 0 | 0 | 14 | 126 | cut during the whole failure |
| EXP-04 | 3 | F3 | 180 | 147 | 33 | 18 | 0 | 2 | 26 | 125 | cut during the whole failure |
| EXP-04 | 3 | F4 | 180 | 128 | 52 | 29 | 0 | 3 | 33 | 125 | cut during the whole failure |
| EXP-04 | 3 | F5 | 180 | 155 | 25 | 14 | 0 | 0 | 16 | 125 | cut during the whole failure |
| EXP-04 | 3 | F6 | 180 | 158 | 22 | 12 | 0 | 0 | 7 | 127 | cut during the whole failure |
| EXP-05 | 1 | F1 | 180 | 180 | 0 | 0 | 0 | 0 | 15 | 126 | R-HQ S0/0/0 shut down T+30 s, restored T+120 s; not affected |
| EXP-05 | 1 | F2 | 180 | 180 | 0 | 0 | 0 | 0 | 16 | 126 | not affected |
| EXP-05 | 1 | F3 | 180 | 133 | 47 | 26 | 0 | 4 | 199 | 125 | Internet lost during the whole failure |
| EXP-05 | 1 | F4 | 180 | 151 | 29 | 16 | 0 | 3 | 40 | 125 | Internet lost during the whole failure |
| EXP-05 | 1 | F5 | 180 | 180 | 0 | 0 | 0 | 0 | 7 | 125 | not affected |
| EXP-05 | 1 | F6 | 180 | 180 | 0 | 0 | 0 | 0 | 16 | 127 | not affected |
| EXP-05 | 2 | F1 | 180 | 180 | 0 | 0 | 0 | 0 | 24 | 126 | not affected |
| EXP-05 | 2 | F2 | 180 | 180 | 0 | 0 | 0 | 0 | 16 | 126 | not affected |
| EXP-05 | 2 | F3 | 180 | 134 | 46 | 26 | 0 | 2 | 32 | 125 | Internet lost during the whole failure |
| EXP-05 | 2 | F4 | 180 | 151 | 29 | 16 | 0 | 3 | 33 | 125 | Internet lost during the whole failure |
| EXP-05 | 2 | F5 | 180 | 180 | 0 | 0 | 0 | 0 | 11 | 125 | not affected |
| EXP-05 | 2 | F6 | 180 | 180 | 0 | 0 | 0 | 0 | 16 | 127 | not affected |
| EXP-05 | 3 | F1 | 180 | 180 | 0 | 0 | 0 | 0 | 8 | 126 | not affected |
| EXP-05 | 3 | F2 | 180 | 180 | 0 | 0 | 0 | 1 | 215 | 126 | not affected; one isolated spike at 215 ms |
| EXP-05 | 3 | F3 | 180 | 142 | 38 | 21 | 0 | 1 | 16 | 125 | Internet lost during the whole failure |
| EXP-05 | 3 | F4 | 180 | 141 | 39 | 22 | 0 | 3 | 31 | 125 | Internet lost during the whole failure |
| EXP-05 | 3 | F5 | 180 | 180 | 0 | 0 | 0 | 0 | 17 | 125 | not affected |
| EXP-05 | 3 | F6 | 180 | 180 | 0 | 0 | 0 | 0 | 8 | 127 | not affected |

## Recorded routing tables

### R-HQ during EXP-02 (G0/1 shutdown)
```
Gateway of last resort is 203.0.113.2 to network 0.0.0.0

     10.0.0.0/8 is variably subnetted, 9 subnets, 4 masks
C       10.10.10.0/24 is directly connected, GigabitEthernet0/0.10
L       10.10.10.1/32 is directly connected, GigabitEthernet0/0.10
C       10.10.20.0/24 is directly connected, GigabitEthernet0/0.20
L       10.10.20.1/32 is directly connected, GigabitEthernet0/0.20
C       10.10.30.0/24 is directly connected, GigabitEthernet0/0.30
L       10.10.30.1/32 is directly connected, GigabitEthernet0/0.30
S       10.30.0.0/16 [1/0] via 10.255.0.6
C       10.255.0.4/30 is directly connected, GigabitEthernet0/2
L       10.255.0.5/32 is directly connected, GigabitEthernet0/2
     203.0.113.0/24 is variably subnetted, 2 subnets, 2 masks
C       203.0.113.0/30 is directly connected, Serial0/0/0
L       203.0.113.1/32 is directly connected, Serial0/0/0
S*   0.0.0.0/0 [1/0] via 203.0.113.2
```
The static route to PROD (10.20.0.0/16) and the 10.255.0.0/30 network have disappeared. No backup route exists, so traffic to PROD now matches the default route and is sent towards the ISP.

### R-HQ during EXP-03 (G0/2 shutdown)
```
Gateway of last resort is 203.0.113.2 to network 0.0.0.0

     10.0.0.0/8 is variably subnetted, 9 subnets, 4 masks
C       10.10.10.0/24 is directly connected, GigabitEthernet0/0.10
L       10.10.10.1/32 is directly connected, GigabitEthernet0/0.10
C       10.10.20.0/24 is directly connected, GigabitEthernet0/0.20
L       10.10.20.1/32 is directly connected, GigabitEthernet0/0.20
C       10.10.30.0/24 is directly connected, GigabitEthernet0/0.30
L       10.10.30.1/32 is directly connected, GigabitEthernet0/0.30
S       10.20.0.0/16 [1/0] via 10.255.0.2
C       10.255.0.0/30 is directly connected, GigabitEthernet0/1
L       10.255.0.1/32 is directly connected, GigabitEthernet0/1
     203.0.113.0/24 is variably subnetted, 2 subnets, 2 masks
C       203.0.113.0/30 is directly connected, Serial0/0/0
L       203.0.113.1/32 is directly connected, Serial0/0/0
S*   0.0.0.0/0 [1/0] via 203.0.113.2
```
Mirror of EXP-02: the route to LOG (10.30.0.0/16) and the 10.255.0.4/30 network have disappeared, with no replacement.

### R-PROD during EXP-04 (R-HQ switched off)
```
Gateway of last resort is not set

     10.0.0.0/8 is variably subnetted, 4 subnets, 2 masks
C       10.20.10.0/24 is directly connected, GigabitEthernet0/0.10
L       10.20.10.1/32 is directly connected, GigabitEthernet0/0.10
C       10.20.40.0/24 is directly connected, GigabitEthernet0/0.40
L       10.20.40.1/32 is directly connected, GigabitEthernet0/0.40
```

### R-LOG during EXP-04 (R-HQ switched off)
```
Gateway of last resort is not set

     10.0.0.0/8 is variably subnetted, 4 subnets, 2 masks
C       10.30.10.0/24 is directly connected, GigabitEthernet0/0.10
L       10.30.10.1/32 is directly connected, GigabitEthernet0/0.10
C       10.30.50.0/24 is directly connected, GigabitEthernet0/0.50
L       10.30.50.1/32 is directly connected, GigabitEthernet0/0.50
```
With R-HQ off, the G0/1 link of both routers goes down, so the default route disappears ("Gateway of last resort is not set"). Each site only knows its own VLANs. Unlike model B, there is no routing loop, because there is no backup route to point at the other site.

### R-HQ during EXP-05 (S0/0/0 shutdown)
```
Gateway of last resort is not set

     10.0.0.0/8 is variably subnetted, 12 subnets, 4 masks
C       10.10.10.0/24 is directly connected, GigabitEthernet0/0.10
L       10.10.10.1/32 is directly connected, GigabitEthernet0/0.10
C       10.10.20.0/24 is directly connected, GigabitEthernet0/0.20
L       10.10.20.1/32 is directly connected, GigabitEthernet0/0.20
C       10.10.30.0/24 is directly connected, GigabitEthernet0/0.30
L       10.10.30.1/32 is directly connected, GigabitEthernet0/0.30
S       10.20.0.0/16 [1/0] via 10.255.0.2
S       10.30.0.0/16 [1/0] via 10.255.0.6
C       10.255.0.0/30 is directly connected, GigabitEthernet0/1
L       10.255.0.1/32 is directly connected, GigabitEthernet0/1
C       10.255.0.4/30 is directly connected, GigabitEthernet0/2
L       10.255.0.5/32 is directly connected, GigabitEthernet0/2
```
The default route to the Internet disappears and nothing replaces it (single Internet exit). The internal routes are unchanged.

## Appendix: discarded runs (EXP-02, first attempt)

These runs were discarded because the link was restored at T+80 s instead of T+120 s, so the failure lasted about 50 s instead of 90 s. They are kept here for transparency and are not used in the averages.

| Exp | Rep | Flow | Sent | Received | Lost | Loss % | RTT min | RTT avg | RTT max | Reply TTL | Remarks |
|---|---|---|---|---|---|---|---|---|---|---|---|
| EXP-02 | 1 | F1 | 180 | 160 | 20 | 12 | 0 | 0 | 10 | 126 | R-HQ G0/1 shut down ~T+30 s, restored ~T+120 s; cut during the whole failure |
| EXP-02 | 1 | F2 | 180 | 180 | 0 | 0 | 0 | 0 | 5 | 126 | not affected |
| EXP-02 | 1 | F3 | 180 | 159 | 21 | 12 | 0 | 4 | 12 | 125 | cut during the whole failure |
| EXP-02 | 1 | F4 | 180 | 180 | 0 | 0 | 1 | 4 | 15 | 125 | not affected |
| EXP-02 | 1 | F5 | 180 | 140 | 40 | 23 | 0 | 2 | 96 | 125 | cut during the whole failure; twice as many losses as F1 (to check: error message during the failure) |
| EXP-02 | 1 | F6 | 180 | 180 | 0 | 0 | 0 | 0 | 11 | 127 | not affected |
| EXP-02 | 2 | F1 | 180 | 158 | 22 | 12 | 0 | 0 | 14 | 126 | cut during the whole failure |
| EXP-02 | 2 | F2 | 180 | 180 | 0 | 0 | 0 | 0 | 15 | 126 | not affected |
| EXP-02 | 2 | F3 | 180 | 158 | 22 | 13 | 0 | 1 | 27 | 125 | cut during the whole failure |
| EXP-02 | 2 | F4 | 180 | 180 | 0 | 0 | 1 | 2 | 20 | 125 | not affected |
| EXP-02 | 2 | F5 | 180 | 149 | 31 | 18 | 0 | 0 | 24 | 125 | cut during the whole failure |
| EXP-02 | 2 | F6 | 180 | 180 | 0 | 0 | 0 | 0 | 14 | 127 | not affected |
| EXP-02 | 3 | F1 | 180 | 147 | 33 | 18 | 0 | 0 | 15 | 126 | cut during the whole failure |
| EXP-02 | 3 | F2 | 180 | 180 | 0 | 0 | 0 | 0 | 10 | 126 | not affected |
| EXP-02 | 3 | F3 | 180 | 143 | 37 | 21 | 0 | 1 | 21 | 125 | cut during the whole failure |
| EXP-02 | 3 | F4 | 180 | 180 | 0 | 0 | 1 | 1 | 23 | 125 | not affected |
| EXP-02 | 3 | F5 | 180 | 114 | 66 | 37 | 0 | 1 | 22 | 125 | cut during the whole failure |
| EXP-02 | 3 | F6 | 180 | 180 | 0 | 0 | 0 | 0 | 17 | 127 | not affected |
