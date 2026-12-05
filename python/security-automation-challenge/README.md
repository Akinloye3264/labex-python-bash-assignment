# Security Automation Challenge

This Python challenge combined a local HTTP service check with access-log analysis and a text report.

| Step | Observed result |
| --- | --- |
| [Socket verification](01-socket-verification.png) | LabEx verified script creation and socket usage for reading the service's HTTP server header. |
| [HTTP client verification](02-http-client-verification.png) | LabEx verified use of the Requests library for the local service authentication check. |
| [Log parsing](03-log-parsing.png) | LabEx verified regex usage. The script collected distinct IP addresses from entries containing HTTP 401 responses. |
| Summary report | LabEx verified report generation and contents. The report showed the server header, a successful authentication check, and two distinct IP addresses associated with HTTP 401 responses. |
| [Challenge completion](04-challenge-completion.png) | LabEx displayed its completion confirmation. |
