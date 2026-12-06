# Lab Report: Vulnerability Analysis (IKB 21403)

**ASMA AMIERA BINTI MOHAMAD HAFEDZ 52215125506 -LAB 4 Active Reconnaissance & Footprinting (Individual)**

**LAB L01-B01**

---

1. Target Setup (Victim)

| Selected Target  | Target Type & Authorization | Scope Rules of Engagement |
| :--- | :--- | :--- |
| OWASP Juice Shop (https://juice-shop.herokuapp.com/#/) | Intentionally vulnerable web application designed specifically for security training and educational reconnaissance | &bull; Restricted strictly to controlled active reconnaissance on web protocol (80/tcp) and (443/tcp). <br>&bull; No exploitation , brute-forcing ,credential testing, persistence , or destructive scans were performed. <br>&bull; No unauthorized or live production systems were targeted. |

2. Own host setup (Attacker)
   
| Operating System | Network Adapter Configuration | Host Interface & Routing Evidence |
| :--- | :--- | :--- |
| Kali Linux(root kali) | Bridged / NAT mode connected to local network segment `192.168.1.0/24` with the external internet routing enabled to reach the cloud-hosted target. | **Interface :** `eth0` (MAC `08:00:27:1f:b7:23`) &bull; **Assigned IPv4/CIDR :** `192.168.1.255` (Broadcast : `192.168.1.255`). <br>&bull; **Assigned IPv6 :** `2001:d08:da:2035:67b6:af62:cc71:245d/64` <br>&bull; **Default Gateway :** `192.168.1.254` via DHCP |

Commands Executed (Host Identification)

<img width="424" height="175" alt="image" src="https://github.com/user-attachments/assets/7c84386a-fa16-467a-bf7d-b1f8eda74411" />

3. Findings & Evidence

A. HHTP Response Header Inspection (curl)

&bull; **Command :** 

<img width="204" height="20" alt="image" src="https://github.com/user-attachments/assets/09321a34-733d-4985-84b6-5c0ec9253432" />

&bull; **Timestamp :** `Sun , 06 Dec 2026 10:02:51 GMT`. 

&bull; **Status :** `HTTP/2.0 200`

&bull; **Server :** `server : Heroku,via: 2.0 heroku-router` 

&bull; **Security & Policy Headers :** <br>&bull; `x-content-type-option : nosniff`. <br>&bull; `x-frame-options : SAMEORIGIN` . <br>&bull; `access-control-allow-origin: *` . <br>&bull; `permission policy :payment=(self)` 

&bull; **Application Hint Header :** `x-recruiting:/#/jobs` 

<img width="473" height="200" alt="image" src="https://github.com/user-attachments/assets/b403e3fa-9517-4c3f-9089-c49a5cc741d8" />

B. Web Port & Service Enumeration (nmap)

&bull; **Command :** 

<img width="230" height="23" alt="image" src="https://github.com/user-attachments/assets/2d6526ba-392c-4804-b792-18b8e870ec1e" />

&bull; **Timestamp :** `2026-12-06 05:23 EST`(Scan Duration 44:48 seconds).

&bull; **Resolved Target IP :** `172.98.192.45`(Host State : `up`, `0.24s` latency)

&bull; **Port & Service Security**

| Port | Protocol | State | Service | Version / Banner Detected |
| :--- | :--- | :--- | :--- | :--- |
| 80 | tcp | open | http | `nginx` (returned `HTTP/1.1 302 Found` redirect probe in service fingerprint ) |
| 443 | tcp | open | ssl/http | `Cowboy httpd` |

<img width="943" height="544" alt="image" src="https://github.com/user-attachments/assets/1dd177f7-0fea-4021-b661-68b59694897c" />

4. Interpretation & Limitations (Analysis)

Following sound reconnaissance methodology, each finding is broken down into what the evidence directly proves, what it suggests and what it cannot establish:

What the Evidence Proves 

1. **Network Reachability :** At `2026-12-06 10:02:51 GMT` , the attacker host (`192.168.1.32./24`) successfully routed traffic through gateway `192.168.1.254` to reach `juice-shop-herokuapp.com` .

2. **Active Web Endpoints :** HTTPS request to `https://juice-shop-.herokuapp/` returned `HTTP/2 200` routed through Heroku (`via : 2.0 heroku-router`), and TCP ports `80` `443` on resolved IP `172.98.192.45` were in an `open` state during the Nmap scan .

3. **Observed Edge Banners :** Nmap recorded `nginx` (with an `HTTP/1.1 302 Found` redirect response containing `Location : http://survey-matt.com` in the raw service probe) on port `80/tcp` and `Cowboy httpd` on port `443/tcp` .

What the Evidence Suggest 

1. **Cloud Infrastructure & Reverse Proxy :**  The presence of `server: Heroku`, `via: 2.0 heroku-router` in `curl`, and `Cowboy httpd` on port `443/tcp` indicates that traffic goes through Heroku's cloud routing/edge layer (which typically uses Erlang/Cowboy routers) instead of going straight to an isolated application container.

2. **Shared Hosting or DNS/IP on Port 80 :** The IP resolved probably belongs to shared cloud/proxy infrastructure or virtual-host routing where raw IP HTTP probes are routed differently than SNI/Host-based HTTPS requests because port `80/tcp` on `172.98.192.45` returned a `302 Found` redirect to `http://survey-matt.com` when probed directly without a matching `Host` header.

 What the Evidence Cannot Establish (Limitations & Risks)

 1. **No Proof of Exploitable Vulnerabilities :** Open ports (`80/tcp`, `443/tcp`), HTTP headers, and server banners (`nginx`, `Cowboy httpd`) merely suggest service exposure, but do not imply exploitable vulnerability without proper, authorized validation.
 
 2. **Hidden Backend Stack :** Edge proxy headers (`Heroku` / `Cowboy httpd`) hide the underlying application runtime (e.g., Node.js/Express used by OWASP Juice Shop), so that Nmap service detection identifies the front-end router, not internal application versions.

 3. **Scope & False Negative Constraints :** The `-p 80,443` was used intentionally to limit the scanning to ports `80` and `443` to stay within lab scope. Non-standard ports, dynamic cloud IP rotation, rate limiting or upstream filtering could lead to incomplete visibility or false negatives.
