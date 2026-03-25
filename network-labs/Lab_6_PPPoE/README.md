# Lab 6 — PPPoE Server & Client Configuration

## Topology
R1 (PPPoE Client) ---- R2 (PPPoE Server) ---- R3 (PPPoE Client)

## Tasks Completed

### PPPoE Server (R2)
- Created IP address pool `pool1` for network `119.84.111.0/24`
- Configured `Virtual-Template 1` with CHAP authentication
- Linked Virtual-Template to `GigabitEthernet 0/0/0`
- Added AAA users: `huawei1` and `huawei2` with PPP service type

### PPPoE Clients (R1, R3)
- Configured `Dialer 1` with CHAP credentials
- Set IP address negotiation via PPP
- Linked Dialer to `GigabitEthernet 0/0/0`
- Added default route through Dialer 1

## Key Concepts
- PPPoE server/client architecture
- AAA user authentication
- Dynamic IP assignment via PPP negotiation
