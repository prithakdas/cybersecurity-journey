# Tools I Have Mentioned or Used in My Cybersecurity Learning

> **Status:** Personal tool inventory/reference. Listing a tool here records that it has been mentioned in my learning context; it does not claim proficiency or that I have used every feature. Update this page when the CV or verified project notes provide a more complete inventory.

## Web application testing and traffic analysis

### Burp Suite
**Purpose:** Intercept, inspect, modify, replay, and organize HTTP(S) traffic during authorized web application testing.

**Learning areas:**
- Proxy and HTTP history
- Repeater for controlled request replay
- Intruder for approved, rate-limited testing
- Decoder and Comparer
- Scope configuration and evidence handling

**Safe workflow reminders:** Configure scope carefully, use test accounts, redact secrets, and avoid uncontrolled automated traffic.

### Nmap
**Purpose:** Network discovery and service/port enumeration.

**Learning areas:**
- Target and scope selection
- Port and service discovery concepts
- Version detection and scan interpretation
- Output management and evidence
- Avoiding excessive scan intensity

### Nikto
**Purpose:** Web-server-oriented checks for potentially unsafe configuration, exposed files, and known issues.

**Learning areas:** Understand what a finding means, verify the observation, assess false positives, and avoid treating a scan result as proof of exploitability.

### Nessus
**Purpose:** Vulnerability scanning and configuration assessment.

**Learning areas:** Scope, scan policy, plugin findings, severity context, validation, remediation prioritization, and reporting. A scanner rating is not a substitute for manual risk assessment.

### Nuclei
**Purpose:** Template-based checks for web and infrastructure observations.

**Learning areas:** Template review, scope control, request behavior, false-positive analysis, and evidence validation. Run only against authorized targets and appropriate test environments.

### Gobuster
**Purpose:** Content and directory discovery in authorized environments.

**Learning areas:** Scope, wordlist selection, rate control, result interpretation, and avoiding unnecessary requests.

## Password and hash analysis

### John the Ripper
**Purpose:** Password-hash auditing and recovery in approved environments.

**Learning areas:** Hash identification, wordlist and rule concepts, controlled password-audit workflows, and interpreting results. Use only hashes you are authorized to audit.

### Hashcat
**Purpose:** GPU/CPU-assisted password-hash recovery and auditing.

**Learning areas:** Hash identification, attack-mode concepts, workload considerations, and authorized password-audit methodology. Do not use against credentials or hashes obtained without authorization.

## Network analysis

### Wireshark
**Purpose:** Capture and analyze network protocols and traffic.

**Learning areas:** Capture filters versus display filters, protocol identification, TCP/HTTP/TLS metadata, troubleshooting, and privacy-aware capture handling.

## Other tools and platforms previously mentioned

The following tools have appeared in my learning/project context; add detailed notes only when the use or learning is verified:

- **Metasploit Framework** — modular security testing framework; understand modules, options, payload concepts, and lab-only use.
- **Hydra / Medusa** — authentication testing tools; use only with explicit authorization, approved accounts, and strict rate limits.
- **Responder** — network protocol/credential-exposure assessment tool; use only in isolated, explicitly authorized lab environments.
- **BloodHound** — Active Directory relationship and attack-path visualization; use with authorized AD data and understand collection privacy.
- **CyberChef** — data transformation and decoding utility.
- **OWASP ZAP** — web application proxy/scanner and testing aid.
- **Postman** — API request organization and testing.
- **Browser Developer Tools** — inspect DOM, storage, and network traffic.

## Tool documentation and references

- [Burp Suite documentation](https://portswigger.net/burp/documentation)
- [Nmap documentation](https://nmap.org/book/man.html)
- [Nessus documentation](https://docs.tenable.com/nessus/)
- [Nikto documentation](https://github.com/sullo/nikto)
- [Nuclei documentation](https://docs.projectdiscovery.io/tools/nuclei)
- [Gobuster documentation](https://github.com/OJ/gobuster)
- [John the Ripper documentation](https://www.openwall.com/john/)
- [Hashcat documentation](https://hashcat.net/wiki/)
- [Wireshark documentation](https://www.wireshark.org/docs/)

---

`root@lordkraken:~/cybersecurity-journey/Tools-and-Labs$`
