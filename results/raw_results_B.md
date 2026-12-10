# Raw results: model B (recorded in Packet Tracer, Realtime mode, `ping -n 180`)

F5 is measured in the LOG-01 → PROD-EMP-01 (10.20.10.102) direction, because PROD-EMP-01 already runs F1.
The TTL of the replies shows the number of routers crossed (128 − TTL).

| Exp | Rep | Flow | Sent | Received | Lost | Loss % | RTT min | RTT avg | RTT max | Reply TTL | Remarks |
|---|---|---|---|---|---|---|---|---|---|---|---|
| EXP-01 | 1 | F1 | 180 | 180 | 0 | 0 | 0 | 0 | 19 | 126 | |
| EXP-01 | 1 | F2 | 180 | 180 | 0 | 0 | 0 | 0 | 20 | 126 | |
| EXP-01 | 1 | F3 | 180 | 180 | 0 | 0 | 1 | 13 | 33 | 125 | |
| EXP-01 | 1 | F4 | 180 | 180 | 0 | 0 | 1 | 13 | 35 | 125 | |
| EXP-01 | 1 | F5 | 180 | 180 | 0 | 0 | 0 | 0 | 11 | 126 | |
| EXP-01 | 1 | F6 | 180 | 180 | 0 | 0 | 0 | 1 | 14 | 127 | |
| EXP-01 | 2 | F1 | 180 | 180 | 0 | 0 | 0 | 0 | 7 | 126 | |
| EXP-01 | 2 | F2 | 180 | 180 | 0 | 0 | 0 | 0 | 7 | 126 | |
| EXP-01 | 2 | F3 | 180 | 180 | 0 | 0 | 1 | 3 | 23 | 125 | |
| EXP-01 | 2 | F4 | 180 | 180 | 0 | 0 | 1 | 4 | 33 | 125 | |
| EXP-01 | 2 | F5 | 180 | 180 | 0 | 0 | 0 | 0 | 20 | 126 | |
| EXP-01 | 2 | F6 | 180 | 180 | 0 | 0 | 0 | 0 | 14 | 127 | |
| EXP-01 | 3 | F1 | 180 | 180 | 0 | 0 | 0 | 1 | 14 | 126 | |
| EXP-01 | 3 | F2 | 180 | 180 | 0 | 0 | 0 | 1 | 20 | 126 | |
| EXP-01 | 3 | F3 | 180 | 180 | 0 | 0 | 1 | 17 | 41 | 125 | |
| EXP-01 | 3 | F4 | 180 | 180 | 0 | 0 | 1 | 17 | 45 | 125 | |
| EXP-01 | 3 | F5 | 180 | 180 | 0 | 0 | 0 | 0 | 14 | 126 | |
| EXP-01 | 3 | F6 | 180 | 180 | 0 | 0 | 0 | 1 | 16 | 127 | |
| EXP-02 | 1 | F1 | 180 | 180 | 0 | 0 | 0 | 1 | 17 | 126 | G0/1 shut down at ~T+30 s, restored at ~T+120 s; no loss |
| EXP-02 | 1 | F2 | 180 | 180 | 0 | 0 | 0 | 1 | 17 | 126 | |
| EXP-02 | 1 | F3 | 180 | 180 | 0 | 0 | 0 | 16 | 58 | 125 | no loss |
| EXP-02 | 1 | F4 | 180 | 180 | 0 | 0 | 1 | 16 | 39 | 125 | |
| EXP-02 | 1 | F5 | 180 | 180 | 0 | 0 | 0 | 1 | 21 | 126 | |
| EXP-02 | 1 | F6 | 180 | 180 | 0 | 0 | 0 | 0 | 23 | 127 | |

## Recorded routing tables

### R-HQ during EXP-02 (G0/1 shutdown)
```
Gateway of last resort is 203.0.113.2 to network 0.0.0.0
     10.0.0.0/8 is variably subnetted, 10 subnets, 4 masks
C       10.10.10.0/24 is directly connected, GigabitEthernet0/0.10
L       10.10.10.1/32 is directly connected, GigabitEthernet0/0.10
C       10.10.20.0/24 is directly connected, GigabitEthernet0/0.20
L       10.10.20.1/32 is directly connected, GigabitEthernet0/0.20
C       10.10.30.0/24 is directly connected, GigabitEthernet0/0.30
L       10.10.30.1/32 is directly connected, GigabitEthernet0/0.30
S       10.20.0.0/16 [10/0] via 10.255.0.6
S       10.30.0.0/16 [1/0] via 10.255.0.6
C       10.255.0.4/30 is directly connected, GigabitEthernet0/2
L       10.255.0.5/32 is directly connected, GigabitEthernet0/2
     203.0.113.0/24 is variably subnetted, 2 subnets, 2 masks
```

