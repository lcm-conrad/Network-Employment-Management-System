## FEATURES — Network & Employment Management System

> [!info] Purpose
> This note lists the functionalities of Network & Employment Management System. Each feature has a short
> description and an assigned developer. System structure is in
> [[SYSTEM-DESIGN|System Design]]; test coverage is in [[TESTING|Testing]].

> [!tip] How to use this note
> Assign a feature by filling in the developer name, then create a branch using
> the conventions in [[CONTRIBUTING#2. Branch Naming Conventions|Branch Naming]].

### Feature List

| ID   | Feature Name             | Short Description                                                                                        | Assigned Developer | Status             |
| ---- | ------------------------ | -------------------------------------------------------------------------------------------------------- | ------------------ | ------------------ |
| F-01 | SERVER MONITORING        | COLLECTS CPU, RAM, DISK AND NETWORK UTILIZATION FROM WINDOWS SERVER 2022.                                | NAME               | `#status/proposed` |
| F-02 | SERVER AVAILABILITY      | TRACKS SERVER UPTIME AND FLAGS THE HOST WHEN THE AGENT STOPS REPORTING.                                  | NAME               | `#status/proposed` |
| F-03 | SERVICE MONITORING       | WATCHES CRITICAL WINDOWS SERVICES AND OPENS A PROBLEM WHEN ONE STOPS OR FAILS.                           | NAME               | `#status/proposed` |
| F-04 | SYSTEM ALERTS            | CREATES ALERTS WHEN THRESHOLDS ARE BREACHED OR A HOST GOES DOWN, WITH SEVERITY LEVELS.                   | NAME               | `#status/proposed` |
| F-05 | WORKSTATION REGISTRATION | ADDS AN OFFICE WORKSTATION TO THE INVENTORY AND LINKS IT TO ITS MONITORING HOST.                         | NAME               | `#status/proposed` |
| F-06 | WORKSTATION HEALTH       | REPORTS AVAILABILITY, DISK USAGE, CPU TEMPERATURE AND GPU TEMPERATURE FOR EACH WORKSTATION.              | NAME               | `#status/proposed` |
| F-07 | NETWORK CONNECTIVITY     | MEASURES THROUGHPUT AND JITTER AND RECORDS PERIODS OF DISCONNECTION PER WORKSTATION.                     | NAME               | `#status/proposed` |
| F-08 | WORKSTATION DASHBOARD    | SHOWS ONE WORKSTATION'S AVAILABILITY, HEALTH AND CONNECTIVITY IN A SINGLE VIEW.                          | NAME               | `#status/proposed` |
| F-09 | LOGIN/LOGOUT TRACKING    | RECORDS WINDOWS LOGIN AND LOGOUT EVENTS PER USER AND BUILDS SESSION DURATIONS.                           | NAME               | `#status/proposed` |
| F-10 | APPLICATION USAGE        | IDENTIFIES WHICH APPLICATIONS RAN ON A WORKSTATION, BY WHOM, AND FOR HOW LONG.                           | NAME               | `#status/proposed` |
| F-11 | WEBSITE ANALYTICS        | CLASSIFIES VISITED DOMAINS AS APPROVED OR NOT AND REPORTS USAGE PER DOMAIN.                              | NAME               | `#status/proposed` |
| F-12 | ACTIVE/IDLE TRACKING     | SEPARATES ACTIVE TIME FROM IDLE TIME FOR EACH LOGIN SESSION.                                             | NAME               | `#status/proposed` |
| F-13 | CENTRAL DASHBOARD        | COMBINES SERVER, WORKSTATION AND USAGE DATA IN LIVE ROLE-BASED DASHBOARDS.                               | NAME               | `#status/proposed` |
| F-14 | MANAGEMENT REPORTING     | GENERATES PDF AND EXCEL REPORTS ON HEALTH, USAGE AND TRENDS OVER A CHOSEN PERIOD.                        | NAME               | `#status/proposed` |
| F-15 | NOTIFICATIONS            | DELIVERS ALERTS THROUGH EMAIL, MICROSOFT TEAMS AND TELEGRAM.                                             | NAME               | `#status/proposed` |
| F-16 | DOCUMENTATION            | MAINTAINS THE TECHNICAL DOCUMENTATION, USER MANUAL AND TEST RECORDS.                                     | NAME               | `#status/proposed` |

### Feature Details

#### F-01 — SERVER MONITORING

- **Description:** Zabbix Agent 2 runs on Windows Server 2022 and reports CPU, RAM,
  disk and network utilization. The application links to the Zabbix host so the server
  is visible in the central dashboard.
- **Assigned developer:** NAME
- **Status:** `#status/proposed`
- **Remarks:** Requires the Zabbix 7.0 LTS server in its Hyper-V guest and Agent 2 MSI.
  Metrics stay in Zabbix; the app reads them through the Zabbix API.

---

#### F-02 — SERVER AVAILABILITY

- **Description:** Tracks server uptime and opens an alert when the agent stops
  sending data for the configured interval.
- **Assigned developer:** NAME
- **Status:** `#status/proposed`
- **Remarks:** Depends on F-01. Uses the Zabbix agent availability trigger.

---

#### F-03 — SERVICE MONITORING

- **Description:** Watches critical Windows services (for example IIS, SQL Server,
  Spooler) and raises a problem when a monitored service stops.
- **Assigned developer:** NAME
- **Status:** `#status/proposed`
- **Remarks:** Depends on F-01. Uses the Zabbix Agent 2 `service` plugin.

---

#### F-04 — SYSTEM ALERTS

- **Description:** Evaluates thresholds (for example CPU above 90% for five minutes,
  disk above 85%) and creates alerts with a severity of info, warning, high or critical.
- **Assigned developer:** NAME
- **Status:** `#status/proposed`
- **Remarks:** Zabbix triggers produce infrastructure alerts; Grafana alert rules cover
  metrics not handled by Zabbix. Feeds F-15.

---

#### F-05 — WORKSTATION REGISTRATION

- **Description:** An IT Manager or Administrator adds a workstation with hostname, IP
  address and assigned user. The hostname is unique; the row stores the matching
  monitoring host ID.
- **Assigned developer:** NAME
- **Status:** `#status/proposed`
- **Remarks:** Base entity for F-06 to F-12. A duplicate hostname must be rejected.

---

#### F-06 — WORKSTATION HEALTH

- **Description:** Displays workstation availability, per-disk usage, CPU temperature
  and GPU temperature, marking readings as unavailable when the hardware does not
  expose them.
- **Assigned developer:** NAME
- **Status:** `#status/proposed`
- **Remarks:** Temperatures come from the WMI thermal zone or LibreHardwareMonitor;
  not every board reports them.

---

#### F-07 — NETWORK CONNECTIVITY

- **Description:** Shows throughput and jitter per workstation and lists periods when
  the workstation was disconnected, based on interface counters and periodic probes.
- **Assigned developer:** NAME
- **Status:** `#status/proposed`
- **Remarks:** Depends on F-05. Probes run from the monitoring side, not the agent.

---

#### F-08 — WORKSTATION DASHBOARD

- **Description:** A dedicated view for one workstation combining F-06 health data and
  F-07 connectivity, refreshed live over SignalR.
- **Assigned developer:** NAME
- **Status:** `#status/proposed`
- **Remarks:** Depends on F-06 and F-07.

---

#### F-09 — LOGIN/LOGOUT TRACKING

- **Description:** The .NET workstation agent reads Security Event Log events 4624
  (logon) and 4634 (logoff) and posts them to the application, which builds
  `login_sessions` rows with duration.
- **Assigned developer:** NAME
- **Status:** `#status/proposed`
- **Remarks:** Depends on F-05. Events missed while the server is unreachable must be
  buffered locally and resent.

---

#### F-10 — APPLICATION USAGE

- **Description:** Tracks foreground applications per login session (process name,
  window title, start and end times) and aggregates duration per application and user.
- **Assigned developer:** NAME
- **Status:** `#status/proposed`
- **Remarks:** Depends on F-09. Captures application metadata only — no keystrokes, no
  screenshots, no file contents.

---

#### F-11 — WEBSITE ANALYTICS

- **Description:** Classifies visited domains against the `approved_domains` list and
  reports time spent on approved and non-approved domains per user and workstation.
- **Assigned developer:** NAME
- **Status:** `#status/proposed`
- **Remarks:** Browser history cannot be read reliably from a Windows service; requires
  the browser extension or proxy/DNS log source. Records the source field.

---

#### F-12 — ACTIVE/IDLE TRACKING

- **Description:** Splits each login session into active and idle periods using the
  Windows last-input time, storing interval rows in `workstation_activity`.
- **Assigned developer:** NAME
- **Status:** `#status/proposed`
- **Remarks:** Depends on F-09. Idle threshold is configurable (default 5 minutes).

---

#### F-13 — CENTRAL DASHBOARD

- **Description:** Role-based live dashboard combining Zabbix infrastructure data with
  SQL Server usage data: server and workstation health, connectivity, alerts and usage
  summaries in one place.
- **Assigned developer:** NAME
- **Status:** `#status/proposed`
- **Remarks:** Depends on F-01 to F-12. Zabbix panels may be embedded in Grafana;
  the Blazor dashboard reads the Zabbix API and SQL Server.

---

#### F-14 — MANAGEMENT REPORTING

- **Description:** Generates scheduled or on-demand PDF (QuestPDF) and Excel
  (ClosedXML) reports summarizing health, usage and trends over a chosen period.
- **Assigned developer:** NAME
- **Status:** `#status/proposed`
- **Remarks:** Depends on F-13 for data; generated files are recorded in `reports`.

---

#### F-15 — NOTIFICATIONS

- **Description:** Delivers alerts through email (SMTP), Microsoft Teams and Telegram
  webhooks, and lets a manager acknowledge or resolve an alert in the application.
- **Assigned developer:** NAME
- **Status:** `#status/proposed`
- **Remarks:** Depends on F-04. Zabbix media types handle infrastructure alerts;
  MailKit handles application-sent notifications.

---

#### F-16 — DOCUMENTATION

- **Description:** Keeps `README.md`, `SYSTEM-DESIGN.md`, `FEATURES.md`, `TESTING.md`
  and the user manual current, including setup steps and known limitations.
- **Assigned developer:** NAME
- **Status:** `#status/proposed`
- **Remarks:** Owner should be the QA/documentation member; review on every merged PR.
