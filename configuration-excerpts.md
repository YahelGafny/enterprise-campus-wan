# V1 selected Cisco IOS configuration excerpts

These are deliberately limited, verified excerpts from captured running-configuration output and the troubleshooting record, not a complete deployable configuration. Only simulated lab addresses are included. Passwords, keys, complete device configurations and images of network operating systems remain private.

## MPLS L3VPN: PE-A and PE-C

The PE-A filtered running configuration shows the shared customer route target and AS override on its CE-facing BGP neighbor:

```cisco
route-target export 65000:100
route-target import 65000:100
neighbor 172.31.255.5 as-override
```

PE-C shows its RD, the same import/export RT, and the CE-facing peer in AS 65000:

```cisco
rd 65004:40
route-target export 65000:100
route-target import 65000:100
neighbor 172.31.255.13 remote-as 65000
neighbor 172.31.255.13 as-override
```

The RT controls VPN route import/export, while AS override permits CE sites using the same customer AS to learn each other's routes. The V1 review identified an RD uniqueness improvement for the subsequent multi-customer version.

[PE-A filtered config and peers](evidence-pe-a-policy.png) · [PE-C filtered config](evidence-pe-c-policy.png) · [HQ VPN import and labels](evidence-hq-vpn-import.png)

## MP-BGP route reflection

Four route-reflector-client lines were shown in the VPN-RR capture:

```cisco
neighbor 10.254.0.1 route-reflector-client
neighbor 10.254.0.3 route-reflector-client
neighbor 10.254.0.4 route-reflector-client
neighbor 10.254.0.5 route-reflector-client
```

[Observed route-reflector capture](evidence-mp-bgp.png) · [LDP forwarding and neighbors](evidence-mpls-ldp.png)

## OSPF filtered redistribution at EDGE-INET

This policy is from the recorded Branch D troubleshooting case. The exact /24 permit is significant; the original static /26 did not match.

```cisco
ip prefix-list GRE-D-LAN seq 10 permit 10.5.10.0/24
route-map GRE-D-TO-OSPF permit 10
 match ip address prefix-list GRE-D-LAN
router ospf 1
 redistribute static subnets route-map GRE-D-TO-OSPF
```

The corrected route:

```cisco
ip route 10.5.10.0 255.255.255.0 Tunnel0 10.255.2.2
```

[Case details](troubleshooting.md) · [ICMP validation](evidence-hq-branch-d.png)

## Centralized DHCP

The following Branch C pool excerpt was captured on DHCP-HQ using the native IOS console:

```cisco
ip dhcp excluded-address 10.4.10.1 10.4.10.9
ip dhcp pool BRANCH-C-USERS
 network 10.4.10.0 255.255.255.0
 default-router 10.4.10.1
```

The CE-C interface operational output showed Internet address 10.4.10.1/24 and helper address 10.1.40.10. Runtime bindings were later present for HQ and A–C. Cold-start DHCP remains unverified.

## Additional design evidence

- Campus: HSRP, OSPF neighbors and trunk VLANs verified through operational output ([capture](evidence-campus.png)).
- Internet: simulated BGP confederation AS 65003, members 65101 and 65102 ([BGP table](evidence-bgp-confederation.png)).
- GRE over IPsec: active Tunnel0 session, IKE/ESP security associations and encapsulation counters. No pre-shared keys are included ([session](evidence-ipsec-session.png), [counters](evidence-ipsec.png)).
- [Interface IPv4 register](interface-addressing.csv) and [physical link register](physical-links.csv): these preserve the source's evidence/provenance qualification; reconstructed entries are not separately verified against both interfaces.
