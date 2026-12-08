
# Digital Forensics and Incident Response Investigation

## Overview
A controlled laboratory investigation of a simulated server breach using Wazuh and Autopsy.

## Objectives
- Investigate suspicious SSH authentication activity.
- Identify unauthorized access using Wazuh alerts.
- Analyze file integrity monitoring events.
- Demonstrate deleted-file recovery using Autopsy.
- Document findings and recommend security controls.

## Tools Used
- Wazuh
- Autopsy
- Kali Linux
- Hydra
- Linux command-line tools

## Key Findings
- Identified a simulated SSH dictionary attack.
- Detected a successful unauthorized login.
- Investigated file staging and an attempted HTTP transfer.
- Analyzed file deletion events through Wazuh.
- Recovered residual command data from a separate training disk image using Autopsy.

## Important Limitation
The HTTP transfer attempt returned HTTP 501, so successful
data exfiltration was not established. The Autopsy recovery
exercise used a separate training disk image.

## Project Documentation
See `DFIR_Report.pdf` for the full investigation,
screenshots, findings, and recommendations.
