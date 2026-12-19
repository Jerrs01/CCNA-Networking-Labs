# Redundant Enterprise Switching – LACP & STP

A Cisco Packet Tracer lab demonstrating VLAN segmentation, 802.1Q trunking,
LACP EtherChannel, STP root bridge election, and failover testing.

## Topology
![Topology](screenshots/01-topology.png)

## What I Configured
- **VLAN 10** with access ports for end devices
- **802.1Q trunk** links between switches
- **LACP EtherChannels** (Po1 and Po2) for link aggregation
- **STP root bridge election**, with root priority set to 24576 (shows as 24586 for VLAN 10)

## Verification and Failover Testing

Failover was tested on more than one port-channel. The screenshots below show the Port-channel 2 test on SW3.

### STP before failure
SW3 blocks the backup path (Gi0/1 is Altn BLK) and reaches the root bridge through Po2.
![STP before failure](screenshots/04-stp-sw3-before-failure.png)

### STP after failover
After shutting down Po2, STP moved Gi0/1 from blocking to Root FWD. The root bridge stayed the same.
![STP after failover](screenshots/05-stp-sw3-after-failover.png)

### EtherChannel with one link down
Po1 stayed up (SU) with Fa0/1 down, because Fa0/2 kept carrying traffic.
![EtherChannel link failure](screenshots/06-etherchannel-link-failure.png)

### SW2 trunk and root path
Gig0/1 is trunking with 802.1Q and carrying VLAN 10, and it is SW2's root port.
![SW2 trunk and STP](screenshots/07-stp-sw2-trunk-and-root.png)

### Connectivity test
PC1 successfully pinged 192.168.10.20 with 0% packet loss.

![Ping test](screenshots/08-post-failover-ping.png)

## Troubleshooting and Resolution

### 1. LACP EtherChannel Failure

**Issue:** Port-channel 1 was down (`SD`), and both physical interfaces were operating independently (`I`).

**Troubleshooting:**
- Used `show etherchannel summary` to identify the failed EtherChannel.
- Reviewed the running configuration on SW2.
- Discovered that SW2 had no channel group configured and Fa0/1 was configured as an access port.

**Resolution:** Configured the interfaces as trunk ports and established LACP using active and passive negotiation modes.

**Result:** Port-channel 1 became operational (`SU`), with both physical interfaces successfully bundled (`P`).

### 2. Suspended EtherChannel Interfaces

**Issue:** Port-channel 2 on SW3 contained four interfaces instead of two, resulting in two suspended interfaces.

**Troubleshooting:**
- Used `show etherchannel summary` to identify suspended interfaces.
- Compared the configured interfaces against the intended network topology.

**Resolution:** Removed Fa0/3 and Fa0/4 from channel group 2.

**Result:** Both intended interfaces were successfully bundled, with no suspended ports remaining.

### 3. STP Convergence and Root Bridge Election

**Issue:** During a simulated Port-channel 1 failure, SW2 temporarily identified itself as the root bridge instead of reaching SW1 through the redundant trunk.

**Troubleshooting:**
- Used `show spanning-tree vlan 10` to examine root bridge elections, port roles, and path costs.
- Used `show interfaces trunk` to verify VLAN 10 forwarding.
- Used `show cdp neighbors` to verify physical connectivity between SW2 and SW3.
- Allowed STP sufficient time to reconverge.

**Result:** SW2 successfully recognized SW1 as the root bridge again and selected Gi0/1 as its new root port. The total root path cost increased from 12 to 16.

## Redundancy and Failover Testing

| Test | Result |
|---|---|
| Normal VLAN 10 connectivity | Successful |
| Single EtherChannel member failure | Port-channel remained operational |
| Complete Port-channel 1 failure | STP reconverged through the alternate path |
| Connectivity after STP reconvergence | Successful with 0% packet loss |

## Troubleshooting Commands Used

- `show etherchannel summary`
- `show running-config`
- `show interfaces trunk`
- `show spanning-tree vlan 10`
- `show cdp neighbors`
- `show vlan brief`
- `ping`

## Skills Demonstrated
VLANs · 802.1Q · LACP · EtherChannel · STP · Failover testing · Network troubleshooting

## Tools
Cisco Packet Tracer
