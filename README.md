# GRC Program

Governance documentation for a segmented home lab that I run as a small security program. The documents here sit above the technical work in my other repositories and record what the controls are, which risks remain, and why each decision was made.

The program follows NIST CSF 2.0 for control mapping and is loosely modeled on NIST SP 800-18 for the system security plan. It began with Project 1 of a [six-project portfolio](https://alasall0.github.io) and is updated as later projects change the environment.

## Documents

| Document | What it covers |
|---|---|
| [System security plan](ssp/system-security-plan.md) | System boundary, components, network architecture, and control status |
| [Control catalog](control-catalog/control-catalog.md) | Three program controls with implementation and test status, including the seven-test segmentation matrix |
| [Risk register](risk-register/risk-register.md) | Three risks with ratings, treatment, and a dated change log |
| [Data classification policy](policies/data-classification-policy.md) | Four classification levels and the checklist that governs what may be published |
| [Business risk context](docs/business-risk-context-project1.md) | Project 1 explained for a non-technical reader |
| [Project 1 reflection](docs/reflection-project1.md) | What failed, how I troubleshot it, and what I changed afterward |

## Where to start

The risk register shows how the program works in practice. R-001 opened when VLAN tagging failed and stayed open with its diagnostic evidence until I found the cause, which was a firewall interface configured as an access port instead of a trunk. R-002 is a risk I accepted on purpose, with the reasoning recorded. R-003 is a temporary firewall exception that was opened, used, closed, and verified on the same day.

## Program status

| Control | Status | Related risk |
|---|---|---|
| C-001 Network segmentation | Implemented, tested | R-001 closed, R-002 accepted |
| C-002 Asset inventory | Implemented, tested | None |
| C-003 Network data flow mapping | Implemented, tested | None |

Detection controls DET-1 through DET-5 are cataloged in [splunk-siem-detections](https://github.com/Alasall0/splunk-siem-detections/blob/main/control-catalog.md). Remediation targets, exceptions, and the POA&M are in [vulnerability-management](https://github.com/Alasall0/vulnerability-management).

## Limitations

One person holds every role in this environment, so no risk acceptance receives independent review. In a production organization that would be a control failure, and I record it as a limitation instead of claiming otherwise.

The program register covers program level risks only. SIEM risks and vulnerability findings are tracked in the repositories where that work was done.

Internal addresses in this repository are replaced with documentation ranges (RFC 5737).

## Related repositories

| Repository | Role in the program |
|---|---|
| [network-security-baseline](https://github.com/Alasall0/network-security-baseline) | Project 1, segmentation and architecture |
| [nmap-asset-scanner](https://github.com/Alasall0/nmap-asset-scanner) | Project 1, asset discovery tool |
| [splunk-siem-detections](https://github.com/Alasall0/splunk-siem-detections) | Project 2, detection engineering |
| [vulnerability-management](https://github.com/Alasall0/vulnerability-management) | Project 3, scanning and remediation |
| [nist-csf-gap-assessment](https://github.com/Alasall0/nist-csf-gap-assessment) | Project 4, assessment of the whole program |

## Author

Anthony LaSalle. [Portfolio](https://alasall0.github.io) and [LinkedIn](https://www.linkedin.com/in/anthony-lasalle-1819891b7).
