# CPCSC Level 1 checklist

Use the [PSPC assessment criteria](https://www.canada.ca/en/public-services-procurement/services/industrial-security/security-requirements-contracting/cyber-security-certification-defence-suppliers-canada/cyber-security-certification-level1.html) to check every part of each requirement. The evidence column gives examples of records you can use to support your answers.

## Before you answer

- [ ] Identify the level, dates, and submission instructions in each solicitation or contract.
- [ ] Trace Specified Information from receipt through disposal. Include paper records and third-party services.
- [ ] List the systems, assets, people, facilities, and activities in scope. Date the boundary and record exclusions using [PSPC's scoping guide](https://www.canada.ca/en/public-services-procurement/services/industrial-security/security-requirements-contracting/cyber-security-certification-defence-suppliers-canada/meet-level1-certification-requirements/scoping-guide.html).
- [ ] Set up a restricted evidence folder and confirm access to the CanadaBuys supplier profile.

## When you subcontract work

- [ ] Record whether each subcontractor needs access to Specified Information and why, even when the answer is no.
- [ ] Put the applicable CPCSC requirements in the subcontract before sharing information.
- [ ] Verify the subcontractor's current declaration or certification covers the work before granting access. Keep the supporting record.
- [ ] Recheck periodically, before expiry, and after material changes to scope or security responsibilities.
- [ ] If status lapses, is suspended, or no longer covers the work, follow the contract's instructions for access, notification, and corrective action.

## The 13 requirements

| Done | ITSP.10.171 | Requirement | Evidence | Rev 2 | CMMC Level 1 |
|---|---|---|---|---|---|
| [ ] | `03.01.01` | Account management | Account policy, account list, monitoring records, disable dates, notifications, and logout rules | 3.1.1 | FAR b.1.i |
| [ ] | `03.01.02` | Access enforcement | Access approvals and effective permissions on systems and shares | 3.1.2 | FAR b.1.ii |
| [ ] | `03.01.20` | Use of external systems | Authorizations, verified safeguards, signed agreements, and portable storage restrictions | 3.1.20 | FAR b.1.iii |
| [ ] | `03.01.22` | Publicly accessible content | Publisher training, content reviews, and removal records for any findings | 3.1.22 | FAR b.1.iv |
| [ ] | `03.05.01` | User identification, authentication, and re-authentication | Unique user IDs, process ownership, and re-authentication settings | 3.5.1, 3.5.2 | FAR b.1.v, b.1.vi |
| [ ] | `03.05.02` | Device identification and authentication | Device types in scope, authentication configuration, and connection test results | 3.5.1, 3.5.2 | FAR b.1.v, b.1.vi |
| [ ] | `03.05.03` | Multi-factor authentication | MFA policy, enforcement settings, and sign-in records for both user account types | 3.5.3 | Not in Level 1 (CMMC Level 2, IA.L2-3.5.3) |
| [ ] | `03.08.03` | Media sanitization | Sanitization and destruction log with method | 3.8.3 | FAR b.1.vii |
| [ ] | `03.10.01` | Physical access authorizations | Approved access list and review dates | 3.10.1 | FAR b.1.viii |
| [ ] | `03.10.07` | Physical access control | Entry and exit logs, visitor escorts, keys, combinations, and output device controls | 3.10.3, 3.10.4, 3.10.5 | FAR b.1.ix |
| [ ] | `03.13.01` | Boundary protection | Firewall rules, managed interfaces, and network segmentation diagram | 3.13.1, 3.13.5 | FAR b.1.x, b.1.xi |
| [ ] | `03.14.01` | Flaw remediation | Release dates, patch deadlines, installation dates, and outstanding software and firmware updates | 3.14.1 | FAR b.1.xii |
| [ ] | `03.14.02` | Malicious code protection | Update status, scan schedule, real-time protection, and action on detection | 3.14.2, 3.14.4, 3.14.5 | FAR b.1.xiii, b.1.xiv, b.1.xv |

## Filing

- [ ] Complete the [annual self-assessment](https://cyberpostureassessments.ops.cyber.gc.ca/cpcsc-pccc) and save the result and expiry date. If relying on CMMC, obtain PSPC's acceptance for the required scope and keep the decision.
- [ ] Confirm the result and expiry date in the CanadaBuys organizational supplier profile. PSPC checks the declaration before award.
- [ ] Follow the solicitation and [PSPC's filing instructions](https://www.canada.ca/en/public-services-procurement/services/industrial-security/security-requirements-contracting/cyber-security-certification-defence-suppliers-canada/meet-level1-certification-requirements.html) for submitting proof and the expiry date with the bid.
- [ ] Schedule renewal before expiry and keep the evidence for the full attestation cycle or at least one year, whichever is longer.

## Preparing for a PSPC oversight review

- [ ] Check the scope, current declaration, and supporting records agree.
- [ ] Keep dated records of how you maintain each of the 13 requirements and who is responsible.
- [ ] Review the declaration after material changes to systems, assets, personnel, facilities, or activities. Record what changed and update the declaration as needed.
- [ ] Keep subcontractor status records available for review and track any corrections PSPC requests through completion.

[PSPC's supplier guidance](https://www.canada.ca/en/public-services-procurement/services/industrial-security/security-requirements-contracting/cyber-security-certification-defence-suppliers-canada/additional-information-support.html) explains what an officer can request and when a contractor must confirm subcontractor status.

The [Windows audit](../scripts/README.md) supplies partial evidence for `03.01.01`, `03.13.01`, `03.14.01`, and `03.14.02`. Verify MFA separately with your identity provider.
