# Lab 5 — HDLC, PPP, OSPF, PAP/CHAP Authentication

## Topology
```
R1 ----Serial---- R2 ----Serial---- R3
10.0.12.1/24    10.0.12.2/24    10.0.23.3/24
                10.0.23.2/24
```

## Tasks Completed
1. Configured hostnames and IP addresses on Serial interfaces
2. Set link-layer encapsulation to **HDLC**
3. Verified interface UP/UP status
4. Configured **OSPF** (Process 1, Area 0) on all routers
5. Changed encapsulation to **PPP**
6. Enabled **PAP** authentication between R1 and R2
7. Enabled **CHAP** authentication between R2 and R3
8. Used `debug` to verify PPP/CHAP negotiation

## Key Concepts
- HDLC vs PPP encapsulation
- OSPF dynamic routing
- PPP authentication: PAP and CHAP
