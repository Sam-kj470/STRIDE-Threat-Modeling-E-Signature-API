# Threat Modelling with STRIDE and MITRE ATT&CK

A threat model for an e-signature API. I built a data-flow diagram, found threats using the STRIDE model, and mapped those threats to MITRE ATT&CK techniques.

## Goal

Find possible threats to an e-signature system before they happen, understand how serious they are, and suggest ways to reduce the risk.

## What I Did

1. Created a data-flow diagram (DFD) of the e-signature API showing users, processes, data stores and data flows.
2. Marked the trust boundaries where data moves between areas with different levels of trust.
3. Went through each part of the diagram and looked for threats in all six STRIDE categories.
4. Mapped each threat to related MITRE ATT&CK techniques.
5. Rated the severity of each threat.
6. Proposed mitigations for each threat.
7. Looked at non-repudiation, which is very important for e-signatures, since a signer should not be able to deny signing a document.

## STRIDE Categories

| Category | What it means |
|---|---|
| Spoofing | Pretending to be another user or system |
| Tampering | Changing data or code without permission |
| Repudiation | Denying that an action was performed |
| Information Disclosure | Exposing data to people who should not see it |
| Denial of Service | Making the system unavailable |
| Elevation of Privilege | Gaining more access than allowed |

## Tools and Frameworks

- STRIDE threat model
- MITRE ATT&CK framework
- Diagramming tool for the data-flow diagram

## Repository Contents

- diagram/ - Data-flow diagram with trust boundaries
- report/ - Threat model report with STRIDE analysis, ATT&CK mapping, severity ratings and mitigations

## What I Learned

- How to break a system down into a data-flow diagram
- Why trust boundaries are where most threats show up
- How to use STRIDE to make sure no type of threat is missed
- How to connect design-level threats to real attacker techniques in ATT&CK
- Why non-repudiation matters for systems that handle signatures and legal documents
