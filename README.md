# detection-as-code-lab

ATT&CK detection simulation lab using Sysmon, Wazuh, and Sigma rules.

## Lab Architecture
- Host: Windows 11
- VM: Windows 11 Eval (VirtualBox) — Sysmon + Wazuh Agent
- Manager: Wazuh 4.7.4 single-node (Docker on host)

## Status
- [x] Week 1: Lab setup complete — Sysmon logs flowing into Wazuh
