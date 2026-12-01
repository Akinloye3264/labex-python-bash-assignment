# File Operations with Shutil

The final screenshot records LabEx completion.

## Verification evidence

| Step | Observed result |
| --- | --- |
| [Directory setup](01-create-directory-structure.png) | `setup_structure.py` created `test_env` with sample files under `config`, `data`, and `logs`. |
| [Moving and renaming](02-move-and-rename.png) | `move_file.py` renamed `app.py` to `main.py` and moved `README.md` into `data`. |
| [Backing up a file](03-backup-config.png) | `backup_config.py` created `settings.conf.bak` alongside the original. |
| [Directory traversal](04-traverse-directories.png) | `traverse_dir.py` listed each visited path and its contents. |
| [Finding configuration files](05-find-config-files.png) | `find_configs.py` returned `settings.conf` and `database.conf` using the `.conf` suffix. |
| [Lab completion](06-lab-completion.png) | LabEx displayed its completion confirmation. |
