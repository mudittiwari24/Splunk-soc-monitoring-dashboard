\# SOC Monitoring Dashboard using Splunk SIEM



\## Overview



This project demonstrates the implementation of a Security Information and Event Management (SIEM) lab using Splunk Enterprise and Splunk Universal Forwarder.



The dashboard collects and analyzes Windows Security, System, and Application logs to provide real-time visibility into system activities and security events.



\---



\## Architecture



Windows 11 Host

│

├── Windows Event Logs

│   ├── Security

│   ├── System

│   └── Application

│

├── Splunk Universal Forwarder

│

└── Splunk Enterprise

&#x20;   ├── Log Collection

&#x20;   ├── Event Analysis

&#x20;   ├── Security Monitoring

&#x20;   └── Dashboard Visualization



\---



\## Features



\- Centralized Windows Log Collection

\- Security Event Monitoring

\- System Event Monitoring

\- Application Event Monitoring

\- Top Security Event Analysis

\- Security Event Timeline Visualization

\- User Activity Monitoring



\---



\## Dashboard Panels



\### Total Events

Displays the total number of collected events.



\### Security Events

Displays the total number of Windows Security events.



\### System Events

Displays the total number of Windows System events.



\### Application Events

Displays the total number of Windows Application events.



\### Top Security Event IDs

Shows the most frequently occurring Windows Security Event IDs.



\### Security Events Timeline

Displays security event trends over time.



\### Top User Activity

Shows user activity distribution.



\### Successful Logins

Visualizes successful login activity.



\---



\## Technologies Used



\- Splunk Enterprise

\- Splunk Universal Forwarder

\- Windows Event Logs

\- SPL (Search Processing Language)



\---



\## Screenshots



\### Dashboard Overview



!\[Dashboard Overview](screenshots/dashboard-overview.png)



\### Top Security Event IDs



!\[Top Security Events](screenshots/top-security-events.png)



\---



\## Author



Mudit Tiwari

