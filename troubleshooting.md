# Selected V1 troubleshooting cases

## 1. OSPF redistribution and Branch D reachability

**Symptom:** The remote GRE tunnel endpoint responded, but PC-D and the HQ Floor 2 client could not reach each other.

**Diagnosis:** The HQ Internet edge had a static route for the remote LAN with a /26 prefix. The OSPF redistribution prefix list permitted the intended /24 exactly. Although the PC address matched the narrower static route, the route itself failed the redistribution policy.

**Correction:** Replaced the static /26 route with the intended /24 via the same GRE next hop.

**Result:** EDGE-INET originated an OSPF Type 5 LSA, CORE-1 learned the route as O E2, and the two endpoints returned 5/5 pings in both directions. [Selected ICMP evidence](evidence-hq-branch-d.png).

## 2. Branch B attachment

**Symptom:** Branch B lost connectivity with the provider attachment and expected customer routes.

**Diagnosis:** In the simulated topology, I traced unexpected CDP neighbors to the old SW-D and CE-B sharing an IOL identifier.

**Correction:** Replaced the affected simulated switch and retested the CE–PE connection.

**Result:** Unexpected CDP neighbors disappeared, CE-B and PE-B each returned 5/5 pings, and CE-B learned five prefixes.

## 3. GRE over IPsec

**Symptom:** The GRE overlay did not establish the required IPsec operation.

**Diagnosis and correction:** During setup I corrected a pre-shared-key mismatch, then aligned the Phase 2 transform settings (AES-128 versus AES-256).

**Result:** The subsequent review recorded active SAs, rising encrypt/decrypt counters during probes and no observed errors in those counters. [Selected IPsec evidence](evidence-ipsec.png).

I used Cisco IOS show commands and connectivity tests, with AI-assisted evidence collection and documentation. This is a simulated lab, not production experience.
