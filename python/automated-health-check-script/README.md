# Automated Health Check Script

This Python challenge combined disk usage and local HTTP service status in a JSON report.

## Verification evidence

| Step | Observed result |
| --- | --- |
| [Disk usage](01-disk-usage.png) | LabEx verified the `subprocess` import and `df` usage. The terminal displayed the output of `df -h`. |
| [Service status](02-service-status.png) | LabEx verified `urllib` and `urlopen()` usage. The local HTTP service was reported as `online`. |
| [JSON output](03-json-output.png) | The script displayed JSON with `disk_usage` and `service_status` fields. |
| [Report generation](04-report-generation.png) | LabEx verified that the script wrote `/tmp/health_report.json`. The terminal displayed the saved report. |
| [Exception handling](05-exception-handling.png) | LabEx verified the exception handling added around disk collection, the HTTP request, and report writing. |
| [Challenge completion](06-challenge-completion.png) | LabEx displayed the completion confirmation. |
