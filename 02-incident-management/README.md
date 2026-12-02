# 02 — Incident management

**Status:** 🔄 In progress

Simulated enterprise incidents handled from the terminal, documented the way a support ticket would be closed in production.

## Folder layout

| Folder | Content |
|---|---|
| `incidents/` | Ticket descriptions and objectives |
| `logs/` | Simulated server and application logs |
| `backups/` | Backups created during the incidents |
| `reports/` | Diagnostic and incident reports |

## Incidents

| ID | Title | Priority | Status |
|---|---|---|---|
| [INC-0001](incidents/INC-0001-application-server-failure.md) | Application Server Failure | P2 | Pending execution |

## Workflow

1. **Ticket** — what was reported
2. **Diagnosis** — commands used and what each result showed
3. **Resolution** — what was done and why
4. **Evidence** — real terminal output
5. **Lessons learned**

Reports use the [incident report template](../templates/incident-report.md).
