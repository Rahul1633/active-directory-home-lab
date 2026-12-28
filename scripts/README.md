# scripts

Place the bulk user-creation PowerShell script here as `1_CREATE_USERS.ps1`, along with `names.txt`.

Both come from the tutorial author's public GitHub repository (see the Credits section of the main README). The script:

- reads each name from `names.txt`
- creates a `_USERS` Organizational Unit
- creates an enabled AD account for each name, with a default lab password and `PasswordNeverExpires`

They are not committed here, to respect the original author's repository — download them from the source and drop them in this folder.
