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

## Commands Used
```
show vlan brief
show interfaces trunk
show etherchannel summary
show spanning-tree vlan 10
```

## Skills Demonstrated
VLANs · 802.1Q · LACP · EtherChannel · STP · Failover testing · Network troubleshooting

## Tools
Cisco Packet Tracer
