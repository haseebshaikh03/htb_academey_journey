# CPTS Path - Pending Questions

---

## Password Attacks (Module 147)
Module: https://academy.hackthebox.com/app/module/147

### Attacking Windows Credential Manager (Section 3714)
Section: https://academy.hackthebox.com/app/module/147/section/3714
* Q1: What is the password mcharles uses for OneDrive?

### Credential Hunting in Network Shares (Section 1334)
Section: https://academy.hackthebox.com/app/module/147/section/1334
* Q2: As this user, search through the additional shares they have access to and identify the password of a domain administrator. What is it?

---

## Linux Privilege Escalation (Module 51)
Module: https://academy.hackthebox.com/app/module/51

### Escaping Restricted Shells (Section 1845)
Section: https://academy.hackthebox.com/app/module/51/section/1845
* Q1: Use different approaches to escape the restricted shell and read the flag.txt file. Submit the contents as the answer.

### Special Permissions (Section 470)
Section: https://academy.hackthebox.com/app/module/51/section/470
* Q2: Find a file with the setgid bit set that was not shown in the section command output (full path to the binary).

### Sudo Rights Abuse (Section 471)
Section: https://academy.hackthebox.com/app/module/51/section/471
* Q1: What command can the htb-student user run as root?

### Capabilities (Section 1844)
Section: https://academy.hackthebox.com/app/module/51/section/1844
* Q1: Escalate the privileges using capabilities and read the flag.txt file in the "/root" directory. Submit its contents as the answer.

### Vulnerable Services (Section 468)
Section: https://academy.hackthebox.com/app/module/51/section/468
* Q1: Connect to the target system and escalate privileges using the Screen exploit. Submit the contents of the flag.txt file in the /root/screen_flag directory.

### Cron Job Abuse (Section 469)
Section: https://academy.hackthebox.com/app/module/51/section/469
* Q1: Connect to the target system and escalate privileges by abusing a cron job. Submit the contents of the flag.txt file in the /root/cron_flag directory.

### LXD (Section 1588)
Section: https://academy.hackthebox.com/app/module/51/section/1588
* Q1: Escalate the privileges and submit the contents of flag.txt as the answer.

### Docker (Section 2411)
Section: https://academy.hackthebox.com/app/module/51/section/2411
* Q1: Escalate the privileges on the target and obtain the flag.txt in the root directory. Submit the contents as the answer.

### Logrotate (Section 1589)
Section: https://academy.hackthebox.com/app/module/51/section/1589
* Q1: Escalate the privileges and submit the contents of flag.txt as the answer.

### Miscellaneous Techniques (Section 478)
Section: https://academy.hackthebox.com/app/module/51/section/478
* Q1: Review the NFS server's export list and find a directory holding a flag.

### Sudo (Section 1590)
Section: https://academy.hackthebox.com/app/module/51/section/1590
* Q1: Escalate the privileges and submit the contents of flag.txt as the answer.

### Polkit (Section 1591)
Section: https://academy.hackthebox.com/app/module/51/section/1591
* Q1: Escalate the privileges and submit the contents of flag.txt as the answer.

### Dirty Pipe (Section 1597)
Section: https://academy.hackthebox.com/app/module/51/section/1597
* Q1: Escalate the privileges and submit the contents of flag.txt as the answer.

---

## Windows Privilege Escalation (Module 67)
Module: https://academy.hackthebox.com/app/module/67

### SeTakeOwnershipPrivilege (Section 642)
Section: https://academy.hackthebox.com/app/module/67/section/642
* Q1: Leverage SeTakeOwnershipPrivilege rights over the file located at "C:\TakeOwn\flag.txt" and submit the contents.

### Windows Built-in Groups (Section 601)
Section: https://academy.hackthebox.com/app/module/67/section/601
* Q1: Leverage SeBackupPrivilege rights and obtain the flag located at c:\Users\Administrator\Desktop\SeBackupPrivilege\flag.txt

### Event Log Readers (Section 602)
Section: https://academy.hackthebox.com/app/module/67/section/602
* Q1: Using the methods demonstrated in this section find the password for the user mary.

### DnsAdmins (Section 603)
Section: https://academy.hackthebox.com/app/module/67/section/603
* Q1: Leverage membership in the DnsAdmins group to escalate privileges. Submit the contents of the flag located at c:\Users\Administrator\Desktop\DnsAdmins\flag.txt

### Print Operators (Section 605)
Section: https://academy.hackthebox.com/app/module/67/section/605
* Q1: Follow the steps in this section to escalate privileges to SYSTEM, and submit the contents of the flag.txt file on administrator's Desktop.

