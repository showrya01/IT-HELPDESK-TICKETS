# Ticket 005: Control Panel blocked by Group Policy

| Field | Detail |
|---|---|
| Status | Resolved |
| Priority | P3 (Medium) |
| Environment | Home lab: `ad.company.test`, DC01 (Windows Server 2022), Windows 11 client (VMware) |

## User issue
"I get a restrictions message when I open Control Panel." (simulated lab incident)

## Symptoms
Running `control` shows: *This operation has been cancelled due to restrictions in effect on this computer.*

## Troubleshooting and evidence
Reviewed GPOs linked in Group Policy Management and checked the settings of the GPO linked to the `India` OU.

### 1. GPO setting and link location
![GPO setting and link location](screenshots/01-gpo-setting.png)

### 2. Control Panel blocked on the client
![Control Panel blocked on the client](screenshots/02-blocked.png)

### 3. Removing the GPO link
![Removing the GPO link](screenshots/03-remove-link.png)

### 4. Control Panel opens
![Control Panel opens](screenshots/04-access-restored.png)

## Root cause
GPO `Control-Panal-Access`, linked to the `India` OU, had **Prohibit access to Control Panel and PC settings** enabled. Child OUs inherit it.

## Resolution
Removed the GPO link from the `India` OU. The GPO itself was not deleted.

## Verification
Control Panel opens on the client.

## Notes and lessons
Unlinking affects every user under the OU. In a workplace, L1 would normally escalate and get approval; an exception through security filtering may be more suitable. `gpresult /r` shows which GPOs apply to a user.

## Closure notes
Control Panel was blocked by an inherited GPO. Link removed in the lab; Control Panel access confirmed.
