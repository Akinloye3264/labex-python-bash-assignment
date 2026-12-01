# Executing Shell Commands

The final screenshot records LabEx completion.

## Verification evidence

| Step | Observed result |
| --- | --- |
| [Importing subprocess](01-import-subprocess.png) | `list_files.py` imported `subprocess` and printed a confirmation. |
| [Running a command](02-run-command.png) | Ran `ls -l` from Python and displayed the directory listing. |
| [Capturing output](03-capture-output.png) | Captured stdout as bytes in the `CompletedProcess` result. |
| [Handling command failures](04-error-handling.png) | `handle_error.py` reported exit code `2` and the error from `ls` for a missing path. |
| [Lab completion](05-lab-completion.png) | LabEx displayed its completion confirmation. |
