# Add a Regression Test for a Protected Endpoint

LabEx confirmed completion of this Python lab. The regression tests checked how a protected endpoint responds to missing, valid, and incorrect authentication tokens.

| Test | Result on the `wrong-auth` variant |
| --- | --- |
| `test_missing_token` | Passed |
| `test_valid_token` | Passed |
| `test_wrong_token` | Failed with `AssertionError`, as expected for the deliberately faulty variant |

The lab expects exit code `0` for the working variant and `1` when the matching assertion detects the known defect. LabEx verified the authentication regression coverage before displaying the completion confirmation.
