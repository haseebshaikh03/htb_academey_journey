# CPTS Remaining Map — live pull 2026-11-01

Path 16 at 85.5%. Source: live Pinia `moduleStore` (`fetchModuleSection`), filtered to questions with **no** stored `userAnswer`. Supersedes the stale IDs in the handoff/quick-submit guide.

Section URL pattern: `https://academy.hackthebox.com/app/module/{moduleId}/section/{sectionId}`

---

## FREE WINS — all questions answered, just click "Mark Complete & Next" (Module 113)
| Section | Title | Answered |
|---------|-------|----------|
| 1091 | Jenkins - Discovery & Enumeration | 1/1 |
| 1092 | Splunk - Discovery & Enumeration | 1/1 |
| 1097 | Attacking Common Applications - Skills Assessment I | 4/4 |
| 1209 | Attacking Drupal | 1/1 |
| 1210 | Attacking Joomla | 1/1 |

Open each, confirm inputs gone, click Mark Complete & Next.

---

## Module 147 — Password Attacks (92.31%) — 2 open questions
- 3714 Attacking Windows Credential Manager — Q3164: password mcharles uses for OneDrive
- 1334 Credential Hunting in Network Shares — Q3170: search additional shares this user can access

## Module 113 — Attacking Common Applications (15.15%) — 23 open sections
- 1100 WordPress Discovery — Q809 flag.txt accessible dir; Q810 another plugin name (3 words); Q811 that plugin version
- 1208 Attacking WordPress — Q807 other user; Q800 that user's password; Q808 system user with /bin/bash; Q812 flag.txt via RCE
- 1095 Joomla Discovery — Q815 admin password
- 1089 Drupal Discovery — Q795 Drupal version (type manually, dotted)
- 1090 Tomcat Discovery — Q817 Tomcat version :8180 (type manually, dotted)
- 1211 Attacking Tomcat — Q821 RCE flag
- 1212 Attacking Jenkins — Q832 RCE flag
- 1213 Attacking Splunk — Q834 flag via RCE
- 1094 PRTG — Q835 RCE flag
- 1214 osTicket — Q823 password found in osTicket
- 1216 GitLab Discovery — Q825 PostgreSQL password in example project
- 1217 Attacking GitLab — Q826 another valid user; Q827 RCE flag
- 2140 Attacking Tomcat CGI — Q1606 user tomcat runs as
- 2166 Shellshock — Q1610 flag
- 2139 Thick Client Apps — Q1611 creds in C:\Apps\Restart-OracleService.exe
- 2164 Web Vulns in Thick-Client — Q1612 IP of eth0 (ServerS...)
- 2134 ColdFusion Discovery — Q1609 protocol on port 5500
- 2135 Attacking ColdFusion — Q1591 user ColdFusion runs as
- 2152 IIS Tilde Enumeration — Q1608 full .aspx filename Gobuster found
- 2153 Attacking LDAP — Q1607 site "Powered by" after login bypass
- 2160 Web Mass Assignment — Q1615 parameter in app source
- 2154 Apps Connecting to Services — Q1613 creds for local DB instance
- 1102 Other Notable Apps — Q836 running application; Q837 RCE flag

## Module 51 — Linux PrivEsc (53.57%) — 13 sections, 1 open Q each (SSH, read flag)
- 1845 Escaping Restricted Shells — Q1799
- 470 Special Permissions — Q107 (setgid file)
- 471 Sudo Rights Abuse — Q108 (command as root)
- 1844 Capabilities — Q1800
- 468 Vulnerable Services — Q104
- 469 Cron Job Abuse — Q105
- 1588 LXD — Q1801
- 2411 Docker — Q1909
- 1589 Logrotate — Q1802
- 478 Miscellaneous Techniques — Q112 (NFS export)
- 1590 Sudo — Q1803
- 1591 Polkit — Q1804
- 1597 Dirty Pipe — Q1805

SSH: htb-student / HTB_@cademy_stdnt!

## Module 67 — Windows PrivEsc (36.36%) — 21 sections, 40 open questions
- 642 SeTakeOwnershipPrivilege — Q653
- 601 Windows Built-in Groups (SeBackupPrivilege) — Q654
- 602 Event Log Readers — Q655
- 603 DnsAdmins — Q656
- 605 Print Operators — Q625
- 606 Server Operators — Q658
- 626 User Account Control — Q659 (reverse shell)
- 628 Weak Permissions — Q660
- 627 Kernel Exploits — Q661
- 910 Vulnerable Services — Q662
- 640 Credential Hunting — Q626 file w/ password; Q627 connect as bob, decrypt
- 639 Other Files — Q628
- 638 Further Credential Theft — Q565; Q629 RDP creds to WE...; Q630 root password; Q631 ftp.ilfreight password
- 2502 Citrix Breakout — Q1943 user flag (pmorgan\Downloads); Q1947 Administrator flag
- 630 Interacting with Users — Q633
- 1637 Pillaging — Q1296 config file; Q1297 Grace slacktestapp cookies; Q1298 Jeff via RDP password; Q1299 restore directory
- 635 Miscellaneous Techniques — Q634
- 912 Windows Server — Q663
- 913 Windows Desktop Versions — Q664 (SYSTEM)
- 637 Skills Assessment Part I — Q670 two KBs; Q666 ldapadmin password; Q665 flag.txt; Q671 confidential file
- 928 Skills Assessment Part II — Q667 iamtheadmin creds; Q669 SYSTEM flag; Q672 disabled local admin user

RDP creds per section: CPTS_Quick_Submit_Guide.md

## Module 163 — Attacking Enterprise Networks (42.86%) — 8 sections, 11 open questions
- 1544 Web Enum & Exploitation (3 of 9 open) — Q1241 HTTP verb tampering flag; Q1243 "status" DB password; Q1245 SSRF-to-LFR flag
- 1546 Initial Access — Q1248 flag.txt /home/srvadm
- 1555 Post-Exploitation Persistence — Q1249 escalate + flag
- 1547 Internal Info Gathering — Q1250 mount NFS share, flag.txt
- 1554 Exploitation & Priv Esc — Q1251 escalate DEV01, Administrator flag
- 1549 Lateral Movement — Q1252 escalate MS01, flag
- 1550 Active Directory Compromise — Q1254 authenticate to DC as Domain Admin, flag
- 1551 Post-Exploitation — Q1255 MGMT01 user flag; Q1256 root on MGMT01, flag

---

## Totals
| Module | % | Open sections | Open questions |
|--------|----|--------------|----------------|
| 147 Password Attacks | 92.31 | 2 | 2 |
| 113 Common Apps | 15.15 | 23 (+5 ready-to-mark) | ~44 |
| 51 Linux PrivEsc | 53.57 | 13 | 13 |
| 67 Windows PrivEsc | 36.36 | 21 | 40 |
| 163 Enterprise Networks | 42.86 | 8 | 11 |

Nearly every remaining question needs a spawned target + hands-on exploitation. Static/guessable answers exhausted.
