## CONTRIBUTING — Network & Employment Management System

> [!important] Read before you start
> These are the Git collaboration rules for the team. Setup steps are in
> [[README#How to Run the System|README]] and feature ownership is in
> [[FEATURES|Features]].

### 1. Team Member Assignments

| Name | Role | Assigned Features / Modules | GitHub Username |
| --- | --- | --- | --- |
| NAME | PROJECT LEAD | F-01 SERVER MONITORING, F-02 SERVER AVAILABILITY, F-03 SERVICE MONITORING, F-04 SYSTEM ALERTS | @USERNAME |
| NAME | DEVELOPER — WORKSTATIONS | F-05 WORKSTATION REGISTRATION, F-06 WORKSTATION HEALTH, F-07 NETWORK CONNECTIVITY, F-08 WORKSTATION DASHBOARD | @USERNAME |
| NAME | DEVELOPER — USAGE AGENT | F-09 LOGIN/LOGOUT TRACKING, F-10 APPLICATION USAGE, F-11 WEBSITE ANALYTICS, F-12 ACTIVE/IDLE TRACKING | @USERNAME |
| NAME | DEVELOPER — DASHBOARDS & REPORTING | F-13 CENTRAL DASHBOARD, F-14 MANAGEMENT REPORTING, F-15 NOTIFICATIONS | @USERNAME |
| NAME | QA / DOCUMENTATION | F-16 DOCUMENTATION, TESTING | @USERNAME |

### 2. Branch Naming Conventions

> [!info] Format
> `TYPE/FEATURE-ID-SHORT-DESCRIPTION` — lowercase words separated by hyphens.

- `main` holds working, reviewed code. Do not commit directly to it.
- Create a branch for every task and merge it through a pull request.
- Delete branches after merging.

| Type | Use for | Example |
| --- | --- | --- |
| `feature/` | New functionality | `feature/F-05-workstation-registration` |
| `fix/` | Bug fixes | `fix/F-09-missed-logout-event` |
| `docs/` | Documentation only | `docs/update-system-design` |
| `test/` | Test cases only | `test/F-12-idle-tracking` |
| `chore/` | Setup, config, tooling | `chore/db-schema` |

### 3. Commit Message Conventions

Format:

```text
TYPE(SCOPE): SHORT SUMMARY

OPTIONAL BODY: WHY THE CHANGE WAS MADE.
```

| Type | Use for |
| --- | --- |
| `feat` | New feature |
| `fix` | Bug fix |
| `docs` | Documentation |
| `test` | Test cases |
| `style` | Formatting only |
| `refactor` | Code restructuring |
| `chore` | Setup or tooling |

> [!example] Examples
>
> ```text
> feat(agent): capture logout event 4634
> fix(alerts): prevent duplicate zabbix problem rows
> docs(readme): add hyper-v guest setup steps
> test(usage): add idle-period boundary test case
> ```

Rules:

- Write the summary in the imperative mood ("add", not "added").
- Keep the summary under 72 characters.
- One logical change per commit.
- Do not commit passwords, `.env` files, `appsettings.Production.json`, certificates or local database dumps.
- Do not commit captured employee usage data or workstation logs from a real machine.

### 4. Pull Request Guidelines

1. Push your branch and open a pull request against `main`.

2. Use a clear title that matches the commit convention.

3. Fill in the description:

   ```markdown
   ## Summary
   WHAT THIS PR ADDS OR CHANGES.

   ## Details
   - FEATURE ID OR ISSUE ADDRESSED.
   - ANOTHER FEATURE

   ## How to test
   STEPS FOR THE REVIEWER.

   ## Checklist
   - [ ] Code runs locally
   - [ ] Tests updated in TESTING.md
   - [ ] Documentation updated
   ```

4. Link the related issue or feature ID.

5. Request review from at least one teammate.

6. Keep the PR focused; avoid unrelated changes.

#### Review Checklist

- [ ] Matches the assigned feature and description in [[FEATURES|Features]].
- [ ] No hardcoded passwords, secrets, API keys or debug output.
- [ ] Input validation and error messages are present.
- [ ] Role access is enforced for Administrator, IT Manager, Supervisor and Employee.
- [ ] Employee data is scoped correctly (own records / own department for supervisors).
- [ ] The workstation agent captures metadata only — no keystrokes, screenshots or file contents.
- [ ] Infrastructure metrics are queried from the monitoring engine, not duplicated into SQL Server; usage events are stored in SQL Server, not pushed into the monitoring engine.
- [ ] Test cases recorded in [[TESTING|Testing]].
- [ ] Naming and formatting are consistent.

### 5. Merging Guidelines

> [!warning] Merge rules
>
> - A pull request needs at least **ONE/TWO** approving review(s).
> - The author does not approve their own pull request.
> - All review comments must be resolved before merging.
> - Use **squash and merge** to keep `main` history clean.
> - Delete the source branch after merging.
> - Never force-push to `main`.

If `main` changed while your PR was open, merge or rebase `main` into your
branch and re-run the tests before merging.

### 6. Team Workflow Summary

1. Pick an unassigned feature from [[FEATURES|Features]].
2. Create a branch using the naming convention.
3. Commit in small, logical steps.
4. Push and open a pull request.
5. Address review comments and confirm tests pass.
6. Squash-merge into `main` and delete the branch.
