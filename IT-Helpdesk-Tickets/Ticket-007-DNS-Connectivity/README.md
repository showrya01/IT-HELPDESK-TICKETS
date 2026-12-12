# Ticket 007: AD DNS not reachable from client

| Field | Detail |
|---|---|
| Status | In Progress |
| Priority | P2 (High) |
| Environment | Home lab: `ad.company.test`, DC01 (Windows Server 2022), Windows 11 client (VMware) |

## User issue
"Internet works, but I can't reliably reach company resources." (simulated lab incident)

## Symptoms
DNS queries to `192.168.10.10` timed out, while queries to the NAT DNS server worked.

## Troubleshooting and evidence
Checked the client adapter statistics. Next: verify DC01's current IP configuration and the VMware network assigned to each adapter.

### 1. Client Ethernet0 status
![Client Ethernet0 status](screenshots/01-ethernet0-status.png)

## Root cause
Not yet identified.

## Resolution
Pending. 

## Verification
Pending.

## Notes and lessons
Ethernet0 showed 0 bytes sent and received after 2 minutes 24 seconds. This is a clue, not a confirmed cause.

## Closure notes
Ticket open.
