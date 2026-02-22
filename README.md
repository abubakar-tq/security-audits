# Security Audits

This repository contains independent smart contract audit reports for EVM-based protocols.

Each audit includes:
- Defined scope
- Severity-classified findings
- Technical root cause analysis
- Exploit scenarios where applicable
- Remediation recommendations
- Proof of Concept tests when necessary

---

## Methodology

Audits are conducted using:

- Manual code review
- State transition and control flow analysis
- Edge case evaluation
- Economic attack surface analysis
- Static analysis (e.g., Slither)
- Invariant and fuzz testing (Foundry)

---

## Severity Classification

- **High** – Loss of funds, permanent freezing of assets, or critical protocol compromise  
- **Medium** – Significant but contained impact  
- **Low** – Incorrect behavior with limited impact  
- **Gas** – Inefficient patterns  
- **Informational** – Code quality or best practice issues  

---

## Repository Structure

Each audit directory follows this structure:

project-name/
├── report.md
├── findings/
│   ├── H-01-issue-title.md
│   ├── M-01-issue-title.md
│   └── ...
└── poc/
    └── Exploit.t.sol

---
