# IT and Ethical Hacking Learning Resources

## Table of Contents

1. [Stage 0: Computer Fundamentals](#stage-0-computer-fundamentals)
2. [Stage 1: Networking](#stage-1-networking)
3. [Stage 2: Linux](#stage-2-linux)
4. [Stage 3: Web and HTTP](#stage-3-web-and-http)
5. [Stage 4: Programming and Scripting](#stage-4-programming-and-scripting)
6. [Stage 5: Cybersecurity Fundamentals](#stage-5-cybersecurity-fundamentals)
7. [Stage 6: Security Tools](#stage-6-security-tools)
8. [Stage 7: Hands-On Lab Practice](#stage-7-hands-on-lab-practice)
9. [Stage 8: Penetration Testing](#stage-8-penetration-testing)
   - [Ethical Hacking Technique Map and GitHub Repositories](#ethical-hacking-technique-map-and-github-repositories)


Follow the stages from top to bottom. Each stage has a checkpoint. The links include courses, practice environments, tools, and reference directories; those types are labeled so a reference list is not mistaken for a course. GitHub stars change over time and are only a rough popularity signal, not a measure of quality.

> **Authorization first:** Only test systems you own, purpose-built learning labs, or systems where you have explicit permission and a clearly defined scope.

## Stage 0: Computer Fundamentals

Begin with how data is represented, how a CPU executes instructions, how programs use memory, and how computer systems fit together. These concepts support later study of operating systems, networking, and binary security.

- [Nand2Tetris — official projects](https://github.com/nand2tetris/projects) — build a computer from logic gates through to a CPU and assembler
- [Computer Systems: A Programmer's Perspective (CS:APP)](https://github.com/lirenjie95/CSAPP) — supplementary labs on computer systems, assembly, and memory
- [Assembly resources](https://github.com/Maijin/awesome-asm) — reference directory for assembly resources
- [Computer architecture repositories — most stars](https://github.com/topics/computer-architecture?o=desc&s=stars)

**Checkpoint:** Explain how a simple program uses registers, memory, and instructions, or complete the Nand2Tetris ALU/CPU projects.

## Stage 1: Networking

Start by understanding how computers communicate. Study IP addressing, TCP/IP, DNS, routing, common ports, and network protocols before using assessment tools.

- [Computer Networking: A Top-Down Approach — study materials and exercises](https://github.com/hvsw/Computer-Networking-A-Top-Down-Approach)
- [Networking repositories — most stars](https://github.com/topics/computer-networking?o=desc&s=stars)

**Checkpoint:** Trace a DNS lookup and TCP connection, then explain the main steps in your own words.

## Stage 2: Linux

Get comfortable with the command line, files, permissions, users, processes, services, and shell scripting. Use a virtual machine for practice.

- [Linux Journey](https://github.com/labex-labs/linuxjourney) — beginner-friendly Linux lessons
- [The Art of the Command Line](https://github.com/jlevy/the-art-of-command-line) — command-line reference
- [Operating Systems: Three Easy Pieces (OSTEP)](https://github.com/remzi-arpacidusseau/ostep-code) — code and exercises on processes, memory, concurrency, and file systems
- [xv6 RISC-V](https://github.com/mit-pdos/xv6-riscv) — small educational operating system
- [Linux insides](https://github.com/0xAX/linux-insides) — advanced reference on Linux kernel internals
- [Operating systems repositories — most stars](https://github.com/topics/operating-systems?o=desc&s=stars)

**Checkpoint:** In a Linux VM, navigate files, inspect permissions and processes, and write a shell script that automates a routine task.

## Stage 3: Web and HTTP

Learn how browsers and servers communicate. Study URLs, HTTP methods, status codes, headers, cookies, sessions, HTML, JavaScript, APIs, authentication, and how web applications connect to databases.

- [MDN Learning Area](https://github.com/mdn/learning-area) — examples for learning HTML, CSS, and JavaScript
- [MDN HTTP documentation](https://github.com/mdn/content/tree/main/files/en-us/web/http) — reference material for HTTP requests, responses, headers, caching, and related concepts
- [SQL Murder Mystery](https://github.com/NUKnightLab/sql-mysteries) — self-directed SQL lesson and database investigation exercise
- [Web application security repositories — most stars](https://github.com/topics/web-application-security?o=desc&s=stars)

**Checkpoint:** Use browser developer tools to inspect a request to a local app. Identify its method, URL, status, headers, and any cookie or session behavior. Write a few SQL queries that filter and join tables in the SQL Murder Mystery exercise.

## Stage 4: Programming and Scripting

Start with Python for scripting. Add Bash for automation and C when you are ready to understand lower-level software. The `awesome-*` repositories are reference directories, not courses.

### Learn and practice

- [Learn Python](https://github.com/trekhleb/learn-python) — topic-based examples with explanations and exercises
- [The Algorithms](https://github.com/TheAlgorithms) — algorithms and data structures implemented in multiple languages

### Reference directories

- [Python — awesome-python](https://github.com/vinta/awesome-python)
- [Bash — awesome-bash](https://github.com/awesome-lists/awesome-bash)
- [Shell — awesome-shell](https://github.com/alebcay/awesome-shell)
- [C — awesome-c](https://github.com/oz123/awesome-c)
- [C++ — awesome-cpp](https://github.com/fffaraz/awesome-cpp)
- [Java — awesome-java](https://github.com/akullpp/awesome-java)
- [Rust — awesome-rust](https://github.com/rust-unofficial/awesome-rust)

- [Assembly learning — 0xAX/asm](https://github.com/0xAX/asm) 

**Checkpoint:** Write a Python command-line program that reads and parses a file, handles invalid input, and produces clear output. Save the work with Git.

## Stage 5: Cybersecurity Fundamentals

Learn confidentiality, integrity, availability, authentication, authorization, least privilege, threat modeling, vulnerability management, secure coding, and responsible disclosure.

### Security and secure-coding references

- [OWASP Top 10](https://github.com/OWASP/Top10) — common web application security risks
- [OWASP Cheat Sheet Series](https://github.com/OWASP/CheatSheetSeries) — practical security guidance and prevention practices
- [Awesome Hacking](https://github.com/Hack-with-Github/Awesome-Hacking) — reference directory for security, pentesting, CTF, and research resources
- [Cybersecurity repositories — most stars](https://github.com/topics/cybersecurity?o=desc&s=stars)

### Cryptography: Encoding, Encryption, Decryption, and Steganography

Learn how encoding differs from encryption and hashing, and how steganography hides the presence of data. Practice with toy examples and challenges; do not use homemade cryptography to protect real data.

- [Crypto 101](https://github.com/crypto101/book) — introductory book on core cryptography concepts
- [CryptoBook by CryptoHack](https://github.com/cryptohack/CryptoBook) — community-written material on cryptographic mathematics, symmetric and asymmetric encryption, RSA, hashes, and elliptic curves
- [Practical Cryptography Course](https://github.com/menacit/practical_cryptography_course) — lecture slides on cryptographic primitives and implementation weaknesses; the repository says the course is still in development
- [CryptoHack](https://cryptohack.org/) — interactive challenges on classical and modern cryptography, encryption, decryption, RSA, AES, and elliptic curves; see also [CryptoHack on GitHub](https://github.com/cryptohack)
- [Cryptopals Crypto Challenges](https://cryptopals.com/) — programming exercises about ciphers and cryptographic weaknesses; attempt challenges before reading solutions
- [Cryptopals practice repository](https://github.com/danielt17/Cryptopals-challenges) — community implementations and write-ups; use these after attempting each challenge
- [Steganography CTF](https://github.com/jdtherobot/steganography-ctf) — local exercises involving image metadata, hidden files, and encryption
- [Image Steganography with Python](https://github.com/JayeshSuryavanshi/Image-Steganography-Cybersecurity) — a small least-significant-bit (LSB) image encode/decode example
- [Steganography repositories — most stars](https://github.com/topics/steganography?o=desc&s=stars)

**Checkpoint:** Decode a simple encoded message, complete a toy encryption/decryption exercise with a standard library, and embed then recover a message in a test PNG. Explain how encoding, encryption, hashing, and steganography differ.

## Stage 6: Security Tools

First learn what each tool measures, what its output means, and what its limits are. Use tools only against lab targets or systems in your authorized scope.

### Tool directories

- [HackingTool](https://github.com/Z4nzu/hackingtool) — all-in-one menu and installer that groups tools across security categories; inspect each upstream tool before installing it
- [The Book of Secret Knowledge](https://github.com/trimstray/the-book-of-secret-knowledge) — reference directory for system and network administration
- [Security tools — most stars](https://github.com/topics/security-tools?o=desc&s=stars)

### Network and reconnaissance tools

- [Nmap](https://github.com/nmap/nmap) — network discovery and service auditing
- [Wireshark](https://github.com/wireshark/wireshark) — network packet and protocol analysis
- [Subfinder](https://github.com/projectdiscovery/subfinder) — passive subdomain discovery
- [Nuclei](https://github.com/projectdiscovery/nuclei) — template-based vulnerability scanning
- [ffuf](https://github.com/ffuf/ffuf) — web fuzzing
- [Impacket](https://github.com/fortra/impacket) — Python classes and example tools for network protocols

### Web and application testing tools

- [OWASP ZAP](https://github.com/zaproxy/zaproxy) — web application testing proxy and scanner
- [sqlmap](https://github.com/sqlmapproject/sqlmap) — automated SQL injection testing
- [Metasploit Framework](https://github.com/rapid7/metasploit-framework) — penetration testing framework
- [CyberChef](https://github.com/gchq/CyberChef) — interactive data analysis and encoding/decoding toolkit

### Password, OSINT, and wireless tools

- [Hashcat](https://github.com/hashcat/hashcat) — password recovery and hash auditing in controlled exercises
- [Sherlock](https://github.com/sherlock-project/sherlock) — search for public username matches across social networks
- [Aircrack-ng](https://github.com/aircrack-ng/aircrack-ng) — Wi-Fi security assessment suite for networks you own or are authorized to test

**Checkpoint:** In a lab, choose one tool, explain what it tests and its limitations, run it against the lab target, then verify and document one result.

## Stage 7: Hands-On Lab Practice

Use intentionally vulnerable applications and local targets before attempting any real engagement. The lab repositories are ordered by stars as a rough popularity signal, not a measure of quality; rankings change over time.

### Popular lab repositories, ordered by GitHub stars

- [Vulhub](https://github.com/vulhub/vulhub) — pre-built vulnerable Docker environments with instructions for each lab
- [OWASP Juice Shop](https://github.com/juice-shop/juice-shop) — deliberately insecure web application with CTF-style challenges
- [Damn Vulnerable Web Application (DVWA)](https://github.com/digininja/DVWA) — PHP/MariaDB web app for practicing common vulnerabilities at different difficulty levels
- [OWASP WebGoat](https://github.com/WebGoat/WebGoat) — deliberately insecure application with interactive web security lessons
- [RPISEC Modern Binary Exploitation (MBE)](https://github.com/RPISEC/MBE) — university course with reverse-engineering and binary-exploitation labs; its original VM and toolchain are dated, so use an isolated VM and review setup requirements
- [Metasploitable3](https://github.com/rapid7/metasploitable3) — vulnerable virtual machine designed as a local security-testing target
- [OWASP NodeGoat](https://github.com/OWASP/NodeGoat) — intentionally vulnerable Node.js app for learning OWASP web security risks
- [OWASP crAPI](https://github.com/OWASP/crAPI) — deliberately vulnerable API training app focused on API security risks
- [OWASP Security Shepherd](https://github.com/OWASP/SecurityShepherd) — web and mobile application security training platform with guided levels
- [OWASP RailsGoat](https://github.com/OWASP/railsgoat) — intentionally vulnerable Rails application with tutorials for common web vulnerabilities
- [WebSploit Labs](https://github.com/The-Art-of-Hacking/websploit) — Docker-based collection of vulnerable applications and CTF challenges

### CTF learning material

- [CyLab CTF Primer](https://github.com/CyLabAcademy/ctf-primer) — textbook-style guide organized by common CTF challenge categories
- [Google CTF](https://github.com/google/google-ctf) — challenge source and supporting files from Google's CTF competitions; useful for practicing web, crypto, pwn, and reverse-engineering challenges
- [CTF repositories — most stars](https://github.com/topics/ctf?o=desc&s=stars)

### Specialized hands-on labs, ordered by GitHub stars

These extend the general web and binary labs above into enterprise, cloud, mobile, IoT, and Kubernetes security. The list is ordered by stars as a rough popularity signal; rankings change over time.

- [GOAD (Game of Active Directory)](https://github.com/Orange-Cyberdefense/GOAD) — vulnerable Active Directory environments for authorized practice
- [Kubernetes Goat](https://github.com/madhuakula/kubernetes-goat) — intentionally vulnerable Kubernetes cluster playground
- [CloudGoat](https://github.com/RhinoSecurityLabs/cloudgoat) — vulnerable-by-design AWS scenarios; deploy only in a dedicated test account and clean up resources after practice
- [OWASP IoTGoat](https://github.com/OWASP/IoTGoat) — intentionally vulnerable OpenWrt firmware and IoT security challenges
- [OWASP MASTG Hacking Playground](https://github.com/OWASP/MASTG-Hacking-Playground) — Android and iOS apps for mobile security testing practice

Mobile testing reference: [OWASP MASTG](https://github.com/OWASP/MASTG) — mobile security testing guide and reference, not a lab.

Run vulnerable applications and VMs only in an isolated lab that you control. Do not expose them to the public internet.

**Checkpoint:** Complete one beginner challenge in a local lab. Record the evidence, root cause, impact, and remediation before consulting a walkthrough.

## Stage 8: Penetration Testing

Apply the earlier stages as a controlled, documented assessment. A typical workflow is: confirm written authorization and scope, plan the test, perform scoped reconnaissance, validate findings safely, assess impact, report fixes, and retest when authorized.

### Ethical Hacking Technique Map and GitHub Repositories

This map connects the technique families in your supplied taxonomy to popular GitHub projects, references, and intentionally vulnerable labs. The repository links are curated starting points, not a claim that one project is the absolute most-starred for every narrow technique. Use the **GitHub results sorted by stars** link in each row to see the current ranking; GitHub star counts change continuously.

| Technique family | Techniques covered | Popular repository starting points | GitHub results sorted by stars |
| --- | --- | --- | --- |
| OSINT and reconnaissance | Public-source research, username and subdomain discovery, metadata, technology fingerprinting, attack-surface mapping | [Sherlock](https://github.com/sherlock-project/sherlock), [Amass](https://github.com/owasp-amass/amass), [Subfinder](https://github.com/projectdiscovery/subfinder), [ExifTool](https://github.com/exiftool/exiftool) | [OSINT repositories](https://github.com/search?q=osint&type=repositories&s=stars&o=desc) |
| Network discovery and scanning | Host and port discovery, service identification, DNS/SNMP/SMB/LDAP enumeration, packet and traffic analysis | [Nmap](https://github.com/nmap/nmap), [Wireshark](https://github.com/wireshark/wireshark), [Impacket](https://github.com/fortra/impacket) | [Network-scanning repositories](https://github.com/search?q=network-scanning&type=repositories&s=stars&o=desc) |
| Web application security | SQL injection, XSS, SSRF, access-control flaws, request smuggling, file upload, deserialization, and other web weaknesses | [PayloadsAllTheThings](https://github.com/swisskyrepo/PayloadsAllTheThings) (reference), [OWASP Juice Shop](https://github.com/juice-shop/juice-shop) (lab), [OWASP WebGoat](https://github.com/WebGoat/WebGoat) (lab) | [Web-application-security repositories](https://github.com/search?q=web-application-security&type=repositories&s=stars&o=desc) |
| Password and authentication security | Password policy assessment, hash auditing, password reuse risks, authentication and session weaknesses | [Hashcat](https://github.com/hashcat/hashcat), [John the Ripper](https://github.com/openwall/john), [OWASP Cheat Sheet Series](https://github.com/OWASP/CheatSheetSeries) | [Password-security repositories](https://github.com/search?q=password-security&type=repositories&s=stars&o=desc) |
| Social-engineering awareness | Phishing-awareness exercises and human-risk education | [Gophish](https://github.com/gophish/gophish) — use only for approved awareness simulations | [Security-awareness repositories](https://github.com/search?q=security-awareness&type=repositories&s=stars&o=desc) |
| Active Directory and Windows security | Directory-service assessment, Kerberos and NTLM security, privilege paths, delegation and configuration review | [GOAD](https://github.com/Orange-Cyberdefense/GOAD) (isolated AD lab), [Impacket](https://github.com/fortra/impacket), [BloodHound](https://github.com/SpecterOps/BloodHound) | [Active-Directory-security repositories](https://github.com/search?q=active-directory-security&type=repositories&s=stars&o=desc) |
| Linux security and privilege boundaries | Local enumeration, permissions, sudo, services, scheduled tasks, capabilities, and container boundaries | [PEASS-ng](https://github.com/peass-ng/PEASS-ng), [GTFOBins](https://github.com/GTFOBins/GTFOBins) (reference) | [Linux-privilege-escalation repositories](https://github.com/search?q=linux-privilege-escalation&type=repositories&s=stars&o=desc) |
| Exploit development and binary security | Memory-safety flaws, binary analysis, debugging, and exploit-development fundamentals in educational targets | [RPISEC MBE](https://github.com/RPISEC/MBE) (course/labs), [pwntools](https://github.com/Gallopsled/pwntools), [Ghidra](https://github.com/NationalSecurityAgency/ghidra) | [Binary-exploitation repositories](https://github.com/search?q=binary-exploitation&type=repositories&s=stars&o=desc) |
| Malware analysis and reverse engineering | Static and dynamic analysis, file formats, behavior analysis, YARA rules, and memory forensics | [Ghidra](https://github.com/NationalSecurityAgency/ghidra), [YARA](https://github.com/VirusTotal/yara), [Volatility 3](https://github.com/volatilityfoundation/volatility3) | [Malware-analysis repositories](https://github.com/search?q=malware-analysis&type=repositories&s=stars&o=desc) |
| Wireless security | Wi-Fi security testing, packet analysis, and wireless protocol learning | [Aircrack-ng](https://github.com/aircrack-ng/aircrack-ng), [Wireshark](https://github.com/wireshark/wireshark) | [Wireless-security repositories](https://github.com/search?q=wireless-security&type=repositories&s=stars&o=desc) |
| Cloud security | IAM and storage configuration review, cloud posture assessment, cloud attack simulation in a lab | [Prowler](https://github.com/prowler-cloud/prowler), [CloudGoat](https://github.com/RhinoSecurityLabs/cloudgoat), [Stratus Red Team](https://github.com/DataDog/stratus-red-team) | [Cloud-security repositories](https://github.com/search?q=cloud-security&type=repositories&s=stars&o=desc) |
| API security | BOLA/BFLA, authentication and authorization, rate limits, GraphQL and REST API weaknesses | [OWASP crAPI](https://github.com/OWASP/crAPI) (lab), [OWASP API Security Project](https://github.com/OWASP/API-Security) (reference) | [API-security repositories](https://github.com/search?q=api-security&type=repositories&s=stars&o=desc) |
| Network infrastructure and protocols | Routing, VLAN, DNS, ARP, SNMP, VPN, firewall and load-balancer configuration review | [Wireshark](https://github.com/wireshark/wireshark), [Nmap](https://github.com/nmap/nmap), [Impacket](https://github.com/fortra/impacket) | [Network-security repositories](https://github.com/search?q=network-security&type=repositories&s=stars&o=desc) |
| Cryptography and steganography | Encoding versus encryption, cryptanalysis concepts, implementation weaknesses, hidden-data exercises | [CryptoHack](https://github.com/cryptohack), [Cryptopals](https://github.com/cryptopals), [Steganography CTF](https://github.com/jdtherobot/steganography-ctf) | [Cryptography repositories](https://github.com/search?q=cryptography&type=repositories&s=stars&o=desc) · [Steganography repositories](https://github.com/search?q=steganography&type=repositories&s=stars&o=desc) |
| Post-exploitation validation and detection | Adversary-emulation tests, control validation, detection engineering, incident-response practice | [Atomic Red Team](https://github.com/redcanaryco/atomic-red-team), [MITRE Caldera](https://github.com/mitre/caldera) | [Adversary-emulation repositories](https://github.com/search?q=adversary-emulation&type=repositories&s=stars&o=desc) |
| Mobile application security *(additional area)* | Android/iOS app testing, reverse engineering, storage, authentication, cryptography and network controls | [OWASP MASTG](https://github.com/OWASP/MASTG) — testing guide and reference | [Mobile-application-security repositories](https://github.com/search?q=mobile-application-security&type=repositories&s=stars&o=desc) |
| IoT and firmware security *(additional area)* | Device and firmware security concepts, embedded systems, insecure services and update mechanisms | [OWASP IoTGoat](https://github.com/OWASP/IoTGoat) (lab), [OWASP IoT Security Testing Guide](https://github.com/OWASP/owasp-istg) (reference) | [IoT-security repositories](https://github.com/search?q=iot-security&type=repositories&s=stars&o=desc) |
| Container and Kubernetes security *(additional area)* | Container configuration, Kubernetes RBAC, exposed APIs, secrets and workload isolation | [Kubernetes Goat](https://github.com/madhuakula/kubernetes-goat) (lab), [OWASP Kubernetes Top Ten](https://github.com/OWASP/www-project-kubernetes-top-ten) (reference) | [Kubernetes-security repositories](https://github.com/search?q=kubernetes-security&type=repositories&s=stars&o=desc) |

**Safe practice:** Run vulnerable targets only in an isolated environment you control. Use password-auditing, wireless, cloud, Active Directory, and social-engineering tools only against your own lab or with explicit written authorization and a defined scope. For post-exploitation topics, prioritize emulation and detection exercises such as Atomic Red Team.

### Methodology and learning references

- [Awesome Penetration Testing](https://github.com/enaqx/awesome-pentest) — reference directory for tools, books, courses, and other resources
- [The Art of Hacking — h4cker](https://github.com/The-Art-of-Hacking/h4cker) — cybersecurity, ethical hacking, and bug bounty learning materials
- [Penetration testing repositories — most stars](https://github.com/topics/penetration-testing?o=desc&s=stars)
- [Ethical hacking repositories — most stars](https://github.com/topics/ethical-hacking?o=desc&s=stars)

### Report checklist

- Scope, authorization, and test date
- Finding title and severity with reasoning
- Evidence and reproduction steps within scope
- Impact and affected component
- Recommended remediation
- Retest result, if applicable

**Checkpoint:** Complete a small assessment of a purpose-built lab, then submit a concise report with at least one verified finding and a practical remediation.

### Optional advanced specialization: Reverse Engineering

After building programming, architecture, operating-system, and debugging skills, explore binary analysis in purpose-built labs.

- [Ghidra](https://github.com/NationalSecurityAgency/ghidra) — software reverse engineering
- [radare2](https://github.com/radareorg/radare2) — reverse engineering and binary analysis framework
- [Reverse engineering repositories — most stars](https://github.com/topics/reverse-engineering?o=desc&s=stars)


