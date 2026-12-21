# IT/OT integration checklist

Work through this with the customer's IT security team and controls engineers before anything connects to operational equipment. Agree an owner for every line.

## Scope and principles
- [ ] Assets and data points in scope listed, with criticality
- [ ] **Read-only first.** Any write or control capability is out of scope until explicitly approved through the customer's change control (see [write access request](../4-deploy/write-access-request.md))
- [ ] Customer's safety systems (PLC interlocks, SIS, hardwired trips) stay the authority; our software never replaces them
- [ ] Rollback plan: how to disconnect in under 5 minutes

## Network
- [ ] Architecture diagram agreed (Purdue level of each component)
- [ ] Edge device location and network zone; no direct internet from Level 0–2
- [ ] Traffic direction: outbound-only from OT where possible, via DMZ or data diode
- [ ] Firewall rules listed (source, destination, port, protocol), requested, approved
- [ ] Remote access method approved (customer VPN / jump host), with named users and session logging

## Protocols and data
- [ ] Protocols confirmed (Modbus TCP/RTU, OPC UA, BACnet, MQTT, vendor API)
- [ ] Tag list with addresses, units, scaling and expected ranges; verified against the HMI on site
- [ ] Polling rates agreed so we don't load PLCs
- [ ] Time sync source confirmed (data is useless with wrong timestamps)
- [ ] Data retention and residency rules

## Security
- [ ] Device hardening: default passwords changed, unused services off, firmware current
- [ ] Credentials and certificates: who holds them, rotation plan
- [ ] Vulnerability scanning and patching responsibility
- [ ] Customer security review / pen test requirements
- [ ] Incident contact on both sides

## Operations
- [ ] Who monitors the integration day to day, and how they're alerted
- [ ] Support hours and escalation path
- [ ] Change control: how updates to our software get approved and deployed
- [ ] Documentation handed over: architecture, tag map, [runbook](../4-deploy/runbook.md)

## Sign-off
| Area | Customer owner | Our owner | Approved (date) |
|---|---|---|---|
| Network | | | |
| Security | | | |
| OT / controls | | | |
| Operations | | | |
