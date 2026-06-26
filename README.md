# Azure Sentinel SOC Platform

A hands-on Cloud Security Operations Center (SOC) built on Azure using
Microsoft Sentinel for log ingestion, monitoring, and threat detection.

---

## Overview

This project simulates a real-world SOC environment in Azure. It
demonstrates how to collect security logs from multiple sources,
centralize them in a Log Analytics Workspace, and monitor them using
Microsoft Sentinel via the Defender Portal.

---

## Architecture

| Component                  | Purpose                          |
|---------------------------|----------------------------------|
| Resource Group             | Container for all lab resources  |
| Log Analytics Workspace    | Central log storage              |
| Microsoft Sentinel         | SIEM and threat detection        |
| Windows Server 2022 VM     | Log source                       |
| Entra ID                   | Identity log source              |
| Microsoft Defender Portal  | Unified security operations      |

---

## Tools and Technologies

- Microsoft Azure
- Microsoft Sentinel
- Log Analytics Workspace
- Microsoft Defender Portal
- Microsoft Entra ID
- Windows Server 2022
- KQL (Kusto Query Language)

---

## Data Sources Connected

- Windows Security Events
- Azure Activity Logs
- Entra ID Sign-in Logs
- Entra ID Audit Logs

---

## Lab Setup Steps

1. Created Resource Group in Central India region
2. Deployed Log Analytics Workspace
3. Enabled Microsoft Sentinel via Defender Portal
4. Connected Windows Security Events data connector
5. Connected Azure Activity Logs data connector
6. Connected Entra ID Sign-in and Audit Logs
7. Verified log ingestion using KQL queries
8. Enabled Azure Activity Workbook for visualization

---

## KQL Queries Used

### Verify Windows Security Events
```kql
SecurityEvent
| take 10

```

### Verify Entra ID Sign-in Logs
```kql
SigninLogs
| take 10
```

---

## Screenshots

> Add your screenshots here:
> - Sentinel Defender Overview
> - Connected Data Connectors
> - Security Logs

---

## Key Learnings

- Azure resource management and lab environment setup
- Log ingestion and data connector configuration
- Microsoft Sentinel setup via unified Defender Portal
- KQL basics for verifying log sources
- Cloud security monitoring fundamentals

## Author

> Ansley
