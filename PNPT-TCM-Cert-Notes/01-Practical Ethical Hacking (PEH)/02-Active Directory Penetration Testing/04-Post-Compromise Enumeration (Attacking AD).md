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
/usr/bin/ldapdomaindump ldaps://192.168.122.75 -u 'ECORP\EAlderson' -p EA@DU443 -o <output-dir>
```

#### Troubleshooting: ldapdomaindump — MD4 Unsupported Hash Type

##### 1. Problem

Running `ldapdomaindump` against the Domain Controller resulted in:

```
ValueError: unsupported hash type MD4
```

##### 2. Root Cause

Two installations of `ldapdomaindump` existed on the Kali machine:

|Installation|Location|Interpreter|
|---|---|---|
|Older installation|`/usr/local/bin/ldapdomaindump`|Python 2.7|
|System installation|`/usr/bin/ldapdomaindump`|Python 3|

The shell prioritized `/usr/local/bin` over `/usr/bin`, so executing `ldapdomaindump` launched the older Python 2 installation.

The older installation used an outdated Python cryptographic dependency that could not access MD4 support through the system's modern cryptographic backend.

MD4 is required internally by the NTLM authentication implementation.

##### 3. Diagnosis

Identified the executable paths:

```
type -a ldapdomaindump
```

Checked Python versions:

```
python2 --version
python3 --version
```

Verified Python 3 dependencies:

```
python3 -m pip show ldapdomaindump ldap3 pycryptodomex
```

Verified MD4 availability:

```
python3 -c "from Cryptodome.Hash import MD4; print('MD4 support available')"
```

##### 4. Solution

Instead of invoking the ambiguous executable name, explicitly used the Python 3 system installation:

```
/usr/bin/ldapdomaindump
```

This bypassed the obsolete Python 2 executable in `/usr/local/bin`.

##### 5. Working Command

Use the following command for future AD LDAP enumeration:

```
/usr/bin/ldapdomaindump \
  ldaps://<DC-IP> \
  -u '<DOMAIN>\<USERNAME>' \
  -p '<PASSWORD>' \
  -o ./<OUTPUT-DIRECTORY>
```

Example:

```
/usr/bin/ldapdomaindump \
  ldaps://192.168.122.75 \
  -u 'ECORP\EAlderson' \
  -p '<PASSWORD>' \
  -o ./ecorp.local
```

##### 6. Key Takeaway

When multiple versions of a security tool are installed, the executable selected through `$PATH` may not be the intended version.

Use `type -a <tool>` to identify executable conflicts and invoke the correct binary through its absolute path when necessary.

**Resolution:** Successfully executed `ldapdomaindump` using the Python 3 system installation.

# Domain Enumeration with BloodHound
Using **BloodHound** to map Active Directory relationships between users, groups, computers, sessions, and permissions. With data collected through **SharpHound**, it visualizes privilege relationships and identifies potential attack paths for privilege escalation, lateral movement, and domain compromise.

Hands-on: (2026 version)
1. run `bloodhound-setup` and set it up, change the password, update it in `/etc/bhapi/bhapi.json`
2. run `bloodhound-start` and navigate to web interface, put up the credentials
3. run `bloodhound-python`
```bash
bloodhound-python -d ECORP.local -u EAlderson -p EA@DU443 -ns 192.168.122.75 -c all
# This will generate injest files.
```
4. Upload the files in BH web interface.
5. Explore the features... Enumerate the components...
> Tip:
> navigate to `Cypher > Saved Queries` to find pre loaded queries (graph-templates).
> This will help to enumerate efficiently as well

# Domain Enumeration using Plumhound
Using **PlumHound** to analyze BloodHound data and generate reports highlighting Active Directory security weaknesses, risky relationships, excessive privileges, and potential attack paths. It helps prioritize findings and identify privilege escalation opportunities within the domain.
> **bloodhound and Neo4j MUST keep running.**

Refer:
- PlumHound Repo: https://github.com/PlumHound/PlumHound
Hands-on:
1. run following `plumhound` cmd to very things
```bash
python3 PlumHound.py --easy -p neo4j1
```
2. Run, for analysis reports (similar to ldapdomaindump)
```bash
python3 PlumHound.py -x tasks/default.tasks -p neo4j1
```

# Domain Enumeration with PingCastle
Using **PingCastle** to assess Active Directory security posture by auditing domain configurations, privileged accounts, trusts, Group Policy, and common security weaknesses. It generates risk scores and detailed reports that help identify misconfigurations and potential attack paths.


