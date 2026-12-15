# PENETRATION TESTING REPORT
## FOOTPRINTING & NETWORK SCANNING PHASES
### W2-PM-FINAL | CYBERSECURITY | NETWORKWALKS

| **Details** | **Information** |
|---|---|
| **Pentester Name** | Khatija Fatima |
| **Designation** | Cybersecurity Professional |
| **Program/Batch** | B084 – Networkwalks |
| **Date** | 15 December 2026 |
| **Modules Completed** | W2-PM1 (Multiple Kali Tools) <br> W2-PM5 (Zenmap Scanning) |
| **Client/Target** | 1. Networkwalks (`networkwalks.com`) – secured written permission already <br> 2. My own local LAN network |
| **Permission Secured from Client?** | Yes |
| **Phases Covered** | Phase 1: Reconnaissance & Footprinting <br> Phase 2: Scanning & Network Discovery <br> Phase 3–5: In Progress |

---

# 1. Liability Disclaimer

I have performed these activities strictly for educational and research purposes as part of the Networkwalks Cybersecurity Internship Program. The reconnaissance activities were conducted against the assigned target, networkwalks.com, within the scope of the practical exercise, while network scanning was performed on my own local network.

All activities were limited to information gathering and network discovery. No exploitation, unauthorized access, modification, or disruption of systems was performed.

The tools and techniques demonstrated in this report should only be used on systems and networks for which appropriate authorization has been obtained. I understand that any misuse of these techniques may have legal consequences.

# 2. Introduction

This report documents the practical activities completed during Week 2 of the Cybersecurity Internship Program at Networkwalks. The activities covered two important phases of penetration testing: Footprinting and Reconnaissance, followed by Network Scanning and Discovery.

The first activity involved performing footprinting and reconnaissance on the networkwalks.com domain using multiple Kali Linux tools. These tools helped explore publicly available domain information, DNS records, website technologies, HTTP response headers, and security-related information.

The second activity involved scanning my own local network using Zenmap, the graphical interface of Nmap. The objective was to identify the local network configuration, discover active hosts, collect their IP and MAC addresses, and generate a network topology.

These exercises provided practical experience in understanding how information can be collected about a target before conducting further security assessments.

# 3. Tools Used

The table below lists each tool used in this report and its purpose.

| **Tool** | **Purpose** |
|---|---|
| Kali Linux & Windows | Operating systems used for reconnaissance activities |
| WHOIS | Find domain registration details (owner, dates, name servers). |
| WhatWeb | Fingerprint web technologies (server, CMS, plugins, IP). |
| Nslookup | Resolve the domain name to its IP address using DNS. |
| Curl -I | Read the HTTP response headers of the website. |
| Wafw00f | Detect whether a Web Application Firewall protects the site. |
| DNSRecon | Enumerate DNS records (NS, MX, SPF, TXT, SRV). |
| Zenmap (Nmap GUI) | Scan the local subnet to find live hosts, IPs and MAC addresses. |
| Windows CMD | Local IP and MAC address identification. |

# 4. Activities Performed

## 4.1 Footprinting & Reconnaissance

I performed footprinting and reconnaissance against the networkwalks.com domain using six Kali Linux tools. Each tool was used to collect a different category of information about the target.

### 1. WHOIS

**Command executed:**

```bash
whois networkwalks.com
```

WHOIS was used to retrieve publicly available domain registration information. The output provided information related to domain registration and name server details.

This information is useful during reconnaissance because it helps identify publicly available details about a domain and its associated infrastructure.

### 2. WhatWeb

**Command executed:**

```bash
whatweb networkwalks.com
```

WhatWeb is a web technology fingerprinting tool used to identify technologies associated with a website, such as web servers, content management systems, frameworks, and plugins.

The command was attempted as part of the practical exercise. However, the Kali Linux virtual machine repeatedly became unresponsive while executing WhatWeb, preventing me from obtaining a reliable scan result.

### 3. Nslookup

**Command executed:**

```bash
nslookup networkwalks.com
```

Nslookup was used to resolve the domain name into its corresponding IP address through the Domain Name System (DNS).

This helped demonstrate how domain names are translated into IP addresses that computers use to communicate over networks.

### 4. Curl

**Command executed:**

```bash
curl -I https://networkwalks.com
```

