# Data request

Getting the customer's data is usually the slowest part of a prototype. Send this in week one so the data is in hand by week two. It is a request for historical, read-only data: an export or extract, not a live connection. A live connection goes through the [IT/OT integration checklist](../2-on-site/it-ot-integration-checklist.md).

Ask for the smallest set that answers the question in the [prototype brief](prototype-brief.md). A month of the right tags beats a year of everything.

| Field | |
|---|---|
| **Prototype** | Link to the brief |
| **Question the data has to answer** | One sentence, from the brief |
| **Requested by (us)** | |
| **Data owner (customer)** | The person who can say yes, not just the person who can run the export |
| **Who extracts it** | Name, and roughly how long it will take them |
| **Needed by** | |

## What we're asking for
One row per source. Name the tags or fields if you know them; it saves a round trip.

| Source system | Assets / tags / tables | Period | Resolution | Format | Why we need it |
|---|---|---|---|---|---|
| e.g. historian | Pump P-101: flow, discharge pressure, motor current | Last 3 months | 1 min | CSV | Baseline for normal running |
| | | | | | |

Also ask for, because the numbers mean little without them:
- [ ] Tag list or data dictionary: names, units, scaling, expected ranges
- [ ] Event or maintenance log for the same period: trips, faults, work orders, shutdowns
- [ ] Shift pattern and any planned downtime in the period
- [ ] Time zone of the timestamps, and whether they move with daylight saving

## Handling
Agree this before anything is sent, and write the answers down.

| | |
|---|---|
| **Agreement it's covered by** | NDA / MSA / data processing agreement, with reference |
| **Personal data?** | Operator names or IDs, badge data, CCTV. If yes, remove it at source or agree the legal basis first |
| **Commercially sensitive?** | Production volumes, energy prices, recipes |
| **Transfer method** | The customer's file share or SFTP. Not personal email, not USB unless their policy allows it |
| **Where we store it** | System, region, who has access |
| **Retention** | Deleted at the end of the prototype, or by ____ |
| **Can we keep anonymised extracts?** | For tests or demos. Default: no, unless agreed in writing |

## Checks on receipt
Do these on the day it arrives and send the results back to the data owner. Problems found in week two are cheap; problems found at the demo are not.

- [ ] Every requested source, tag and period is present
- [ ] Row counts match the period and resolution (gaps listed with dates)
- [ ] Units and scaling match the tag list; a few values checked against the HMI or a known reading
- [ ] Timestamps are consistent: one time zone, no duplicate or missing hours at daylight saving changes
- [ ] Flatlines, out-of-range values and obvious sensor faults listed, not silently dropped
- [ ] Events in the log line up with what the data shows

| Issue found | Source / tag | Impact on the prototype | Raised with | Resolved? |
|---|---|---|---|---|
| | | | | |

## Close-out
- [ ] Data deleted, or retention agreed in writing, when the prototype ends
- [ ] Deletion confirmed to the data owner
- [ ] Anything we learned about their data quality noted in the [site survey](../1-before-site/site-survey.md) or a [field insight](../5-feed-back/field-insight.md)
