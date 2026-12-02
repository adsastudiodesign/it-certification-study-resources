# CISSP Domain Checklist

The whole CISSP field, organised by the exam's eight domains. Tick a topic only when you can explain it out loud, from memory — and, in the management-heavy domains, say what a security leader would *decide* about it, not just what it is. CISSP questions test judgment at the manager's desk: the best answer is usually the one that protects the business, in the right order, within policy.

## Domain 1 — Security and Risk Management

- [ ] The CIA triad plus authenticity, non-repudiation, and the Parkerian hexad — and which control protects which property
- [ ] Governance: how strategy, policies, standards, procedures, and guidelines cascade — and who owns each layer
- [ ] Legal families: criminal, civil, and administrative law; intellectual property (copyright, trademark, patent, trade secret); privacy law in outline
- [ ] Compliance and regulation: what drives a control — law, contract, or policy — and how you prove each one
- [ ] Ethics: the ISC2 Code of Ethics canons, in order, and how they resolve a conflict of interest
- [ ] Risk management end to end: asset valuation, threat and vulnerability analysis, exposure factor, and the quantitative chain SLE → ARO → ALE
- [ ] Risk treatment decisions: mitigate, transfer, avoid, accept — who signs acceptance, and when acceptance is never allowed
- [ ] Qualitative vs quantitative assessment: when each is used and what each produces
- [ ] Business continuity foundations: the BIA, impact categories, MTD, RTO, RPO, and how the numbers set the recovery strategy
- [ ] Personnel security: screening, onboarding, transfers, offboarding, NDAs, separation of duties, mandatory vacations, job rotation
- [ ] Threat modelling in outline: STRIDE, PASTA, and where modelling sits in a programme
- [ ] Security awareness and training: the difference between awareness, training, and education — and measuring whether any of it worked

**Acronyms to own in this domain:** CIA · SLE · ARO · ALE · BIA · MTD · RTO · RPO · NDA · STRIDE

## Domain 2 — Asset Security

- [ ] Data classification: classification levels, who classifies (owner vs custodian vs user), and what a label obliges the organisation to do
- [ ] Data states and handling: at rest, in transit, in use — and the protection each state demands
- [ ] Asset lifecycle: acquisition, use, archival, and disposal — including media sanitisation (clear, purge, destroy) and when each is enough
- [ ] Retention: what the law, the contract, and the business each require — and destroying data on schedule, not forever
- [ ] Privacy in the data lifecycle: collection limitation, purpose specification, PII and PHI handling, data subject rights in outline
- [ ] Protecting stored data: encryption, tokenisation, masking, and the key-management duty that travels with all three

**Acronyms to own in this domain:** PII · PHI · DLP · DRM · GDPR

## Domain 3 — Security Architecture and Engineering

- [ ] Security models: Bell-LaPadula (confidentiality), Biba (integrity), Clark-Wilson, Brewer-Nash — which property each protects and the rule each enforces
- [ ] Evaluation and assurance: Common Criteria in outline, certification vs accreditation, and what an EAL does and does not promise
- [ ] System architecture: trusted computing base, security kernel, reference monitor, rings of protection, open vs closed systems
- [ ] Cryptography: symmetric vs asymmetric, block cipher modes (why ECB leaks patterns), hashing, digital signatures, certificates and PKI end to end
- [ ] Cryptographic attacks in outline: brute force, birthday, rainbow tables, side channels — and the defence each one implies
- [ ] Site and facility design: CPTED, defence in depth at the fence line, mantraps, bollards, Faraday cages, TEMPEST in outline
- [ ] Fire and environment: detection and suppression classes, HVAC, water and power risks, clean-agent systems
- [ ] Physical access control: badges, biometrics, locks, guards, CCTV — layered, logged, and reviewed

**Acronyms to own in this domain:** TCB · PKI · CA · EAL · CPTED · HVAC

## Domain 4 — Communication and Network Security

- [ ] The OSI and TCP/IP models cold — which protocol, attack, and control lives at which layer
- [ ] Network segmentation: VLANs, microsegmentation, screened subnets, jump servers, air gaps — and the traffic each one stops
- [ ] Secure protocols and their insecure ancestors: HTTPS/TLS, SFTP, FTPS, LDAPS, DNSSEC, SNMPv3, secure email (S/MIME, DKIM, SPF, DMARC)
- [ ] Remote access: VPN families (IPsec, TLS), split vs full tunnel, RADIUS and TACACS+ in their proper roles
- [ ] Wireless security: WPA2 vs WPA3, enterprise authentication (802.1X/EAP), rogue APs and evil twins
- [ ] Network attacks and their counters: on-path, spoofing, amplification, DDoS families, and where detection sits
- [ ] Firewalls and proxies by generation: packet filter, stateful, application proxy, NGFW — and rule-base hygiene
- [ ] Voice and multimedia in outline: VoIP risks, SRTP, and why convergence widened the attack surface

