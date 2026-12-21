# 14 System and information integrity

6 requirements, 2 at Level 1. Patch on a cadence with proof, run current malware protection everywhere in scope, act on the alerts your own tools raise, and do administrative work only from a dedicated, isolated workstation.

Compare your update inventory with the systems in scope. Include firmware and applications alongside the operating system, and check when each update was released and installed.

Templates for this family:

- [Change management policy and change request record](https://hans.study/cpcsc/templates/change-management/)
- [Build "Change management policy and change request record" in the policy builder](https://hans.study/tools/policy-builder/?profile=cpcsc&policy=POL-CM)
- [Backup policy paragraph and restore test log](https://hans.study/cpcsc/templates/backup-and-restore-test/)
- [Build "Backup policy paragraph and restore test log" in the policy builder](https://hans.study/tools/policy-builder/?profile=cpcsc&policy=POL-BR)

Full reading for the family on hans.study: [System and information integrity](https://hans.study/cpcsc/requirements/system-and-information-integrity/). The standard's own text for every requirement is in [ITSP.10.171](https://www.cyber.gc.ca/en/guidance/protecting-specified-information-non-government-canada-systems-and-organizations-itsp10171).

## 03.14.01 Flaw remediation (Level 1)

Identify, report, and correct flaws, and install security-relevant software and firmware updates within a time you define after release. Keep proof.

Evidence to keep: patch deadlines, release dates, installation records, and a list of outstanding software and firmware updates.

You set: time period. Record each value in your system security plan.

The audit script compares the age of the last qualifying Windows update with `-PatchDays` and checks for a pending reboot. A recent installation can coexist with overdue patches.

[hans.study reading](https://hans.study/cpcsc/requirements/system-and-information-integrity/#03.14.01) · [ITSP.10.171 text](https://www.cyber.gc.ca/en/guidance/protecting-specified-information-non-government-canada-systems-and-organizations-itsp10171)

- [ ] Met, with evidence filed

## 03.14.02 Malicious code protection (Level 1)

Protect system entry and exit points against malicious code. Update the protection as releases become available under your change procedures.

Schedule system scans and scan external files in real time as they're downloaded, opened, or run. Configure the system to block, quarantine, or otherwise contain malicious code when it detects it.

Evidence to keep: update settings and status, scan schedule, real-time protection settings, and the action configured for detections.

You set: how often to run scheduled scans. Record the frequency in your system security plan.

The audit script checks Defender's operating mode and signature age. If another product is registered, confirm its protection status and update history in its own console.

[hans.study reading](https://hans.study/cpcsc/requirements/system-and-information-integrity/#03.14.02) · [ITSP.10.171 text](https://www.cyber.gc.ca/en/guidance/protecting-specified-information-non-government-canada-systems-and-organizations-itsp10171)

- [ ] Met, with evidence filed

## 03.14.03 Security alerts, advisories, and directives

Receive security alerts and advisories from outside organizations on an ongoing basis, and issue internal ones when needed. A subscription to the Cyber Centre's alerts is a start.

Evidence to keep: alert subscriptions, internal advisory examples, response records.

[hans.study reading](https://hans.study/cpcsc/requirements/system-and-information-integrity/#03.14.03) · [ITSP.10.171 text](https://www.cyber.gc.ca/en/guidance/protecting-specified-information-non-government-canada-systems-and-organizations-itsp10171)

- [ ] Met, with evidence filed

## 03.14.06 System monitoring

Monitor the system to detect attacks and indicators of attacks, unauthorized connections, and unauthorized use, and watch inbound and outbound traffic for unusual activity.

Evidence to keep: monitoring tool configuration, alert samples, review records.

[hans.study reading](https://hans.study/cpcsc/requirements/system-and-information-integrity/#03.14.06) · [ITSP.10.171 text](https://www.cyber.gc.ca/en/guidance/protecting-specified-information-non-government-canada-systems-and-organizations-itsp10171)

- [ ] Met, with evidence filed

## 03.14.08 Information management and retention

Manage and retain Specified Information and output from your systems according to the laws, directives, and policies that apply.

Evidence to keep: records retention schedule, disposal procedure.

[hans.study reading](https://hans.study/cpcsc/requirements/system-and-information-integrity/#03.14.08) · [ITSP.10.171 text](https://www.cyber.gc.ca/en/guidance/protecting-specified-information-non-government-canada-systems-and-organizations-itsp10171)

- [ ] Met, with evidence filed

## 03.14.09 Dedicated administration workstation

Use a dedicated, hardened physical workstation or thin client for administrative and superuser tasks. Isolate it from other functions and networks, including the internet, and keep separate devices for each security domain.

Remote connections to the target network require a carrier private network such as VPLS or MPLS with VPN encryption. The discussion in ITSP.10.171 also describes keeping the workstation off the domain and delivering updates without direct internet access.

Evidence to keep: workstation inventory by security domain, hardening settings, update process, and a diagram showing isolation and remote connections.

Audit script: Manual item: a script on one endpoint can't show where administration happens.

[hans.study reading](https://hans.study/cpcsc/requirements/system-and-information-integrity/#03.14.09) · [ITSP.10.171 text](https://www.cyber.gc.ca/en/guidance/protecting-specified-information-non-government-canada-systems-and-organizations-itsp10171)

- [ ] Met, with evidence filed

Previous: [13 System and communications protection](13-system-and-communications-protection.md) · [All controls](README.md) · Next: [15 Planning](15-planning.md)
