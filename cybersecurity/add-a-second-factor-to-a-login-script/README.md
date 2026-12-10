# Add a Second Factor to a Login Script

This lab added a second-factor check to a local Python login script.

| Check | Observed result |
| --- | --- |
| Password-only baseline | The original script accepted the correct lab password and rejected an incorrect one. |
| MFA secret | LabEx verified the secret file. Its permissions allowed only the owner to read and write it. |
| Code generator | LabEx verified that the generator produced the expected code for the sample user. |
| MFA enforcement | The updated script required a code and verified it after the password check. |
| End-to-end login | A missing or incorrect code prevented login. The correct password and code allowed login. |
| Lab completion | LabEx displayed its completion confirmation. |

The terminal screenshots display lab credentials, including the password, MFA secret, or generated code. The table records the verification results for the repository.
