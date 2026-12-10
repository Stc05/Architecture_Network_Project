# Enterprise Network Routing Comparison

Group project for the Network course at ESILV (subject 15: *Design and Performance Evaluation of a Campus or Enterprise Network*), built in Cisco Packet Tracer.

We simulate the network of an industrial company spread over three sites:

- **Headquarters (HQ)**: head office, administration and central IT services
- **Production (PROD)**: industrial production site
- **Logistics (LOG)**: logistics and stock management

The sites are linked by a private WAN. Each one has its own LAN, split into VLANs by business function. DNS and the intranet are hosted at HQ, while DHCP runs locally on each site. There is a single Internet exit at HQ, where R-HQ does NAT/PAT for all sites.

All of this (VLANs, DHCP, DNS, intranet, NAT/PAT, ACLs, IP addressing) is already set up in the base file. The project focuses on inter-site routing: each member took the same base file, implemented a different routing design, and ran the same tests so the four designs can be compared.

## Authors

- Guillaume BLAIN
- Steven CHANG
- Valentin GEMPP
- Youssef KHARROUBI

## Routing models

| Model | Routing | Redundancy | Packet Tracer | Report | Results |
|-------|---------|------------|---------------|--------|---------|
| A | Static | No (baseline) | [Modele-A.pkt](networks/Modele-A.pkt) | [Model_A.md](documentation/Model_A.md) | [raw_results_A.md](results/raw_results_A.md) |
| B | Static + floating static routes | Yes | [ModeleB.pkt](networks/ModeleB.pkt) | [Model_B.md](documentation/Model_B.md) | [raw_results_B.md](results/raw_results_B.md) |
| C | OSPF | No | *coming soon* | [Model_C.md](documentation/Model_C.md) | [raw_results_C.md](results/raw_results_C.md) |
| D | OSPF | Yes | [ModeleD.pkt](networks/ModeleD.pkt) | [Model_D.md](documentation/Model_D.md) | [raw_results_D.md](results/raw_results_D.md) |

For B and D, the extra link between R-PROD and R-LOG uses `10.255.0.8/30`: R-PROD G0/2 = `10.255.0.9`, R-LOG G0/2 = `10.255.0.10`.

## Test protocol

### Before testing

Everyone starts from the same base file and only changes what is needed for their routing. One fix must be applied on R-PROD first: VLAN 40 (Production/OT) should not reach the Internet but must keep access to the internal network.

```cisco
ip access-list extended OT_RESTRICTION
 permit udp any eq 68 any eq 67
 permit ip 10.20.40.0 0.0.0.255 10.0.0.0 0.255.255.255
 deny ip 10.20.40.0 0.0.0.255 any
exit
interface GigabitEthernet0/0.40
 ip access-group OT_RESTRICTION in
```

Before each run, check connectivity and let the ARP and routing tables settle.

### Simulation settings

Simulation mode, Complex PDU, ICMP ping, periodic sending every 1 s, 64-byte packets, TTL 128. Each run lasts 180 s of simulated time and every scenario is repeated 3 times.

### Flows (sent at the same time)

| ID | Source | Destination |
|----|--------|-------------|
| F1 | PROD-EMP-01 | Intranet (10.10.30.20) |
| F2 | LOG-EMP-01 | Intranet (10.10.30.20) |
| F3 | PROD-EMP-02 | SRV-PUBLIC (198.51.100.10) |
| F4 | LOG-EMP-02 | SRV-PUBLIC (198.51.100.10) |
| F5 | PROD-EMP-01 | LOG-EMP-01 (10.30.10.101) |
| F6 | HQ-EMP-01 | Intranet (10.10.30.20) |

F6 is a control flow: it checks that local HQ services stay available.

### Scenarios

| ID | Scenario |
|----|----------|
| EXP-01 | Normal operation, no failure |
| EXP-02 | HQ–PROD link down |
| EXP-03 | HQ–LOG link down |
| EXP-04 | R-HQ router fully down |
| EXP-05 | HQ–ISP link down |

Failure timeline: PDUs start at **T = 0 s**, the failure happens at **T = 30 s**, it is fixed at **T = 120 s**, and the run ends at **T = 180 s**. Links are cut with `shutdown` / `no shutdown` on the interfaces; R-HQ is powered off and back on. All times are simulation time, not real time.

We also check access to DNS, the intranet and the public website from the Employees VLAN of all three sites.

### What we record

For each scenario, flow and run: packets sent and received, packet loss (%), min/avg/max RTT (ms), recovery time after the failure and after the restore (s), hop count before and after the failure, and any observations. If Packet Tracer can't give a value, we write N/A. If traffic never recovers during the failure, we say so.

## Repository structure

```
README.md
networks/
├── Commun-base.pkt       common base network
├── Modele-A.pkt
├── ModeleB.pkt
├── ModeleC.pkt           (coming soon)
└── ModeleD.pkt
documentation/            one report per model (config, routing tables, analysis)
├── Model_A.md ... Model_D.md
results/                  raw measurements per model
├── raw_results_A.md ... raw_results_D.md
report/
└── Static_and_Dynamic_Routing_in_a_Three_Site_Enterprise_Network (1).pdf
```

The full write-up comparing the four models is in the [final report](<report/Static_and_Dynamic_Routing_in_a_Three_Site_Enterprise_Network (1).pdf>).
