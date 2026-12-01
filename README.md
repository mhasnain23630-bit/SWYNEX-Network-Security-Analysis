# SWYNEX – Network Security Analysis

## Cybersecurity Internship Project

### 1. Project Overview

This project focuses on practical network security analysis through network traffic capture, monitoring, and protocol inspection.

The assessment was performed using **Kali Linux** and **Wireshark** to observe network communication, analyze different protocols, and identify potential security concerns in the captured traffic.

### 2. Project Objectives

- Capture and monitor network traffic.
- Identify commonly used network protocols.
- Analyze DNS, ICMP, TCP, TLS, and HTTP traffic.
- Understand encrypted and unencrypted communication.
- Examine network packets and communication patterns.
- Document findings and provide security recommendations.

### 3. Tools and Technologies

| Tool | Purpose |
|---|---|
| Kali Linux | Security testing environment |
| Wireshark | Network traffic capture and analysis |
| TShark | Command-line packet analysis |
| Ping | Network connectivity testing |
| Nslookup | DNS troubleshooting |

### 4. Protocols Analyzed

| Protocol | Purpose |
|---|---|
| DNS | Domain name resolution |
| ICMP | Network connectivity testing |
| TCP | Reliable data transmission and connection management |
| TLS | Encrypted network communication |
| HTTP | Web communication |

### 5. Key Findings

The following observations were identified during the examination of the captured traffic:

- DNS traffic was observed, including a query for `ads.mozilla.org`.
- ICMP analysis showed four Echo Requests and four Echo Replies.
- TCP analysis identified ACK, FIN-ACK, and RST-ACK packets.
- TLS 1.2 Application Data traffic was observed.
- No matching HTTP packets were identified using the HTTP display filter in the examined capture.

**Overall Result:** No confirmed malicious activity was identified in the examined traffic.

### 6. Security Recommendations

- Monitor unusual DNS queries and network communication.
- Investigate unexpected TCP resets when supported by additional evidence.
- Use secure HTTPS/TLS communication.
- Maintain updated operating systems and applications.
- Apply appropriate firewall rules.
- Perform regular network traffic monitoring and security assessments.

### 7. Repository Structure

```text
SWYNEX-Network-Security-Analysis/
│
├── README.md
│
├── Report/
│   └── Network_Security_Analysis.pdf
│
├── Evidence/
│   ├── 05_live_packet_capture.png
│   ├── 10_dns_packet_analysis.png
│   ├── 11_icmp_packet_analysis.png
│   ├── 12_tcp_packet_analysis.png
│   ├── 13_tls_packet_analysis.png
│   └── 14_http_packet_analysis.png
│
└── Documentation/
    └── Technical_Findings.md
```

### 8. Learning Outcomes

Through this project, I gained practical experience in:

- Network traffic capture and monitoring.
- Wireshark packet inspection.
- Understanding common network protocols.
- Basic network troubleshooting.
- Identifying and documenting potential security concerns.
- Preparing technical security reports.

### 9. Project Limitations

The findings are based only on the traffic captured during this assessment. They do not represent a complete security audit or guarantee that the entire network is free from malicious activity.

### 10. Disclaimer

This project was conducted as part of a cybersecurity internship assessment using the available testing environment. All analysis was limited to the captured network traffic.

**Prepared By:** Hasnain  
**Organization:** SWYNEX  
