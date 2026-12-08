<div align="center">

```mermaid
ishikawa-beta
  Blue Team Defensive Operations
    Months 1-2: Foundations and Architecture
      Governance
        Blue team charter
        Roles and responsibilities
        Escalation paths
        Legal and privacy requirements
      Asset awareness
        Critical systems
        Data classification
        Business services
        Identity infrastructure
      Network foundations
        TCP-IP
        DNS
        HTTP and TLS
        Firewalls and network flows
      Host foundations
        Windows security
        Linux security
        Active Directory
        Cloud identity
      Deliverables
        Asset inventory
        Network diagram
        Defensive architecture baseline

    Months 3-4: Telemetry and SIEM
      Endpoint telemetry
        Windows Event Logs
        Sysmon
        Linux auditd
        EDR telemetry
      Network telemetry
        DNS
        Proxy
        Firewall
        Zeek
        Suricata
      Cloud telemetry
        Identity-provider logs
        Control-plane logs
        Workload logs
        Storage access logs
      SIEM engineering
        Collection
        Parsing
        Normalization
        Enrichment
        Retention
      Query languages
        KQL
        SPL
        ES-QL
        Lucene
      Deliverables
        Telemetry catalogue
        Log-health dashboard
        Investigation dashboard

    Months 5-6: Detection and Investigation
      Detection engineering
        Detection hypothesis
        Threat behavior
        Required telemetry
        Expected evidence
      Detection content
        Sigma
        Native SIEM queries
        Correlation rules
        Behavioral analytics
      Detection quality
        False positives
        False negatives
        Threshold tuning
        Environmental baselines
      Alert triage
        Validation
        Enrichment
        Prioritization
        Escalation
      Investigation
        Timeline reconstruction
        Process trees
        Entity correlation
        Evidence preservation
      Deliverables
        Detection repository
        Triage checklist
        Investigation report

    Months 7-8: Endpoint, Identity, Network and Cloud
      Endpoint defense
        Process execution
        File activity
        Registry changes
        Persistence indicators
        EDR containment
      Identity defense
        Authentication anomalies
        Privileged access
        Group membership changes
        Token and session activity
      Network defense
        Beaconing
        Lateral movement
        DNS anomalies
        Suspicious data transfer
      Cloud defense
        Control-plane changes
        Workload identity
        Storage access
        Security-group changes
      Threat hunting
        Hypothesis
        Data collection
        Analysis
        Findings
        Detection creation
      Deliverables
        Endpoint playbook
        Identity playbook
        Network and cloud hunt report

    Months 9-10: Incident Response and Threat Hunting
      Incident management
        Classification
        Prioritization
        Coordination
        Communication
      Response
        Containment
        Eradication
        Recovery
        Validation
      Forensics
        Disk evidence
        Memory evidence
        Network evidence
        Cloud evidence
      Threat intelligence
        Indicators
        Adversary behavior
        ATT&CK mapping
        Intelligence requirements
      Hunting operations
        Hunt hypothesis
        Query development
        Evidence review
        Detection opportunities
      Deliverables
        Incident playbook
        Forensic report
        Intelligence-led hunt package

    Months 11-12: Automation and Improvement
      Automation
        Python
        PowerShell
        SOAR workflows
        API integrations
      Metrics
        Mean time to detect
        Mean time to acknowledge
        Mean time to contain
        False-positive rate
      Coverage
        Techniques monitored
        Detection validation
        Telemetry availability
        Regression testing
      Continuous improvement
        Lessons learned
        Detection tuning
        Playbook revision
        Control remediation
      Capstone
        Incident simulation
        SOC investigation
        Containment decision
        Executive report
      Deliverables
        Automated enrichment workflow
        Blue team scorecard
        Capstone incident report
```

# **`Awesome`** [Blue](https://wikipedia.org/wiki/Blue_team_(computer_security)) [Teaming](https://www.ibm.com/think/topics/blue-team) [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
</div>