Curl was used with the `-I` option to retrieve the HTTP response headers from the target website.

HTTP response headers provide information about the server's response, including the HTTP status and other technical details. This activity helped me understand how information can be collected from a website without downloading its complete page content.

### 5. Wafw00f

**Command executed:**

```bash
wafw00f networkwalks.com
```

Wafw00f was used to identify whether the target website was protected by a Web Application Firewall (WAF).

A WAF helps monitor and filter HTTP requests to protect web applications against various web-based attacks. This tool demonstrated how security technologies protecting a website can be identified during reconnaissance.

### 6. DNSRecon

**Command executed:**

```bash
dnsrecon -d networkwalks.com
```

DNSRecon was used to perform DNS enumeration against the target domain.

The tool helps identify DNS-related information, including name server records, mail server records, TXT records, and other available DNS information.

This activity demonstrated the importance of DNS enumeration in understanding the infrastructure associated with a domain.

## 4.2 Network Scanning with Zenmap

For the second practical activity, I used Zenmap to perform network discovery on my own local Wi-Fi network.

First, I downloaded and installed Zenmap on my Windows computer. I then used the Windows Command Prompt and executed the `ipconfig` command to identify my local IP address, subnet mask, and default gateway.

The network configuration identified was:

- **Local IPv4 Address:** `192.168.29.167`
- **Subnet Mask:** `255.255.255.0`
- **Default Gateway:** `192.168.29.1`
- **LAN Subnet:** `192.168.29.0/24`

After identifying the subnet, I opened Zenmap and entered `192.168.29.0/24` in the Target field. I selected the Ping Scan profile to discover active hosts on the local network.

The corresponding Nmap command was:

```bash
nmap -sn 192.168.29.0/24
```

The scan examined 256 IP addresses and successfully identified six live hosts.

**The discovered IP addresses were:**

1. `192.168.29.1`
2. `192.168.29.124`
3. `192.168.29.156`
4. `192.168.29.205`
5. `192.168.29.209`
6. `192.168.29.167`

**The scan also identified the following MAC addresses:**

| **IP Address** | **MAC Address** |
|---|---|
| 192.168.29.1 | 3C:55:DB:03:E2:41 |
| 192.168.29.124 | 02:41:29:E1:15:67 |
| 192.168.29.156 | AA:4B:5C:B2:6F:43 |
| 192.168.29.205 | 00:68:EB:99:CD:88 |
| 192.168.29.209 | F0:40:AF:3B:B7:0F |
| 192.168.29.167 | Not displayed in scan output |

After completing the scan, I opened the Topology tab in Zenmap and enabled the legend to view the discovered network structure. I then saved the network topology in PDF format as required by the practical exercise.

This activity helped me understand how network scanning can be used to identify active hosts and visualize devices present on a local network.

# 5. Risk Analysis / Impact

Based on the information collected during the footprinting and network scanning activities, I identified the following potential risks.

| # | Risk / Finding | Evidence / Observation | Potential Impact | Risk Level |
|---|---|---|---|---|
| 1 | Publicly available domain information | WHOIS retrieved publicly available domain registration information for networkwalks.com. | Public domain information may help an attacker gather details about the target and its associated infrastructure. | 🟢 Low |
| 2 | Domain IP address identification | Nslookup was used to resolve networkwalks.com to its corresponding IP address. | The resolved IP address may help an attacker identify the network location of the web service and conduct further reconnaissance. | 🟢 Low |
| 3 | HTTP response information | Curl was used with the `-I` option to retrieve HTTP response headers from networkwalks.com. | HTTP response headers may reveal technical details that could assist further fingerprinting and reconnaissance. | 🟢 Low |
| 4 | WAF identification | Wafw00f was used to check networkwalks.com for the presence of a Web Application Firewall. | Information about WAF protection may provide insight into the website's defensive security architecture. | 🟢 Low |
| 5 | DNS information gathering | DNSRecon was used to enumerate DNS records associated with networkwalks.com. | Publicly available DNS records may help build a broader profile of the domain's infrastructure and associated services. | 🟢 Low |
| 6 | Multiple live hosts visible on local network | Zenmap identified six responsive hosts on the local subnet `192.168.29.0/24`. | Unknown or unauthorized devices, if present, may introduce potential security risks to the local network. | 🟡 Medium |

