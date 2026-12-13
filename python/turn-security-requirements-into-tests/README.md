# Turn Security Requirements into Tests

Completed in LabEx. This was the final lab on page 17 of the assigned Python catalog range. [LabEx exercise](https://labex.io/labs/python-turn-security-requirements-into-tests-738018)

## Test coverage

The original test checked that a valid token returned HTTP 200 and the expected ticket data. It passed against the healthy service and both deliberately faulty comparison services. The expanded suite checks that requests with a missing or incorrect token each return HTTP 401 and the expected unauthorized JSON response.

## Verification

| LabEx target | Observed result |
| --- | --- |
| `good` | All three tests passed. |
| `missing-auth` | The missing-token test failed with the expected assertion error. The valid-token test passed in that run. |
| `wrong-auth` | The wrong-token test failed with the expected assertion error. The missing-token and valid-token tests passed. |

The final screen confirmed completion after the healthy service passed all three tests.