[![YouTube](https://img.shields.io/badge/YouTube-%23FF0000.svg?style=for-the-badge&logo=YouTube&logoColor=white)](https://youtube.com/playlist?list=PL9V4Zu3RroiX2vPB0Y0Qwt0fFvNY9fKgT&si=qtPGnoYjPYoUO9LV)
[![Reddit](https://img.shields.io/badge/Reddit-FF4500?style=for-the-badge&logo=reddit&logoColor=white)](https://www.reddit.com/r/blueteamsec/)

<p align="center">
    <a href="https://github.com/cybersecurity-dev/"><img height="25" src="https://github.com/cybersecurity-dev/cybersecurity-dev/blob/main/assets/github.svg" alt="GitHub"></a>
    &nbsp;
    <a href="https://www.youtube.com/@CyberThreatDefence"><img height="25" src="https://github.com/cybersecurity-dev/cybersecurity-dev/blob/main/assets/youtube.svg" alt="YouTube"></a>
    &nbsp;
    <a href="https://cyberthreatdefence.com/my_awesome_lists"><img height="20" src="https://github.com/cybersecurity-dev/cybersecurity-dev/blob/main/assets/blog.svg" alt="My Awesome Lists"></a>
    <img src="https://github.com/cybersecurity-dev/cybersecurity-dev/blob/main/assets/bar.gif">
</p>

## 📖 Contents
- [Blue Teams vs Purple Teams vs. Red Teams](#blue-teams-vs-purple-teams-vs-red-teams)
- [My Other Awesome Lists](#my-other-awesome-lists)
- [Contributing](#contributing)
- [Contributors](#contributors)

## Blue Teams vs [Purple Teams](https://github.com/cybersecurity-dev/awesome-purple-teaming) vs. [Red Teams](https://github.com/cybersecurity-dev/awesome-red-teaming)

## Blue Team: Summary by Phase

| Blue Team Phase | Objective | Key Activities | Common Tools |
|----------------|-----------|---------------|--------------|
| **1. Asset Discovery** | Identify and inventory assets | Discover hosts, services, applications, and external exposure | Nmap, Masscan, ZMap, Shodan |
| **2. Security Hardening** | Reduce attack surface | Patch systems, secure configurations, enforce baseline controls | Lynis, CIS-CAT, OpenSCAP, Group Policy |
| **3. Vulnerability Management** | Find and prioritize weaknesses | Scan, assess, and remediate vulnerabilities | Nessus, OpenVAS, Qualys VMDR, Rapid7 InsightVM |
| **4. Log Collection** | Gather security telemetry | Collect logs from endpoints, servers, applications, and network devices | Sysmon, Wazuh, Logstash, Fluentd |
| **5. Monitoring & Alerting** | Detect suspicious activity | Correlate logs and generate alerts | Splunk, Microsoft Sentinel, QRadar, Elastic SIEM, Graylog |
| **6. Network Security Monitoring** | Detect network-based attacks | Analyze traffic, identify anomalies, inspect communications | Zeek, Suricata, Snort, Security Onion, Wireshark |
| **7. Endpoint Detection & Response** | Detect threats on endpoints | Monitor processes, file activity, persistence, and malware | Microsoft Defender for Endpoint, CrowdStrike Falcon, SentinelOne, Cortex XDR |
| **8. Threat Intelligence** | Enrich investigations | Collect, share, and consume indicators of compromise (IOCs) and threat intelligence | MISP, OpenCTI, Maltego, VirusTotal |
| **9. Threat Hunting** | Proactively search for threats | Investigate suspicious behaviors not detected by alerts | Velociraptor, Sentinel, Splunk, Elastic, KQL |
| **10. Incident Response** | Investigate and contain incidents | Triage alerts, isolate devices, eradicate threats | TheHive, Cortex XSOAR, Defender XDR, GRR |
| **11. Digital Forensics** | Analyze evidence after compromise | Investigate endpoints, memory, and artifacts | Volatility, Autopsy, Velociraptor, Chainsaw |
| **12. Recovery & Remediation** | Restore business operations | Remove persistence, restore systems, validate fixes | Backup Solutions, EDR Platforms, IR Playbooks |
| **13. Automation & Orchestration** | Improve operational efficiency | Automate alert handling and response actions | Cortex XSOAR, Splunk SOAR, Tines |
| **14. Reporting & Compliance** | Measure and improve security posture | Generate dashboards, audit reports, and compliance evidence | Kibana, Power BI, Splunk, QRadar |



##
### My Other Awesome Lists
You can access the my other awesome lists [here](https://cyberthreatdefence.com/my_awesome_lists)

### Contributing

[Contributions of any kind welcome, just follow the guidelines](contributing.md)!

### Contributors

[Thanks goes to these contributors](https://github.com/cybersecurity-dev/awesome-blue-teaming/graphs/contributors)!

[🔼 Back to top](#awesome-blue-teaming-)
