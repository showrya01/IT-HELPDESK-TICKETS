# Ticket 004: Account locked out

| Field | Detail |
|---|---|
| Status | Resolved |
| Priority | P2 (High) |
| Environment | Home lab: `ad.company.test`, DC01 (Windows Server 2022), Windows 11 client (VMware) |

## User issue
"My account is locked and I can't sign in." (simulated lab incident)

## Symptoms
Sign-in fails with: *The referenced account is currently locked out and may not be logged on to.*

## Troubleshooting and evidence
```powershell
Get-ADUser test -Properties Enabled,LockedOut,badPwdCount,lockoutTime |
  Format-List SamAccountName,Enabled,LockedOut,badPwdCount,lockoutTime
Unlock-ADAccount -Identity "test"
```

### 1. Lockout message on the client
![Lockout message on the client](screenshots/01-lockout-message.png)

### 2. AD confirms the account is locked
![AD confirms the account is locked](screenshots/02-locked-status.png)

### 3. Account unlocked and rechecked
![Account unlocked and rechecked](screenshots/03-unlocked.png)

### 4. AD\test signing in
![AD\test signing in](screenshots/04-signing-in.png)

### 5. Signed in as test@ad.company.test
![Signed in as test@ad.company.test](screenshots/05-desktop.png)

## Root cause
Repeated failed password attempts (reproduced in the lab). Lab policy: threshold 5 attempts, duration 15 minutes (policy screen not captured).

## Resolution
Unlocked the account with `Unlock-ADAccount`.

## Verification
`LockedOut` is False, `badPwdCount` is 0, and the user signed in.

## Notes and lessons
Verify the user's identity before unlocking. For repeated lockouts, look for saved old passwords (mapped drives, phones, scheduled tasks) and check event ID 4740 on the domain controller.

## Closure notes
Account `test` locked after failed sign-ins. Unlocked and confirmed successful sign-in.
