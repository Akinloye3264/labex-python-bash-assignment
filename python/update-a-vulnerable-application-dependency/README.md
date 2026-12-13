# Update a Vulnerable Application Dependency

LabEx confirmed completion after verifying the installed dependency and delivery records.

- The initial course scan flagged urllib3 2.2.1 for CVE-2024-37891.
- The lab installed the supplied urllib3 2.2.2 wheel offline in the virtual environment and updated the pins in both requirements.txt and requirements.lock.
- The follow-up scan reported zero findings for the two advisories in the selected course snapshot. The original ticket request and response passed the functional check.
