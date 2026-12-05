# Automating Log Analysis

This lab practiced reading an HTTP access log and extracting source IP addresses with Python.

| Step | Observed result |
| --- | --- |
| Script creation | LabEx verified that the script read the sample log line by line. |
| [Regex verification](01-regex-verification.png) | LabEx verified the IPv4 pattern. The script printed the first matching address from each of the five sample entries. |
| SQL injection detection | LabEx verified the detection logic. The script flagged two of the five sample requests for review. |
| CSV report | LabEx verified report.csv generation. The report contained five rows with source IP, detection status, and the original log entry. Two rows were flagged and three were clear. |
| Lab completion | LabEx displayed its completion confirmation. |
