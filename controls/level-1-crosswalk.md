# CPCSC Level 1 crosswalk

CPCSC Level 1's 13 requirements against NIST SP 800-171 Rev 3, Rev 2, and CMMC Level 1 (the 15 basic safeguarding requirements of FAR 52.204-21).

ITSP.10.171 keeps the NIST SP 800-171 Rev 3 identifiers, so the ITSP and Rev 3 columns match by design. The Rev 2 and CMMC columns are this project's reading of how the requirements line up; confirm against NIST's official Rev 2 to Rev 3 crosswalk and PSPC's Level 1 criteria before relying on them in an assessment.

| ITSP.10.171 / Rev 3 | Requirement | NIST SP 800-171 Rev 2 | CMMC Level 1 | Evidence to keep |
|---|---|---|---|---|
| `03.01.01` | Account management | 3.1.1 | FAR b.1.i | Account policy, account list, monitoring records, disable dates, notifications, and logout rules |
| `03.01.02` | Access enforcement | 3.1.2 | FAR b.1.ii | Access approvals and effective permissions on systems and shares |
| `03.01.20` | Use of external systems | 3.1.20 | FAR b.1.iii | Authorizations, verified safeguards, signed agreements, and portable storage restrictions |
| `03.01.22` | Publicly accessible content | 3.1.22 | FAR b.1.iv | Publisher training, content reviews, and removal records for any findings |
| `03.05.01` | User identification, authentication, and re-authentication | 3.5.1, 3.5.2 | FAR b.1.v, b.1.vi | Unique user IDs, process ownership, and re-authentication settings |
| `03.05.02` | Device identification and authentication | 3.5.1, 3.5.2 | FAR b.1.v, b.1.vi | Device types in scope, authentication configuration, and connection test results |
| `03.05.03` | Multi-factor authentication | 3.5.3 | Not in Level 1 (CMMC Level 2, IA.L2-3.5.3) | MFA policy, enforcement settings, and sign-in records for both user account types |
| `03.08.03` | Media sanitization | 3.8.3 | FAR b.1.vii | Sanitization and destruction log with method |
| `03.10.01` | Physical access authorizations | 3.10.1 | FAR b.1.viii | Approved access list and review dates |
| `03.10.07` | Physical access control | 3.10.3, 3.10.4, 3.10.5 | FAR b.1.ix | Entry and exit logs, visitor escorts, keys, combinations, and output device controls |
| `03.13.01` | Boundary protection | 3.13.1, 3.13.5 | FAR b.1.x, b.1.xi | Firewall rules, managed interfaces, and network segmentation diagram |
| `03.14.01` | Flaw remediation | 3.14.1 | FAR b.1.xii | Release dates, patch deadlines, installation dates, and outstanding software and firmware updates |
| `03.14.02` | Malicious code protection | 3.14.2, 3.14.4, 3.14.5 | FAR b.1.xiii, b.1.xiv, b.1.xv | Update status, scan schedule, real-time protection, and action on detection |

## What the mapping shows

The table maps all 15 [FAR safeguarding requirements](https://www.acquisition.gov/far/52.204-21) to related Canadian controls. Check each obligation separately before reusing evidence, especially where the information, devices, or users in scope differ.

CPCSC Level 1 includes strong multi-factor authentication under `03.05.03`. The [formal criteria](https://www.canada.ca/en/public-services-procurement/services/industrial-security/security-requirements-contracting/cyber-security-certification-defence-suppliers-canada/cyber-security-certification-level1.html) cover privileged and non-privileged user accounts in scope.

[PSPC's how-to page](https://www.canada.ca/en/public-services-procurement/services/industrial-security/security-requirements-contracting/cyber-security-certification-defence-suppliers-canada/meet-level1-certification-requirements.html) highlights privileged accounts and systems that store Specified Information. Check both account types against the formal criteria even if you've already completed CMMC Level 1.

PSPC may accept a valid CMMC certification case by case for Level 1, after confirming its scope covers the Canadian contract data. There's no automatic mutual recognition, and nothing published extends that acceptance past Level 1.
