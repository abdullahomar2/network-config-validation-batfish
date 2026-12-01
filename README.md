# Pre-Deployment Network Configuration Validation Using Batfish and Ansible

**Graduation Project** — Department of Network Engineering, College of Information Engineering, Al-Nahrain University  
**Author:** Abdullah Omar

---

## Project Summary
A large share of network outages originates from configuration changes that are syntactically valid yet semantically wrong. This project introduces an automated **pre-deployment verification stage** into a network automation pipeline:
1. **Configuration Generation:** Intended network designs are rendered from Jinja2 templates using **Ansible**.
2. **Static Analysis & Policy Verification:** Candidate configurations are parsed and modeled using **Batfish** to verify zone-to-zone reachability, loop-free forwarding, route filtering, and security policies prior to production rollout.
3. **Automated Gating:** The CI/CD pipeline automatically blocks deployment whenever any policy assertion fails.

## Repository Structure
- `catalogue/` — Versioned **Fault Catalogue** (`v1.0` onwards) derived from documented real-world network outages and operational fault classes.
- `topology/` — Multi-router laboratory network topology *(Upcoming)*.
- `ansible/` — Inventory, group variables, and Jinja2 configuration templates *(Upcoming)*.
- `validation/` — Python (`pybatfish`) verification scripts and policy assertions *(Upcoming)*.
