# Interacting with Web Apps (Requests)

This lab practiced sending HTTP requests with Python's Requests library, inspecting responses, and using a session to retain login state.

## Verification evidence

| Step | Observed result |
| --- | --- |
| [GET request](01-get-request.png) | `get_request.py` printed the JSON response confirming a successful GET. |
| [Status and headers](02-status-and-headers.png) | `check_status.py` reported HTTP 200 and displayed the `Content-Type` and `Server` headers. |
| [POST request](03-post-request.png) | `post_request.py` received HTTP 200 and a successful login response from the lab app. |
| [Session management](04-session-management.png) | `session_request.py` received HTTP 401 before login and HTTP 200 when requesting the profile after login. |
| [Lab completion](05-lab-completion.png) | LabEx displayed its completion confirmation. |
