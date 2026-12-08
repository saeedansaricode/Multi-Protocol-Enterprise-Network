# Enterprise Network Design & Implementation

## Project Overview

This project demonstrates the design and implementation of a
multi-network enterprise infrastructure using Cisco Packet Tracer.

It includes network segmentation, Layer 2 and Layer 3 switching,
multiple routing domains, route redistribution, and essential network
services.

## Network Topology

The diagram below provides an overview of the network architecture
implemented in this project.

```{=html}
<p align="center">
```
`<img src="./network-topology.png" alt="Enterprise Network Topology" width="100%">`{=html}
```{=html}
</p>
```
## Packet Tracer Project

The complete network configuration is available in the Packet Tracer
project file:

[Download the Packet Tracer project](enterprise-network.pkt)

## Technologies & Protocols

-   VLANs and SVI
-   Inter-VLAN Routing
-   IEEE 802.1Q trunking
-   Layer 2 and Layer 3 switching
-   EtherChannel with LACP
-   Static Routing
-   EIGRP (Autonomous System 100)
-   OSPF
-   Route Redistribution between EIGRP and OSPF
-   DHCP, DNS, and HTTP services

## Routing & Connectivity

The network uses multiple routing methods to provide connectivity
between different network segments.

-   Static routes are used for selected networks.
-   EIGRP and OSPF operate in separate routing domains.
-   Route redistribution enables the exchange of routing information
    between EIGRP and OSPF.
-   Layer 3 switch interfaces and routed Port-channels provide routed
    connectivity between network devices.

## Network Services

The project includes the following network services configured in Cisco
Packet Tracer:

-   DHCP
-   DNS
-   HTTP (Web)

## Verification & Testing

Routing and neighbor relationships were verified using Cisco IOS show
commands.

### Routing Table

`<img src="routing-table.png" alt="Routing Table" width="100%">`{=html}

### EIGRP and OSPF Neighbors

`<img src="routing-neighbors.png" alt="EIGRP and OSPF Neighbor Information" width="100%">`{=html}

## Project Files

  File                       Description
  -------------------------- --------------------------------------
  `network-topology.png`     Network topology diagram
  `enterprise-network.pkt`   Cisco Packet Tracer project
  `routing-table.png`        Routing table verification
  `routing-neighbors.png`    EIGRP and OSPF neighbor verification

## Tools

-   Cisco Packet Tracer
-   Cisco IOS CLI

## Conclusion

This project demonstrates practical enterprise networking concepts,
including network segmentation, dynamic routing, route redistribution,
Layer 3 switching, and network service configuration.
