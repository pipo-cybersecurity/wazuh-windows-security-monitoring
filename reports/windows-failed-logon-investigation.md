# SOC Investigation Report: Windows Failed Logon Activity

## 1. Incident Summary

**Project:** Wazuh SIEM Home Lab  
**Endpoint:** Home_lab  
**SIEM Manager:** Wazuh-Server  
**Agent ID:** 002  
**Windows Event ID:** 4625 – Failed Logon  
**Wazuh Rule ID:** 100100  
**Alert Level:** 10 – High  

Wazuh detected and correlated five failed Windows logon events within a two-minute period. The custom detection rule generated a Level 10 alert to identify a possible brute-force pattern.

## 2. Detection Details

The custom Wazuh rule was configured to detect repeated failed logon events using:

- Rule ID: 100100
- Frequency: 5 events
- Timeframe: 120 seconds
- Matching rule: 60122
- Correlation field: `win.eventdata.ipAddress`
- MITRE ATT&CK: T1110 – Brute Force

The alert was successfully triggered during controlled testing in the home lab.

## 3. Evidence Collected

The following information was reviewed in Wazuh and Windows Event Viewer:

| Field | Observed value |
|---|---|
| Event ID | 4625 |
| Source IP | 127.0.0.1 |
| Logon Type | 2 – Interactive |
| Logon Process | User32 |
| Authentication Package | Negotiate |
| Caller Process | svchost.exe |
| Status | 0xc000006d |
| SubStatus | 0xc0000380 |
| Computer | Home_lab |

The target username was not available in the collected event details.

## 4. Investigation and Analysis

The investigation began by reviewing the Level 10 Wazuh alert and examining the associated Windows Security events.

The source IP address was identified as `127.0.0.1`, which is the loopback address used by the local machine.

The Windows Event Viewer was then used to review Event ID 4625 and verify the authentication failure information.

The caller process was identified as `C:\Windows\System32\svchost.exe`. This is a legitimate Windows process and is not, by itself, evidence of malicious activity.

The available evidence confirms repeated failed authentication events, but does not establish that an external attacker was responsible.

## 5. Findings

The investigation established the following:

1. Wazuh successfully detected five failed logon events within the configured two-minute timeframe.
2. Custom rule 100100 triggered successfully.
3. The source address was the local loopback address, 127.0.0.1.
4. The target username was not available in the reviewed event details.
5. The available evidence does not confirm a successful compromise or an external brute-force attack.

**Investigation classification:** Controlled lab detection test; no confirmed external threat.

## 6. Recommended SOC Response

A Tier 1 SOC analyst should:

- Review related Windows Security events for additional authentication activity.
- Investigate the process associated with the failed logons.
- Determine whether the authentication activity is expected.
- Monitor for additional failed or successful logon events.
- Escalate the investigation if unexplained activity continues.
- Avoid blocking 127.0.0.1 because it is the local loopback address.

## 7. Skills Demonstrated

- SIEM alert monitoring using Wazuh.
- Windows Security Event Log analysis.
- Failed authentication investigation.
- Custom detection rule creation.
- Event correlation and alert validation.
- Basic MITRE ATT&CK mapping.
- SOC investigation documentation.

## 8. Conclusion

This project demonstrated how a SIEM can identify repeated failed Windows logon events and generate a custom security alert.

The investigation also demonstrated the importance of validating alert evidence before classifying activity as malicious.

The custom Wazuh detection rule was successfully tested, and the findings were documented as part of a hands-on SOC Analyst home lab project.
