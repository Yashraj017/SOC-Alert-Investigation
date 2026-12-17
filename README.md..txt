# SOC Alert Investigation – Windows Security Event Logs
This is a very basic, beginner-level cybersecurity project designed for students taking their first steps into practical cybersecurity.
The focus is on viewing, identifying, and understanding Windows Security Event Logs rather than performing an advanced SOC investigation.

🔒 Privacy & Security: Some screenshots have been edited, and certain details have been modified or masked for privacy and security purposes. The content is shared strictly for educational purposes.
## 1. Project Overview
This project demonstrates a basic Security Operations Center (SOC) investigation using Windows Security Event Logs.

The investigation focuses on Event ID 4625, which records failed logon attempts.

## 2. Objective
- Understand Windows authentication failure events.
- Identify failed logon attempts.
- Examine event details using Windows Event Viewer.
- Document investigation findings.

## 3. Lab Environment
- Operating System: Windows 10 Home (22H2)
- Virtualization: Oracle VirtualBox
- Tool: Windows Event Viewer
- Command-line utility: auditpol

## 4. Audit Policy Configuration
The following command was used to enable failure auditing:

`auditpol /set /subcategory:"Logon" /failure:enable`

## 5. Investigation
Generated controlled failed logon attempts in the Windows 10 virtual machine and examined the resulting Event ID 4625 records.

### Observed Event Details
- Event ID: 4625
- Logon Type: 2 – Interactive
- Failed Account: xyz..
- Failure Reason: Unknown user name or bad password
- Computer: Win10

## 6. Findings
The Windows Security log recorded failed authentication attempts.

Event ID 4625 indicates that a logon attempt was unsuccessful. Logon Type 2 indicates an interactive logon attempt.

These events were generated intentionally as part of this controlled lab exercise. They do not establish that a real security attack occurred.

## 7. Evidence
The `evidence` folder contains:
- Event ID 4625 screenshot
- Exported failed-logon event file (.evtx)

## 8. Key Learnings
- Navigating Windows Event Viewer.
- Understanding Event ID 4625.
- Configuring logon failure auditing using auditpol.
- Examining authentication failure details.
- Documenting basic SOC investigation findings.

## 9. Scope and Ethics
All testing was performed in my own isolated virtual machine for educational purposes.
