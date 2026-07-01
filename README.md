EmberForge — Sentinel Incident Investigation
Microsoft Sentinel | KQL | Incident Response | Detection Engineering
Overview
EmberForge is a simulated enterprise security incident investigation conducted inside Microsoft Sentinel. Using a custom log table (EmberForgeX_CL) across the emberforge.local domain environment, this project walks through the full IR lifecycle — from alert triage through root cause determination and post-incident documentation.
What This Project Demonstrates

Multi-stage KQL queries correlating events across log sources
Full incident response lifecycle: triage → hypothesis → evidence collection → root cause → documentation
Custom log table analysis using Sysmon and Windows Security event fields
Reusable detection logic and investigation playbook

Investigation Scope

Environment: emberforge.local domain
Log Table: EmberForgeX_CL (custom)
Fields Analyzed: Computer, EventCode_s, CommandLine_s, Channel_s, Caller_User_Name_s
Investigation Window: January 30–31, 2026
Hosts in Scope: 3 endpoints

Tools & Technologies

Microsoft Sentinel
KQL (Kusto Query Language) — advanced multi-stage queries
Sysmon
Windows Security Event Logs
MITRE ATT&CK Framework

IR Lifecycle Documented

Alert Triage
Hypothesis Formation
Evidence Collection
Threat Actor Movement Analysis
Attack Timeline Reconstruction
Root Cause Determination
Post-Incident Documentation

Files in This Repository

README.md — Project overview and investigation summary
kql_queries/ — All KQL queries used during the investigation
investigation_report.md — Full IR report with timeline and findings
detection_playbook.md — Reusable detection logic for production SOC environments
