<p align="center">
  <img src="./assets/signal.svg" width="100%" alt="Yousef Gaddah â€” Cybersecurity engineering student at ENIM in Rabat. Animated network radar.">
</p>

Iâ€™m a cybersecurity and cloud computing engineering student at **ENIM, Rabat**. I build small networks, collect security events and test whether an analyst can trace an alert back to its source.

[LinkedIn](https://www.linkedin.com/in/yousef-gaddah-b6a165342) Â· [All repositories](https://github.com/gaddah-yousef?tab=repositories)

## Start here

### [SecureCorp](https://github.com/gaddah-yousef/SecureCorp) Â· Linux infrastructure & security monitoring

<img src="./assets/securecorp.gif" width="100%" alt="SecureCorp lab replay. A rotating 3D network sphere accompanies the path from a ModSecurity HTTP 403 to Wazuh rule 30411 and a local Postfix notification.">

Can a web application firewall block a test request while keeping the intranet available? In my three-VM lab, I verified the HTTP sequence **200 â†’ 403 â†’ 200**, traced the refusal to Wazuh rule **30411** and checked the notification in the local mailbox.

[Web configuration](https://github.com/gaddah-yousef/SecureCorp/tree/main/web) Â· [Suricata rules](https://github.com/gaddah-yousef/SecureCorp/blob/main/suricata/local.rules) Â· [Lab checks](https://github.com/gaddah-yousef/SecureCorp/blob/main/services/ACCES.md)

<details>
<summary><b>Investigate the alert</b> · Evidence from the lab</summary>

| UTC | Source | Observation |
| --- | --- | --- |
| 16:44:21 | Suricata | The control DNS query was allowed. |
| 16:44:29 | ModSecurity | The test header triggered a web request denial. Wazuh recorded rule 30411. |
| 16:44:29 | Suricata | A separate DNS test matched the block rule. |
| 16:44:31 | Postfix | The local notification carried the WAF rule number. |

The DNS and web tests ran independently. Only the web denial triggered this email.

[Inspect the response script](https://github.com/gaddah-yousef/SecureCorp/blob/main/services/soc-incident) · [Read the Wazuh configuration](https://github.com/gaddah-yousef/SecureCorp/blob/main/services/response.xml)

</details>

## More projects

| Area | Project | What I worked on |
| :--- | :--- | :--- |
| Detection engineering | [SOC-LAB](https://github.com/gaddah-yousef/SOC-LAB) | Correlating Windows endpoint events with network alerts in a segmented lab. |
| Threat intelligence | [Cyber Threat Intelligence](https://github.com/gaddah-yousef/-PFA-Cyber-Threat-Intelligence) | Processing vulnerability data and prioritizing risks for small businesses. |
| IoT security | [Smart Hospital](https://github.com/gaddah-yousef/-Smart-Hospital-SIEM) | Monitoring connected medical devices in a simulated hospital network. |
| Automation | [n8n Security Audit](https://github.com/gaddah-yousef/-n8n-security-audit) | Automating repository checks for secrets and configuration issues. |
| Application security | [YGscan](https://github.com/gaddah-yousef/YGscan) | Building a modular Python scanner for authorized web security assessments. |

## Tools I use

- **Investigations** Â· Wazuh, Splunk, Sysmon, Suricata, Zeek
- **Infrastructure** Â· Linux, Active Directory, WireGuard, Docker, AWS, Azure
- **Development & monitoring** Â· Python, Bash, FastAPI, GitHub Actions, Prometheus, Grafana
