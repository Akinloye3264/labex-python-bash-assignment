# Manage Files and Directories in RHEL

**Status** · Completed in LabEx

## Work completed

- Used `pwd` to confirm the working directory and `ls -a`, `ls -la`, and `ls -R` to inspect hidden entries, file metadata, and nested directories.
- Created directories with `mkdir` and empty files with `touch`. LabEx verified the `documents` directory and the `report.txt` and `notes.txt` files.
- Moved `report.txt` to `drafts` and removed the lab's `projects` directory. Practiced interactive removal with `rm -i` and observed that `rmdir` requires an empty directory.
- Created hard links with `ln` and symbolic links with `ln -s`. Used `pwd -P` to resolve a directory symlink and observed that a symbolic link became dangling after its target was removed.
- Used brace expansion to create multiple directories, globbing to match filenames, and command substitution to generate a date-stamped filename. Compared single and double quotes to see when Bash expands variables.

[LabEx exercise](https://labex.io/labs/rhel-manage-files-in-red-hat-enterprise-linux-588463)


## Screenshot evidence

- [navigation and listing](screenshots/01-navigation-and-listing.png)
- [file creation](screenshots/02-file-creation.png)
- [removal and move](screenshots/03-removal-and-move.png)
- [hard and symbolic links](screenshots/04-hard-and-symbolic-links.png)
- [completion](screenshots/05-completion.png)
