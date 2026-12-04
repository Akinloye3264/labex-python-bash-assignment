# Python Ops Automation

This Python challenge counted distinct IP addresses in an access log.

## Verification evidence

| Step | Observed result |
| --- | --- |
| [Script verification](01-script-verification.png) | `analyzer.py` read `access.log` line by line, skipped blank lines, and used a set to deduplicate the first field of each entry. LabEx verified the script and its output, `Unique IPs: 10`. |
| [Challenge completion](02-challenge-completion.png) | LabEx displayed its completion confirmation. |
