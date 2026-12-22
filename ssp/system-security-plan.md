# System Security Plan (SSP)

Living description of the homelab environment, its boundary, its controls,
and their implementation state. Maintained across all program projects.
Modeled loosely on the NIST SP 800-18 SSP structure, scaled for a lab.

Last updated: 2026-12-22

## 1. System Identification

**System Name:** Homelab GRC Program Environment
**System Owner:** A. LaSalle
**Purpose:** Simulated enterprise security environment used to build, test, and
govern a security program from baseline through incident response, producing
portfolio-grade GRC artifacts.

## 2. System Boundary

Virtualized environment on a single Proxmox VE 8.4 host (HP EliteDesk 800 G2).
All internal systems sit behind an OPNsense firewall. WAN uplink to home network;
no inbound exposure from the internet.

## 3. System Components

| Component | Role | Segment | IP Address | Notes |
|-----------|------|---------|------------|-------|
| OPNsense (VM 101) | Firewall / gateway | All (trunk) | 192.0.2.1 / 198.51.100.1 / 203.0.113.1 | Inter-VLAN policy enforcement. LAN NIC configured as a trunk carrying VLANs 20 and 30 tagged, with Management as the native untagged VLAN. |
| Kali Linux (VM 100) | Analyst / attack workstation | Management (native) | 192.0.2.117 | Asset scanning, future adversary emulation |
| Ubuntu Server (VM 102) | SIEM host (Splunk) | Monitoring (VLAN 20) | 198.51.100.169 | Splunk Enterprise deployed in Project 2. Ingests firewall and Windows Security events |
| Windows Server 2022 (VM 103) | Lab server and scan target | Lab (VLAN 30) | 203.0.113.120 | Ships Security events to Splunk. Active Directory promotion is planned |
| Metasploitable2 | Deliberately vulnerable scan target | Lab (VLAN 30) | 203.0.113.195 | Added in Project 3. Risk accepted under EXC-001 |

## 4. Network Architecture

Three-tier VLAN segmentation is implemented and verified. Least-privilege
inter-VLAN firewall rules enforce a default-deny posture between segments.

- **Management (native, untagged)** - 192.0.2.0/24. Administrative access and
  the analyst workstation. Permitted to reach all other segments.
- **Monitoring (VLAN 20, tagged)** - 198.51.100.0/24. SIEM and log aggregation.
  Egress restricted to DNS and NTP only; cannot initiate connections to other
  internal segments (SIEM pivot defense).
- **Lab / Vulnerable (VLAN 30, tagged)** - 203.0.113.0/24. Intentionally
  vulnerable systems used as attack targets. Permitted to reach Monitoring only
  on TCP/9997 for log forwarding. Internet egress was open through Project 2 and
  is blocked as of Project 3, except under a time-boxed change record. Explicitly
  blocked from reaching the Management segment (lateral movement prevention).

The OPNsense LAN interface operates as an 802.1Q trunk carrying VLANs 20 and 30
as tagged, with Management traffic on the native untagged VLAN. See Risk R-002
for the accepted hardening tradeoff associated with using the native VLAN for
management traffic.

Control effectiveness was verified through positive and negative testing of all
inter-segment flows. See Control Catalog C-001.

## 5. Control Implementation Summary

Controls are tracked in the Control Catalog. As of this revision:

- C-001 (Network Segmentation) - Implemented, Tested
- C-002 (Asset Inventory) - Implemented, Tested
- C-003 (Network Data Flow Mapping) - Implemented, Tested
- DET-1 through DET-5 (Detection controls) - Deployed, validated. Cataloged in
  the splunk-siem-detections repository

## 6. Data Classification

Governed by the Data Classification Policy (see /policies). Classification
levels and handling requirements defined therein.

## Change Log

- 2026-12-22 - Reconciled with Projects 2 and 3. Recorded the Splunk deployment, added Metasploitable2, updated Lab egress to match the isolation tested in Project 3, and referenced the detection controls. No control was changed by this revision.

- 2026-07-12 - SSP updated following completion of VM-level VLAN segmentation. All hosts are now on their intended segments and the interim native-LAN placement noted in the previous revision no longer applies. C-001 updated to Implemented and Tested. Added R-002 reference documenting the accepted hardening tradeoff of running management traffic on the native VLAN.