### Server Operators (Section 606)
Section: https://academy.hackthebox.com/app/module/67/section/606
* Q1: Escalate privileges using the methods shown in this section and submit the contents of the flag located at c:\Users\Administrator\Desktop\ServerOperators\flag.txt

### User Account Control (Section 626)
Section: https://academy.hackthebox.com/app/module/67/section/626
* Q1: Follow the steps in this section to obtain a reverse shell connection with normal user privileges and another which bypasses UAC. Submit the contents of flag.txt on the sarah user's Desktop when finished.

### Weak Permissions (Section 628)
Section: https://academy.hackthebox.com/app/module/67/section/628
* Q1: Escalate privileges on the target host using the techniques demonstrated in this section. Submit the contents of the flag in the WeakPerms folder on the Administrator Desktop.

### Kernel Exploits (Section 627)
Section: https://academy.hackthebox.com/app/module/67/section/627
* Q1: Try out the 3 examples in this section to escalate privileges to NT AUTHORITY\SYSTEM on the target host. Submit the contents of the flag on the Administrator Desktop.

### Vulnerable Services (Section 910)
Section: https://academy.hackthebox.com/app/module/67/section/910
* Q1: Work through the steps above to escalate privileges on the target system using the Druva inSync flaw. Submit the contents of the flag in the VulServices folder on the Administrator Desktop.

### Credential Hunting (Section 640)
Section: https://academy.hackthebox.com/app/module/67/section/640
* Q1: Search the file system for a file containing a password. Submit the password as your answer.
* Q2: Connect as the bob user and practice decrypting the credentials in the pass.xml file. Submit the contents of the flag.txt on the desktop once you are done.

### Other Files (Section 639)
Section: https://academy.hackthebox.com/app/module/67/section/639
* Q1: Using the techniques shown in this section, find the cleartext password for the bob_adm user on the target system.

### Further Credential Theft (Section 638)
Section: https://academy.hackthebox.com/app/module/67/section/638
* Q1: Using the techniques covered in this section, retrieve the sa password for the SQL01.inlanefreight.local user account.
* Q2: Which user has credentials stored for RDP access to the WEB01 host?
* Q3: Find and submit the password for the root user to access https://vc01.inlanefreight.local/ui/login
* Q4: Enumerate the host and find the password for ftp.ilfreight.local

### Citrix Breakout (Section 2502)
Section: https://academy.hackthebox.com/app/module/67/section/2502
* Q1: Submit the user flag from C:\Users\pmorgan\Downloads
* Q2: Submit the Administrator's flag from C:\Users\Administrator\Desktop

### Interacting with Users (Section 630)
Section: https://academy.hackthebox.com/app/module/67/section/630
* Q1: Using the techniques in this section obtain the cleartext credentials for the SCCM_SVC user.

### Pillaging (Section 1637)
Section: https://academy.hackthebox.com/app/module/67/section/1637
* Q1: Access the target machine using Peter's credentials and check which applications are installed. What's the application installed used to manage and connect to remote systems?
* Q2: Find the configuration file for the application you identify and attempt to obtain the credentials for the user Grace. What is the password for the local account, Grace?
* Q3: Log in as Grace and find the cookies for the slacktestapp.com website. Use the cookie to log in into slacktestapp.com from a browser within the RDP session and submit the flag.
* Q4: Log in as Jeff via RDP and find the password for the restic backups. Submit the password as the answer.
* Q5: Restore the directory containing the files needed to obtain the password hashes for local users. Submit the Administrator hash as the answer.

### Miscellaneous Techniques (Section 635)
Section: https://academy.hackthebox.com/app/module/67/section/635
* Q1: Using the techniques in this section, find the cleartext password for an account on the target host.

### Windows Privilege Escalation - Skills Assessment I (Section 912)
Section: https://academy.hackthebox.com/app/module/67/section/912
* Q1: Obtain a shell on the target host, enumerate the system and escalate privileges. Submit the contents of the flag.txt file on the Administrator Desktop.

### Windows Privilege Escalation - Skills Assessment II (Section 913)
Section: https://academy.hackthebox.com/app/module/67/section/913
* Q1: Enumerate the target host and escalate privileges to SYSTEM. Submit the contents of the flag on the Administrator Desktop.

### Windows Privilege Escalation - Skills Assessment III (Section 637)
Section: https://academy.hackthebox.com/app/module/67/section/637
* Q1: Which two KBs are installed on the target system? (Answer format: 3210000&3210060)
* Q2: Find the password for the ldapadmin account somewhere on the system.
* Q3: Escalate privileges and submit the contents of the flag.txt file on the Administrator Desktop.
* Q4: After escalating privileges, locate a file named confidential.txt. Submit the contents of this file.

