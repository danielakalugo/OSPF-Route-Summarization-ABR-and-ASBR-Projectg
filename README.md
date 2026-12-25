# OSPF Route Summarisation (ABR & ASBR)

## Project Overview

This project demonstrates the implementation of OSPF route summarisation in a multi-area network using EVE-NG. A five-router topology was designed to explore how Area Border Routers (ABRs) and Autonomous System Boundary Routers (ASBRs) aggregate routing information to reduce routing table entries and improve routing efficiency.

## Network Topology

The following topology was implemented using EVE-NG.

![Lab Topology](<screenshots/Lab Topology.png>)

## Implementation and Verification

### 1. Routing Table Before Summarisation

The routing table on R3 shows the individual network prefixes before summarisation.

![Full Routing Table on R3 Before Summarisation](<screenshots/Full routing table on R3 before summarization.png>)

### 2. Evidence of Route Summarisation

The routing table on R2 demonstrates the summarised `172.16.0.0/22` prefix advertised through OSPF.

![Evidence of Summarised Route on R2](<screenshots/Evidence of the summarized 172.16.0.0 on R2.png>)

## Objectives

- Implement a multi-area OSPF topology.
- Configure inter-area route summarisation on an ABR.
- Configure external route summarisation on an ASBR.
- Understand how summarised routes are advertised across OSPF areas.
- Verify route aggregation and propagation.
- Troubleshoot OSPF summarisation and routing inconsistencies.

## Technologies and Concepts

- EVE-NG Community Edition
- Cisco IOS
- OSPFv2
- Multi-area OSPF
- Area Border Routers (ABR)
- Autonomous System Boundary Routers (ASBR)
- Inter-area route summarisation
- External route summarisation
- OSPF LSAs and routing tables

## Network Design

The lab consists of five routers configured in a multi-area OSPF environment.

The implementation covers:

- OSPF Area 0 (Backbone Area).
- Multiple non-backbone areas.
- ABR-based summarisation of internal networks.
- ASBR-based summarisation of external routes.

An ABR summarisation range of `172.16.0.0/22` was configured for networks within Area 20.

## Verification and Testing

The following Cisco IOS commands were used to examine OSPF operation and validate the implementation:

```cisco
show ip ospf neighbor
show ip ospf database
show ip route ospf
show ip protocols
show ip route
```

Verification focused on:

- OSPF neighbour relationships.
- Summary LSA advertisements.
- External route propagation.
- Summarised prefixes in routing tables.
- Correct operation of inter-area routing.

## Key Learning Outcomes

This lab provided practical experience in controlling routing information within a multi-area OSPF network, understanding the roles of ABRs and ASBRs, and troubleshooting route summarisation.

It also demonstrated how route aggregation can simplify routing tables in larger enterprise networks.

## Lab Environment

- **Platform:** EVE-NG Community Edition
- **Routing Protocol:** OSPFv2
- **Devices:** 5 Cisco routers

## Project Files

- EVE-NG exported lab archive.
- Network topology screenshot.
- Routing table and summarisation verification screenshots.
- Project documentation.

---

**Author:** Daniel Akalugo  
**Project Category:** Network Engineering / Routing and Switching