## Results (continued)

| Exp | Rep | Flow | Sent | Received | Lost | Loss % | RTT min | RTT avg | RTT max | Reply TTL | Remarks |
|---|---|---|---|---|---|---|---|---|---|---|---|
| EXP-02 | 2 | F1 | 180 | 180 | 0 | 0 | 0 | 1 | 19 | 126 → 125 during the failure | TTL 125 observed during the failure (detour through R-LOG) |
| EXP-02 | 2 | F2 | 180 | 180 | 0 | 0 | 0 | 1 | 63 | 126 | |
| EXP-02 | 2 | F3 | 180 | 179 | 1 | 1 | 0 | 16 | 37 | 125 | 1 packet lost during the failover |
| EXP-02 | 2 | F4 | 180 | 180 | 0 | 0 | 1 | 15 | 53 | 125 | |
| EXP-02 | 2 | F5 | 180 | 180 | 0 | 0 | 0 | 0 | 22 | 126 | |
| EXP-02 | 2 | F6 | 180 | 180 | 0 | 0 | 0 | 1 | 20 | 127 | |
| EXP-02 | 3 | F1 | 180 | 180 | 0 | 0 | 0 | 1 | 19 | 126 | |
| EXP-02 | 3 | F2 | 180 | 180 | 0 | 0 | 0 | 0 | 15 | 126 | |
| EXP-02 | 3 | F3 | 180 | 179 | 1 | 1 | 1 | 16 | 40 | 125 | 1 packet lost during the failover |
| EXP-02 | 3 | F4 | 180 | 180 | 0 | 0 | 1 | 15 | 37 | 125 | |
| EXP-02 | 3 | F5 | 180 | 180 | 0 | 0 | 0 | 1 | 20 | 126 | |
| EXP-02 | 3 | F6 | 180 | 180 | 0 | 0 | 0 | 0 | 19 | 127 | |

### R-HQ during EXP-03 (G0/2 shutdown)
```
Gateway of last resort is 203.0.113.2 to network 0.0.0.0
     10.0.0.0/8 is variably subnetted, 10 subnets, 4 masks
C       10.10.10.0/24 is directly connected, GigabitEthernet0/0.10
L       10.10.10.1/32 is directly connected, GigabitEthernet0/0.10
C       10.10.20.0/24 is directly connected, GigabitEthernet0/0.20
L       10.10.20.1/32 is directly connected, GigabitEthernet0/0.20
C       10.10.30.0/24 is directly connected, GigabitEthernet0/0.30
L       10.10.30.1/32 is directly connected, GigabitEthernet0/0.30
S       10.20.0.0/16 [1/0] via 10.255.0.2
S       10.30.0.0/16 [10/0] via 10.255.0.2
C       10.255.0.0/30 is directly connected, GigabitEthernet0/1
L       10.255.0.1/32 is directly connected, GigabitEthernet0/1
     203.0.113.0/24 is variably subnetted, 2 subnets, 2 masks
C       203.0.113.0/30 is directly connected, Serial0/0/0
L       203.0.113.1/32 is directly connected, Serial0/0/0
S*   0.0.0.0/0 [1/0] via 203.0.113.2
```

