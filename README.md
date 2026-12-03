# IAM-Password-Manager
Password Manager Specifically for Privileged Access Management

A local privileged-access workflow and credential lifecycle simulator, developed in Python for hands-on learning about Privileged Access Management (PAM).
Educational demonstration only. This is not CyberArk software, a production password vault, or a password rotation engine. It does not retrieve, store, expose, or change actual privileged account passwords.

Why this project exists
My original password manager was a small Python authentication exercise using an in-memory dictionary and SHA-256 password hashes. This project shifts the focus toward a central PAM use case: tracking privileged accounts, measuring rotation compliance, and modeling approval-based, time-limited access.
Features
- Inventory account metadata (user ID, target system, environment, owner, rotation period)
- Detect overdue, due soon, and unmanaged privileged accounts
- Simulate a rotation by updating its date without changing any credentials
- Append audit events for inventory additions, simulated rotations, and reports
- Persist lab inventory in a local SQLite database
- Export compliance assessments to CSV
- Request time-limited privileged access with a business justification
- Require separate approver identity (reject self-approval) and support approval/denial
- Activate approved simulated access windows, expire them, or revoke them early
- Prevent two simultaneous active access windows for the same account
- Python standard library only, with unit tests
Quick start
Requires Python 3.10+.
python pam_lab.py sample
python pam_lab.py list
python pam_lab.py report --out compliance_report.csv
python pam_lab.py audit
Simulated privileged access workflow
After loading sample accounts, run these commands in order. The example IDs are the IDs displayed by your local database; replace them if yours differ.
python pam_lab.py request 1 --requester alice --reason "Perform approved lab maintenance" --minutes 30
python pam_lab.py access-list
python pam_lab.py approve 1 --approver bob
python pam_lab.py activate 1 --requester alice
python pam_lab.py access-list
python pam_lab.py revoke 1 --actor bob
python pam_lab.py audit
approve, activate, and revoke only update the local simulated state. They do not grant or remove access to any real target. Expiration is applied when a subsequent command checks access state, not by a background scheduler.

To simulate a denied request, use deny REQUEST_ID --approver bob instead of approve.

Use your own records (metadata only):
python pam_lab.py add --username svc_demo --system lab-server-01 --environment LAB --owner Infrastructure --rotation-days 90 --last-rotated 2026-09-01
python pam_lab.py rotate 1 --date 2026-12-03
The default database is ~/.pam_lifecycle_lab/inventory.sqlite3. For isolated testing, set --db ./demo.sqlite3 before the subcommand, e.g.:
python pam_lab.py --db ./demo.sqlite3 sample
Compliance logic
- UNMANAGED: the account is not marked as centrally managed
- OVERDUE: days since recorded rotation exceed the permitted interval
- DUE_SOON: within seven days of the due date
- COMPLIANT: managed and within policy
- INVALID_FUTURE_DATE: last-rotation date is in the future
This is illustrative policy logic and is not an authoritative compliance engine.
Tests
python -m unittest discover -s tests -v
Safety and limitations
- Do not add real company credentials, sensitive account inventories, customer data, or internal endpoints.
- The SQLite database is local and not encrypted; it holds metadata only. OS file permissions are restrictive when the app creates it, but this is not a hardened security boundary.
- Audit entries are illustrative and can be altered by anyone with database access; they are not tamper-evident.
- Simulated rotation does not actually rotate or reconcile target passwords.
- The access workflow models states and approval checks but does not authenticate actors or integrate with an access enforcement mechanism. Anyone with local CLI/database access could claim a different actor identity. It is not an authorization system.
- Access expiration is enforced only in local simulation state, when checked; the application does not grant or revoke real privileges.
- This repository does not connect to live CyberArk, Active Directory, or production systems.
- CSV files and SQLite data are ignored by Git via .gitignore.
Next milestones
- Add a demo dashboard showing compliance and access-request states
- Add import of synthetic CyberArk-shaped JSON to exercise API data parsing
- Add an interactive dashboard or command-line summary
- Add configurable compliance policies and scheduled report generation
- Write more tests for failure and permission cases
Resume bullet (after you've run and understood the project)
Built a Python PAM simulator with SQLite-backed privileged-account inventory, rotation-compliance reports, approval-based access requests, time-limited access-state tracking, and audit logs.
