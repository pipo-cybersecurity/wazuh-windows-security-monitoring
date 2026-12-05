# Wazuh SIEM – Windows Security Monitoring & Failed Logon Detection

## Project Overview

This project demonstrates the deployment and configuration of a Wazuh Security Information and Event Management (SIEM) platform to monitor Windows security events, detect repeated failed login attempts, and investigate authentication activity.

The project was developed in a virtualized home lab using an Ubuntu-based Wazuh server and a Windows 11 endpoint.

The main objective was to gain hands-on experience with security monitoring, alert analysis, custom detection rules, Windows event investigation, and incident documentation.

## Project Objectives

- Deploy and configure a Wazuh SIEM server.
- Connect a Windows 11 endpoint using the Wazuh agent.
- Collect and monitor Windows Security events.
- Identify failed login attempts using Windows Event ID 4625.
- Create a custom Wazuh detection rule.
- Detect five failed login attempts within a two-minute period.
- Investigate generated alerts using Wazuh Dashboard and Windows Event Viewer.
- Document findings using a SOC-style investigation process.

## Lab Environment

The project was performed in a virtualized home lab.

| Component | Configuration |
|---|---|
| SIEM Platform | Wazuh |
| SIEM Server OS | Ubuntu Linux |
| Endpoint OS | Windows 11 |
| Virtualization | Oracle VirtualBox |
| Monitored Endpoint | Home_lab |
| Wazuh Agent ID | 002 |
| Windows Event ID | 4625 |
| Custom Wazuh Rule | 100100 |

### Lab Architecture

The lab consists of a Wazuh server running on an Ubuntu virtual machine and a Windows 11 endpoint monitored by the Wazuh agent.

The Windows endpoint forwards security events to the Wazuh server, where they are analyzed and displayed in the Wazuh Dashboard.

## 1. Windows Endpoint Monitoring

After installing and configuring the Wazuh agent, I successfully connected my Windows 11 endpoint to the Wazuh server.

The endpoint appeared in the Wazuh Dashboard with the following information:

- **Agent Name:** Home_lab
- **Agent ID:** 002
- **Operating System:** Windows 11

Windows Security events were successfully collected and displayed in the Wazuh Dashboard.

This confirmed that endpoint monitoring and event collection were functioning correctly.

## 2. Windows Failed Logon Detection

Windows Security Event ID **4625** records unsuccessful account logon attempts.

I used this event as the foundation for a custom Wazuh detection rule designed to identify repeated failed authentication attempts.

### Default Wazuh Rule

The default Wazuh rule used for this detection was:

| Field | Value |
|---|---|
| Rule ID | 60122 |
| Description | Logon Failure - Unknown user or bad password |
| Severity Level | 5 |

This rule identifies failed authentication events and provides the foundation for my custom detection logic.

## 3. Custom Wazuh Detection Rule

I developed custom Wazuh rule **100100** to detect five failed Windows logon events within a 120-second timeframe.

### Detection Configuration

| Setting | Value |
|---|---|
| Custom Rule ID | 100100 |
| Severity Level | 10 |
| Event Source | Windows Security |
| Event ID | 4625 |
| Frequency | 5 |
| Timeframe | 120 seconds |
| Correlation Field | `win.eventdata.ipAddress` |
| Related Rule | 60122 |
| MITRE ATT&CK | T1110 – Brute Force |

### How the Rule Works

1. Wazuh receives Windows failed logon events.
2. Default rule 60122 identifies the failed authentication events.
3. The custom rule monitors repeated events.
4. Events are correlated using the source IP address.
5. When five matching failed logon events occur within 120 seconds, Wazuh generates a Level 10 alert.

This configuration demonstrates how custom detection logic can extend the capabilities of a SIEM platform.

## 4. Detection Testing and Validation

I performed controlled testing in my home lab to verify that the custom Wazuh detection rule functioned correctly.

During testing, five failed Windows authentication events were generated within the configured two-minute timeframe.

Wazuh successfully correlated the events and triggered custom rule 100100.

### Alert Results

| Field | Result |
|---|---|
| Rule ID | 100100 |
| Severity Level | 10 |
| Windows Event ID | 4625 |
| Agent Name | Home_lab |
| Source IP | 127.0.0.1 |
| Detection Result | Successfully Triggered |

### Detection Outcome

