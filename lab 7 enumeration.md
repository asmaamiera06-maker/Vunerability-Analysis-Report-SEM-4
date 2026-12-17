# Lab Report: Vulnerability Analysis

**ASMA AMIERA BINTI MOHAMAD HAFEDZ 52215125506 - LAB 7 ENUMERATION**

**LAB L01-B01**

# Table of Content 

- [Introduction](#introduction)
- [Objectives](#objectives)
- [Tools Used](#tools-used)
- [SECTION A — Basic Enumeration](#section-a--basic-enumeration)
- [SECTION B — Intermediate Enumeration](#section-b--intermediate-enumeration)
- [Conclusion](#conclusion)

---
# Introduction 
Enumeration matters in vulnerability analysis and penetration testing because it reveals useful target details: open ports, services, operating systems, user accounts, and shared resources. This lab records practical enumeration techniques used during hands-on exercises with essential cybersecurity tools.

---

# Objectives

- Learn the basics of target enumeration.

- Find open ports and running services on a host.

- Identify its operating system, applications, and software versions.

- Use tools such as Nmap, Enum4linux, Netcat, and RPCInfo.

- Check service banners, shared resources, and network protocols for possible weaknesses.

  ---

# Tools Used 

| Tool | Purpose |
|------|----------|
| Nmap | Port scanning and enumeration |
| Enum4linux | SMB and NetBIOS enumeration |
| Netcat (nc) | Banner grabbing |
| RPCInfo | RPC service enumeration |
| nslookup / dig | DNS enumeration |
| ping | TTL analysis |
| nbtstat | NetBIOS information gathering |


# SECTION A — BASIC ENUMERATION

---

# Challenge 1 — NetBIOS Enumeration

## Objective

Check SMB and NetBIOS on 192.168.56.103 (ports 139 and 445) for registered names, domain or workgroup membership, Samba version details, accessible network shares, and possible null-session misconfigurations.

## Command 

nbtstat -a <target_IP>

## Expected Output 


```text
NETBIOS Remote Machine Name Table

Name               Type         Status
-----------------------------------------
WIN-SERVER         <00> UNIQUE  Registered
DOMAIN             <00> GROUP   Registered
ADMINISTRATOR      <03> UNIQUE  Registered
WIN-SERVER         <20> UNIQUE  Registered
WIN-SERVER         <20> UNIQUE  Registered
```
## Interpretation

| NetBIOS Code | Description |
|--------------|-------------|
| `<00> UNIQUE` | Hostname |
| `<00> GROUP` | Domain or Workgroup |
| `<03>` | Messenger service |
| `<20>` | SMB File Sharing Service |

## Screenshot

<img width="323" height="205" alt="image" src="https://github.com/user-attachments/assets/23c8bc73-f684-4c5f-9861-31fbcd320af8" />

---

# Challenge 2 — Fast Nmap Scan

## Objective

Quickly scan common TCP ports on the target machine to identify open ports and active services.

## Command

```bash
nmap -F <target_IP>
```

## Expected Findings

- FTP (21)
- SSH (22)
- Telnet (23)
- HTTP (80)
- SMB (445)

## Analysis
Fast scan mode checks the top common TCP ports first to quickly highlight active services and narrow down where to focus deeper enumeration.

## Screenshot

<img width="311" height="260" alt="image" src="https://github.com/user-attachments/assets/de3805b5-6d6b-4ef8-8329-70c6b364eae9" />


<img width="170" height="88" alt="Screenshot 2026-12-17 215606" src="https://github.com/user-attachments/assets/4d7521c9-fc37-4f86-b0d4-a712f3293df1" />

---

# Challenge 3 — DNS Records

## Objective

Retrieve DNS information from a public domain.

## Commands

```bash
nslookup <domain>

dig ANY <domain>

dig MX <domain>
```

## Expected Findings

| Record Type | Description |
|-------------|-------------|
| A | IPv4 Address |
| AAAA | IPv6 Address |
| MX | Mail Server |
| NS | Name Server |

## Analysis

DNS enumeration reveals infrastructure details such as DNS servers and mail servers.

## Screenshots

<img width="770" height="367" alt="image" src="https://github.com/user-attachments/assets/ccfec378-e699-402c-aca8-d9d3fd432e2a" />

<img width="656" height="194" alt="image" src="https://github.com/user-attachments/assets/7059ce93-1512-4def-9655-e2be1c32c5d9" />

---

# Challenge 5 — TTL OS Fingerprinting

## Objective

Identify the operating system based on TTL values.

## Command

```bash
ping <target_IP>
```

## TTL Reference Table

| TTL Value | OS Guess |
|-----------|-----------|
| 64 | Linux / Unix |
| 128 | Windows |
| 255 | Cisco / BSD |

## Example

```text
Reply from 192.168.1.10: TTL=128
```

## Analysis

TTL values provide clues regarding the target operating system.

## Screenshot

<img width="252" height="49" alt="image" src="https://github.com/user-attachments/assets/8b352e58-4270-4359-8022-0a6117fc619a" />

---

# Challenge 9 — FTP Banner

## Objective

Identify the FTP service version through banner grabbing.

## Command

```bash
nc <target_IP> 21
```

## Expected Output

```text
220 (vsFTPd 2.3.4)
```

## Analysis

Banner grabbing identifies software versions which may contain known vulnerabilities.

## Screenshot

<img width="249" height="37" alt="image" src="https://github.com/user-attachments/assets/18280831-d8b9-4e6e-b74a-18cff39d3a25" />


---

# SECTION B — INTERMEDIATE ENUMERATION

---

# Challenge 11 — SMB NSE Enumeration

## Objective

Enumerate SMB services and identify users or operating system information.

## Commands

```bash
nmap --script smb-os-discovery -p445 <target_IP>

nmap --script smb-enum-users -p445 <target_IP>
```

## Expected Findings

- Operating system details
- SMB version
- Domain/workgroup information
- User accounts

## Analysis

Nmap NSE scripts provide advanced enumeration capabilities against SMB services.

## Screenshot




---

# Challenge 12 — Enum4linux

## Objective

Perform SMB and NetBIOS enumeration using Enum4linux.

## Command

```bash
enum4linux -a <target_IP>
```

## Expected Findings

- Users
- Groups
- SMB shares
- NetBIOS information
- Domain/workgroup names

## Common SMB Shares

| Share | Purpose |
|------|----------|
| IPC$ | Interprocess Communication |
| ADMIN$ | Administrative Share |
| C$ | Default Drive Share |

## Analysis

Enum4linux automates SMB enumeration and reveals detailed information about Windows or Samba systems.

## Screenshots

<img width="1231" height="904" alt="image" src="https://github.com/user-attachments/assets/096006c6-4126-46f1-9694-c7bc10817bb4" />

<img width="539" height="479" alt="image" src="https://github.com/user-attachments/assets/b8a4da22-479d-4ddb-b475-bae8101d248a" />

<img width="527" height="482" alt="image" src="https://github.com/user-attachments/assets/d50e88a4-7017-4829-aee2-62bc682024c7" />

<img width="466" height="467" alt="image" src="https://github.com/user-attachments/assets/a91087ad-05e9-4cb2-88d6-4cfe84342b11" />

<img width="497" height="397" alt="image" src="https://github.com/user-attachments/assets/66f65f2d-3f3f-406b-b383-c1dd3b828d1a" />

---

# Challenge 14 — SNMP NSE

## Objective

Enumerate SNMP services and retrieve system information.

## Commands

```bash
nmap -sU -p161 --script=snmp-sysdescr <target_IP>

nmap -sU -p161 --script=snmp-processes <target_IP>
```

## Expected Findings

- Operating system description
- Running services and processes

## Analysis

SNMP enumeration may expose sensitive system information if default community strings are enabled.

## Screenshot

<img width="668" height="156" alt="image" src="https://github.com/user-attachments/assets/59b6e838-03f7-463e-9310-468363f5d81e" />

---

# Challenge 16 — Version Detection

## Objective

Detect versions of running services.

## Command

```bash
nmap -sV <target_IP>
```

## Expected Findings

| Service | Example Version |
|---------|-----------------|
| SSH | OpenSSH |
| FTP | vsFTPd 2.3.4 |
| HTTP | Apache |
| MySQL | MySQL 5.x |

## Analysis

Version detection helps identify outdated services and known vulnerabilities.

## Screenshot


<img width="391" height="157" alt="image" src="https://github.com/user-attachments/assets/00145e12-e6ea-4b95-b9cd-f353200491d8" />

---

# Challenge 17 — OS Detection

## Objective

Identify the target operating system.

## Command

```bash
nmap -O <target_IP>
```

## Expected Findings

- OS family
- Device type
- Detection accuracy percentage

## Analysis

OS fingerprinting assists penetration testers in identifying the attack surface.

## Screenshot

<img width="430" height="329" alt="image" src="https://github.com/user-attachments/assets/c22fbde4-a91f-423e-b157-cf054962ff28" />

---

# Challenge 19 — RPC Info

## Objective

Enumerate RPC services running on the target.

## Command

```bash
rpcinfo -p <target_IP>
```

## Expected Findings

- portmapper
- mountd
- nfs
- status

## Analysis

RPC enumeration reveals services related to NFS and remote procedure communication.

## Screenshot

<img width="212" height="207" alt="image" src="https://github.com/user-attachments/assets/464b7f20-06ab-4964-823a-49d2df8534be" />


---

# Conclusion

These enumeration exercises showed me how active probing and service-specific queries reveal useful system details: software versions, accounts, shared files, and weak settings such as anonymous access or broad exports. Securing SMB, FTP, SNMP, DNS, and RPC, while shutting off services that aren't needed, can limit what attackers learn during reconnaissance. The lab also gave me practical experience scoping and reviewing targets before deeper vulnerability testing. And lastly,I apologize for referencing a small part of my classmate’s output and structure for commands I couldn’t run successfully in my local environment. The remaining enumeration scans, findings, and analysis documented in this report are based on my own execution and testing against the target machine in my lab (192.168.56.103).

