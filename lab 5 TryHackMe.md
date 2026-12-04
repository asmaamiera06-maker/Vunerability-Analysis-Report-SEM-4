# Lab Report: Vulnerability Analysis (IKB 21403)

**ASMA AMIERA BINTI MOHAMAD HAFEDZ 52215125506 - LAB 5 TryHackMe Just a VPN Login Walkthrough**

**LAB L01-B01**

---
1. Target Information 

Platform - TryHackMe

Pracice Challenge Name= Just a VPN Login

Challenge URL= https://tryhackme.com/room/justavpnlogin

Alert User= susan.martin@probablyfine.thm

IP source= 37.19.201.132 (Singapore)

Suspicious file SHA-256 = b8e02f2bc0ffb42e8cf28e37a26d8d825f639079bf6d948f8debab6440ee5630

2. Methodology 

a. This invistigation followed the structured **SOC Alert Triage & Threat Intelligence** methadology:

b. **Alert Triage & IP Enrichment :** Queried the source IP in TryDetectThis to identify ASN ownership and exposed services.

c. **Infrastructure & Certificate Pivoting :** Examined contacted domains and SSL/TLS Subject Alternative Name (SAN) entries to map campaign infrastucture.

d. **YARA & Threat Report Correlation :** Reviewed matching YARA rules and linked threat intelingence report to attribute the malware family , affliate tools, and MITRE ATT&CK technique

3. Step-by-Step Investigation
   
**Step 1 : Source IP ASN & Analysis** 
Searched 37.19.201.132 in TryDetectThis 

<img width="449" height="93" alt="Screenshot 2026-12-03 014528" src="https://github.com/user-attachments/assets/ecdbaa21-08f3-4925-81b7-9b7090f90509" />

Identified the ASN  and confirmed the primary service hosted on the IP 

**Step 2 : Malware Hash & Vendor Detection**

<img width="469" height="450" alt="image" src="https://github.com/user-attachments/assets/66e8dd65-e95a-451e-9a02-a0c49c673a88" /> 

Noted the executable name (zY9sqWs.exe-Filename) and checked Microsoft's detection label in the vendor analysis section.

**Step 3 Contacted Domains & Certificates SAN Enumeration**

-Reviewed contacted domains to isolates suspicious domains lacking standard records.

-Inspected the linked HTTPS certification's `subjectAlternativeName` field and deduplicated the entries to determine the total number of unique associated with the campaign

**Step 4 : YARA Rule & Threat Intelligence Report Analysis**

-Checked the **YARA Rules** tab for the rule authored by `kevoreilly` and extracted the exact the rule condition .

<img width="710" height="254" alt="image" src="https://github.com/user-attachments/assets/89d91ca5-e53c-4193-a819-25b8b46c0fef" />

-Opened the **Report** tab (*Behind the Curtain : How Lumma AffliatesOperates*) to identify the early 2024 proxy collaboration , the Android infostealer deployed by the Mexican affliates ,and the MITRE ATT&CK sub-techniques for acquiring VSP/RDP infrastructure .

4. Flags/Answers Summary

<img width="477" height="499" alt="Screenshot 2026-12-03 014616" src="https://github.com/user-attachments/assets/8b453e35-1d31-41b5-a133-a3d22b050889" />

<img width="478" height="524" alt="Screenshot 2026-12-03 014626" src="https://github.com/user-attachments/assets/672f2920-157c-41e1-88e9-df3e6f7404db" />

<img width="477" height="314" alt="Screenshot 2026-12-03 014634" src="https://github.com/user-attachments/assets/cdc00b70-a0ac-4b4d-b49e-f7113cecc5f2" />