### Windows Privilege Escalation - Skills Assessment IV (Section 928)
Section: https://academy.hackthebox.com/app/module/67/section/928
* Q1: Find left behind cleartext credentials for the iamtheadministrator domain admin account.
* Q2: Escalate privileges to SYSTEM and submit the contents of the flag.txt file on the Administrator Desktop.
* Q3: There is 1 disabled local admin user on this system with a weak password that may be used to access other systems in the network and is worth reporting to the client. After escalating privileges retrieve the NTLM hash for this user and crack it offline. Submit the cleartext password for this account.

---

## Attacking Common Applications (Module 113)
Module: https://academy.hackthebox.com/app/module/113

### Application Discovery & Enumeration (Section 1088)
Section: https://academy.hackthebox.com/app/module/113/section/1088
* Q1: Use what you've learned from this section to generate a report with EyeWitness. What is the name of the .db file EyeWitness creates in the inlanefreight_eyewitness folder? (Format: filename.db)
* Q2: What does the header on the title page say when opening the aquatone_report.html page with a web browser? (Format: 3 words, case sensitive)

### WordPress - Discovery & Enumeration (Section 1100)
Section: https://academy.hackthebox.com/app/module/113/section/1100
* Q1: Enumerate the host and find a flag.txt flag in an accessible directory.
* Q2: Perform manual enumeration to discover another installed plugin. Submit the plugin name as the answer (3 words).
* Q3: Find the version number of this plugin. (i.e., 4.5.2)

### Attacking WordPress (Section 1208)
Section: https://academy.hackthebox.com/app/module/113/section/1208
* Q1: Perform user enumeration against http://blog.inlanefreight.local. Aside from admin, what is the other user present?
* Q2: Perform a login bruteforcing attack against the discovered user. Submit the user's password as the answer.
* Q3: Using the methods shown in this section, find another system user whose login shell is set to /bin/bash.
* Q4: Following the steps in this section, obtain code execution on the host and submit the contents of the flag.txt file in the webroot.

### Joomla - Discovery & Enumeration (Section 1095)
Section: https://academy.hackthebox.com/app/module/113/section/1095
* Q1: Fingerprint the Joomla version in use on http://app.inlanefreight.local (Format: x.x.x)
* Q2: Find the password for the admin user on http://app.inlanefreight.local

### Attacking Joomla (Section 1210)
Section: https://academy.hackthebox.com/app/module/113/section/1210
* Q1: Leverage the directory traversal vulnerability to find a flag in the web root of the http://dev.inlanefreight.local/ Joomla application

### Drupal - Discovery & Enumeration (Section 1089)
Section: https://academy.hackthebox.com/app/module/113/section/1089
* Q1: Identify the Drupal version number in use on http://drupal-qa.inlanefreight.local

### Attacking Drupal (Section 1209)
Section: https://academy.hackthebox.com/app/module/113/section/1209
* Q1: Work through all of the examples in this section and gain RCE multiple ways via the various Drupal instances on the target host. When you are done, submit the contents of the flag.txt file in the /var/www/drupal.inlanefreight.local directory.

### Tomcat - Discovery & Enumeration (Section 1090)
Section: https://academy.hackthebox.com/app/module/113/section/1090
* Q1: What version of Tomcat is running on the application located at http://web01.inlanefreight.local:8180?
* Q2: What role does the admin user have in the configuration example?

### Attacking Tomcat (Section 1211)
Section: https://academy.hackthebox.com/app/module/113/section/1211
* Q1: Perform a login bruteforcing attack against Tomcat manager at http://web01.inlanefreight.local:8180. What is the valid username?
* Q2: What is the password?
* Q3: Obtain remote code execution on the http://web01.inlanefreight.local:8180 Tomcat instance. Find and submit the contents of tomcat_flag.txt

### Jenkins - Discovery & Enumeration (Section 1091)
Section: https://academy.hackthebox.com/app/module/113/section/1091
* Q1: Log in to the Jenkins instance at http://jenkins.inlanefreight.local:8000. Browse around and submit the version number when you are ready to move on.

### Attacking Jenkins (Section 1212)
Section: https://academy.hackthebox.com/app/module/113/section/1212
* Q1: Attack the Jenkins target and gain remote code execution. Submit the contents of the flag.txt file in the /var/lib/jenkins3 directory

### Splunk - Discovery & Enumeration (Section 1092)
Section: https://academy.hackthebox.com/app/module/113/section/1092
* Q1: Enumerate the Splunk instance as an unauthenticated user. Submit the version number to move on (format 1.2.3).

