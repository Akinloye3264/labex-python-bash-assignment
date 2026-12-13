# Investigate and Prevent a Security Regression

Completed in LabEx. [Lab page](https://labex.io/labs/cybersecurity-investigate-and-prevent-a-security-regression-738012)

## Investigation and repair

- Correlated a historical ticket request with the active logging configuration and confirmed that authorization data appeared in the request log. Preserved the original log as incident evidence.
- Disabled authorization logging and restarted the service. Used a fresh request ID to verify that the service still responded and that the new log entry omitted the authorization field.
- Revoked the exposed bearer token and confirmed that it returned HTTP 401. Stored the replacement in a protected file with mode `0640` and verified that the updated client returned HTTP 200 with the expected ticket.

## Regression tests and deployment

The original valid-token test passed on both the known-good and deliberately regressed services. The added redaction test inspected the log event associated with a fresh authenticated request. It failed on the logging-regression control and passed on the repaired live service alongside the valid-token test.

The deployment gate built and started the candidate, verified log redaction and the behavior for valid, missing, and wrong tokens, then deployed the tested candidate to the local service. The client returned HTTP 200 after deployment.

## Evidence

The screenshots showed the LabEx completion screen and the verification results. The original screenshots were excluded from the repository because the terminal captures contain an exposed lab credential or fragments of it.
