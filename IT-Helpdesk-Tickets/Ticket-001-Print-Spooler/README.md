# Ticket 001: Unable to print (Print Spooler stopped)

| Field | Detail |
|---|---|
| Status | Resolved |
| Priority | P3 (Medium) |
| Environment | Home lab: `ad.company.test`, DC01 (Windows Server 2022), Windows 11 client (VMware) |

## User issue
"I can't print from Notepad." (simulated lab incident)

## Symptoms
The print dialog shows error `0x800706ba` and the **Print** button is greyed out.

## Troubleshooting and evidence
```powershell
Get-Service -Name spooler       # check state
Start-Service -Name spooler     # start it (needs an elevated shell)
Get-CimInstance Win32_Service -Filter "Name='spooler'"   # check start mode and state
```

### 1. Print error in Notepad
![Print error in Notepad](screenshots/01-print-error.png)

### 2. Spooler is stopped
![Spooler is stopped](screenshots/02-spooler-stopped.png)

### 3. Spooler started
![Spooler started](screenshots/03-spooler-started.png)

### 4. Print dialog without error
![Print dialog without error](screenshots/04-dialog-fixed.png)

### 5. Service start mode and state
![Service start mode and state](screenshots/05-service-details.png)

## Root cause
The Print Spooler service was stopped (reproduced in the lab).

## Resolution
Started the Print Spooler service from an administrator PowerShell session.

## Verification
The service shows Running with start mode Auto, and the print dialog loads without the error. A test page was not printed.

## Notes and lessons
Check the spooler service early when print dialogs fail. If it stops again, check Event Viewer for the reason.

## Closure notes
Print Spooler was stopped, causing error 0x800706ba. Service started and confirmed running; print dialog loads normally.
