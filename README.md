# Credential Exposure Analysis

## Objective
The purpose of this lab is to analyze how legacy HTTP protocols transmit sensitive information and demonstrate the critical vulnerability of plaintext authentication. By analyzing network traffic, this project illustrates how threat actors can intercept unencrypted parameters.

## Tools & Resources Used
* Network Protocol Analyzer: Wireshark
* Target Application: Acunetix Vulnerable Web App (`http://testphp.vulnweb.com/login.php`)

## Execution Steps
1. Initiate Packet Capture: Started a live network capture on the active interface using Wireshark.
   <img width="1949" height="969" alt="image" src="https://github.com/user-attachments/assets/a9cf93d3-b4a7-4a60-8329-e52391283553" />
3. Simulate Authentication: Navigated to the target HTTP login page via a web browser and submitted test login credentials.
4. Isolate Traffic: Stopped the Wireshark capture and applied the following display filter to isolate the authentication submission:
   `http.request.method == POST`
5. **Packet Investigation:** Selected the relevant HTTP POST packet and analyzed the **HTML Form URL Encoded** section. 
6. **Credential Extraction:** Successfully identified and extracted the `uname` and `pass` parameters transmitted in clear text.

> **[Insert Screenshot Here: Show the Wireshark interface with the POST filter applied and the clear text credentials highlighted in the packet details pane]**

## 🚨 Business Impact (Credential Sniffing)
This analysis demonstrates the severe risk of credential sniffing over unencrypted channels. If an attacker is positioned on the same network (e.g., public Wi-Fi, compromised router, or via ARP spoofing), they can passively harvest these credentials. 

**Analyst Note:** As an L1 SOC Analyst, any internal or external authentication page transmitting data without TLS/HTTPS encryption should be flagged immediately as a high-risk vulnerability, as it can lead to unauthorized access and lateral movement.

## 🛡️ Remediation & Recommendations
To mitigate this vulnerability, the following actions should be taken:
* **Enforce HTTPS:** Implement Transport Layer Security (TLS) across all web assets.
* **Traffic Redirection:** Configure the web server to automatically redirect all Port 80 (HTTP) traffic to Port 443 (HTTPS).
* **HSTS Implementation:** Enable HTTP Strict Transport Security (HSTS) headers to force web browsers to interact with the site only over secure connections.
