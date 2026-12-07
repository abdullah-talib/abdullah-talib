# Abdullah Bin Talib

Cybersecurity and digital forensics graduate. I build detection tools, mostly in Python, and I'm preparing for an MSc in Cyber Security in Germany. Open to Werkstudent and junior SOC / DFIR roles.

## About

- BS Digital Forensics and Cyber Security, Lahore Garrison University
- Final year project: **BTCSleuth**, a machine learning system that flags anomalous Bitcoin transactions and possible 51% attack activity
- 6 years in digital marketing before moving into security. Running outreach campaigns showed me how easily people can be profiled and targeted online, and that is a big part of why I care about phishing and social engineering defense.
- Interested in intrusion detection, network traffic analysis, anomaly detection and incident investigation
<!-- Languages, e.g.: English (IELTS x.x), Urdu (native), German (A1, learning) -->

## Projects

| Project | What it does | Stack |
|---|---|---|
| [BTCSleuth](https://github.com/abdullah-talib/BTCSleuth) | Flags anomalous Bitcoin transactions with an SVM, Random Forest, AdaBoost and XGBoost ensemble. Live Binance feed, testnet simulation, PDF reports. | Python, Flask, scikit-learn, XGBoost, SQLAlchemy |
| [NetGuard Pro](https://github.com/abdullah-talib/netguard-pro) | Network monitor with an IDS, an iptables firewall and an attack practice simulator. Detections are mapped to MITRE ATT&CK. | Python, raw sockets, iptables, Linux |

<details>
<summary>NetGuard Pro detections and MITRE ATT&CK techniques</summary>

| Detection | Technique |
|---|---|
| Port scans, NULL / XMAS / FIN stealth scans | T1046 Network Service Discovery |
| SSH, RDP, FTP, MySQL and VNC brute force | T1110 Brute Force |
| Connections to common C2 ports (4444, 6667, 31337) | T1571 Non-Standard Port |
| DNS queries to C2 or phishing domains | T1071.004 Application Layer Protocol: DNS |
| SYN and ICMP floods | T1498 Network Denial of Service |
</details>

## Skills

- **Languages:** Python, SQL, Bash, HTML/CSS/JS
- **Security:** IDS signatures, packet analysis, iptables hardening, hash-based malware checks, MITRE ATT&CK
- **ML and data:** scikit-learn, XGBoost, pandas, Jupyter
- **Platforms:** Kali Linux, Ubuntu, WSL, Flask
<!-- Add forensics / SOC tools you have actually used, e.g. Wireshark, Autopsy, FTK Imager, Volatility, Splunk, Wazuh -->

<!-- ## Certifications
- Add each one with a verification link -->

## Contact

abdullah.talib296@gmail.com
<!-- LinkedIn: https://www.linkedin.com/in/YOUR-HANDLE -->