**Acronyms to own in this domain:** OSI · VLAN · VPN · IPsec · TLS · RADIUS · TACACS+ · NGFW · DDoS

## Domain 5 — Identity and Access Management

- [ ] Identity lifecycle: provisioning, review and recertification, transfers, deprovisioning — and why the last one is time-critical
- [ ] Authentication factors and methods: passwords and their limits, MFA, biometrics and their error rates (FAR, FRR, CER), tokens, smart cards
- [ ] Access control models: RBAC, ABAC, rule-based, MAC, DAC — which fits which problem, and least privilege and separation of duties across all of them
- [ ] Kerberos end to end: AS, TGS, tickets, session keys — and its known weaknesses
- [ ] Federation and SSO: SAML, OAuth 2.0, OpenID Connect — who asserts identity, who grants access, and what a token actually is
- [ ] Directory and account management: LDAP in outline, privileged access management, credential vaulting, just-in-time access
- [ ] Physical identity: badge systems, visitor control, tailgating and piggybacking counters

**Acronyms to own in this domain:** IAM · MFA · RBAC · ABAC · MAC · DAC · SAML · OIDC · FAR · FRR · PAM

## Domain 6 — Security Assessment and Testing

- [ ] Assessment families: vulnerability scanning vs penetration testing vs full audits — scope, permission, and what each can and cannot find
- [ ] Penetration test process: rules of engagement, recon, enumeration, exploitation, reporting — and the legal line never to cross
- [ ] Knowledge levels: zero (black box), partial (grey box), full (white box) — and how the level changes the test's value
- [ ] Vulnerability management as a programme: scanning cadence, credentialed vs non-credentialed scans, CVSS scoring, remediation SLAs, exception handling
- [ ] Testing the rest of the programme: log review, code review, interface and API testing, misuse-case testing, account audits
- [ ] Social engineering assessments: phishing and pretexting tests, their ethics, and what a result obliges the programme to fix
- [ ] Reporting: findings written for the audience that must act — severity, evidence, and a remediation the owner can schedule

**Acronyms to own in this domain:** CVE · CVSS · SLA · ROE

## Domain 7 — Security Operations

- [ ] Incident response in order: preparation, detection, analysis, containment, eradication, recovery, lessons learned — and what happens at each hand-off
- [ ] Digital forensics: order of volatility (cache → RAM → disk → logs → archival media), imaging, hashing, chain of custody, legal hold
- [ ] Logging and monitoring: SIEM and SOAR roles, what to log, alert tuning, and protecting the logs themselves
- [ ] Hardening and baselines: configuration management, patch management, change control — and emergency change without chaos
- [ ] Resilience in operations: backups (full, incremental, differential), restoration testing, RAID, clustering, hot/warm/cold sites against the Domain 1 numbers
- [ ] Disaster recovery execution: declaration, activation, the DR plan's order of operations, and testing types (tabletop, walkthrough, simulation, parallel, full interruption)
- [ ] Resource and asset operations: media management, endpoint protection (EDR/XDR), DLP in operations, physical security operations day to day
- [ ] Foundational operations concepts: need-to-know, least privilege in daily work, privileged-entity controls, job rotation as a detective control

**Acronyms to own in this domain:** SIEM · SOAR · EDR · XDR · DR · IR

## Domain 8 — Software Development Security

- [ ] The SDLC with security at every phase: requirements, design, development, testing, deployment, operations, disposal — and the gate at each
- [ ] Development models in outline: waterfall, agile, DevOps and DevSecOps — where security work lands in each
- [ ] Secure coding: input validation, output encoding, parameterised queries, error handling that does not leak, safe session management
- [ ] The classic application attacks: injection, XSS, CSRF, broken access control, insecure deserialisation — cause, effect, and the coding defence
- [ ] Code assurance: peer review, static vs dynamic analysis (SAST/DAST), fuzzing, signed code, and protecting the repository
- [ ] Databases in outline: aggregation, inference, polyinstantiation, and transactional integrity
- [ ] Change and release: version control, build integrity, separation of environments, and who may promote code to production
- [ ] Maturity models in outline: what a capability maturity model measures and why an examiner expects you to know it exists

**Acronyms to own in this domain:** SDLC · SAST · DAST · XSS · CSRF · CI/CD

---

*This checklist is part of the free study resources from **Mastering Careers & Skills**, drawn from the structure of our complete book **Certified Information Systems Security Professional (CISSP) — The Complete Information Security Course** — all eight domains taught from the ground up, with explained practice questions, a diagnostic, and full-length practice forms. **Read Chapter 1 free:** https://careersskillsbooks.com/book/cissp/*

*An independent study resource. Not affiliated with, sponsored by, or endorsed by ISC2.*
