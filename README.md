# FORGE LINUX LAB — Linux IT Operations Lab

![Linux](https://img.shields.io/badge/Linux-practical%20fundamentals-informational)
![Bash](https://img.shields.io/badge/Bash-practical%20fundamentals-informational)
![WSL](https://img.shields.io/badge/WSL-in%20use-informational)
![Status](https://img.shields.io/badge/status-in%20development-yellow)

Hands-on Linux learning repository focused on IT operations, system administration, incident resolution and technical documentation.

I work in Level 2 application support (enterprise CPQ platform, ServiceNow, incident management). This lab is where I build the Linux and Bash skills behind infrastructure troubleshooting, one documented exercise at a time.

> All exercises run in a personal lab environment (Ubuntu on WSL). Incidents are **simulated** enterprise scenarios; no production systems or employer data are involved.

---

## Repository structure

```
linux-it-operations-lab/
├── README.md
├── 01-filesystem-management/      # Navigation, file and directory management, Bash expansions
├── 02-incident-management/        # Simulated incidents: logs, backups, reports
│   ├── backups/
│   ├── incidents/
│   ├── logs/
│   └── reports/
├── 03-system-information/         # System diagnostics (planned)
└── templates/                     # Incident report and runbook templates
```

---

## 01 — Current technical knowledge

Only skills I have already practiced are listed here.

**Filesystem navigation:** `pwd`, `ls`, `cd`, `cd ..`, `~`, `.`, `tree`

**File and directory management:** `mkdir`, `mkdir -p`, `touch`, `cp -r`, `mv`, `mv -i`, `rm -i`, `nano`, `cat`

**Bash shell operations:**
- Brace expansion
- Wildcards (`*`)
- Absolute and relative paths
- Hierarchical filesystem organization
- Creating multiple directories in a single command

Details and examples: [01-filesystem-management](01-filesystem-management/README.md)

---

## 02 — Learning roadmap

| Area | Status |
|---|---|
| Linux terminal and navigation | ✅ Practiced |
| Filesystem management | ✅ Practiced |
| File manipulation | ✅ Practiced |
| Bash expansions and wildcards | ✅ Practiced |
| GitHub repository organization | 🔄 In progress |
| Incident management | 🔄 In progress |
| Log analysis | ⏳ Pending |
| Text filtering and pipelines | ⏳ Pending |
| Backup and recovery | ⏳ Pending |
| Users and permissions | ⏳ Pending |
| Process management | ⏳ Pending |
| System monitoring | ⏳ Pending |
| Service management | ⏳ Pending |
| Linux networking | ⏳ Pending |
| Package management | ⏳ Pending |
| Bash scripting | ⏳ Pending |
| Task automation | ⏳ Pending |
| Linux server administration | ⏳ Pending |
| Security and system hardening | ⏳ Pending |
| Docker and containers | ⏳ Pending |

Status changes only when an exercise has been executed and documented in this repository.

---

## 03 — Next exercise

**[INC-0001 — Application Server Failure](02-incident-management/incidents/INC-0001-application-server-failure.md)** · P2 · Pending execution

Simulated server logs, application and database connection errors, filtering critical events, backups and a diagnostic report.

---

## 04 — Professional application

The lab builds skills that complement my L2 support experience:

- Technical troubleshooting
- Incident management
- Application support
- Enterprise IT operations
- Technical documentation
- Root cause analysis
- System administration
- Automation

---

## 05 — Technology stack

| Technology | Current level |
|---|---|
| Linux | Practical fundamentals |
| Bash | Practical fundamentals |
| WSL | Practical use |
| Filesystem management | Practical fundamentals |
| GitHub | In progress |
| Git | Pending formal practice |
| Bash scripting | Pending |
| Linux system administration | Pending |

---

## 06 — Project objective

Build a practical Linux and IT operations portfolio through hands-on exercises, simulated enterprise incidents, technical documentation, troubleshooting scenarios and automation projects.

Method for every exercise: **Ticket → Diagnosis → Resolution → Evidence → Lessons learned.**

---

**Liam Camacho Flores** · IT Support Specialist (L2) · [LinkedIn](https://www.linkedin.com/in/liam-camacho-flores-023a30226/)
