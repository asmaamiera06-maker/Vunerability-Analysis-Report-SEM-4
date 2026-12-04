# Lab Report: Vulnerability Analysis

**ASMA AMIERA BINTI MOHAMAD HAFEDZ 52215125506 - LAB 6 SCANNING**

**LAB L01-B01**

Question 1: Analyse packet1.pcap and find the flag

<img width="1918" height="975" alt="image" src="https://github.com/user-attachments/assets/20c7ed57-1e1d-490c-bdbb-2f359eb3abd5" />

<img width="1918" height="970" alt="image" src="https://github.com/user-attachments/assets/e45ad40d-d99e-40e7-8b36-198c1cd3e335" />

<img width="1915" height="1025" alt="image" src="https://github.com/user-attachments/assets/a4d4a9ec-c730-44ee-8b34-c4b6a7215281" />

Summary Findings : 

1. The capture consists of ICMP ping request and replies containing unusual payload data rather than standard ping padding.

2. Extracting the data from the ICMP packets reveals a Base64-encoded string (U1VDVEYyMDIze2FpX2lzX2Nvb2x9).

3. Flag Found: SUCTF2023 {ai_is_cool}.

Question 2 : Analyse packet2.pcap 

![Stream Filtering](https://github.com/user-attachments/assets/ce42ebc9-5fb4-41d7-9e34-b68bb569b737)

<img width="1048" height="385" alt="image" src="https://github.com/user-attachments/assets/3ec5006d-0009-44ef-9a64-2888bf0b75cc" />

![Tic-Tac-Toe Code Reference](https://github.com/user-attachments/assets/9cf7d059-4c74-4503-a9f7-b9bf7df6a9d7)

Summary Findings :

1. Traffic Type : Primarily TCP and FTP network traffic

2. Hidden Link : Filtering for `tcp.stream eq 2` reveals an embedded URL or reference leading to an image of Tic-Tac-Toe (Pigpen) cipher symbols .

3. Cipher Decryption : Matching the grid and X-shaped against a standard Tic-Tac-Toe/Pigpen cipher key decodes to `exmachinaava` or `ex machina ava`

Question 3 : Interpret Nmap Output

| PORT | STATE | SERVICE | VERSION|
| :--- | :--- | :--- | :--- |
| 21/tcp | open | ftp | vsftpd 2.3.4 |
| 22/tcp | open | ssh | OpenSSH 5.3p1 |
| 80/tcp | open | http | Apache 2.2.8 |
| 139/tcp | open | netbios-ssn | |
| 445/tcp | open | microsoft-ds | Windows 7 Professional 7601 Service Pack 1 |

---
1. What an Attacker Can Do on Each port
   
   - 21/tcp (ssh-vsftpd 2.3.4) : Attempt anonymous or brute-force logins, or trigger the version-specific backdoor to open a remote shell and access files.

   - 22/tcp (ssh-OpenSSH 5.3p1) : Perform brute-force credential attacks, enumerates valid username , grab the service banner to identify exact OS/software details.

   - 80/tcp (http- Apache 2.2.8) : Enumerates hidden directories/files (example gobuster/dirb) , test for web vulnerabilities such ass XXS or directory traversal, or send malformed requests to trigger DOS condition.

   - 139/tcp (netbios-ssn) & 445/tcp (microsoft-ds-Windows 7 Professional 7601 SP 1) : Enumerates SMB shares and user accounts ,dump password hashes, or exploit SMB vulnerabilities for remote code execution.
  
2.Likely Vulnerabilities Based on Version
   
   - vsf 2.3.4 (port21): Known compromised source backdoor (CV-2011-2053), where sending :) in the FTP username triggers a listening shell on port 6200
   
   - OpenSSH 5.3p1 (port22): Outdated SSH release with the  legacy cryptographic options and historical user-enumeration weaknesses (such as CVE-2016-6210/CVE-2018-15473).
   
   - Apache 2.2.8 (port 80) : End-of-life 2.2 branch vulnerable to CVE-2008-2364(HTTP Header DoS) and older `mod_proxy`/ XSS flaws.
   
   - Windows 7 Professional 7601 SP1 /SMB (PORT 139 & 445): Vulnerable to MS17-010 (EternalBlue/CVE-2017-0144) in SMBv1 ,plus End-of-Life OS exposure.

3.Highest Risk Port and Why 

Port 445/tcp (microsoft-ds/SMB on window7 SP1) is the highest risk(alongside Port21/tcp vsftpd 2.3.4 on avulnerable lab target).

Unauthenticated remote code execution via MS17-010 can grant SYSTEM-level control without valid credentials and enables worm-style lateral movement across Windows hosts.

4. Possible Attack Path
   
1. **Reconnaissance:** Identify OS and service versions via Nmap.

2. **Vulnerability Scanning:** Run `nmap --script smb-vuln-ms17-010` to confirm EternalBlue.

3. **Exploitation:** Use Metasploit (`exploit/windows/smb/ms17_010_eternalblue`) to obtain a Meterpreter shell.

4. **Post-Exploitation:** Dump SAM database password hashes and move laterally.

5. Remediation
   - Immediate Patching:Install the **MS17-010** security update.

   - **Decommission Legacy Systems:** Upgrade Windows 7 to a supported version (Windows 10/11) or isolate it.

   - **Disable Unnecessary Services:** Shut down vsftpd if FTP is not required.

   - **Update Software:** Move to Apache 2.4.x and current OpenSSH versions.

   - **Network Segmentation:** Use a firewall to restrict SMB access to trusted IPs

Question 4 : Identify the OS (OS Fingerprinting) — TTL

| Source Image | Observed TTL | Identified OS / Device |
| :--- | :--- | :--- |
| ![Image 1](https://github.com/user-attachments/assets/2911b3bf-8aee-48cd-80bc-27d5658fc926) | 64 | Linux or Unix-based |
| ![Image 2](https://github.com/user-attachments/assets/be717d59-45cf-4547-962d-a632741b58e8) | 255 | Cisco Router / Network Infrastructure |
| ![Image 3](https://github.com/user-attachments/assets/4960edc1-5f38-409c-bdbe-3cea3d8dd917) | 128 | Windows |

Question 5: Analyse the Nessus File (Network_Scan.nessus) — "Ghostcat"

1. Affected port Number Protocol : `8009`

2. Affected protocol : `TCP (ajp13- Apache JServ Protocol)`

3. CVSS Score of vulnerabilities found : 9.8(Critical ,CVSS v3.x)

4. Exploit Availability : PoC (Proof of Concept) . Allows unauthenticated file reading or potential Remote Code Execution (RCE).

5. CVE-ID :`CVE-2020-1938`
