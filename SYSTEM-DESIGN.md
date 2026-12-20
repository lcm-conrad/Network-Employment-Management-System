# SYSTEM DESIGN — Network & Employment Management System

> [!info] Scope
> Basic structure of Network & Employment Management System: user roles, workflow, modules and database
> entities. Feature ownership is listed in [[FEATURES|Features]].

## 1. User Roles

| Role | Description | Main Permissions |
| --- | --- | --- |
| **Administrator** | OWNS SYSTEM CONFIGURATION AND ACCOUNTS. | MANAGE USERS AND ROLES, CONFIGURE MONITORING INTEGRATION AND ALERT RULES, MANAGE APPROVED DOMAINS, VIEW EVERYTHING |
| **IT Manager** | RUNS DAY-TO-DAY MONITORING AND REPORTING. | REGISTER WORKSTATIONS, VIEW ALL DASHBOARDS, ACKNOWLEDGE ALERTS, GENERATE AND EXPORT REPORTS |
| **Supervisor** | REVIEWS USAGE AND HEALTH FOR THEIR TEAM. | VIEW DASHBOARDS AND REPORTS FOR ASSIGNED EMPLOYEES, VIEW ALERTS, EXPORT REPORTS |
| **Employee** | OWNS THEIR OWN WORKSTATION ACTIVITY. | VIEW OWN LOGIN SESSIONS, APPLICATION USAGE AND ACTIVE/IDLE SUMMARY; NO ACCESS TO OTHER EMPLOYEES |

> [!note] Role split
> Infrastructure data (servers, workstations, services, alerts) is visible to
> Administrator, IT Manager and Supervisor. Employee usage records are visible to
> Administrator and IT Manager, to Supervisors for their own team only, and to
> Employees for themselves only.

## 2. Basic Workflow

1. A user signs in through Windows Authentication (Active Directory groups map to a role) or falls back to an application account.
2. The system resolves the role and opens the matching dashboard.
3. Zabbix Agent 2 reports server and workstation health to the Zabbix server; the .NET workstation agent posts login/logout, application usage and idle intervals to the application API.
4. The application stores employee usage data in SQL Server and reads infrastructure metrics through the Zabbix API.
5. An IT Manager registers a workstation, reviews dashboards, acknowledges alerts and exports reports.
6. A Supervisor views dashboards and reports for their team; an Employee views their own usage summary.
7. Alerts above the configured thresholds are delivered by email, Teams or Telegram, and all users log out when finished.

```mermaid
flowchart TD
    A[Open system] --> B[Sign in via Active Directory or app account]
    B --> C{Valid account?}
    C -->|No| B
    C -->|Yes| D{Role?}
    D -->|Administrator| E[Admin dashboard: users, rules, approved domains]
    D -->|IT Manager| F[Monitoring dashboard: hosts, alerts, reports]
    D -->|Supervisor| G[Team dashboard: health and usage of team]
    D -->|Employee| H[Personal usage summary]
    E --> I[Configure system and integrations]
    F --> J[Register workstations, acknowledge alerts, export reports]
    G --> K[Review team dashboards and reports]
    H --> L[Review own sessions, apps and idle time]
    I --> M[Monitoring guest + SQL Server store data]
    J --> M
    L --> M
    M --> N[Log out]
```

## 3. Main Modules

| Module | Purpose | Key Functions |
| --- | --- | --- |
| Authentication & Access | VERIFY IDENTITY AND ROLE | Windows Authentication sign-in, role resolution, session handling, logout |
| User Management | MAINTAIN ACCOUNTS | List, create, edit, deactivate users; assign role and department |
| Workstation Registry | INVENTORY MONITORED HOSTS | Register workstation, store hostname/IP/monitoring host ID, assign user, reject duplicates |
| Infrastructure Monitoring | COLLECT HEALTH AND AVAILABILITY | Zabbix host and agent status, CPU/RAM/disk/network, Windows service state, temperature readings |
| Usage Analytics | RECORD EMPLOYEE ACTIVITY | Login/logout sessions, application usage, approved-domain analytics, active/idle intervals |
| Alerts & Notifications | DETECT AND INFORM | Alert rules and thresholds, alert lifecycle (open, acknowledged, resolved), email/Teams/Telegram delivery |
| Dashboards | VISUALIZE LIVE STATE | Workstation dashboard, central server + workstation dashboard, SignalR live updates |
| Reporting | SUMMARIZE FOR MANAGEMENT | Periodic and on-demand PDF/Excel reports, report history |

