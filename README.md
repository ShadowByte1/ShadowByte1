[![Typing SVG](https://readme-typing-svg.herokuapp.com?font=Fira+Code&pause=1000&color=58A6FF&center=true&vCenter=true&width=435&lines=Security+Researcher;Penetration+Tester;CTF+Player;0-Day+Developer)](https://git.io/typing-svg)

### ShadowByte

[![Email](https://img.shields.io/badge/Email-Contact-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:shadowpentesting@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-ShadowByte1-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/ShadowByte1)

## Professional Summary

I am a cybersecurity researcher and penetration tester from Australia. I specialize in **Web Application Security, Binary Exploitation, and Vulnerability Research**. My work focuses on discovering zero-day vulnerabilities in open-source software and commercial applications through systematic code analysis and fuzzing. I practice responsible disclosure and contribute to securing the software supply chain through CVE reporting and proof-of-concept development.

## Security Advisories

| ID | Package | Vulnerability | Impact | CVE |
|---|---|---|---|---|
| **[GHSA-m3vr-7329-44ww](https://github.com/argoproj/argo-cd/security/advisories/GHSA-m3vr-7329-44ww)** | `Argo CD` | **Arbitrary File Read via Jsonnet Import** | Unconfined `import`/`importstr`/`importbin` in the repo-server Jsonnet evaluator allows reading any file the process can access, including `/proc/self/environ`, service account tokens, SSH keys, and repository credentials. Placing file contents in a ConfigMap bypasses Secret redaction. CVSS 9.9 Critical. *Affects v0.9.0 - v3.3.14, v3.4.0 - v3.4.9, v3.5.0 - v3.5.3* | [CVE-2026-113672](https://nvd.nist.gov/vuln/detail/CVE-2026-113672) |
| **[GHSA-rxm8-qc6h-3c8h](https://github.com/argoproj/argo-cd/security/advisories/GHSA-rxm8-qc6h-3c8h)** | `Argo CD` | **Stored XSS via Helm Chart Home URL** | `Chart.yaml` `home` field passed directly to `window.open()` in application details and deployment history views with no URL-scheme validation. A `javascript:` URL executes in the Argo CD origin on click, calling the API with the viewer's session permissions -- admin click = full admin API access. No Argo CD account required if the attacker controls a chart repository. CVSS High. *Affects v2.8.0+ (v2, unpatched), v3.0.0 - v3.4.14, v3.5.0 - v3.5.8, v3.6.0 - v3.6.2* | Pending CVE |
| **[GHSA-8jrg-wx88-g75j](https://github.com/zephyrproject-rtos/zephyr/security/advisories/GHSA-8jrg-wx88-g75j)** | `Zephyr RTOS (HTTP/2)` | **Out-of-bounds Write** | HTTP/2 static-filesystem handler aliases the receive-buffer length counter with on-disk file size, causing OOB read/write and `zsock_recv` length underflow. Reachable by any unauthenticated HTTP/2 GET; leads to memory corruption and potential code execution. CVSS 9.1 Critical. *Affects v4.0.0 - v4.4.2* | [CVE-2026-82391](https://nvd.nist.gov/vuln/detail/CVE-2026-82391) |
| **[GHSA-7q72-8f9r-v4mw](https://github.com/advisories/GHSA-7q72-8f9r-v4mw)** | `PoDoFo` | **Heap Use-After-Free** | Memory corruption in PdfTokenizer::ReadDictionary causing DoS via malformed PDF. *Affects v0.10.0 - v0.10.5* | [CVE-2025-46205](https://nvd.nist.gov/vuln/detail/CVE-2025-46205) |
| **[GHSA-77h4-r63x-87f8](https://github.com/advisories/GHSA-77h4-r63x-87f8)** | `Poppler` | **Stack Overflow** | DoS via deeply nested PDF metadata structures causing uncontrolled recursion. *Affects v24.06.1 - v25.03.0* | [CVE-2025-43718](https://nvd.nist.gov/vuln/detail/CVE-2025-43718) |
| **[GHSA-w8h4-r8m3-rf5j](https://github.com/zephyrproject-rtos/zephyr/security/advisories/GHSA-w8h4-r8m3-rf5j)** | `Zephyr RTOS (WireGuard)` | **Off-path Tunnel Hijack** | `handle_transport_data()` overwrites `peer->endpoint` from an unauthenticated 16-byte UDP datagram, redirecting all handshake initiations and tunnel traffic to the attacker with no prior session required. CVSS 8.2 High. *Affects v4.4.0 - v4.4.2* | [CVE-2026-79977](https://nvd.nist.gov/vuln/detail/CVE-2026-79977) |
| **[GHSA-8rm2-7qqf-34qm](https://github.com/advisories/GHSA-8rm2-7qqf-34qm)** | `Prometheus` | **DoS** | Snappy-compressed remote read endpoint allocates memory without validating decoded length, allowing unauthenticated heap exhaustion. *Affects < v3.5.3, < v3.11.3* | [CVE-2026-42154](https://nvd.nist.gov/vuln/detail/CVE-2026-42154) |
| **[GHSA-jmc7-28c7-wx66](https://github.com/advisories/GHSA-jmc7-28c7-wx66)** | `Kissflow Platform` | **Stored XSS** | Stored XSS enabling privilege escalation account takeover and PII Data stolen. *Affects v2.0 - v4.2* | [CVE-2025-57393](https://nvd.nist.gov/vuln/detail/CVE-2025-57393) |
| **[GHSA-x867-qv23-g3mv](https://github.com/advisories/GHSA-x867-qv23-g3mv)** | `Neto CMS` | **CRLF Injection** | HTTP response splitting allowing arbitrary code execution. *Affects v6.313.0 - v6.314.0* | [CVE-2025-28357](https://nvd.nist.gov/vuln/detail/CVE-2025-28357) |
| **[GHSA-vc9j-w4ch-7h3j](https://github.com/advisories/GHSA-vc9j-w4ch-7h3j)** | `Codazon Magento` | **Reflected XSS** | XSS allowing arbitrary JavaScript execution via crafted payload in cat parameter. *Affects v1.1.0.0 - v2.4.7* | [CVE-2025-60991](https://nvd.nist.gov/vuln/detail/CVE-2025-60991) |
| **[GHSA-63m8-3cc3-jr6j](https://github.com/advisories/GHSA-63m8-3cc3-jr6j)** | `Neto E-Commerce` | **XSS** | XSS via kw parameter enabling privilege escalation. *Affects v6.313.0 - v6.3115* | [CVE-2024-57494](https://nvd.nist.gov/vuln/detail/CVE-2024-57494) |

## Technical Stack

### Languages

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![C](https://img.shields.io/badge/C-A8B9CC?style=for-the-badge&logo=c&logoColor=black)
![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnu-bash&logoColor=white)
![Assembly](https://img.shields.io/badge/Assembly-654FF0?style=for-the-badge&logo=assemblyscript&logoColor=white)

### Security & Infrastructure

![Kali Linux](https://img.shields.io/badge/Kali_Linux-557C94?style=for-the-badge&logo=kali-linux&logoColor=white)
![Burp Suite](https://img.shields.io/badge/Burp_Suite-FF6633?style=for-the-badge&logo=burpsuite&logoColor=white)
![Metasploit](https://img.shields.io/badge/Metasploit-12100E?style=for-the-badge&logo=metasploit&logoColor=white)
![Wireshark](https://img.shields.io/badge/Wireshark-1679A7?style=for-the-badge&logo=wireshark&logoColor=white)
![IDA Pro](https://img.shields.io/badge/IDA_Pro-7F52FF?style=for-the-badge)
![Ghidra](https://img.shields.io/badge/Ghidra-B71C1C?style=for-the-badge)
![GDB](https://img.shields.io/badge/GDB-3A4E5C?style=for-the-badge)
![Radare2](https://img.shields.io/badge/Radare2-4B0082?style=for-the-badge)

### Frameworks & Tools

![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![OWASP](https://img.shields.io/badge/OWASP-000000?style=for-the-badge&logo=owasp&logoColor=white)

## Key Projects

### [XSS Payload Collection](https://github.com/ShadowByte1/XSS)
**Web Security • XSS Research**  
Comprehensive collection of XSS payloads for penetration testing and security research. Contains bypass techniques for modern WAFs and CSP policies.

### [SwaggerX](https://github.com/ShadowByte1/SwaggerX)
**API Security • Automation**  
Automated security testing tool for Swagger/OpenAPI endpoints with vulnerability detection capabilities.

### [CVE Reports](https://github.com/ShadowByte1/CVE-Reports)
**Vulnerability Research • Disclosure**  
Repository documenting discovered vulnerabilities with technical analysis, PoCs, and responsible disclosure timelines.

## Research Highlights

- **11 CVEs** published across multiple platforms and frameworks
- **128+ stars** on XSS payload repository
- Discovered vulnerabilities in: Argo CD, Zephyr RTOS, Poppler PDF library, PoDoFo, Prometheus, Neto CMS, Kissflow, Codazon Magento themes
- Focus areas: Memory corruption bugs, web application security, API fuzzing, binary analysis, embedded/RTOS security

## Activity

![GitHub stats](https://github-readme-stats.vercel.app/api?username=ShadowByte1&show_icons=true&theme=radical&hide_border=true&bg_color=0d1117&title_color=58a6ff&icon_color=58a6ff&text_color=c9d1d9)
![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=ShadowByte1&layout=compact&theme=radical&hide_border=true&bg_color=0d1117&title_color=58a6ff&icon_color=58a6ff&text_color=c9d1d9&hide=html,css)

## Contact & Collaboration

I'm interested in collaborating on security research, CTF competitions, and vulnerability disclosure. Feel free to reach out for:
- Security research collaboration
- Penetration testing projects
- CTF team participation
- Responsible disclosure coordination

---
