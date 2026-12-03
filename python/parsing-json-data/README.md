# Parsing JSON Data

This lab practiced reading a JSON configuration into Python, updating it, and saving the result to a separate file.

## Verification evidence

| Step | Observed result |
| --- | --- |
| [Create the configuration](01-create-config.png) | LabEx verified that `config.json` existed. The displayed settings include `debug: false` and `maxConnections: 100`. |
| [Parse JSON](02-parse-json.png) | `parse_json.py` printed the configuration and confirmed that Python loaded it as a dictionary. |
| [Update the debug flag](03-update-debug.png) | The script changed `debug` from `False` to `True` in memory. |
| [Write the new configuration](04-write-new-config.png) | The script reported that it saved the updated settings to `new_config.json`. |
| [Verify the saved output](05-verify-new-config.png) | `diff` showed that the output had `debug: true`, while the original had `debug: false`. The other values matched. |
| [Lab completion](06-lab-completion.png) | LabEx displayed its completion confirmation. |
