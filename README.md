# Network & Employment Management System

> [!abstract] Overview
> Network & Employment Management System is a server and workstation monitoring
> platform for enterprise clients. It combines Zabbix infrastructure monitoring with
> a .NET 10 web application to track server health, workstation availability, employee
> login/logout activity, application usage and active/idle time — and turns that data
> into centralized dashboards, alerts and management reports.

**Course:** CS118 — Software Engineering 1 · **Team:** TEAM NAME · **Status:** `#status/in-progress`

> **Deployment model:** ASP.NET Core 10 on IIS (Windows Server 2022) + Zabbix 7.0 LTS
> server in a Hyper-V Linux guest + Zabbix Agent 2 (native Windows) on every monitored
> host + a .NET 10 worker-service workstation agent.

## Objectives

A. Network and Server Monitoring
   - Deploy Zabbix Server in a Hyper-V Linux guest and install Zabbix Agent 2 on Windows Server 2022.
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
    subgraph Win["Windows Server 2022 (host)"]
        IIS["IIS 10 + .NET 10 app<br/>Blazor dashboard, API, reports"]
        SQL[("SQL Server 2022<br/>users, sessions, app usage")]
        GF["Grafana (Windows MSI)<br/>management dashboards"]
        IIS --> SQL
        GF --> SQL
    end
    subgraph VM["Hyper-V guest — Ubuntu Server 24.04"]
        ZS["Zabbix Server 7.0 LTS"]
        ZDB[("PostgreSQL")]
        ZS --> ZDB
    end
    WS["Workstations (Windows 10/11)"]
    SRV["Monitored servers (Windows)"]
    WS -->|"Agent 2 (native MSI)"| ZS
    SRV -->|"Agent 2 (native MSI)"| ZS
    WS -->|".NET 10 Worker Service<br/>login/logout, apps, idle"| IIS
    IIS -->|"Zabbix JSON-RPC API"| ZS
    GF -->|"Zabbix datasource plugin"| ZS
    ZS -->|"Email / Teams / Telegram"| ALERT(["Alert channels"])