**Risk Level Key:**

- 🔴 Critical
- 🟡 Medium
- 🟢 Low

The risks above are observations from the footprinting and scanning exercises, not confirmed vulnerabilities.

The practical exercises primarily involved information gathering and host discovery. No exploitation or vulnerability validation was performed as part of these two modules.

Therefore, the presence of information such as a software version, IP address or DNS record does not by itself mean that the system is vulnerable. Further authorized security testing would be required to confirm any actual vulnerability.

# 6. Recommendations

Based on the observations made during these practical activities, the following security improvements are recommended:

### 1. Review Publicly Exposed Domain Information

Organizations should periodically review publicly available domain registration information and ensure that unnecessary sensitive information is not exposed.

### 2. Keep Website Technologies Updated

Web servers, content management systems, frameworks, and plugins should be regularly updated to reduce the risk of exploitation through known vulnerabilities.

### 3. Review HTTP Response Headers

Organizations should review their HTTP response headers and avoid exposing unnecessary technical information that could assist attackers during reconnaissance.

### 4. Monitor DNS Records

DNS records should be reviewed regularly to ensure that only required records and services are publicly available and correctly configured.

### 5. Properly Configure and Monitor the WAF

Web Application Firewalls should be properly configured, regularly updated, and monitored to help detect and prevent malicious web requests.

### 6. Perform Regular Network Discovery

Organizations should periodically scan their internal networks to identify active hosts and maintain an accurate understanding of their network environment.

### 7. Investigate Unknown Devices

Unexpected devices discovered during network scanning should be investigated to verify whether they are authorized to access the network.

### 8. Maintain Network Documentation

Organizations should maintain updated records of network devices, IP addresses, MAC addresses, and network topology to support network administration and security monitoring.

### 9. Perform Security Testing with Authorization

All reconnaissance, scanning, and security testing activities should be performed only on systems and networks where appropriate authorization has been obtained.

# 7. Conclusion

During Week 2 of my Cybersecurity Internship Program at Networkwalks, I completed practical activities covering Footprinting, Reconnaissance, and Network Scanning.

In the footprinting activity, I worked with six Kali Linux tools: WHOIS, WhatWeb, Nslookup, Curl, Wafw00f, and DNSRecon. These tools demonstrated how publicly available domain information, DNS records, HTTP response headers, and website security technologies can be investigated during the initial stages of a security assessment.

In the network scanning activity, I used Zenmap to identify my local network configuration and discover active hosts. I identified six live hosts on my local subnet, collected their available IP and MAC address information, and generated a network topology in PDF format.

These practical exercises helped me understand the importance of information gathering and network discovery in cybersecurity. I learned how different tools serve different purposes and how their results can help security professionals understand a target's publicly visible information and network environment.

I also learned the importance of documenting technical findings, evaluating their potential security impact, and recommending appropriate improvements.

Finally, these activities reinforced the importance of performing cybersecurity assessments within an authorized scope and using the knowledge gained responsibly.

# 8. Evidence Collected

The following screenshots provide evidence of the practical activities performed during the Footprinting, Reconnaissance, and Network Scanning phases.

## 8.1 Footprinting & Reconnaissance – Kali Linux

### 1. WHOIS – Domain Registration Information

![WHOIS](Screenshots/1_whois.png)

### 2. Nslookup – DNS Resolution

![Nslookup](Screenshots/3_nslookup.png)

### 3. Curl – HTTP Response Headers

![Curl](Screenshots/4_curl.png)

### 4. Wafw00f – Web Application Firewall Detection

![Wafw00f](Screenshots/5_wafw00f.png)

### 5. DNSRecon – DNS Enumeration

![DNSRecon](Screenshots/6_dnsrecon.png)

## 8.2 Network Scanning – Zenmap

### 6. Zenmap – Network Discovery Scan

![Zenmap Scan](Screenshots/7_zenmap.png)

### 7. Zenmap – Additional Scan Results

![Zenmap Additional Results](Screenshots/8_zenmap2.png)



These screenshots document the commands executed, scan results obtained, and practical activities completed during the assigned modules.

---

# Author

**Khatija Fatima**  
Cybersecurity Professional | B084

**LinkedIn:** [Khatija Fatima](https://www.linkedin.com/in/khatija-fatima-0ba150327)
