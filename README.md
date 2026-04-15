# Incident Reporting System

## Overview
A SharePoint Online incident reporting solution with a structured submission form, automatic severity-based routing, status tracking, and dashboard reporting.

## Features
- Power Apps form for structured incident submission
- Automatic routing based on severity (Critical → IT Director, High → IT Manager)
- Full status lifecycle: Reported → Investigating → Resolved → Closed
- SLA timer tracking (time to acknowledge, time to resolve)
- Email/Teams notifications at each stage change
- Monthly incident trend dashboard
- Post-incident review workflow for Major/Critical incidents

## Incident List Schema
| Column | Type | Description |
|--------|------|-------------|
| Title | Text | Short incident description |
| IncidentID | Text | Auto INC-YYYYMMDD-#### |
| Category | Choice | IT / Security / Facilities / HR / Safety |
| Severity | Choice | Critical / High / Medium / Low |
| Status | Choice | Reported / Investigating / Resolved / Closed |
| ReportedBy | Person | Reporter |
| AssignedTo | Person | Investigator |
| AcknowledgedAt | DateTime | Time to first response |
| ResolvedAt | DateTime | Time to resolution |
| RootCause | Note | Root cause analysis |
| Resolution | Note | Fix applied |
| SLABreached | Boolean | Whether SLA was missed |

## SLA Targets
| Severity | Acknowledge | Resolve |
|----------|-------------|---------|
| Critical | 15 mins | 4 hours |
| High | 1 hour | 8 hours |
| Medium | 4 hours | 3 days |
| Low | 1 day | 7 days |

## Project Structure
```
09-incident-reporting-system/
├── scripts/
│   ├── Provision-IncidentSystem.ps1
│   └── Get-SLABreachReport.ps1
├── config/
│   └── incident-config.json
└── docs/
    └── escalation-matrix.md
```

## License
MIT
