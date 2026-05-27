# 🔐 Security Scripts

> Pentesting utilities, security audit scripts, and defensive tooling.

Built by **Abdul Moez** · [github.com/ladylogsworth](https://github.com/ladylogsworth)

---

## ⚠️ Authorized Use Only

> **DISCLAIMER**: These tools are intended **exclusively** for authorized security testing, CTF challenges, security research, and defensive purposes. Using these scripts against systems you do not own or have explicit written permission to test is illegal and unethical. The author assumes no responsibility for misuse. Always obtain proper authorization before running any security tool against a target.

---

## ✨ Features

- 🔍 **Reconnaissance** — passive and active information gathering utilities
- 🌐 **Web auditing** — HTTP header analysis, common vulnerability scanners
- 🔑 **Credential testing** — password policy auditors for authorized systems
- 📡 **Network tools** — port scanning helpers, service fingerprinting
- 🛡️ **Defensive scripts** — log analyzers, intrusion detection helpers, hardening checklists
- 📋 **Reporting** — auto-generate findings reports in markdown/HTML

---

## 📁 Structure

```
security-scripts/
├── recon/          # Passive OSINT and reconnaissance
├── web/            # Web application security auditing
├── network/        # Network scanning and analysis
├── credentials/    # Credential and password policy testing
├── defensive/      # Hardening, log analysis, IDS helpers
└── reporting/      # Report generation utilities
```

---

## 🚀 Installation

```bash
git clone https://github.com/ladylogsworth/security-scripts.git
cd security-scripts
pip install -r requirements.txt
```

Some scripts require additional system dependencies:
```bash
sudo apt install nmap curl whois dnsutils   # Debian/Ubuntu
brew install nmap curl whois                # macOS
```

---

## 🎮 Usage Examples

```bash
# Web header audit
python web/header_audit.py --url https://example.com

# Subdomain enumeration (passive, authorized domain only)
bash recon/subdomain_enum.sh --domain example.com --passive

# HTTP security checklist
python web/security_checklist.py --url https://example.com --report report.md

# Log analysis for suspicious patterns
python defensive/log_analyzer.py --log /var/log/nginx/access.log

# Server hardening checklist
bash defensive/hardening_check.sh
```

---

## 🏆 CTF Helpers

A dedicated `ctf/` folder contains tools specifically for Capture The Flag competitions:

```bash
# Decode common encodings
python ctf/decoder.py --input "SGVsbG8gV29ybGQ=" --type base64

# Basic steganography checker
python ctf/stego_check.py --file challenge.png

# Hash identifier
python ctf/hash_id.py --hash "5f4dcc3b5aa765d61d8327deb882cf99"
```

---

## 🛠️ Development

Contributions welcome for:
- New audit checks
- CTF helper tools
- Defensive utilities
- Better report templates

Please open an issue first for significant changes.

---

## 📄 License

MIT · © Abdul Moez · [github.com/ladylogsworth](https://github.com/ladylogsworth)

*Use responsibly. Test only what you own or have written permission to test.*
