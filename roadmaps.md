# Cybersecurity Learning Roadmap

## Stage 1 — Computers, Operating Systems, and Tools

- **Computer architecture:** learn binary and hexadecimal, CPU components and registers, instruction cycles, the role of an instruction set architecture (ISA), memory hierarchy and caches, and how programs use memory and execute instructions.
- Learn the basics of hardware, processes, memory, files, permissions, and how applications interact with the operating system.
- **Computer architecture:** learn binary and hexadecimal, CPU components and registers, instruction cycles, the role of an instruction set architecture (ISA), memory hierarchy and caches, and how programs use memory and execute instructions.
- Use the Linux terminal for navigation, search, permissions, processes, services, packages, and logs.
- Get familiar with Windows, PowerShell, users and groups, services, Event Viewer, and Windows logs.
- Use Git, an editor, virtual machines, and snapshots to manage notes, code, and lab environments.
- **Milestone:** Set up Linux and Windows virtual machines, find relevant logs, manage users, and explain file permissions.

## Stage 2 — Computer Networking

- Learn the TCP/IP model, Ethernet, IPv4/IPv6 addressing, subnets, routing, NAT, ports, and firewalls.
- Understand ARP, ICMP, TCP, UDP, DNS, DHCP, HTTP/HTTPS, TLS, and VPNs at a basic level.
- Practice with `ping`, `traceroute`, `ip`, `ss`, `dig`, and Wireshark.
- **Milestone:** Explain the path of a web request and identify protocols in a packet capture.

## Stage 3 — Programming and Development Foundations

- **Python:** data types, functions, modules, file/JSON handling, HTTP, and small automation scripts.
- **Bash or PowerShell:** system operations, pipelines, and basic task automation.
- **Web basics:** HTML, JavaScript, HTTP, APIs, and basic SQL to understand web applications.
- **Java:** syntax, object-oriented programming, collections, exceptions, and the JVM; useful when studying enterprise applications.
- Learn Git, how to read documentation and APIs, basic debugging, and how to write code that is easy to test.
- Get an introduction to C/C++, Rust, and Assembly as appropriate. Study them in depth in a systems security path if needed; mastering all three is not a prerequisite for starting cybersecurity.
- **Milestone:** Write a Python script to process logs or call an API, and build a small application that runs locally.

## Stage 4 — Security Principles and Professional Practice

- Learn confidentiality, integrity, and availability; authentication, authorization, least privilege, and asset management.
- Understand symmetric and asymmetric encryption, hashing, digital signatures, certificates, TLS, and key management at a conceptual level.
- Learn about vulnerabilities, threats, risk, patching, secure configuration, backups, and secrets management.
- Study data classification, threat modeling, vulnerability management, logging, and basic incident response.
- Understand scope, rules of engagement, privacy, and evidence handling. Do not test targets without permission.
- **Milestone:** Assess a lab configuration, describe its risks, and recommend mitigations in priority order.

## Stage 5 — Application Security and Guided Practice

- Understand authentication, sessions and cookies, access control, CORS, APIs, and data flows.
- Study common risk areas: access control, misconfiguration, software supply chain, cryptography, injection, insecure design, authentication, and logging.
- Use Burp Suite or OWASP ZAP to inspect applications in a lab; verify findings and record evidence safely.
- Practice the remediation side too: code review, input validation, dependency and secrets management, and security testing in CI/CD.
- Practice with OWASP Juice Shop, DVWA, or beginner CTFs. For each exercise, record the root cause, impact, and remediation.
- **Milestone:** Complete a lab and write a report that includes scope, safe reproduction steps, impact, and a remediation proposal.

## Stage 6 — Choose a Specialization

Choose one primary path first. You can expand into other areas after completing a practical project.

- **Pentesting/Red Team:** testing methodology, web/API, internal networks, Windows/Active Directory, reporting, and rules of engagement.
- **Blue Team/SOC:** Windows/Linux logs, SIEM, alert triage, detection, investigation, incident response, and basic threat hunting.
- **Cloud Security:** IAM, cloud networking, storage, logging, secrets, containers, and secure configuration on one cloud provider.
- **Application Security/DevSecOps:** threat modeling, secure coding, code review, dependency and supply-chain security, CI/CD, and testing.
- **Reverse Engineering/Systems Security:** C/C++ and memory, x86-64 Assembly, debuggers/disassemblers, executable formats, and program analysis in a lab. Study Rust where it helps with memory safety or building safer tools.
- **Governance, Risk, and Compliance:** risk management, policies, controls, audits, privacy, and communicating risk to an organization.
- **Milestone:** Choose a path, complete a documented lab or project, and identify skill gaps for your target role.

## Stage 7 — Projects, Portfolio, and Continuous Learning

- Build a portfolio with lab notes, original code, diagrams, sanitized sample reports, and instructions for reproducing your environment.
- Practice writing concise reports with evidence, impact, and prioritized remediation recommendations.
- Read official documentation, advisories, and incident reports; check publication dates and verify information before applying it.
- Set learning goals around a specific role and update the roadmap as technology and career goals change.
- **Milestone:** Have at least one project demonstrating skills in your chosen path and a clear plan for further learning.

## Reference Resources

- [OWASP Top 10:2025](https://top10.owasp.org/) — an overview of common web application risk areas.
- [OWASP ASVS](https://asvs.owasp.org/) — requirements for web application security verification; see the project site for the current stable release.
- [NIST NICE Framework](https://www.nist.gov/itl/applied-cybersecurity/nice/nice-framework-resource-center) — reference work roles and skills when choosing a path.
- [The-Art-of-Hacking/h4cker](https://github.com/The-Art-of-Hacking/h4cker)
- [hack-with-github/awesome-hacking](https://github.com/hack-with-github/awesome-hacking) — a resource list; evaluate individual resources before relying on them.
- [Z4nzu/hackingtool](https://github.com/Z4nzu/hackingtool) — a tool collection, not a curriculum; use tools only in an authorized environment.
