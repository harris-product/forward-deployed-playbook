# Deployment readiness

Go/no-go review before production. Every "no" needs an owner and a date, or an explicit, signed acceptance of the risk.

## Value
- [ ] Outcome and measure agreed with the sponsor, with a baseline measured, and a [value review](../5-feed-back/value-review.md) booked for 30 and 90 days after go-live
- [ ] Users trained, and at least one user champion per shift
- [ ] Old process: retired, or running in parallel with an end date

## Technical
- [ ] [IT/OT integration checklist](../2-on-site/it-ot-integration-checklist.md) signed off
- [ ] Load and failure tested: what happens if the network drops, the edge device restarts, or data stops?
- [ ] Monitoring and alerting live; someone is on the receiving end
- [ ] Rollback tested, not just written down
- [ ] Data quality checks in place for every source

## Safety and control
- [ ] Any write or control path approved through customer change control, with a [write access request](write-access-request.md) for each
- [ ] Guardrails documented: limits, interlocks, approvals, audit log
- [ ] Health & safety review completed where required

## Support
- [ ] [Runbook](runbook.md) handed over and walked through on site
- [ ] Support hours, escalation path and SLAs agreed
- [ ] Hypercare period scheduled (we're on site or on call for the first 2 weeks)

## Decision
| | |
|---|---|
| Go / No-go | |
| Accepted risks | |
| Approved by (customer) | |
| Approved by (us) | |
| Date | |
