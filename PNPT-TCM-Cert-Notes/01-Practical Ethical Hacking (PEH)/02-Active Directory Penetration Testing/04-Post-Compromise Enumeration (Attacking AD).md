# Introduction
Performing systematic enumeration after **gaining an initial foothold** in an Active Directory environment to identify domain users, groups, computers, trusts, privileges, sessions, and security misconfigurations. Tools like **BloodHound, SharpHound, and PowerView** help map relationships and uncover potential privilege escalation and lateral movement paths.

Tools used:
- Bloodhound
- Plumhound
- Ldapdomaindump
- PingCastle

# Domain Enumeration with Ldapdomaindump
Using **ldapdomaindump** to query Active Directory through LDAP and extract domain information such as users, groups, computers, group memberships, and domain policies. It generates structured HTML, JSON, and CSV reports to help map the domain environment and identify potential attack paths.

Hands-on:
```bash
ldapdomaindump ldaps://192.168.122.11 -u 'ECORP\EAlderson' -p EA@DU443 -o <output-dir>


```