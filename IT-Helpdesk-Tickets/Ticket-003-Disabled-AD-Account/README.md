# Ticket 003: Cannot sign in (AD account disabled)

| Field | Detail |
|---|---|
| Status | Resolved |
| Priority | P2 (High) |
| Environment | Home lab: `ad.company.test`, DC01 (Windows Server 2022), Windows 11 client (VMware) |

## User issue
"Windows says my account has been disabled." (simulated lab incident)

## Symptoms
Sign-in fails with: *Your account has been disabled. Please see your system administrator.*

## Troubleshooting and evidence
```powershell
Get-ADUser test -Properties Enabled | Select-Object Name, SamAccountName, Enabled
Enable-ADAccount -Identity "test"
```
The test user was created with `New-ADUser` and disabled with `Disable-ADAccount` to reproduce the issue.

### 1. Test user created in OU=IT,OU=India
![Test user created in OU=IT,OU=India](screenshots/01-user-created.png)

### 2. Account disabled to reproduce the issue
![Account disabled to reproduce the issue](screenshots/02-account-disabled.png)

### 3. Sign-in error on the client
![Sign-in error on the client](screenshots/03-login-error.png)

### 4. Account re-enabled
![Account re-enabled](screenshots/04-account-enabled.png)

### 5. Successful sign-in
![Successful sign-in](screenshots/05-login-success.png)

## Root cause
The AD account was disabled (done deliberately for the lab).

## Resolution
Re-enabled the account with `Enable-ADAccount`.

## Verification
`Enabled` returns True and the user signed in to the Windows 11 client.

## Notes and lessons
In a real workplace, confirm the user's identity and why the account was disabled (for example offboarding or a security hold) before enabling it.

## Closure notes
Account `test` was disabled. Re-enabled and confirmed successful sign-in.
