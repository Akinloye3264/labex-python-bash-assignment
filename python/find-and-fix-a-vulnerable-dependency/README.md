# Find and Fix a Vulnerable Dependency

LabEx confirmed completion after the Requests upgrade, dependency checks, and application test.

1. Inspected the project's Python 3.10 virtual environment. It contained Requests 2.32.3 and urllib3 2.2.2.
2. Scanned `requirements.lock` with `course-deps`. The course snapshot flagged Requests 2.32.3 for CVE-2024-47081 and listed 2.32.4 as the fix for that advisory.
3. Updated the Requests pin in `requirements.txt`, installed the supplied 2.32.4 wheel offline, and regenerated `requirements.lock` with the virtual environment's `pip freeze`.
4. Confirmed the installed version and pins matched. `pip check` found no broken requirements, and the follow-up scan found no issues among the two advisories in the course snapshot.
5. Ran `bash test.sh` and the application. The original ticket request passed and returned the expected ticket.

The verification and completion screenshots were supplied in chat. The repository records their results in these notes.