> [!important] Data ownership split
> High-frequency infrastructure metrics live in the **monitoring engine** (Zabbix
> history/trends) and are queried through the Zabbix API. High-cardinality employee
> events (sessions, application usage, idle intervals, domain visits) live in
> **SQL Server**, owned by the application. Do not push per-user events into Zabbix
> as trapper metrics.

## 4. Database Tables / Entities

### `users`

| Column | Type | Notes |
| --- | --- | --- |
| id | INT | Primary key |
| name | VARCHAR | Full name |
| email | VARCHAR | Unique |
| ad_username | VARCHAR | Unique, nullable; Active Directory account name |
| password_hash | VARCHAR | Nullable; fallback for local accounts only |
| role | ENUM | `admin` / `it_manager` / `supervisor` / `employee` |
| department | VARCHAR | Used to scope supervisor views |
| is_active | BOOLEAN | Deactivated users cannot sign in |
| created_at | DATETIME | Account creation timestamp |

### `workstations`

| Column | Type | Notes |
| --- | --- | --- |
| id | INT | Primary key |
| hostname | VARCHAR | Unique |
| ip_address | VARCHAR | Current IP |
| mac_address | VARCHAR | Network adapter address |
| os_version | VARCHAR | Windows edition and build |
| assigned_user_id | INT | Foreign key → `users.id`, nullable |
| monitoring_host_id | VARCHAR | Zabbix host ID (or Prometheus target label) |
| agent_version | VARCHAR | Installed usage-agent version |
| status | ENUM | `online` / `offline` / `pending` |
| registered_at | DATETIME | Registration timestamp |

### `login_sessions`

| Column | Type | Notes |
| --- | --- | --- |
| id | INT | Primary key |
| workstation_id | INT | Foreign key → `workstations.id` |
| user_id | INT | Foreign key → `users.id` |
| logged_in_at | DATETIME | From event 4624 or agent fallback |
| logged_out_at | DATETIME | Nullable until event 4634 or timeout close |
| duration_minutes | INT | Computed on logout |
| event_source | VARCHAR | `ad_event` / `agent_fallback` |

### `workstation_activity`

| Column | Type | Notes |
| --- | --- | --- |
| id | INT | Primary key |
| login_session_id | INT | Foreign key → `login_sessions.id` |
| workstation_id | INT | Foreign key → `workstations.id` |
| user_id | INT | Foreign key → `users.id` |
| state | ENUM | `active` / `idle` |
| started_at | DATETIME | Interval start |
| ended_at | DATETIME | Nullable while interval is open |
| duration_seconds | INT | Interval length |

### `app_usage`

| Column | Type | Notes |
| --- | --- | --- |
| id | INT | Primary key |
| login_session_id | INT | Foreign key → `login_sessions.id` |
| workstation_id | INT | Foreign key → `workstations.id` |
| user_id | INT | Foreign key → `users.id` |
| process_name | VARCHAR | Executable name only |
| window_title | VARCHAR | Foreground window title |
| started_at | DATETIME | Focus start |
| ended_at | DATETIME | Focus end |
| duration_seconds | INT | Accumulated focus time |

### `approved_domains`

| Column | Type | Notes |
| --- | --- | --- |
| id | INT | Primary key |
| domain | VARCHAR | Unique, e.g. `company.example` |
| category | VARCHAR | e.g. work, documentation, blocked |
| is_approved | BOOLEAN | Approved or not |
| added_by | INT | Foreign key → `users.id` |
| added_at | DATETIME | Timestamp |

### `website_usage`

| Column | Type | Notes |
| --- | --- | --- |
| id | INT | Primary key |
| workstation_id | INT | Foreign key → `workstations.id` |
| user_id | INT | Foreign key → `users.id` |
| domain | VARCHAR | Visited domain |
| approved_domain_id | INT | Foreign key → `approved_domains.id`, nullable |
| is_approved | BOOLEAN | Resolved at ingestion |
| visited_at | DATETIME | Visit start |
| duration_seconds | INT | Time on domain |
| source | VARCHAR | `browser_extension` / `proxy_log` |

### `alert_rules`

| Column | Type | Notes |
| --- | --- | --- |
| id | INT | Primary key |
| name | VARCHAR | Rule label |
| metric | VARCHAR | e.g. `cpu_percent`, `disk_percent`, `agent_availability` |
| operator | VARCHAR | `>`, `<`, `=` |
| threshold | DECIMAL | Compared value |
| duration_minutes | INT | Must hold this long before firing |
| severity | ENUM | `info` / `warning` / `high` / `critical` |
| channels | VARCHAR | Comma list: `email`, `teams`, `telegram` |
| is_enabled | BOOLEAN | Rule switch |

### `alerts`

