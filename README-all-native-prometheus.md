# Network & Employment Management System

> [!abstract] Overview
> Network & Employment Management System is a server and workstation monitoring
> platform for enterprise clients. It uses a fully native Windows Server 2022 stack —
> Prometheus, windows_exporter, blackbox_exporter and Grafana — together with a
> .NET 10 web application to track server health, workstation availability, employee
> login/logout activity, application usage and active/idle time, and turns that data
> into centralized dashboards, alerts and management reports.

**Course:** CS118 — Software Engineering 1 · **Team:** TEAM NAME · **Status:** `#status/in-progress`

> **Deployment model:** Every component runs natively on Windows Server 2022 — no Linux
> VM, no containers. ASP.NET Core 10 on IIS + Prometheus + Grafana + .NET 10 worker
> services + SQL Server 2022.

> [!note] Deviation from the original lab objective
> The lab brief named **Zabbix**. Zabbix Server has no supported native Windows build
> (only the agent and web frontend do), so this deployment substitutes an equivalent
> native Windows monitoring stack. The objective below has been rewritten to match.

## Objectives

A. Network and Server Monitoring
   - Deploy Prometheus 3.x, windows_exporter and blackbox_exporter natively on Windows Server 2022.
   - Monitor CPU, RAM, disk, and network utilization.
   - Monitor server availability, uptime and critical services.
   - Configure automated system alerts.

B. Workstation Monitoring
   - Register and configure office workstations.
   - Monitor workstation availability and system health (disks, CPU temps, GPU temps).
   - Monitor workstation network connectivity (throughput, jitter, times of disconnection).
   - Develop a workstation monitoring dashboard.

C. Employee Computer Usage Analytics
   - Implement workstation login/logout tracking.
   - Develop application usage monitoring.
   - Implement approval website/domain usage analytics.
   - Develop active and idle time tracking.

D. Dashboard and Reporting
   - Develop and customize centralized monitoring dashboards.
   - Integrate server and workstation monitoring information.
   - Develop management reporting modules.
   - Implement automated alerts and notifications.
   - Prepare technical documentation and user manuals.

## Architecture

```mermaid
flowchart LR
    subgraph Win["Windows Server 2022 — single host, all native"]
        IIS["IIS 10 + .NET 10 app<br/>Blazor dashboard, API, reports"]
        SQL[("SQL Server 2022<br/>users, sessions, app usage")]
        PROM["Prometheus 3.x<br/>TSDB (Windows service)"]
        BB["blackbox_exporter<br/>ICMP / TCP / HTTP probes"]
        GF["Grafana OSS<br/>dashboards + alert rules"]
        IIS --> SQL
        PROM -->|scrape| WEX_S["windows_exporter :9182"]
        PROM -->|probe| BB
        GF -->|PromQL| PROM
        IIS -->|"PromQL HTTP API"| PROM
    end
    subgraph Hosts["Workstations & servers"]
        WEX["windows_exporter (MSI)"]
        AG["Nems.Agent (.NET 10 service)<br/>login/logout, apps, idle, temps"]
    end
    WEX -->|metrics :9182| PROM
    AG -->|usage events / HTTPS| IIS
    BB -.->|"ping / TCP probes"| Hosts
    GF -->|"SMTP / Teams / Telegram"| ALERT(["Alert channels"])
```

## Features

| Feature                  | Short description                                                                                             |
| ------------------------ | ------------------------------------------------------------------------------------------------------------- |
| SERVER MONITORING        | windows_exporter tracks CPU, RAM, disk and network utilization on Windows Server 2022.                          |
| SERVER AVAILABILITY      | Prometheus + blackbox_exporter monitor availability and uptime in real time.                                   |
| SERVICE MONITORING       | The windows_exporter `service` collector flags critical Windows services that stop or fail.                    |
| SYSTEM ALERTS            | Grafana alert rules send notifications when thresholds are breached or a host goes down.                       |
| WORKSTATION REGISTRATION | Registers and configures office workstations in the monitoring system.                                         |
| WORKSTATION HEALTH       | Monitors workstation availability, disk usage, CPU temperature and GPU temperature.                            |
| NETWORK CONNECTIVITY     | windows_exporter network counters and blackbox probes measure throughput, jitter and disconnection events.     |
| WORKSTATION DASHBOARD    | Displays workstation availability, health and connectivity on a dedicated dashboard.                           |
| LOGIN/LOGOUT TRACKING    | Records workstation login and logout events per user.                                                          |
| APPLICATION USAGE        | Monitors which applications are used on workstations and for how long.                                        |
| WEBSITE ANALYTICS        | Analyzes usage of approved websites and domains.                                                               |
| ACTIVE/IDLE TRACKING     | Tracks active and idle time on workstations.                                                                   |
| CENTRAL DASHBOARD        | Grafana and Blazor dashboards integrate Prometheus metrics with employee usage data.                           |
| MANAGEMENT REPORTING     | Generates PDF and Excel reports on system health, usage and trends for management.                             |
| NOTIFICATIONS            | Delivers automated alerts and notifications through email, Teams and Telegram.                                 |
| DOCUMENTATION            | Provides technical documentation and user manuals for the monitoring system.                                   |

