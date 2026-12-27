# V1 addressing and validation

## Addressing overview

All addresses are from the simulated lab; the Internet endpoint addresses use documentation ranges.

| Segment | Network |
|---|---|
| HQ Floor 1 | 10.1.10.0/24 |
| HQ Floor 2 | 10.1.30.0/24 |
| HQ services | 10.1.40.0/24 |
| Branch A | 10.2.10.0/24 |
| Branch B | 10.3.10.0/24 |
| Branch C | 10.4.10.0/24 |
| Branch D | 10.5.10.0/24 |
| GRE overlay (HQ–D) | 10.255.2.0/30 |

MPLS provider AS 65004; customer route target 65000:100; simulated Internet confederation AS 65003. Branches A, B and C use centralized DHCP; Branch D uses a static client address.

## Observed validation

- 42 directed ICMP checks passed across the documented collection periods; 26 were from the final follow-up, one from repair review and 15 from earlier captures. Many samples contained only one packet.
- Distribution A was HSRP active and B standby; the observed campus forwarding paths were working.
- MPLS provider LDP peers and MP-BGP route-reflector clients were observed; PE–CE AS override was verified in the selected output.
- IPsec SAs were active and encryption/decryption counters increased in both directions during selected probes.
- Runtime DHCP bindings matched expected clients; automatic acquisition after a cold start was not verified.

## Known limitations and next steps

Validate startup persistence and cold-start DHCP, review STP root alignment and duplex differences, and review RD uniqueness before relying on overlapping customer addresses. No sustained availability or measured failover result is claimed. EIGRP and LACP were practiced in an earlier lab; active implementation was not established in V1's sampled outputs.

V1 establishes a functional, annotated baseline, not production deployment or a full acceptance test.
