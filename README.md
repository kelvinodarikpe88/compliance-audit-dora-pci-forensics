# compliance-audit-dora-pci-forensics

**Overview:**
Log integrity verification engine validating cryptographic chain-of-custody for DORA/PCI-DSS compliance

## Project Architecture
- **Domain:** DFIR / Malware Analysis / Security Automation / Bug Bounty
- **Standards:** Aligned with MITRE ATT&CK, NIST SP 800-86, DORA, and PCI-DSS requirements.

## Folder Structure
```text
├── src/            # Core logic and analysis modules
├── tests/          # Automated testing suite
├── rules/          # YARA, Sigma, or detection logic
├── docs/           # Forensics artifacts and architectural specs
└── scripts/        # Automation deployment scripts
```

## Quick Start
```bash
git clone https://github.com/kelvinodarikpe88/compliance-audit-dora-pci-forensics.git
cd compliance-audit-dora-pci-forensics
python3 -m venv venv && source venv/bin/activate
pip install -r requirements.txt
```

## Author
**Kelvin Odarikpe** - [kelvinodarikpe88@gmail.com](mailto:kelvinodarikpe88@gmail.com)
