# Network Configuration Fault Catalogue

**Student:** Abdullah Omar  
**Department:** Computer Networks Engineering — College of Information Engineering (Al-Nahrain University)  
**Current Version:** `v1.0` (December 1, 2026)

---

## Overview
This directory contains the evolving **Fault Catalogue** used to evaluate the pre-deployment network configuration validation pipeline (`Ansible` + `Batfish`). Each entry defines a single, realistic, semantically incorrect configuration change inspired by documented real-world network outages or standard operational mistakes, along with its expected testable impact on network traffic.

## Version History
- **`v1.0` (`fault_catalogue_v1.0.docx`)**: Initial baseline catalogue comprising **16 fault scenarios (`F01`–`F16`)** distributed evenly (2 faults per category) across the **8 core fault categories**:
  1. Access list ordering
  2. Wrong subnet mask
  3. Missing route redistribution
  4. One-direction filtering
  5. Unintended reachability
  6. Static route loop
  7. Undefined reference
  8. Addressing standard drift

## Roadmap
- Expand the catalogue to **30+ fault scenarios** (`v2.0`).
- Map each abstract scenario to concrete device configuration snippets (Cisco IOS / Junos) and automated **Batfish** policy assertions (`pybatfish`).