| Exp | Rep | Flow | Sent | Received | Lost | Loss % | RTT min | RTT avg | RTT max | Reply TTL | Remarks |
|---|---|---|---|---|---|---|---|---|---|---|---|
| EXP-03 | 1 | F1 | 180 | 180 | 0 | 0 | 0 | 1 | 19 | 126 | G0/2 shut down at ~T+30 s, restored at ~T+120 s |
| EXP-03 | 1 | F2 | 180 | 180 | 0 | 0 | 0 | 1 | 25 | 126 | |
| EXP-03 | 1 | F3 | 180 | 180 | 0 | 0 | 1 | 17 | 43 | 125 | |
| EXP-03 | 1 | F4 | 180 | 179 | 1 | 1 | 1 | 15 | 37 | 125 | 1 packet lost during the failover |
| EXP-03 | 1 | F5 | 180 | 180 | 0 | 0 | 0 | 1 | 21 | 126 | |
| EXP-03 | 1 | F6 | 180 | 180 | 0 | 0 | 0 | 1 | 24 | 127 | |
| EXP-03 | 2 | F1 | 180 | 180 | 0 | 0 | 0 | 1 | 21 | 126 | |
| EXP-03 | 2 | F2 | 180 | 180 | 0 | 0 | 0 | 1 | 21 | 126 | |
| EXP-03 | 2 | F3 | 180 | 180 | 0 | 0 | 1 | 16 | 47 | 125 | |
| EXP-03 | 2 | F4 | 180 | 180 | 0 | 0 | 1 | 16 | 50 | 125 | |
| EXP-03 | 2 | F5 | 180 | 180 | 0 | 0 | 0 | 1 | 39 | 126 | |
| EXP-03 | 2 | F6 | 180 | 180 | 0 | 0 | 0 | 1 | 21 | 127 | |
| EXP-03 | 3 | F1 | 180 | 180 | 0 | 0 | 0 | 0 | 21 | 126 | |
| EXP-03 | 3 | F2 | 180 | 180 | 0 | 0 | 0 | 1 | 24 | 126 | |
| EXP-03 | 3 | F3 | 180 | 180 | 0 | 0 | 1 | 17 | 43 | 125 | |
| EXP-03 | 3 | F4 | 180 | 180 | 0 | 0 | 1 | 16 | 42 | 125 | |
| EXP-03 | 3 | F5 | 180 | 180 | 0 | 0 | 0 | 1 | 14 | 126 | |
| EXP-03 | 3 | F6 | 180 | 180 | 0 | 0 | 0 | 1 | 22 | 127 | |
| EXP-04 | 1 | F1 | 180 | 159 | 21 | 12 | 0 | 0 | 25 | 126 | R-HQ switched off at ~T+30 s, switched on at ~T+120 s; during the failure each ping waits for its timeout, so fewer pings are sent during the outage |
| EXP-04 | 1 | F2 | 180 | 159 | 21 | 12 | 0 | 0 | 19 | 126 | |
| EXP-04 | 1 | F3 | 180 | 161 | 19 | 11 | 0 | 19 | 44 | 125 | |
| EXP-04 | 1 | F4 | 180 | 162 | 18 | 10 | 1 | 16 | 39 | 125 | |
| EXP-04 | 1 | F5 | 180 | 180 | 0 | 0 | 0 | 1 | 19 | 126 | direct PROD–LOG link: no loss |
| EXP-04 | 1 | F6 | 180 | 158 | 22 | 13 | 0 | 0 | 17 | 127 | HQ inter-VLAN routing also goes through R-HQ |
| EXP-04 | 2 | F1 | 180 | 160 | 20 | 12 | 0 | 1 | 26 | 126 | "Request timed out" during the failure (no "TTL expired") |
| EXP-04 | 2 | F2 | 180 | 160 | 20 | 12 | 0 | 0 | 31 | 126 | |
| EXP-04 | 2 | F3 | 180 | 164 | 16 | 9 | 1 | 16 | 42 | 125 | |
| EXP-04 | 2 | F4 | 180 | 164 | 16 | 9 | 1 | 17 | 56 | 125 | |
| EXP-04 | 2 | F5 | 180 | 180 | 0 | 0 | 0 | 3 | 414 | 126 | no loss; one spike at 414 ms when the failure started |
| EXP-04 | 2 | F6 | 180 | 160 | 20 | 12 | 0 | 0 | 14 | 127 | |
| EXP-04 | 3 | F1 | 180 | 159 | 21 | 12 | 0 | 0 | 22 | 126 | |
| EXP-04 | 3 | F2 | 180 | 159 | 21 | 12 | 0 | 0 | 23 | 126 | |
| EXP-04 | 3 | F3 | 180 | 163 | 17 | 10 | 1 | 19 | 47 | 125 | |
| EXP-04 | 3 | F4 | 180 | 163 | 17 | 10 | 1 | 18 | 43 | 125 | |
| EXP-04 | 3 | F5 | 180 | 180 | 0 | 0 | 0 | 1 | 21 | 126 | no loss |
| EXP-04 | 3 | F6 | 180 | 159 | 21 | 12 | 0 | 0 | 16 | 127 | |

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
The default route (S* 0.0.0.0/0 via 203.0.113.2) disappears: there is no second Internet access, so no backup route is possible.

