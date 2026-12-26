<p align="center"><img src="./banner.svg" width="100%" alt="Saif Ossama Ibrahim, cybersecurity student at AASTMT on the red team track"></p>

### Saif Ossama Ibrahim

Computer Science (Cybersecurity) student at AASTMT, Egypt, focused on penetration testing and red teaming. I learn attacks by building them end to end: get in, prove the impact, then write up the fix.

Open to penetration testing internships and junior roles · class of 2027

**Portfolio:** [saifgebril.github.io](https://saifgebril.github.io)

**Currently:** co-leading ARES (graduation project) and working through the HTB Academy web penetration testing path.

---

#### Projects

Each project lists the result I measured, not just what it does.

| # | Project | My role | Result |
|---|---|---|---|
| 01 | **ARES: UAV Defense Platform**<br><sub>graduation project · team of 6 · in progress</sub> | Co-lead · telemetry back end, integration, test bench | Built the two-VM ArduPilot SITL test bench; a live GPS spoof is detected in 0.5-1.0 s, and the onboard agent's safe-mode command was confirmed 0.02 s after a real ground-link cut. Fixed ~30 bugs, each with a regression test. |
| 02 | [**Active Directory Pentest**](https://github.com/saifgebril/ad-kerberoasting-pentest)<br><sub>team of 4 · lab engagement</sub> | Team lead · recon, vulnerability scanning, report owner | From one standard user to local admin on a member server with no CVE exploited; 8 findings scored with CVSS v3.1, plus a remediation roadmap. |
| 03 | **Exploit Kit Static Analyzer**<br><sub>team project · JavaScript · Python · private</sub> | JS de-obfuscation, shellcode extraction, threat mapping | Pipeline that analyses exploit-kit JavaScript without executing the full sample: AST-based de-obfuscation with controlled emulation of decoder snippets, shellcode decoded from Base64 and hex, and behaviour mapped to CVEs and MITRE ATT&CK. |
| 04 | [**Modbus/TCP MitM Lab**](https://github.com/saifgebril/modbus-mitm-lab)<br><sub>team of 3 · Python · Docker · TLS</sub> | Team lead · lab environment, integration, testing, mitigation evaluation | ARP poisoning plus in-flight Modbus rewriting overflowed a simulated water tank; under mutual TLS the same attack made 0 rewrites and the tank stayed stable. |
| 05 | [**ZK Delivery Tracking**](https://github.com/saifgebril/zk-delivery-tracking)<br><sub>Solidity · Circom · Groth16 · React · solo</sub> | Sole developer | Only the buyer holding a secret delivery code can confirm delivery, proven in zero knowledge; front-running, replay and cross-product reuse of a proof all fail in 13 tests. Deployed on Sepolia. |
| 06 | [**HTTP Credential Exposure Lab**](https://github.com/saifgebril/http-credential-exposure-lab)<br><sub>Python · Scapy · Docker</sub> | Sole developer | Attack tool recovered credentials from all 6 hiding techniques; the detector flagged every request exactly once, with secrets masked in alerts. |
| 07 | [**PARI/GP Crypto Suite**](https://github.com/saifgebril/pari-crypto-suite)<br><sub>PARI/GP · Python</sub> | Sole developer | Built DH, ElGamal, ECDSA (secp256k1) and a 2-of-3 threshold signature; proved the assigned threshold scheme leaks its secret key from a single signature. |
| 08 | [**Cyber Escape Room**](https://github.com/saifgebril/cyber-escape-room)<br><sub>Flask · team</sub> | Team lead | 13 puzzles across ciphers, firewall logic and steganography, with scoring, hints and timed bonuses. |
| 09 | [**Student Grade Predictor**](https://github.com/saifgebril/student-grade-predictor)<br><sub>scikit-learn · team of 5</sub> | Team member | 323 survey records we collected; best model 40.6% vs a 14.1% baseline across 13 grade classes. |
| 10 | **Disk Forensics: SCHARDT case**<br><sub>The Sleuth Kit · solo · course lab</sub> | Analyst | Verified and analysed the NIST CFReDS "Mr. Evil" image: deleted-file recovery, slack space, registry artifacts and an activity timeline. |

#### Skills

| | |
|---|---|
| **Offense** | Active Directory attacks (enumeration, Kerberoasting, lateral movement) · network attacks (ARP spoofing, MitM, credential sniffing) · ICS/OT attacks (Modbus/TCP) |
| **Also** | Applied cryptography · smart contracts and zero-knowledge proofs (Solidity, Circom) · detection engineering basics · disk forensics |
| **Tools** | Kali Linux · Nmap · Metasploit · Wireshark · Scapy · BloodHound · Impacket · The Sleuth Kit · Docker |
| **Code** | Python (main) · Bash · Java · C · SQL · Flask · scikit-learn · PARI/GP |
| **Enterprise IT** | Active Directory · Microsoft 365 administration · Microsoft Intune |

#### Experience

**IT Intern, Ashal Microfinance** (Jul–Aug 2026): Active Directory, Microsoft 365 administration and Intune.

#### Certification

**Sprints x Microsoft Summer Camp, Cybersecurity** (2025, 40 hours): [verify](https://sprints.ai/journeys/learning/ID%20-%20SPR%20-%2054T8NJ/view-certificate-serial)

#### Contact

[Portfolio](https://saifgebril.github.io) · [LinkedIn](https://www.linkedin.com/in/saif-ossama-558186304/)