```

## Features

| Feature                  | Short description                                                                                            |
| ------------------------ | ------------------------------------------------------------------------------------------------------------ |
| SERVER MONITORING        | Zabbix Agent 2 tracks CPU, RAM, disk and network utilization on Windows Server 2022.                          |
| SERVER AVAILABILITY      | Monitors server availability and uptime in real time.                                                         |
| SERVICE MONITORING       | Tracks critical Windows services and flags any that stop or fail.                                             |
| SYSTEM ALERTS            | Zabbix triggers and Grafana alert rules send notifications when thresholds are breached or a host goes down.  |
| WORKSTATION REGISTRATION | Registers and configures office workstations in the monitoring system.                                        |
| WORKSTATION HEALTH       | Monitors workstation availability, disk usage, CPU temperature and GPU temperature.                           |
| NETWORK CONNECTIVITY     | Measures workstation throughput and jitter, and records times of disconnection.                               |
| WORKSTATION DASHBOARD    | Displays workstation availability, health and connectivity on a dedicated dashboard.                          |
| LOGIN/LOGOUT TRACKING    | Records workstation login and logout events per user.                                                         |
| APPLICATION USAGE        | Monitors which applications are used on workstations and for how long.                                       |
| WEBSITE ANALYTICS        | Analyzes usage of approved websites and domains.                                                              |
| ACTIVE/IDLE TRACKING     | Tracks active and idle time on workstations.                                                                  |
| CENTRAL DASHBOARD        | Grafana and Blazor dashboards integrate Zabbix infrastructure data with employee usage data.                  |
| MANAGEMENT REPORTING     | Generates PDF and Excel reports on system health, usage and trends for management.                            |
| NOTIFICATIONS            | Delivers automated alerts and notifications through email, Teams and Telegram.                                |
| DOCUMENTATION            | Provides technical documentation and user manuals for the monitoring system.                                  |

> [!tip] Full feature list
> See [[FEATURES|Features]] for feature IDs, descriptions and assigned developers.

## Technologies Used

| Layer | Technology | Purpose |
| --- | --- | --- |
| Server OS | Windows Server 2022, IIS 10, Hyper-V | Application host and hypervisor |
| Monitoring guest | Ubuntu Server 24.04 LTS (Hyper-V Gen2 VM) | Runs the Zabbix server, which has no supported Windows build |
| Monitoring engine | Zabbix 7.0 LTS server + PostgreSQL | Thresholds, triggers, escalations, maintenance windows, host groups |
| Host agent | Zabbix Agent 2 for Windows (MSI) | Native passive/active collection: `perf_counter`, WMI, `net.if`, `service` |
| Monitoring frontend | Zabbix web frontend (PHP on the guest) | Admin UI for hosts, templates, media types |
| Dashboards | Grafana OSS on Windows + Zabbix datasource plugin | Management-facing live dashboards |
| Runtime | .NET 10 LTS (ASP.NET Core 10) | Web app, API and workstation agent in one language |
| Web host | IIS 10 + ASP.NET Core Hosting Bundle | HTTPS, app pool, Windows Authentication |
| Front end | Blazor Web App + Bootstrap 5 + Chart.js / ApexCharts | Application UI, registration, reports |
| Realtime | SignalR (WebSocket) | Live dashboard updates |
| Database | SQL Server 2022 (Express for dev) + EF Core 10 | Users, workstations, login sessions, app/website usage, alerts |
| Authentication | Windows Authentication (Kerberos/NTLM) + AD groups; ASP.NET Core Identity fallback | Role mapping: Administrator, IT Manager, Supervisor, Employee |
| Workstation agent | .NET 10 Worker Service (Windows Service, published self-contained) | Login/logout (Event Log 4624/4634), foreground apps (ETW/WinEventHook), idle time (`GetLastInputInfo`), temperatures (LibreHardwareMonitorLib) |
| Integration | Zabbix JSON-RPC API over HTTPS; trapper items for low-cardinality business metrics | Read history/trends, acknowledge problems from the app |
| Reporting | QuestPDF (PDF), ClosedXML (Excel), Hangfire or Task Scheduler | Scheduled management reports |
| Notifications | Zabbix media types (SMTP, Teams/Telegram webhooks) + MailKit in the app | Automated alerts |
| Logging | Serilog with Windows Event Log sink | Operational auditing |
| Testing | xUnit + FluentAssertions, Playwright | Unit, integration and UI tests (see [[TESTING|Testing]]) |
| Packaging | WiX Toolset v5 MSI; Group Policy / Intune deployment | Silent install of the agent across workstations |
| CI | GitHub Actions on `windows-latest` | Build, test, MSI artifact |
| Version control | Git and GitHub | Source control and pull requests |
| Tools | Visual Studio 2022, SSMS, psql, Postman, Zabbix, Grafana, Obsidian | Development and documentation |

## How to Run the System

> [!info] Requirements
> - Windows Server 2022 with the **Hyper-V** role enabled and an external virtual switch
> - Hyper-V guest: **Ubuntu Server 24.04 LTS**, 2 vCPU, 4 GB RAM, 40 GB disk, static IP
> - **Zabbix 7.0 LTS** server + PostgreSQL inside the guest
> - **Zabbix Agent 2 for Windows** (MSI) on the server and monitored workstations
> - **.NET 10 SDK** and the **ASP.NET Core 10 Hosting Bundle**
> - **IIS 10** with the WebSocket Protocol feature
> - **SQL Server 2022** (Express is sufficient)
> - **Grafana OSS** for Windows (optional management dashboards)
> - Git

### Setup

1. Clone the repository:

   ```bash
   git clone REPOSITORY-URL
   cd PROJECT-FOLDER
   ```

2. Enable Hyper-V and create the monitoring guest (elevated PowerShell):

   ```powershell
   Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V -All
   # after reboot: create an external switch and a Gen2 VM, then install Ubuntu Server 24.04
   New-VMSwitch -Name "NEMS-External" -NetAdapterName "Ethernet"
   New-VM -Name "zabbix" -MemoryStartupBytes 4GB -Generation 2 -SwitchName "NEMS-External"
   ```

3. Inside the guest, install Zabbix server and PostgreSQL:

   ```bash
   sudo apt install postgresql zabbix-server-pgsql zabbix-frontend-php
   sudo -u postgres createuser --pwprompt zabbix
   sudo -u postgres createdb -O zabbix zabbix
   zcat /usr/share/zabbix-sql-scripts/postgresql/server.sql.gz | sudo -u zabbix psql zabbix
   ```

   Set `DBPassword` in `/etc/zabbix/zabbix_server.conf`, then `sudo systemctl enable --now zabbix-server zabbix-apache-conf`. Open firewall ports **10051/tcp** (server) and **80/tcp, 443/tcp** (frontend).

4. Enable IIS and the ASP.NET Core Hosting Bundle, then create `appsettings.Production.json` with the SQL Server connection string (`Integrated Security=True` is recommended).

5. Apply the database migrations:

   ```bash
   dotnet ef database update --project src/Nems.Infrastructure --startup-project src/Nems.Web
   ```

6. Publish and create the IIS site:

   ```powershell
   dotnet publish src/Nems.Web -c Release -o C:\inetpub\nems
   New-Website -Name "NEMS" -PhysicalPath C:\inetpub\nems -Port 8080 -ApplicationPool "NEMS"
   ```

7. Install Zabbix Agent 2 on the server and each workstation (deploy via Group Policy):

   ```powershell
   msiexec /i zabbix_agent2-7.0.0-windows-amd64.msi SERVER=<zabbix-vm-ip> HOSTNAME=%COMPUTERNAME%
   ```

8. Install the workstation usage agent (MSI or `sc.exe`):

   ```powershell
   sc.exe create NemsAgent binPath= "C:\Program Files\NEMS\Agent\Nems.Agent.exe" start= auto
   ```

9. (Optional) Install Grafana and add the Zabbix datasource plugin pointing at the guest's frontend API.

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
> - **Zabbix Server does not run natively on Windows.** Only Agent 2 and the PHP frontend
>   do. The server and its database live in a Hyper-V Linux guest on the same host.
> - **Website/domain analytics** cannot be read reliably from a service; browser history
>   is per-user and encrypted. This feature requires a browser extension or proxy/DNS
>   log source and is scoped accordingly.
> - **CPU/GPU temperatures** depend on the motherboard's WMI thermal zone or on
>   LibreHardwareMonitor; readings may be unavailable on some models.
> - High-cardinality per-user usage events are stored in **SQL Server**, not in Zabbix.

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

- [ ] Milestone 1 — Hyper-V guest, Zabbix server + Agent 2 running, base app on IIS
- [ ] Milestone 2 — .NET workstation agent reporting login/logout, application usage and idle time
- [ ] Milestone 3 — centralized dashboards, alerts and management reports
- [ ] Final testing and documentation review

`LICENSE NAME AND LINK` — or, for a course project: `Course project — not licensed for reuse.`