> [!tip] Full feature list
> See [[FEATURES|Features]] for feature IDs, descriptions and assigned developers.

## Technologies Used

| Layer | Technology | Purpose |
| --- | --- | --- |
| Server OS | Windows Server 2022, IIS 10 | Whole stack runs natively, no virtualization required |
| Metrics engine | Prometheus 3.x (windows-amd64), Windows service via WinSW/NSSM | Scraping, TSDB, PromQL, local retention |
| Host exporter | windows_exporter (MSI) | CPU, memory, disk, network, services, textfile metrics |
| Availability probes | blackbox_exporter (windows-amd64) | ICMP/TCP/HTTP probes; latency, jitter, packet loss, disconnect timeline |
| Temperature probe | PowerShell scheduled task + LibreHardwareMonitorLib → `textfile_inputs\*.prom` | CPU/GPU temps not exposed by WMI reliably |
| Dashboards & alerting | Grafana OSS (Windows MSI) | Dashboards, alert rules, contact points (SMTP, Teams, Telegram) |
| Runtime | .NET 10 LTS (ASP.NET Core 10) | Web app, API and workstation agent in one language |
| Web host | IIS 10 + ASP.NET Core Hosting Bundle | HTTPS, app pool, Windows Authentication |
| Front end | Blazor Web App + Bootstrap 5 + Chart.js / ApexCharts | Application UI, registration, reports |
| Realtime | SignalR (WebSocket) | Live dashboard updates |
| Database | SQL Server 2022 (Express for dev) + EF Core 10 | Users, workstations, login sessions, app/website usage, alerts |
| Authentication | Windows Authentication (Kerberos/NTLM) + AD groups; ASP.NET Core Identity fallback | Role mapping: Administrator, IT Manager, Supervisor, Employee |
| Workstation agent | .NET 10 Worker Service (Windows Service, published self-contained) | Login/logout (Event Log 4624/4634), foreground apps (ETW/WinEventHook), idle time (`GetLastInputInfo`), ships events to the app API |
| Integration | PromQL HTTP API (`/api/v1/query`, `/api/v1/query_range`) | Reports and app dashboards read metrics from Prometheus |
| Reporting | QuestPDF (PDF), ClosedXML (Excel), Hangfire or Task Scheduler | Scheduled management reports |
| Notifications | Grafana contact points + MailKit in the app | Automated alerts |
| Logging | Serilog with Windows Event Log sink | Operational auditing |
| Testing | xUnit + FluentAssertions, Playwright, `promtool test rules` | Unit, integration, UI and alert-rule tests |
| Packaging | WiX Toolset v5 MSI; Group Policy / Intune deployment | Silent install of agent and windows_exporter |
| CI | GitHub Actions on `windows-latest` | Build, test, MSI artifact |
| Version control | Git and GitHub | Source control and pull requests |
| Tools | Visual Studio 2022, SSMS, Postman, Prometheus, Grafana, Obsidian | Development and documentation |

## How to Run the System

> [!info] Requirements
> - Windows Server 2022 with **IIS 10** (WebSocket Protocol feature enabled)
> - **Prometheus 3.x** windows-amd64 release + WinSW or NSSM for service wrapping
> - **windows_exporter** MSI on the server and every monitored workstation
> - **blackbox_exporter** windows-amd64 release
> - **Grafana OSS** for Windows (MSI)
> - **.NET 10 SDK** and the **ASP.NET Core 10 Hosting Bundle**
> - **SQL Server 2022** (Express is sufficient)
> - Git

### Setup

1. Clone the repository:

   ```bash
   git clone REPOSITORY-URL
   cd PROJECT-FOLDER
   ```