### Attacking Splunk (Section 1213)
Section: https://academy.hackthebox.com/app/module/113/section/1213
* Q1: Attack the Splunk target and gain remote code execution. Submit the contents of the flag.txt file in the c:\loot directory.

### PRTG Network Monitor (Section 1094)
Section: https://academy.hackthebox.com/app/module/113/section/1094
* Q1: What version of PRTG is running on the target?
* Q2: Attack the PRTG target and gain remote code execution. Submit the contents of the flag.txt file on the administrator Desktop.

### osTicket (Section 1214)
Section: https://academy.hackthebox.com/app/module/113/section/1214
* Q1: Find your way into the osTicket instance and submit the password sent from the Customer Support Agent to the customer Charles Smithson.

### Gitlab - Discovery & Enumeration (Section 1216)
Section: https://academy.hackthebox.com/app/module/113/section/1216
* Q1: Enumerate the GitLab instance at http://gitlab.inlanefreight.local. What is the version number?
* Q2: Find the PostgreSQL database password in the example project.

### Attacking GitLab (Section 1217)
Section: https://academy.hackthebox.com/app/module/113/section/1217
* Q1: Find another valid user on the target GitLab instance.
* Q2: Gain remote code execution on the GitLab instance. Submit the flag in the directory you land in.

### Attacking Tomcat CGI (Section 2140)
Section: https://academy.hackthebox.com/app/module/113/section/2140
* Q1: After running the URL Encoded 'whoami' payload, what user is tomcat running as?

### Attacking CGI Applications - Shellshock (Section 2166)
Section: https://academy.hackthebox.com/app/module/113/section/2166
* Q1: Enumerate the host, exploit the Shellshock vulnerability, and submit the contents of the flag.txt file located on the server.

### Attacking Thick Client Applications (Section 2139)
Section: https://academy.hackthebox.com/app/module/113/section/2139
* Q1: Perform an analysis of C:\Apps\Restart-OracleService.exe and identify the credentials hidden within its source code. Submit the answer using the format username:password.

### Exploiting Web Vulnerabilities in Thick-Client Applications (Section 2164)
Section: https://academy.hackthebox.com/app/module/113/section/2164
* Q1: What is the IP address of the eth0 interface under the ServerStatus -> Ipconfig tab in the fatty-client application?

### ColdFusion - Discovery & Enumeration (Section 2134)
Section: https://academy.hackthebox.com/app/module/113/section/2134
* Q1: What ColdFusion protocol runs on port 5500?

### Attacking ColdFusion (Section 2135)
Section: https://academy.hackthebox.com/app/module/113/section/2135
* Q1: What user is ColdFusion running as?

### IIS Tilde Enumeration (Section 2152)
Section: https://academy.hackthebox.com/app/module/113/section/2152
* Q1: What is the full .aspx filename that Gobuster identified?

### Attacking LDAP (Section 2153)
Section: https://academy.hackthebox.com/app/module/113/section/2153
* Q1: After bypassing the login, what is the website "Powered by"?

### Web Mass Assignment Vulnerabilities (Section 2160)
Section: https://academy.hackthebox.com/app/module/113/section/2160
* Q1: We placed the source code of the application we just covered at /opt/asset-manager/app.py inside this exercise's target, but we changed the crucial parameter's name. SSH into the target, view the source code and enter the parameter name that needs to be manipulated to log in to the Asset Manager web application.

### Attacking Applications Connecting to Services (Section 2154)
Section: https://academy.hackthebox.com/app/module/113/section/2154
* Q1: What credentials were found for the local database instance while debugging the octopus_checker binary? (Format username:password)

### Other Notable Applications (Section 1102)
Section: https://academy.hackthebox.com/app/module/113/section/1102
* Q1: Enumerate the target host and identify the running application. What application is running?
* Q2: Enumerate the application for vulnerabilities. Gain remote code execution and submit the contents of the flag.txt file on the administrator desktop.

### Attacking Common Applications - Skills Assessment I (Section 1097)
Section: https://academy.hackthebox.com/app/module/113/section/1097
* Q1: What vulnerable application is running?
* Q2: What port is this application running on?
* Q3: What version of the application is in use?
* Q4: Exploit the application to obtain a shell and submit the contents of the flag.txt file on the Administrator desktop.

### Attacking Common Applications - Skills Assessment II (Section 1108)
Section: https://academy.hackthebox.com/app/module/113/section/1108
* Q2: What is the name of the public GitLab project?

### Attacking Common Applications - Skills Assessment III (Section 2175)
Section: https://academy.hackthebox.com/app/module/113/section/2175
* Q1: What is the hardcoded password for the database connection in the MultimasterAPI.dll file?

