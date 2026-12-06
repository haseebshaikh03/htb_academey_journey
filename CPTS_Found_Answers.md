# CPTS Path - Found Answers (Compiled from Writeups)

> Note: Many questions produce dynamic flags per target spawn. Multiple answer variants listed where found.
> Questions not listed here had NO answers found in any accessible source.

---

## Active Directory Enumeration & Attacks (Module 143)

### ACL Enumeration (Section 1485)
* Q2 (PowerView flag for ObjectAceType readable): **-ResolveGUIDs**

### Privileged Access (Section 1275)
* Q2 (host via WinRM): **ACADEMY-EA-DB01**

### Attacking Domain Trusts - Child -> Parent (Section 1457)
* Q1 (child domain SID): **S-1-5-21-2806153819-209893948-922872689**
* Q2 (Enterprise Admins SID): **S-1-5-21-3842939050-3880317879-2865463114-519**

### Known Credentials (from walkthrough commands, useful for interactive sections):
- htb-student / HTB_@cademy_stdnt! (SSH)
- htb-student / Academy_student_AD! (RDP)
- forend / Klmcargo2
- wley / transporter@4
- backupagent / h1backup55
- svc_qualys / security#1
- sgage / Welcome1
- dbranch / Winter2022
- damundsen / Pwn3d_by_ACLs!
- damundsen SQL: SQL1234!
- sa (database): ILFREIGHTDB01!
- LOGISTICS krbtgt NT hash: 9d765b482771505cbe97411065964d5f

---

## Windows Privilege Escalation (Module 67)

### Situational Awareness (Section 927)
* Q2 (executable blocked by AppLocker besides cmd.exe): **powershell.exe**

### Pillaging (Section 1637)
* Q1 (app for managing remote systems): **mRemoteNG**

### Known RDP Credentials per section:
- Most sections: htb-student / HTB_@cademy_stdnt!
- SeImpersonate (607): sql_dev / Str0ng_P@ssw0rd!
- SeDebugPrivilege (631): jordan / HTB_@cademy_j0rdan!
- SeBackupPrivilege (601): svc_backup / HTB_@cademy_stdnt!
- Event Log Readers (602): logger / HTB_@cademy_stdnt!
- DnsAdmins (603): netadm / HTB_@cademy_stdnt!
- Print Operators (605): printsvc / HTB_@cademy_stdnt!
- Server Operators (606): server_adm / HTB_@cademy_stdnt!
- UAC (626): sarah / HTB_@cademy_stdnt!
- Credential Hunting (640) Q2: bob / Str0ng3ncryptedP@ss!
- Further Credential Theft (638) Q1: jordan / HTB_@cademy_j0rdan!
- Pillaging (1637): Peter / Bambi123

---

## Attacking Common Applications (Module 113)

### Application Discovery & Enumeration (Section 1088)
* Q1 (.db filename EyeWitness creates): **ew.db**
* Q2 (aquatone_report.html header, 3 words case sensitive): **Pages by Similarity**

### Tomcat - Discovery & Enumeration (Section 1090)
* Q2 (role of admin user in config): **manager-gui**

### Skills Assessment I (Section 1097)
* Q1 (vulnerable application): **Tomcat** (or Apache Tomcat)
* Q2 (port): **8080**
* Q3 (version): **9.0.0.M1**
* Q4 (flag): **f55763d31a8f63ec935abd07aee5d3d0**

### Skills Assessment II (Section 1108)
* Q1 (WordPress URL): **http://blog.inlanefreight.local**
* Q3 (FQDN third vhost): **monitoring.inlanefreight.local**
* Q4 (application, one word): **Nagios**
* Q5 (admin password): **oilaKglm7M09@CPL&^lC**
* Q6 (flag): **afe377683dce373ec2bf7eaf1e0107eb**

### Skills Assessment III (Section 2175)
* Q1 (hardcoded password in MultimasterAPI.dll): **D3veL0pM3nT!**

---

## Attacking Enterprise Networks (Module 163)

### External Information Gathering (Section 1543)
* Q1 (non-standard service banner, word_word_word): **1337_HTB_DNS**
* Q2 (DNS Zone Transfer flag): **HTB{DNs_ZOn3_Tr@nsf3r}**
  - Alt: **HTB{dbca4dc5d99cdb3311404ea74921553c}**
* Q3 (FQDN of subdomain): **flag.inlanefreight.local**
* Q4 (additional vhost, one word): **monitoring**

### Service Enumeration & Exploitation (Section 1545)
* Q1 (flag): **HTB{0eb0ab788df18c3115ac43b1c06ae6c4}**

### Web Enumeration & Exploitation (Section 1544)
* Q1 (IDOR flag): **HTB{8f40ecf17f681612246fa5728c159e46}**
* Q2 (HTTP verb tampering flag): **HTB{4lw4y5_c0v3r_4ll_v3rb5}**
* Q3 (WordPress flag/DB password): **W0rdpr3ss_sekur1ty!**
* Q5 (cookie stealing / John user flag): **HTB{1nS3cuR3_c00k135}**
* Q6 (SSRF flag): **HTB{bdd8a93aff53fd63a0a14de4eba4cbc1}**
* Q8 (XXE flag): **HTB{32596e8376077c3ef8d5cf52f15279ba}**

### Post-Exploitation Persistence (Section 1555)
* Q1 (/root flag): **HTB{PeopleReuse_PWsEverywhere!}**

### Lateral Movement (Section 1549)
* Q1 (backupadm password): **!qazXSW@**
* Q2 (backupjob Kerberoast password): **lucky7**
* Q3 (MS01 flag or related): **Ftpuser!** (ftp password, may map to Q3 or Q4)
* Q4 (mpalledorous NTLMv2 cracked): **1squints2**

### Active Directory Compromise (Section 1550)
* Q1 (ttimmons Kerberoast password): **Repeat09**

### Post-Exploitation (Section 1551)
* Q2 (MGMT01 root flag, possible): **HTB{3xpl0i7iNG_Py7h0n_lI8R4ry_HIjiNX}**

### Additional Known Credentials (for interactive sections):
- srvadm: ILFreightnixadm!
- hporter: Gr8hambino!
- ssmalls: Str0ngpass86!
- Administrator (DNN): D0tn31Nuk3R0ck$$@123
- ilfserveradm: Sys26Admin
- mssqladm: DBAilfreight1!
- frontdesk: ILFreightLobby!
- kdenunez: Welcome1
- mmertle: Welcome1
- admin (monitoring): 12qwaszx
- ilfreightwp: password1

---

## Summary

| Module | Questions Found | Questions Remaining |
|--------|----------------|-------------------|
| Password Attacks (147) | 0 | 2 |
| AD Enum & Attacks (143) | 3 static | ~27 target-dependent |
| Linux PrivEsc (51) | 0 | 17 (all target-dependent) |
| Windows PrivEsc (67) | 2 static | ~38 target-dependent |
| Attacking Common Apps (113) | 10 | ~40 target-dependent |
| Enterprise Networks (163) | ~18 | ~7 target-dependent |

**Total answers found: ~33 out of ~130+ questions**
Most remaining require spawning target VMs and performing actual exploitation.
