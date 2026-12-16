# Runbook

What the customer's team needs to keep it running when we're not in the room. Write it for the person on nights who has never met us. Hand it over before go-live, then walk through it on site with them, not by email.

If a step needs us to do it, it isn't handed over yet.

| Field | |
|---|---|
| **System** | |
| **Site(s)** | |
| **Version / date** | |
| **Owner (customer)** | Who keeps this document current after hypercare |
| **Owner (us)** | |
| **Linked** | [IT/OT integration checklist](../2-on-site/it-ot-integration-checklist.md) · [Deployment readiness](deployment-readiness.md) |

## What it does
Two or three sentences in the operators' words. What it reads, what it writes (if anything), and what it never does.

| Component | Where it runs | Purdue level | Physical location | Who can access it |
|---|---|---|---|---|
| | | | | |

## Normal looks like
How someone on shift can tell, in under a minute, that it's healthy.
- Dashboard / screen to check:
- Expected values or ranges:
- Expected alerts per shift (so silence or noise both stand out):

## Alerts
Every alert needs a meaning and a first action. If nobody knows what to do with an alert, delete it.

| Alert | What it means | First action | Escalate if |
|---|---|---|---|
| | | | |

## Common problems
| Symptom | Likely cause | Fix (step by step) | Safe for operators to do? |
|---|---|---|---|
| No data / stale data | Network, edge device, upstream PLC | | |
| Values look wrong | Scaling, units, sensor fault, time sync | | |
| | | | |

## Safe to do / never do
| Safe for site team | Never do (and why) |
|---|---|
| Restart the edge device | Bypass an interlock or force a value to make our system work |
| | |

The customer's safety systems stay the authority. If in doubt, stop our system and run the process the old way.

## Stop and roll back
How to disconnect us completely in under 5 minutes, without affecting the process. Tested on: ____ by: ____

1. 
2. 
3. 

How to fall back to the old process, and who needs to know.

## Restart and recover
Order of start-up, what to check after each step, and how to confirm it's healthy again (see *Normal looks like*).

## Escalation
| Level | Who | How to reach | Hours | When |
|---|---|---|---|---|
| 1. Site | | | | First response |
| 2. Customer IT / OT | | | | Network, access, equipment |
| 3. Us | | | | Software fault, data issue |
| Safety concern | Site's own procedure | | 24/7 | Always first, never wait for us |

## Access and credentials
Where credentials live (never in this document), who holds them, and the rotation date.

## Changes
Any change to configuration, tags, thresholds or software goes through customer change control.

| Date | Change | Approved by | Done by |
|---|---|---|---|
| | | | |

## Handover
- [ ] Walked through on site with the people who'll use it, on each shift
- [ ] Rollback performed by the site team, not us
- [ ] Every alert in the table has fired at least once in test, and someone acted on it
- [ ] Gaps found in the walkthrough fixed in this document

| | Name | Date |
|---|---|---|
| Handed over by (us) | | |
| Accepted by (customer) | | |
