# TESTING — Network & Employment Management System

> [!info] Test environment
> **Tested by:** NAME · **Date:** YYYY-MM-DD · **Environment:** Windows Server 2022 (IIS 10, .NET 10, SQL Server 2022), Zabbix 7.0 LTS in a Hyper-V Ubuntu 24.04 guest with Zabbix Agent 2, Windows 11 workstation, Edge latest
> Features under test are defined in [[FEATURES|Features]]; roles are defined in [[SYSTEM-DESIGN#1. User Roles|System Design]].

## Test Cases and Results

| ID | Feature Tested | Test Scenario | Expected Result | Actual Result | Result |
| --- | --- | --- | --- | --- | --- |
| T-01 | F-01 SERVER MONITORING | Agent 2 is running on the server; open the Zabbix host view. | CPU, RAM, disk and network items show latest data and refresh each interval. | Not executed. | ⬜ Not run |
| T-02 | F-02 SERVER AVAILABILITY | Stop the Zabbix agent service on the server for longer than the check interval. | Host becomes unavailable and an availability alert opens. | Not executed. | ⬜ Not run |
| T-03 | F-03 SERVICE MONITORING | Stop a monitored critical service (for example Spooler) on a workstation. | A service problem appears for that host within the check interval. | Not executed. | ⬜ Not run |
| T-04 | F-04 SYSTEM ALERTS | Apply sustained CPU load above the configured threshold for the rule duration. | Alert is created with the configured severity and threshold rule. | Not executed. | ⬜ Not run |
| T-05 | F-05 WORKSTATION REGISTRATION | IT Manager registers a new workstation with hostname, IP and assigned user. | Workstation appears in the registry with a linked monitoring host. | Not executed. | ⬜ Not run |
| T-06 | F-05 WORKSTATION REGISTRATION | IT Manager registers a workstation using an existing hostname. | Form rejects the duplicate with a clear error; no row is created. | Not executed. | ⬜ Not run |
| T-07 | F-06 WORKSTATION HEALTH | Open health data for a workstation that reports disk and CPU temperature, and one whose board does not expose temperature. | Disk usage and available temperatures are shown; unsupported readings show "unavailable" without an error. | Not executed. | ⬜ Not run |
| T-08 | F-07 NETWORK CONNECTIVITY | Disconnect a workstation from the network for 60 seconds, then reconnect. | Disconnection period is recorded and throughput/jitter metrics resume after reconnect. | Not executed. | ⬜ Not run |
| T-09 | F-08 WORKSTATION DASHBOARD | Open the dedicated dashboard for a registered workstation. | Availability, health and connectivity for that workstation appear in one view. | Not executed. | ⬜ Not run |
| T-10 | F-09 LOGIN/LOGOUT TRACKING | Log in to a monitored workstation as a test user, then log out. | A login session row is created with logon time, and closed with logout time and duration. | Not executed. | ⬜ Not run |
| T-11 | F-09 LOGIN/LOGOUT TRACKING | Stop the application API while logging in and out on the workstation, then restart the API. | Agent buffers events locally and uploads them after reconnect; no session is lost. | Not executed. | ⬜ Not run |
| T-12 | F-10 APPLICATION USAGE | Focus application A for 10 minutes, then application B for 5 minutes. | Usage rows record process names and approximately 10 and 5 minutes of focus time. | Not executed. | ⬜ Not run |
| T-13 | F-11 WEBSITE ANALYTICS | Visit one approved domain and one non-approved domain on a workstation. | Approved visit is classified as approved; the other is flagged as not approved with its source recorded. | Not executed. | ⬜ Not run |
| T-14 | F-12 ACTIVE/IDLE TRACKING | Leave the workstation idle for 5 minutes, then move the mouse. | An idle interval is recorded; active time excludes the idle period. | Not executed. | ⬜ Not run |
| T-15 | F-13 CENTRAL DASHBOARD | Open the central dashboard as IT Manager while an agent posts new data. | Server, workstation and usage widgets load and update live via SignalR without a manual refresh. | Not executed. | ⬜ Not run |
| T-16 | F-13 CENTRAL DASHBOARD | Open the central dashboard while the Zabbix guest is powered off. | Dashboard shows a "monitoring data unavailable" notice; usage widgets from SQL Server still load and no crash occurs. | Not executed. | ⬜ Not run |
| T-17 | ACCESS CONTROL | Employee opens an Administrator-only URL directly. | Access denied; no administrative data is shown. | Not executed. | ⬜ Not run |
| T-18 | ACCESS CONTROL | Employee requests another employee's usage page; Supervisor requests an employee outside their department. | Access denied in both cases. | Not executed. | ⬜ Not run |
| T-19 | F-14 MANAGEMENT REPORTING | IT Manager generates a monthly report in PDF and Excel. | Both files download and contain health, usage and trend sections for the chosen period; a `reports` row is saved. | Not executed. | ⬜ Not run |
| T-20 | F-15 NOTIFICATIONS | Trigger a critical alert; then acknowledge it as IT Manager. | Email and Teams/Telegram message arrive; alert status changes to acknowledged with user and timestamp. | Not executed. | ⬜ Not run |
| T-21 | F-15 NOTIFICATIONS | Leave a high-severity alert unacknowledged past the escalation time. | Escalation sends a second notification to the configured recipient. | Not executed. | ⬜ Not run |
| T-22 | PRIVACY | Inspect the workstation agent traffic and stored application rows during a session. | Only process names, window titles, timestamps and durations are captured; no keystrokes, screenshots or file contents. | Not executed. | ⬜ Not run |

## Summary

> [!success] Results
> | Result | Count |
> | --- | --- |
> | ✅ Pass | 0 |
> | ❌ Fail | 0 |
> | ⬜ Not run | 22 |
> | **Total** | **22** |

## Failed Tests and Fixes

| Test ID | Issue Found | Action Taken | Retest Result |
| --- | --- | --- | --- |
| T-00 | EXAMPLE ROW — replace with a real failure once executed. | ADD THE FIX AND LINK THE COMMIT OR PR. | PENDING / PASS |

## Notes

- How to reproduce: run the setup steps in [[README#How to Run the System|README]] and use the test accounts listed under [[README#Test Accounts|Test Accounts]].
- Run the agent-specific cases (T-10 to T-14, T-22) on a physical or virtual Windows 11 workstation, not on the server.
- Dashboard cases (T-15, T-16) need a wired workstation that can be disconnected from the network for T-08.
- Website analytics (T-13) requires the browser extension or proxy log source to be enabled for the test machine.
- Known limitations to keep in mind when recording results: Zabbix Server does not run on Windows (it runs in the Hyper-V guest), browser history cannot be read by a service, and CPU/GPU temperatures are hardware dependent.
- If the all-native topology (`README-all-native-prometheus.md`) is used instead, substitute Prometheus/windows_exporter/Grafana for Zabbix in the environment line and in T-01 to T-04, T-16 and T-20.

## Retest Checklist

- [ ] Re-run all failed test cases after fixes.
- [ ] Update the Result column above.
- [ ] Update the Summary counts to match the table.
- [ ] Record the retest date and tester in the Test environment callout above.
