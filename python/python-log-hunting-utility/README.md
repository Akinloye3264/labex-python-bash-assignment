# Python Log Hunting Utility

This Python challenge analyzed a sample web access log for indicators of compromise and grouped matching requests by source.

| Check | Observed result |
| --- | --- |
| Log ingestion | LabEx verified ingestion. The JSON summary counted six log entries. |
| Indicator extraction | LabEx verified extraction. Four sample entries matched a SQL injection indicator. |
| [Alert generation](01-alert-verification.png) | LabEx verified one alert for a source that exceeded the threshold with four matches. |
| [Challenge completion](02-challenge-completion.png) | LabEx confirmed completion. |

The indicator extraction screenshot displays raw suspicious request strings. The table summarizes that check.
