# Enterprise Campus & WAN | EVE-NG

A hands-on network engineering portfolio project by Yahel Gafny. V1 models an enterprise headquarters and four branches connected through simulated service-provider networks, using Cisco IOS in EVE-NG. The lab contains 33 devices (27 IOS devices and six virtual PC clients).

**Status:** V1 functional baseline validated on 25 December 2026, with documented limitations. V2 is in development.

## Topology

![V1 EVE-NG topology](topology-v1.png)

*Archived V1 topology capture. SW-D was subsequently replaced during troubleshooting; its logical role and the intended connectivity remained unchanged.*

- **Headquarters:** Three-tier campus (core, distribution, access), VLAN segmentation, Layer 3 routing, HSRP redundant gateways and centralized DHCP.
- **Branches A–C:** MPLS L3VPN with VRFs, route distinguishers and route targets, MP-BGP VPNv4, route reflection, LDP and CE–PE eBGP.
- **Branch D:** GRE over IPsec with a simulated Internet underlay and static addressing.
- **Internet:** eBGP between simulated autonomous systems and an internal BGP confederation.
- **Routing and operations:** OSPF, redistribution using route maps and prefix lists, Cisco IOS CLI troubleshooting, ICMP validation.

## Validation

The final V1 review documented **42/42 in-scope directed ICMP checks** across multiple collection periods. These are sampled reachability tests, not measured uptime or failover. Six Branch D-to/from A/B/C directions were outside the selected test scope; they were not tested for isolation.

| Area | Evidence |
|---|---|
| Campus VLANs, HSRP and OSPF | [CLI output](evidence-campus.png) |
| MPLS forwarding and LDP | [CLI output](evidence-mpls-ldp.png) |
| MP-BGP VPNv4 route reflection | [CLI output](evidence-mp-bgp.png) |
| GRE over IPsec | [SA counters](evidence-ipsec.png) |
| HQ to Branch D | [5/5 ICMP replies](evidence-hq-branch-d.png) |

- [Directed connectivity matrix (CSV)](connectivity-matrix.csv)
- [Addressing and validation notes](validation.md)
- [Interface addressing register (CSV)](interface-addressing.csv) and [physical links (CSV)](physical-links.csv)
- [Selected IOS configuration excerpts and verification evidence](configuration-excerpts.md)
- [Troubleshooting case studies](troubleshooting.md)

These selected lab outputs were reviewed for portfolio publication; raw configurations, keys, device images and the private full evidence archive are not included.

## V2 | In progress

The next version expands the MPLS provider core, introduces a second customer with overlapping private addressing and separate VRFs, and will implement DMVPN as a backup WAN path. V2 is a separate development copy; customer isolation, backup and failover testing are not yet signed off.