---

## Attacking Enterprise Networks (Module 163)
Module: https://academy.hackthebox.com/app/module/163

### External Information Gathering (Section 1543)
Section: https://academy.hackthebox.com/app/module/163/section/1543
* Q1: Perform a banner grab of the services listening on the target host and find a non-standard service banner. Submit the name as your answer (format: word_word_word)
* Q2: Perform a DNS Zone Transfer against the target and find a flag. Submit the flag value as your answer (flag format: HTB{ }).
* Q3: What is the FQDN of the associated subdomain?
* Q4: Perform vhost discovery. What additional vhost exists? (one word)

### Service Enumeration & Exploitation (Section 1545)
Section: https://academy.hackthebox.com/app/module/163/section/1545
* Q1: Enumerate the accessible services and find a flag. Submit the flag value as your answer (flag format: HTB{ }).

### Web Enumeration & Exploitation (Section 1544)
Section: https://academy.hackthebox.com/app/module/163/section/1544
* Q1: Use the IDOR vulnerability to find a flag. Submit the flag value as your answer (flag format: HTB{}).
* Q2: Exploit the HTTP verb tampering vulnerability to find a flag. Submit the flag value as your answer (flag format: HTB{}).
* Q3: Exploit the WordPress instance and find a flag in the web root. Submit the flag value as your answer (flag format: HTB{}).
* Q4: Enumerate the "status" database and retrieve the password for the "Flag" user. Submit the value as your answer.
* Q5: Steal an admin's session cookie and gain access to the support ticketing queue. Submit the flag value for the "John" user as your answer.
* Q6: Use the SSRF to Local File Read vulnerability to find a flag. Submit the flag value as your answer (flag format: HTB{}).
* Q7: Register an account and log in to the Gitlab instance. Submit the flag value (flag format: HTB{}).
* Q8: Use the XXE vulnerability to find a flag. Submit the flag value as your answer (flag format: HTB{}).
* Q9: Use the command injection vulnerability to find a flag in the web root. Submit the flag value as your answer (flag format: HTB{}).

### Initial Access (Section 1546)
Section: https://academy.hackthebox.com/app/module/163/section/1546
* Q1: Submit the contents of the flag.txt file in the /home/srvadm directory.

### Post-Exploitation Persistence (Section 1555)
Section: https://academy.hackthebox.com/app/module/163/section/1555
* Q1: Escalate privileges on the target host and submit the contents of the flag.txt file in the /root directory.

### Internal Information Gathering (Section 1547)
Section: https://academy.hackthebox.com/app/module/163/section/1547
* Q1: Mount an NFS share and find a flag.txt file. Submit the contents as your answer.

### Exploitation & Privilege Escalation (Section 1554)
Section: https://academy.hackthebox.com/app/module/163/section/1554
* Q1: Retrieve the contents of the SAM database on the DEV01 host. Submit the NT hash of the administrator user as your answer.
* Q2: Escalate privileges on the DEV01 host. Submit the contents of the flag.txt file on the Administrator Desktop.

### Lateral Movement (Section 1549)
Section: https://academy.hackthebox.com/app/module/163/section/1549
* Q1: Find a backup script that contains the password for the backupadm user. Submit this user's password as your answer.
* Q2: Perform a Kerberoasting attack and retrieve TGS tickets for all accounts set as SPNs. Crack the TGS of the backupjob user and submit the cleartext password as your answer.
* Q3: Escalate privileges on the MS01 host and submit the contents of the flag.txt file on the Administrator Desktop.
* Q4: Obtain the NTLMv2 password hash for the mpalledorous user and crack it to reveal the cleartext value. Submit the user's password as your answer.

### Active Directory Compromise (Section 1550)
Section: https://academy.hackthebox.com/app/module/163/section/1550
* Q1: Set a fake SPN on the ttimmons user. Kerberoast this user and crack the TGS ticket offline to reveal their cleartext password. Submit this password as your answer.
* Q2: After obtaining Domain Admin rights, authenticate to the domain controller and submit the contents of the flag.txt file on the Administrator Desktop.
* Q3: Compromise the INLANEFREIGHT.LOCAL domain and dump the NTDS database. Submit the NT hash of the Administrator account as your answer.

### Post-Exploitation (Section 1551)
Section: https://academy.hackthebox.com/app/module/163/section/1551
* Q1: Gain access to the MGMT01 host and submit the contents of the flag.txt file in a user's home directory.
* Q2: Escalate privileges to root on the MGMT01 host. Submit the contents of the flag.txt file in the /root directory.