| Exp | Rep | Flow | Sent | Received | Lost | Loss % | RTT min | RTT avg | RTT max | Reply TTL | Remarks |
|---|---|---|---|---|---|---|---|---|---|---|---|
| EXP-05 | 1 | F1 | 180 | 180 | 0 | 0 | 0 | 1 | 21 | 126 | S0/0/0 shut down at ~T+30 s, restored at ~T+120 s; internal traffic not affected |
| EXP-05 | 1 | F2 | 180 | 180 | 0 | 0 | 0 | 1 | 18 | 126 | |
| EXP-05 | 1 | F3 | 180 | 153 | 27 | 15 | 0 | 16 | 54 | 125 | Internet lost during the failure (no second ISP) |
| EXP-05 | 1 | F4 | 180 | 164 | 16 | 9 | 0 | 17 | 42 | 125 | Internet lost during the failure |
| EXP-05 | 1 | F5 | 180 | 180 | 0 | 0 | 0 | 0 | 21 | 126 | |
| EXP-05 | 1 | F6 | 180 | 180 | 0 | 0 | 0 | 1 | 21 | 127 | |
| EXP-05 | 2 | F1 | 180 | 180 | 0 | 0 | 0 | 1 | 17 | 126 | |
| EXP-05 | 2 | F2 | 180 | 180 | 0 | 0 | 0 | 1 | 16 | 126 | |
| EXP-05 | 2 | F3 | 180 | 151 | 29 | 17 | 0 | 17 | 43 | 125 | Internet lost during the failure |
| EXP-05 | 2 | F4 | 180 | 155 | 25 | 14 | 0 | 18 | 49 | 125 | Internet lost during the failure |
| EXP-05 | 2 | F5 | 180 | 180 | 0 | 0 | 0 | 1 | 15 | 126 | |
| EXP-05 | 2 | F6 | 180 | 180 | 0 | 0 | 0 | 1 | 20 | 127 | |
| EXP-05 | 3 | F1 | 180 | 180 | 0 | 0 | 0 | 0 | 22 | 126 | |
| EXP-05 | 3 | F2 | 180 | 180 | 0 | 0 | 0 | 0 | 25 | 126 | |
| EXP-05 | 3 | F3 | 180 | 160 | 20 | 12 | 0 | 18 | 52 | 125 | Internet lost during the failure |
| EXP-05 | 3 | F4 | 180 | 164 | 16 | 9 | 0 | 17 | 37 | 125 | Internet lost during the failure |
| EXP-05 | 3 | F5 | 180 | 180 | 0 | 0 | 0 | 1 | 22 | 126 | |
| EXP-05 | 3 | F6 | 180 | 180 | 0 | 0 | 0 | 1 | 21 | 127 | |

## Checking the loop during the R-HQ failure (EXP-04)

R-HQ switched off, tables recorded a few seconds later:

### R-PROD during the R-HQ failure
```
Gateway of last resort is 10.255.0.10 to network 0.0.0.0
C       10.20.10.0/24 is directly connected, GigabitEthernet0/0.10
C       10.20.40.0/24 is directly connected, GigabitEthernet0/0.40
S       10.30.0.0/16 [1/0] via 10.255.0.10
C       10.255.0.8/30 is directly connected, GigabitEthernet0/2
S*   0.0.0.0/0 [10/0] via 10.255.0.10
```

### R-LOG during the R-HQ failure
```
Gateway of last resort is 10.255.0.9 to network 0.0.0.0
S       10.20.0.0/16 [1/0] via 10.255.0.9
C       10.30.10.0/24 is directly connected, GigabitEthernet0/0.10
C       10.30.50.0/24 is directly connected, GigabitEthernet0/0.50
C       10.255.0.8/30 is directly connected, GigabitEthernet0/2
S*   0.0.0.0/0 [10/0] via 10.255.0.9
```

`traceroute 10.10.30.20` from R-PROD: hop 1 = 10.255.0.10 (R-LOG), then only `*`.
After R-HQ restarted: R-LOG goes back to `S* 0.0.0.0/0 [1/0] via 10.255.0.5` and `ping 10.10.30.20` succeeds at 100 %.
