# Vulnerability Remediation Report – June 2025

## Overview

This documentation outlines the process of identifying, triaging, and resolving over 800 vulnerabilities detected via Wazuh SIEM after deploying a Linux-based environment on VMware.

## Summary of Achievements

-  *Performed a full Linux image upgrade* to eliminate outdated and vulnerable packages
-  *Resolved 800+ vulnerabilities*, reducing the number of active CVEs from hundreds to just 4
-  Verified that all critical and high-severity CVEs were either patched or no longer active
-  Investigated *CVE-2023-5574* and confirmed:
  - System is running the latest version of all affected packages
  - The vulnerability is low-risk due to being local and requiring user interaction
-  Hardened system by ensuring no GUI-related services are exposed unnecessarily

## Tools Used

- *Wazuh SIEM* for real-time CVE detection and vulnerability status tracking
- *APT package manager* to upgrade, patch, and verify affected packages
- *dpkg & apt-cache* for manual version validation
- *Manual triage workflow* using CVSS and CVE intelligence

## Current Status

-  No active critical or high-risk vulnerabilities
-  System monitored continuously by Wazuh
-  Awaiting upstream patch for CVE-2023-5574

-  ![Screenshot 2025-06-26 153032](https://github.com/user-attachments/assets/9af76ade-302d-41a9-abac-6c2384cda59f)