2. Install Prometheus as a Windows service (elevated PowerShell):

   ```powershell
   # place prometheus.exe and prometheus.yml under C:\Monitoring\prometheus
   winsw install C:\Monitoring\prometheus\prometheus-service.xml
   winsw start prometheus
   ```

   Scrape targets are listed in `deploy/prometheus/prometheus.yml` (workstation `windows_exporter` on `:9182`, `blackbox_exporter` on `:9115`, Prometheus itself). Keep `:9090` bound to `127.0.0.1` unless remote access is required.

3. Install `windows_exporter` on the server and workstations (deploy via Group Policy):

   ```powershell
   msiexec /i windows_exporter-0.30.0-amd64.msi ENABLED_COLLECTORS="cpu,cs,logical_disk,memory,net,os,service,system,textfile" LISTEN_PORT=9182
   New-NetFirewallRule -DisplayName "windows_exporter" -Direction Inbound -Protocol TCP -LocalPort 9182 -RemoteAddress <prometheus-ip> -Action Allow
   ```

4. Configure `blackbox_exporter` with the ICMP/TCP/HTTP modules from `deploy/blackbox/blackbox.yml` and install it the same way.

5. (Optional) Schedule `scripts/temps-to-prom.ps1` to write CPU/GPU temperatures from LibreHardwareMonitorLib into `C:\ProgramData\windows_exporter\textfile_inputs\temps.prom` for the textfile collector.

6. Install Grafana, add the Prometheus datasource (`http://localhost:9090`), and import the provisioned dashboards and alert rules from `deploy/grafana/`.

7. Apply the application database migrations:

   ```bash
   dotnet ef database update --project src/Nems.Infrastructure --startup-project src/Nems.Web
   ```

8. Publish and create the IIS site:

   ```powershell
   dotnet publish src/Nems.Web -c Release -o C:\inetpub\nems
   New-Website -Name "NEMS" -PhysicalPath C:\inetpub\nems -Port 8080 -ApplicationPool "NEMS"
   ```

9. Install the workstation usage agent (MSI or `sc.exe`):

   ```powershell
   sc.exe create NemsAgent binPath= "C:\Program Files\NEMS\Agent\Nems.Agent.exe" start= auto
   ```

10. Open `http://localhost:8080` and sign in with a test account.

> [!warning] Secrets
> Never commit `.env` files, `appsettings.Production.json`, database passwords or API keys.
> Ask a teammate privately for local credentials.

### Test Accounts

| Role | Username | Password |
| --- | --- | --- |
| Administrator | ADMIN01 | PASSWORD |
| IT Manager | ITMGR01 | PASSWORD |
| Supervisor | SUP01 | PASSWORD |
| Employee | EMP01 | PASSWORD |

> [!caution] Known limitations
> - **Zabbix is not used**, because its server has no supported native Windows build.
>   This README records the substitution explicitly.
> - **Prometheus ships no official Windows service wrapper**; WinSW/NSSM is required and
>   must be verified after patching and reboots.
> - **Website/domain analytics** cannot be read reliably from a service; browser history
>   is per-user and encrypted. This feature requires a browser extension or proxy/DNS
>   log source and is scoped accordingly.
> - **CPU/GPU temperatures** depend on LibreHardwareMonitor and the motherboard; readings
>   may be unavailable on some models.
> - Grafana alerting does not provide Zabbix-style maintenance windows or host
>   dependencies out of the box; use mute timings.
> - High-cardinality per-user usage events are stored in **SQL Server**, not Prometheus.

## Documentation Map

| Note | Contents |
| --- | --- |
| [[FEATURES\|Features]] | System functionalities and assigned developers |
| [[SYSTEM-DESIGN\|System Design]] | User roles, workflow, modules and database entities |
| [[CONTRIBUTING\|Contributing]] | Team assignments and Git collaboration guidelines |
| [[TESTING\|Testing]] | Test cases and results |

## Team

| Name | Role |
| --- | --- |
| NAME | PROJECT LEAD / BACKEND & WEB |
| NAME | DEVELOPER — WORKSTATION AGENT |
| NAME | DEVELOPER — DASHBOARDS & REPORTING |
| NAME | DOCUMENTATION / QA |

## Status and License

- [ ] Milestone 1 — Prometheus, windows_exporter, blackbox_exporter and Grafana running; base app on IIS
- [ ] Milestone 2 — .NET workstation agent reporting login/logout, application usage and idle time
- [ ] Milestone 3 — centralized dashboards, alerts and management reports
- [ ] Final testing and documentation review

`LICENSE NAME AND LINK` — or, for a course project: `Course project — not licensed for reuse.`
