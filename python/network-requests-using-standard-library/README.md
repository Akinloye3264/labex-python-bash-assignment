# Network Requests Using Standard Library

This lab practiced making HTTP requests with Python's standard library and reporting connection errors.

## Verification evidence

| Step | Observed result |
| --- | --- |
| [File creation and imports](01-file-and-imports.png) | LabEx verified that `connectivity_check.py` existed and imported `urllib.request` and `urllib.error`. |
| [Function definition](02-function-definition.png) | LabEx verified the `check_url(url)` function. |
| [Opening a URL](03-urlopen.png) | LabEx verified `urlopen()` usage. The exercise reads the response status with `getcode()`. |
| [Error handling](04-error-handling.png) | LabEx verified the handlers for `HTTPError` and `URLError`. |
| [Script execution](05-script-execution.png) | LabEx passed the execution check. The terminal reported `Network is unreachable` for `www.example.com` and `Name or service not known` for the deliberately invalid hostname. |
| [Lab completion](06-lab-completion.png) | LabEx displayed its completion confirmation and the Lab Enthusiast badge. |