| Column | Type | Notes |
| --- | --- | --- |
| id | INT | Primary key |
| rule_id | INT | Foreign key → `alert_rules.id`, nullable for engine-originated alerts |
| workstation_id | INT | Foreign key → `workstations.id`, nullable for server alerts |
| host_name | VARCHAR | Server or workstation hostname |
| source | ENUM | `zabbix` / `prometheus` / `app` |
| source_event_id | VARCHAR | Zabbix event ID for de-duplication |
| severity | ENUM | `info` / `warning` / `high` / `critical` |
| message | TEXT | Human-readable description |
| status | ENUM | `open` / `acknowledged` / `resolved` |
| triggered_at | DATETIME | Detection timestamp |
| acknowledged_at | DATETIME | Nullable |
| acknowledged_by | INT | Foreign key → `users.id`, nullable |
| resolved_at | DATETIME | Nullable |

### `reports`

| Column | Type | Notes |
| --- | --- | --- |
| id | INT | Primary key |
| title | VARCHAR | Report name |
| report_type | ENUM | `daily` / `weekly` / `monthly` / `custom` |
| period_start | DATE | Reporting window start |
| period_end | DATE | Reporting window end |
| generated_by | INT | Foreign key → `users.id` |
| generated_at | DATETIME | Timestamp |
| format | ENUM | `pdf` / `xlsx` |
| file_path | VARCHAR | Stored file location |

### Relationships

```mermaid
erDiagram
    USERS ||--o{ WORKSTATIONS : "is assigned"
    USERS ||--o{ LOGIN_SESSIONS : opens
    WORKSTATIONS ||--o{ LOGIN_SESSIONS : records
    LOGIN_SESSIONS ||--o{ WORKSTATION_ACTIVITY : contains
    LOGIN_SESSIONS ||--o{ APP_USAGE : contains
    USERS ||--o{ WEBSITE_USAGE : visits
    WORKSTATIONS ||--o{ WEBSITE_USAGE : records
    APPROVED_DOMAINS ||--o{ WEBSITE_USAGE : classifies
    ALERT_RULES ||--o{ ALERTS : produces
    WORKSTATIONS ||--o{ ALERTS : triggers
    USERS ||--o{ ALERTS : acknowledges
    USERS ||--o{ REPORTS : generates

    USERS {
        int id PK
        string name
        string email UK
        string ad_username UK
        string role
        string department
        bool is_active
    }
    WORKSTATIONS {
        int id PK
        string hostname UK
        string ip_address
        int assigned_user_id FK
        string monitoring_host_id
        string status
    }
    LOGIN_SESSIONS {
        int id PK
        int workstation_id FK
        int user_id FK
        datetime logged_in_at
        datetime logged_out_at
        int duration_minutes
    }
    WORKSTATION_ACTIVITY {
        int id PK
        int login_session_id FK
        string state
        datetime started_at
        datetime ended_at
        int duration_seconds
    }
    APP_USAGE {
        int id PK
        int login_session_id FK
        string process_name
        string window_title
        datetime started_at
        datetime ended_at
        int duration_seconds
    }
    APPROVED_DOMAINS {
        int id PK
        string domain UK
        bool is_approved
    }
    WEBSITE_USAGE {
        int id PK
        int workstation_id FK
        int user_id FK
        string domain
        int approved_domain_id FK
        bool is_approved
        string source
    }
    ALERT_RULES {
        int id PK
        string name
        string metric
        decimal threshold
        string severity
    }
    ALERTS {
        int id PK
        int rule_id FK
        int workstation_id FK
        string source
        string severity
        string status
        datetime triggered_at
    }
    REPORTS {
        int id PK
        string title
        int generated_by FK
        datetime generated_at
        string format
    }
```

## 5. Monitoring Topology (Approach 1 — default)

| Component | Host | Notes |
| --- | --- | --- |
| Zabbix 7.0 LTS server + PostgreSQL | Ubuntu Server 24.04 LTS in Hyper-V guest | Zabbix Server has no supported Windows build |
| Zabbix frontend (PHP) | Same guest | Admin UI; optional |
| Zabbix Agent 2 | Windows Server 2022 and workstations | Native Windows MSI; CPU, RAM, disk, network, services, WMI |
| Grafana OSS + Zabbix datasource | Windows Server 2022 | Management dashboards |
| .NET 10 application + SQL Server 2022 | Windows Server 2022, IIS 10 | Business logic, usage analytics, reports |

> [!note] Alternative topology
> An all-native option (Prometheus + windows_exporter + blackbox_exporter + Grafana,
> no Linux) is documented in `README-all-native-prometheus.md`. Application modules,
> roles, entities and workflows above are unchanged — only the monitoring engine and
> its `source` / `monitoring_host_id` values differ.
