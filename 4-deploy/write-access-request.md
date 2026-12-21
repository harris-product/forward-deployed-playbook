# Write access request

The case for moving from read-only to writing to equipment. Fill it in with controls engineering and the operators who'll live with it, then take it through the customer's own change control. This supports their process; it doesn't replace it.

One request per control loop or function. "Write access to the PLC" is not a request; "adjust the chilled water setpoint between 6 and 9 °C" is.

| Field | |
|---|---|
| **System / site** | |
| **What we want to write** | One sentence, in the operators' words |
| **Why reading isn't enough** | What a person does by hand today, how often, and what it costs |
| **Requested by / date** | |
| **Customer change control ref** | |

## Earned the right?
If any of these is a "no", stay read-only and fix that first.
- [ ] Read-only has run on this asset for an agreed period, covering normal running, a start-up and a shutdown
- [ ] We've logged what we *would* have written, and operators have reviewed it against what they did
- [ ] Every disagreement in that log is explained: we were wrong, they were, or the data was
- [ ] Bad or stale data has happened (or been simulated), and the recommendation stopped rather than guessed

| Shadow period | Recommendations made | Operators agreed | Disagreements, and what we changed |
|---|---|---|---|
| | | | |

## Exactly what gets written
Anything not in this table stays read-only, and the access we're given should enforce that, not just our code.

| Tag / point | Address | Units | Min | Max | Max change per write | Max writes per hour | Who else writes to it |
|---|---|---|---|---|---|---|---|
| | | | | | | | |

If an operator, a schedule or another system also writes to the point, agree who wins before going further.

## What could go wrong
Work through this with the people who know the process, not from the tag list.

| If this happens | Effect on the process | What stops it | Tested (date) |
|---|---|---|---|
| We write a wrong value that is within limits | | | |
| Our input data is stale or a sensor is faulty | | | |
| We lose connection halfway through a change | | | |
| The write is accepted but the equipment doesn't respond | | | |
| An operator changes it by hand at the same time | | | |
| Our system stops completely | | | |

- [ ] The equipment's own interlocks and trips still work with our system connected, and none depend on it
- [ ] Limits are enforced in the controller where possible, not only in our software
- [ ] The state the equipment falls back to without us is known, and safe to stay in

## Who stays in control
- **Mode:** a person approves every write / we write within limits and a person can veto / we write unattended. Start with the first.
- **How an operator takes over:** at the equipment or HMI, in one step, without calling us
- **How they can tell we're in control:** what they see on the screen they already use
- **When we must not write:** maintenance, lockout, local/manual mode, start-up, alarms active
- **Audit log:** every write records time, old value, new value, reason and who approved it. Where it lives, and who can read it:

## Trial
| Stage | Scope | Who's present | Length | Move on when | Stop if |
|---|---|---|---|---|---|
| 1. Supervised | One asset, every write approved | Controls engineer and us, on site | | | |
| 2. Attended | One asset, operators approve | Operators, us on call | | | |
| 3. Normal use | Agreed scope and mode | Site team | | | |

Read each write back and check the equipment did what was asked. Moving on a stage, widening a limit, adding a tag or changing mode is a new approval, not a config change.

## Decision
| Area | Name | Approved / rejected | Conditions | Date |
|---|---|---|---|---|
| OT / controls | | | | |
| Operations | | | | |
| Health & safety | | | | |
| IT / security | | | | |
| Us | | | | |

**Review or expiry date:** ____ If nobody renews it, we go back to read-only.

## Once approved
- [ ] [Runbook](runbook.md) updated: what we write, how to take over, how to stop us
- [ ] Operators on every shift have taken over from us at least once
- [ ] [Deployment readiness](deployment-readiness.md) reviewed again with writes in scope
