# 🛡️ SecOps Compass

<p align="center">
  <svg xmlns="http://www.w3.org/2000/svg" width="960" height="320" viewBox="0 0 960 320" role="img" aria-label="SecOps Compass — Discover, Learn, Secure">
    <defs>
      <linearGradient id="bg" x1="0" y1="0" x2="1" y2="1">
        <stop offset="0" stop-color="#07111f"/>
        <stop offset="1" stop-color="#0d2135"/>
      </linearGradient>
      <linearGradient id="cyan" x1="0" y1="0" x2="1" y2="0">
        <stop offset="0" stop-color="#32d4c9"/>
        <stop offset="1" stop-color="#67e8f9"/>
      </linearGradient>
      <filter id="glow">
        <feGaussianBlur stdDeviation="5" result="blur"/>
        <feMerge><feMergeNode in="blur"/><feMergeNode in="SourceGraphic"/></feMerge>
      </filter>
    </defs>
    <rect width="960" height="320" rx="24" fill="url(#bg)"/>
    <g opacity=".13" stroke="#67e8f9">
      <path d="M0 80H960M0 160H960M0 240H960M120 0V320M240 0V320M360 0V320M480 0V320M600 0V320M720 0V320M840 0V320"/>
    </g>
    <g transform="translate(480 126)">
      <circle r="82" fill="#0b1a2a" stroke="#67e8f9" stroke-width="3" filter="url(#glow)"/>
      <circle r="66" fill="none" stroke="#32d4c9" stroke-width="1" stroke-dasharray="5 8"/>
      <path d="M0-54L18-14L54 0L18 14L0 54L-18 14L-54 0L-18-14Z" fill="url(#cyan)" opacity=".95"/>
      <path d="M0-54L18-14L0 0Z" fill="#dffcff"/>
      <circle r="7" fill="#07111f" stroke="#dffcff" stroke-width="2"/>
    </g>
    <g text-anchor="middle" font-family="Segoe UI, Arial, sans-serif">
      <text x="480" y="245" fill="#f8fafc" font-size="44" font-weight="800" letter-spacing="3">SECOPS COMPASS</text>
      <text x="480" y="282" fill="#67e8f9" font-size="20" font-weight="700" letter-spacing="6">DISCOVER  •  LEARN  •  SECURE</text>
    </g>
    <g fill="none" stroke="#32d4c9" stroke-width="2" opacity=".7">
      <path d="M92 160H398"/><path d="M562 160H868"/><circle cx="92" cy="160" r="5" fill="#32d4c9"/><circle cx="868" cy="160" r="5" fill="#32d4c9"/>
    </g>
  </svg>
</p>

### The open-source compass for navigating cybersecurity.

A curated collection of cybersecurity tools, open-source projects, free learning resources, hands-on labs, cloud security platforms, and practical guides for developers, IT professionals, security engineers, and curious minds.

Whether you're learning cybersecurity, building a home lab, securing cloud infrastructure, investigating threats, or advancing your career — find your next tool, resource, or rabbit hole here.

> **Discover. Learn. Secure. Repeat.**

## 🌎 Why SecOps Compass?

Cybersecurity moves fast. New tools, vulnerabilities, platforms, labs, and learning resources appear every day.

Finding the right resource shouldn't take hours of searching.

**SecOps Compass aims to make cybersecurity discovery easier.**

This repository brings together useful resources from across the security ecosystem and organizes them into a practical, searchable directory.

### 🎯 Built for

- 🧑‍💻 Developers looking to build more secure applications
- ☁️ Cloud engineers securing AWS, Azure, and GCP
- 🛡️ Security professionals and SOC analysts
- ⚙️ DevOps, DevSecOps, and Platform Engineers
- 🔐 IAM, Identity, and Access Management professionals
- 🧪 Penetration testers and ethical hackers
- 🎓 Students and cybersecurity beginners
- 🏠 Home lab enthusiasts
- 🚀 Anyone curious about cybersecurity

---

## 📚 Explore the Compass

