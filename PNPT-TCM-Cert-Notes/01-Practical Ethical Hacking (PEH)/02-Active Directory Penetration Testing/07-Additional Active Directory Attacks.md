# Abusing ZeroLogon
ZeroLogon (CVE-2020-1472) is a critical Netlogon protocol vulnerability that exploits weak cryptographic authentication to reset a Domain Controller's machine account password without valid credentials. Successful exploitation can allow an attacker to compromise the Domain Controller, extract the `NTDS.dit` database, and potentially gain complete domain control.

**Note:** Exploitation can trigger critical security alerts and SIEM/EDR detections. It can also disrupt domain authentication by changing the Domain Controller's machine account password.

**Resources:**
1. What is ZeroLogon? : https://www.trendmicro.com/en_us/what-is/zerologon.html
2. dirkjanm CVE-2020-1471 repo : https://github.com/dirkjanm/CVE-2020-1472
3. bvcyber ZeroLogon Checker repo : https://github.com/bvcyber/CVE-2020-1472

# PrintNightmare (CVE-2021-34527)
PrintNightmare (CVE-2021-34527) is a Windows Print Spooler vulnerability that can allow remote code execution or local privilege escalation through malicious printer drivers and RPC functionality. Successful exploitation can provide SYSTEM-level access on vulnerable systems, potentially enabling further Active Directory compromise.

**Note:** Exploitation may trigger EDR/AV alerts and SIEM detections, particularly through suspicious Print Spooler activity and printer-driver installation.

**Resources:**
1. cube0x0 RCE repo : https://github.com/cube0x0/CVE-2021-1675
2. calebstewart LPE repo : https://github.com/calebstewart/CVE-2021-1675

---
# Active Directory Case Studies
#### Case Study #1 - `You Spent How Much on Security??`
**Link :** https://tcm-sec.com/pentest-tales-001-you-spent-how-much-on-security

####  Case Study #2 - `Digging Deep`
**Link :** https://tcm-sec.com/pentest-tales-002-digging-deep
#### Case Study #3 - ``