The successful alert confirmed that the custom Wazuh rule was functioning as configured under controlled testing conditions.

![Wazuh Custom Detection Alert](screenshots/wazuh-alert-rule-100100.png)
![Wazuh Custom Detection Alert](screenshots/wazuh-alert-rule-100100-details.png)

## 5. Windows Event Viewer Investigation

After the custom Wazuh alert triggered, I used Windows Event Viewer to investigate the underlying authentication events.

I examined Windows Security Event ID 4625 and inspected its General and XML details.

### Event Investigation Results

| Event Field | Observed Value |
|---|---|
| Event ID | 4625 |
| Account Name | `HOME_LAB$` |
| Failure Reason | `%%2304` |
| Caller Process Name | `C:\Windows\System32\svchost.exe` |
| Process ID | `0x850` |
| Source Network Address | `127.0.0.1` |
| Logon Type | 2 |
| Logon Process | `User32` |
| Authentication Package | `Negotiate` |
| Status | `0xc000006d` |
| SubStatus | `0xc0000380` |

### Initial Analysis

- **Account:** `HOME_LAB$` represents the Windows computer account.
- **Source IP:** `127.0.0.1` is the loopback address, indicating local activity.
- **Process:** `svchost.exe` is a legitimate Windows process used to host system services.
- **Logon Type 2:** Indicates an interactive logon attempt.
- **Authentication Package:** Negotiate is used by Windows to select an authentication method.
- **Status:** `0xc000006d` indicates a generic logon failure.

  ![Windows Event Viewer Investigation](screenshots/windows-event-4625.png)

The available evidence did not establish that the activity originated from an external attacker.

6. Investigation Findings

The investigation confirmed that Wazuh successfully detected and correlated repeated failed Windows authentication events.

The custom detection rule 100100 generated a Level 10 alert after five matching failed logon events occurred within the configured 120-second timeframe.

Key Findings

Windows Event ID 4625 was successfully collected by Wazuh.

Custom detection rule 100100 triggered successfully.

Five failed logon events were correlated within 120 seconds.

The source address was 127.0.0.1, indicating local activity.

The associated process was svchost.exe.

The available evidence did not establish an external attack.

Investigation Classification

Controlled detection test – local failed authentication activity.

This project demonstrates successful security event detection and investigation under controlled lab conditions. The alert should not be interpreted as confirmation of a real external brute-force attack.

## 7. Recommended SOC Response

If similar alerts occur in a production environment, a SOC analyst should:

1. Review failed authentication events and their timestamps.
2. Identify the source IP address and determine whether it is local or remote.
3. Identify the affected endpoint and account.
4. Investigate the associated process and authentication details.
5. Correlate the activity with other security events.
6. Determine whether the activity is authorized, accidental, or potentially malicious.
7. Document findings and escalate unexplained suspicious activity according to organizational procedures.

## 8. Skills Demonstrated

Through this project, I gained hands-on experience with:

- SIEM deployment and configuration
- Wazuh server and agent administration
- Windows endpoint monitoring
- Windows Security Event Log analysis
- Failed authentication investigation
- Custom Wazuh detection rule development
- Event correlation and alert generation
- MITRE ATT&CK framework mapping
- Security event triage
- SOC investigation documentation

## 9. Project Conclusion

This project demonstrated how a SIEM platform can collect, analyze, and correlate endpoint security events to identify repeated authentication failures.

By configuring Wazuh, connecting a Windows endpoint, developing a custom detection rule, and investigating Windows Event ID 4625, I gained practical experience with security monitoring and incident investigation.

The successful triggering of custom rule 100100 validated the detection logic under controlled lab conditions.

This project represents a foundation for further development in Security Operations Center (SOC) monitoring, threat detection, and incident response.

## 10. Future Improvements

Potential improvements to this lab include:

- Developing additional custom Wazuh detection rules.
- Monitoring successful and failed authentication patterns.
- Investigating PowerShell activity and suspicious process execution.
- Adding additional Windows endpoints.
- Integrating network traffic analysis.
- Developing dashboards for security event visualization.
- Testing additional MITRE ATT&CK detection scenarios.

---

**Project Type:** Cybersecurity Home Lab / SIEM Monitoring  
**Platform:** Wazuh  
**Environment:** Virtualized Home Lab  
**Focus:** Security Monitoring, Detection Engineering, and Incident Investigation


