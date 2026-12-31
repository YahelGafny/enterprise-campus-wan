# Enterprise Campus & WAN | EVE-NG

## Interactive Network Portfolio

[**Explore the Interactive 3D Network →**](https://www.yahelgafny.com/)

Explore the network through an interactive visualization featuring:

- Interactive 3D network topology
- Device-level inspection
- End-to-end packet walkthroughs
- Troubleshooting scenarios and verification evidence
- Guided technical presentation

> **Version overview**
>
> **V1** — Implemented and validated lab, including device
> configurations, connectivity tests and verification evidence
> available in this repository.
>
> **V2** — Expanded MPLS L3VPN architecture, a second customer
> network and DMVPN backup connectivity currently in development.
> The interactive topology previews the V2 architecture.

---

## Project Overview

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

## Reproduce the V1 lab

- [EVE-NG import archive (ZIP)](Enterprise-Campus-WAN-V1-EVE-NG.zip): topology, 40 internal links/networks and embedded startup configurations for all 33 nodes.
- [Per-device startup configurations](configs/): 27 IOS configurations and six VPCS scripts, extracted from the same V1 export.

**Requirements:** EVE-NG Community or compatible edition with the required, legally obtained Cisco IOL L2/L3 images and VPCS. Device images, license files and the private evidence archive are not included. The original image references remain in the lab metadata; choose equivalent installed images if your environment uses different filenames.

1. Download the lab ZIP and import it from the EVE-NG lab/file manager.
2. Open the imported topology and verify that node templates and images match your installation. The sanitized copy enables the embedded startup configuration for every node.
3. Before starting the VPN endpoints, replace the illustrative `CHANGE_ME_LAB_ONLY` IKEv1 pre-shared key on both EDGE-INET and CE-D with the same locally chosen lab-only key. The original keys have been removed from both the import archive and individual configs. Run the lab in an isolated emulated network.
4. Start nodes in manageable groups and allow routing protocols to converge. Inspect DHCP leases on the VPCS nodes (PC-D uses a static address). Use the [connectivity matrix](connectivity-matrix.csv) and [validation notes](validation.md) to repeat the documented checks.

The public import archive was derived from the actual 25 December V1 EVE-NG export. Its XML, device count, configuration coverage and correspondence with the per-device files were checked; a fresh cold-start import and failover have not been independently validated. The startup-config flags were enabled for the public copy, and only the two IPsec pre-shared key values were replaced.

## V2 | In progress

The next version expands the MPLS provider core, introduces a second customer with overlapping private addressing and separate VRFs, and will implement DMVPN as a backup WAN path. V2 is a separate development copy; customer isolation, backup and failover testing are not yet signed off.