| Category | What's inside |
|---|---|
| 🔐 [Identity & Access Management](#-identity--access-management-iam) | IAM, SSO, MFA, PAM, identity security |
| 🛡️ [Application Security](#-application-security-appsec) | SAST, DAST, code scanning, secure development |
| ☁️ [Cloud Security](#-cloud-security) | AWS, Azure, GCP security resources |
| 🔎 [Vulnerability Management](#-vulnerability-management) | Vulnerability scanners, CVE research, remediation |
| 🔑 [Secrets & Cryptography](#-secrets-management--cryptography) | Secrets, encryption, PKI, certificates |
| 🌐 [Network Security](#-network-security) | Network discovery, traffic analysis, firewalls |
| 📡 [Threat Intelligence](#-threat-intelligence--osint) | OSINT, threat feeds, intelligence platforms |
| 🚨 [SIEM & Security Monitoring](#-siem--security-monitoring) | Logs, SIEM, detections, alerting |
| 🧬 [Incident Response](#-incident-response--forensics) | DFIR, forensic analysis, investigation |
| 🐳 [Container & Kubernetes Security](#-container--kubernetes-security) | Container scanning, runtime security, Kubernetes |
| 🏗️ [Infrastructure as Code Security](#-infrastructure-as-code-iac-security) | Terraform, Kubernetes manifests, IaC scanning |
| 📦 [Supply Chain Security](#-software-supply-chain-security) | Dependency security, SBOM, provenance |
| 🧪 [Labs & Practice](#-cybersecurity-labs--practice) | CTFs, playgrounds, hands-on environments |
| 📖 [Learning & Certifications](#-learning--certifications) | Courses, documentation, certifications |
| 🧰 [Developer Security Tools](#-developer-security-toolkit) | CLI, utilities, security testing tools |

---

# 🔐 Identity & Access Management (IAM)

Identity is the new perimeter.

Explore tools for identity lifecycle management, authentication, authorization, SSO, MFA, access governance, and privileged access.

| Resource | Description |
|---|---|
| [Keycloak](https://www.keycloak.org/) | Open-source identity and access management with SSO and identity federation |
| [Authentik](https://goauthentik.io/) | Identity provider with authentication, access control, and integrations |
| [Authelia](https://www.authelia.com/) | Authentication and authorization server for protected applications |
| [OpenLDAP](https://www.openldap.org/) | Open-source LDAP directory services |
| [FreeIPA](https://www.freeipa.org/) | Linux identity, authentication, policy, and directory management |
| [Kanidm](https://kanidm.com/) | Modern identity and authentication infrastructure |
| [OAuth 2.0](https://oauth.net/2/) | Authorization framework |
| [OpenID Connect](https://openid.net/developers/how-connect/) | Identity layer built on OAuth 2.0 |
| [SCIM](https://www.rfc-editor.org/rfc/rfc7644) | Identity provisioning and lifecycle management standard |

---

# 🛡️ Application Security (AppSec)

Find vulnerabilities before they become production problems.

### Static Analysis & Code Security

| Resource | Description |
|---|---|
| [Semgrep](https://semgrep.dev/) | Static analysis and security rules for code |
| [SonarQube](https://www.sonarsource.com/products/sonarqube/) | Code quality and security analysis |
| [CodeQL](https://codeql.github.com/) | Semantic code analysis and vulnerability detection |
| [Bandit](https://bandit.readthedocs.io/) | Python security linting |
| [Gitleaks](https://github.com/gitleaks/gitleaks) | Detect secrets in Git repositories |
| [Bearer](https://github.com/Bearer/bearer) | Security scanning for application code |

### Dynamic Application Security

| Resource | Description |
|---|---|
| [OWASP ZAP](https://www.zaproxy.org/) | Web application security testing |
| [Burp Suite](https://portswigger.net/burp) | Web application testing platform |
| [Nuclei](https://github.com/projectdiscovery/nuclei) | Template-based vulnerability scanning |
| [Nikto](https://github.com/sullo/nikto) | Web server vulnerability scanning |

### Secure Development

- [OWASP](https://owasp.org/) — Application security standards and projects
- [OWASP Top 10](https://owasp.org/www-project-top-ten/) — Common web application security risks
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/) — Practical security guidance
- [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/) — Application security verification standard

---

# ☁️ Cloud Security

Secure the cloud. Reduce risk. Keep misconfigurations from becoming incidents.

### AWS

- [Prowler](https://prowler.com/) — Cloud security assessments and compliance checks
- [ScoutSuite](https://github.com/nccgroup/ScoutSuite) — Multi-cloud security auditing
- [CloudMapper](https://github.com/duo-labs/cloudmapper) — AWS visualization and security analysis
- [AWS Security Hub](https://aws.amazon.com/security-hub/) — Centralized security findings and posture management
- [IAM Access Analyzer](https://aws.amazon.com/iam/access-analyzer/) — Identify unintended access

### Azure

- [Microsoft Defender for Cloud](https://learn.microsoft.com/en-us/azure/defender-for-cloud/) — Cloud security posture and threat protection
- [Azure Security Benchmark](https://learn.microsoft.com/en-us/security/benchmark/azure/) — Security recommendations for Azure
- [Maester](https://maester.dev/) — Microsoft 365 and Entra security testing

### Multi-Cloud

- [Cloud Custodian](https://cloudcustodian.io/) — Cloud governance through policy automation
- [Checkov](https://www.checkov.io/) — Cloud infrastructure security scanning
- [Wiz](https://wiz.io/) — Cloud security platform
- [Trivy](https://trivy.dev/) — Vulnerability and misconfiguration scanner

---

# 🔎 Vulnerability Management

Identify. Prioritize. Remediate. Repeat.

- [Nmap](https://nmap.org/) — Network discovery and security auditing
- [Greenbone](https://greenbone.net/) — Vulnerability management and scanning
- [Nessus](https://www.tenable.com/products/nessus) — Vulnerability assessment
- [OpenVAS](https://www.openvas.org/) — Open-source vulnerability scanner
- [Rapid7](https://www.rapid7.com/) — Vulnerability management and security operations
- [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) — Known exploited vulnerability catalog
- [NVD](https://nvd.nist.gov/) — National Vulnerability Database
- [FIRST CVSS](https://www.first.org/cvss/) — Vulnerability severity scoring

---

# 🔑 Secrets Management & Cryptography

Protect credentials, keys, certificates, and sensitive data.

### Secrets Management

- [HashiCorp Vault](https://www.hashicorp.com/products/vault) — Secrets management and identity-based access
- [OpenBao](https://openbao.org/) — Open-source secrets management
- [Infisical](https://infisical.com/) — Secrets management and developer security
- [SOPS](https://github.com/getsops/sops) — Encrypt configuration and secrets files
- [age](https://github.com/FiloSottile/age) — Modern file encryption

### PKI & Certificates

- [Let's Encrypt](https://letsencrypt.org/) — Free TLS certificates
- [Certbot](https://certbot.eff.org/) — Automated certificate issuance and renewal
- [OpenSSL](https://www.openssl.org/) — Cryptographic toolkit
- [SSL Labs](https://www.ssllabs.com/ssltest/) — TLS configuration analysis
- [testssl.sh](https://testssl.sh/) — TLS and SSL testing
- [mkcert](https://github.com/FiloSottile/mkcert) — Local development certificates

### Password & Security Utilities

- [CyberChef](https://github.com/gchq/CyberChef) — Encoding, decoding, cryptography, and data analysis
- [Have I Been Pwned](https://haveibeenpwned.com/) — Check known data breaches
- [KeePassXC](https://keepassxc.org/) — Local password management

---

# 🌐 Network Security

Tools for network visibility, discovery, monitoring, and security analysis.

- [Wireshark](https://www.wireshark.org/) — Network protocol analysis
- [tcpdump](https://www.tcpdump.org/) — Packet capture and analysis
- [Zeek](https://zeek.org/) — Network security monitoring
- [Suricata](https://suricata.io/) — Network threat detection
- [OPNsense](https://opnsense.org/) — Open-source firewall and routing platform
- [pfSense](https://www.pfsense.org/) — Firewall and network security platform
- [NetBox](https://netbox.dev/) — Network infrastructure documentation and management

---

# 📡 Threat Intelligence & OSINT

Understand the threat landscape and investigate suspicious activity.

- [MITRE ATT&CK](https://attack.mitre.org/) — Adversary tactics, techniques, and procedures
- [VirusTotal](https://www.virustotal.com/) — File, URL, and threat analysis
- [URLScan.io](https://urlscan.io/) — Website and URL analysis
- [AbuseIPDB](https://www.abuseipdb.com/) — IP reputation and abuse reports
- [AlienVault OTX](https://otx.alienvault.com/) — Open threat intelligence
- [Shodan](https://www.shodan.io/) — Internet-connected asset discovery
- [Censys](https://search.censys.io/) — Internet infrastructure search
- [theHarvester](https://github.com/laramies/theHarvester) — OSINT collection
- [Maltego](https://www.maltego.com/) — Investigative link analysis

---

# 🚨 SIEM & Security Monitoring

Turn logs into visibility. Turn visibility into action.

- [Wazuh](https://wazuh.com/) — Open-source security monitoring, detection, and response
- [Security Onion](https://securityonion.net/) — Security monitoring and threat hunting platform
- [Elastic Security](https://www.elastic.co/security) — SIEM and security analytics
- [Splunk](https://www.splunk.com/) — Data analytics and security monitoring
- [Graylog](https://graylog.org/) — Log management and analysis
- [Grafana](https://grafana.com/) — Monitoring and visualization
- [Loki](https://grafana.com/oss/loki/) — Log aggregation

### Detection Engineering

- [Sigma](https://sigmahq.io/) — Portable detection rules
- [YARA](https://virustotal.github.io/yara/) — Pattern matching for malware research
- [MITRE ATT&CK](https://attack.mitre.org/) — Detection and adversary mapping
- [Atomic Red Team](https://atomicredteam.io/) — Test security controls with atomic tests

---

# 🧬 Incident Response & Forensics

Tools for investigating incidents, analyzing evidence, and understanding what happened.

- [Velociraptor](https://docs.velociraptor.app/) — Digital forensic and incident response platform
- [Autopsy](https://www.autopsy.com/) — Digital forensic investigation
- [Volatility](https://volatilityfoundation.org/) — Memory forensics
- [The DFIR Report](https://thedfirreport.com/) — Real-world intrusion analysis
- [CyberChef](https://github.com/gchq/CyberChef) — Investigative data analysis
- [REMnux](https://remnux.org/) — Malware analysis Linux toolkit

---

# 🐳 Container & Kubernetes Security

Secure workloads from build to runtime.

- [Trivy](https://trivy.dev/) — Container, filesystem, dependency, and IaC scanning
- [Falco](https://falco.org/) — Runtime threat detection
- [Kubescape](https://kubescape.io/) — Kubernetes security posture and compliance
- [Kube-bench](https://github.com/aquasecurity/kube-bench) — Kubernetes benchmark checks
- [Kyverno](https://kyverno.io/) — Kubernetes policy engine
- [Kubernetes Goat](https://github.com/madhuakula/kubernetes-goat) — Kubernetes security learning lab
- [Docker Bench](https://github.com/docker/docker-bench-security) — Docker security checks

---

# 🏗️ Infrastructure as Code (IaC) Security

Shift security left. Catch misconfigurations before deployment.

- [Checkov](https://www.checkov.io/) — IaC security and compliance scanning
- [Terrascan](https://github.com/tenable/terrascan) — IaC vulnerability scanning
- [KICS](https://github.com/Checkmarx/kics) — Infrastructure misconfiguration detection
- [tfsec](https://github.com/aquasecurity/tfsec) — Terraform security scanning
- [OPA](https://www.openpolicyagent.org/) — Policy-as-code engine
- [Infracost](https://www.infracost.io/) — Cloud cost estimates in pull requests

---

# 📦 Software Supply Chain Security

Know what you're shipping.

- [Dependency-Track](https://dependencytrack.org/) — Software component risk management
- [OWASP Dependency-Check](https://owasp.org/www-project-dependency-check/) — Dependency vulnerability detection
- [Syft](https://github.com/anchore/syft) — Generate Software Bill of Materials (SBOM)
- [Grype](https://github.com/anchore/grype) — Vulnerability scanner
- [Cosign](https://github.com/sigstore/cosign) — Container signing and verification
- [Sigstore](https://www.sigstore.dev/) — Software signing and supply-chain security
- [Socket](https://socket.dev/) — Package security analysis

---

# 🧪 Cybersecurity Labs & Practice

Don't just read about security. Break things in a lab. Learn how to fix them.

### Hands-On Platforms

- [TryHackMe](https://tryhackme.com/) — Guided cybersecurity learning
- [Hack The Box](https://www.hackthebox.com/) — Offensive security labs and challenges
- [OverTheWire](https://overthewire.org/) — Security games and Linux challenges
- [PortSwigger Web Security Academy](https://portswigger.net/web-security) — Free web security training
- [picoCTF](https://picoctf.org/) — Capture-the-flag challenges
- [CyberDefenders](https://cyberdefenders.org/) — Blue-team investigation challenges
- [Blue Team Labs Online](https://blueteamlabs.online/) — Defensive security exercises
- [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/) — Intentionally vulnerable application

### Home Lab Projects

- Build a home SOC with Wazuh
- Deploy a SIEM and ingest real logs
- Configure an identity provider with SSO and MFA
- Build a certificate authority lab
- Secure a Kubernetes cluster
- Create an AWS security monitoring environment
- Implement secrets management in CI/CD
- Simulate incidents and write incident reports

---

# 📖 Learning & Certifications

### Free Learning Resources

- [Microsoft Learn](https://learn.microsoft.com/) — Cloud, security, and infrastructure learning
- [AWS Skill Builder](https://skillbuilder.aws/) — AWS training and labs
- [Google Cloud Skills Boost](https://www.cloudskillsboost.google/) — Cloud and security labs
- [Cisco Networking Academy](https://www.netacad.com/) — Networking and cybersecurity learning
- [SANS Cyber Aces](https://www.cyberaces.org/) — Security fundamentals
- [Open Security Training](https://opensecuritytraining.info/) — Technical security training
- [OWASP](https://owasp.org/) — Application security knowledge

### Security Frameworks

- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)
- [NIST SP 800-53](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final)
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks)
- [SOC 2](https://www.aicpa-cima.com/resources/landing/system-and-organization-controls-soc-suite-of-services)
- [ISO 27001](https://www.iso.org/isoiec-27001-information-security.html)
- [PCI DSS](https://www.pcisecuritystandards.org/)

---

# 🧰 Developer Security Toolkit

### Command-Line Utilities

- [jq](https://jqlang.org/) — JSON processing
- [yq](https://github.com/mikefarah/yq) — YAML processing
- [httpie](https://httpie.io/) — HTTP client for API testing
- [curl](https://curl.se/) — Transfer and test data over HTTP
- [Nmap](https://nmap.org/) — Network discovery
- [Git](https://git-scm.com/) — Version control and change tracking

### Useful Security References

- [Exploit Database](https://www.exploit-db.com/)
- [CVE.org](https://www.cve.org/)
- [NIST NVD](https://nvd.nist.gov/)
- [CISA](https://www.cisa.gov/)
- [MITRE](https://www.mitre.org/)

---

# 🌟 Hidden Gems

Know a useful tool that deserves more attention?

This section is dedicated to lesser-known projects, new tools, indie security products, and community discoveries.

> Not every great security tool has a massive marketing budget.

Contributions are welcome.



# 🤝 Contributing

Help make SecOps Compass better.

Have a favorite security tool? Found a broken link? Know an underrated project? Contributions are welcome.

### Adding a resource

Please ensure your submission:

- Is relevant to cybersecurity, infrastructure security, privacy, or secure development
- Has a valid official project link
- Includes a short, clear description
- Is placed in the appropriate category
- Avoids duplicate entries
- Clearly identifies free, open-source, or paid offerings when relevant

### Format

```markdown
- [Tool Name](https://example.com/) — Short, useful description of what it does.
```

### Contribute in 3 steps

1. Fork this repository
2. Add or update a resource
3. Open a Pull Request

Small contributions make a big difference.

---

# ⭐ Support the Project

If this repository helps you discover a tool, learn something new, or improve your security workflow:

- ⭐ Star the repository
- 🔀 Share it with your team
- 🧩 Contribute a resource
- 🐛 Report broken links
- 💡 Suggest new categories

Every star helps this resource reach more people.

---

## ⚠️ Disclaimer

This repository is intended for education, research, defensive security, and authorized testing.

Always obtain proper authorization before testing systems, networks, applications, or infrastructure that you do not own or administer.

Tools listed here may have different licenses, pricing, capabilities, and usage restrictions. Please review each project's official documentation.

---

<p align="center">

### 🌐 Navigate the security landscape. One resource at a time.

**Discover. Learn. Secure.**

</p>
