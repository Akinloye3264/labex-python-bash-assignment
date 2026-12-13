# Find and Fix Unsafe Database Queries

LabEx confirmed completion after verifying parameter binding and the original ticket lookup behavior in a local SQLite database with fictional records.

1. Checked baseline lookups for Alice and Bob. Each returned the expected ticket.
2. Ran the course scanner against `lookup.py`. Its SQL parameter-binding rule flagged the owner name being interpolated into the query. A legitimate name with an apostrophe caused a syntax error, and the lab's injection test returned tickets across owners.
3. Repaired the lookup by using fixed SQL with a placeholder and binding the owner name as a parameter.

## Verification

| Case | Result after the fix |
| --- | --- |
| Alice | Ticket 1, Printer offline |
| O'Neil | Ticket 2, Login issue |
| Missing owner | Empty ticket list |
| Injection-like test input | Empty ticket list |

The lab's `bash test.sh` passed all four cases. A repeat scan of `lookup.py` reported zero findings under the course's SQL parameter-binding rule.
