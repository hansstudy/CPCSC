# CMMC and the US program

Start with the solicitation. A Canadian supplier bidding in both countries needs to check which information each contract covers and how each buyer wants the supplier to demonstrate compliance.

## US rollout

On July 13, 2026, the US Department of War [suspended the transition to Phase II](https://www.war.gov/News/Releases/Release/Article/4542329/forging-the-arsenal-of-freedom-department-of-war-suspends-cmmc-phase-ii-require/) scheduled for November 10, 2026. Phase I self-assessments continued.

The table describes assessment options in the [CMMC rule](https://www.ecfr.gov/current/title-32/subtitle-A/chapter-I/subchapter-G/part-170). Check the current solicitation and any applicable acquisition deviations before arranging an assessment.

## Sources

| Source | What it covers |
|---|---|
| [32 CFR Part 170](https://www.ecfr.gov/current/title-32/subtitle-A/chapter-I/subchapter-G/part-170) | The CMMC program rule, in effect December 16, 2024. |
| [Federal Register: CMMC Program final rule](https://www.federalregister.gov/documents/2024/10/15/2024-22905/cybersecurity-maturity-model-certification-cmmc-program) | The October 15, 2024 publication of the rule. |
| [FAR 52.204-21](https://www.acquisition.gov/far/52.204-21) | The 15 basic safeguarding requirements behind CMMC Level 1. |
| [The Cyber AB](https://cyberab.org/) | The accreditation body for CMMC third-party assessment organizations (C3PAOs). |
| [US CMMC program update](https://www.war.gov/News/Releases/Release/Article/4542329/forging-the-arsenal-of-freedom-department-of-war-suspends-cmmc-phase-ii-require/) | The suspension of Phase II and the continuing Phase I obligations. |
| [32 CFR 170.14](https://www.law.cornell.edu/cfr/text/32/170.14) | The requirements at each CMMC level. |
| [32 CFR 170.21](https://www.law.cornell.edu/cfr/text/32/170.21) | Conditions for open items and closeout assessments. |
| [PSPC supplier guidance](https://www.canada.ca/en/public-services-procurement/services/industrial-security/security-requirements-contracting/cyber-security-certification-defence-suppliers-canada/additional-information-support.html) | Canada's rollout, oversight, and subcontractor requirements. |
| [NIST SP 800-171 Rev 2](https://csrc.nist.gov/pubs/sp/800/171/r2/upd1/final) | The 110 requirements CMMC Level 2 assesses. |
| [NIST SP 800-172](https://csrc.nist.gov/pubs/sp/800/172/final) | The enhanced requirements behind CMMC Level 3. |

## Comparison

| | CPCSC (Canada) | CMMC (United States) |
|---|---|---|
| Program lead | Public Services and Procurement Canada | US Department of War |
| Level 1 | Annual self-assessment of 13 requirements | Annual self-assessment of 15 requirements under FAR 52.204-21 |
| MFA at Level 1 | Required (`03.05.03`) | No equivalent requirement |
| Level 2 standard | 98 requirements in ITSP.10.171, adapted from NIST SP 800-171 Rev 3 | 110 requirements in NIST SP 800-171 Rev 2 |
| Level 2 assessment | External assessment by a certification body accredited by the Standards Council of Canada, with annual affirmation | Self-assessment or assessment by a certified third-party assessment organization (C3PAO) |
| Level 3 | National Defence assesses 130 or more controls, with annual affirmation | DCMA DIBCAC assesses Level 2 plus 24 enhanced requirements from NIST SP 800-172 |
| Level 1 declaration | CanadaBuys | Supplier Performance Risk System (SPRS) |
| Contract mechanism | Clauses in the solicitation and contract | DFARS 252.204-7021 and 252.204-7025 |
| Data protected | Specified Information | Controlled Unclassified Information and Federal Contract Information |
| Recognition | PSPC may accept a valid CMMC certification for Level 1 after a scope review | Check the CMMC requirements in the US solicitation |

## Reusing evidence

- Check both privileged and non-privileged user accounts for strong MFA under `03.05.03`. The [Level 1 crosswalk](../controls/level-1-crosswalk.md) shows how the other requirements overlap.
- Confirm that the assessed systems cover the Canadian contract information. Keep [PSPC's decision](https://www.canada.ca/en/public-services-procurement/services/industrial-security/security-requirements-contracting/cyber-security-certification-defence-suppliers-canada/meet-level1-certification-requirements.html) if you rely on CMMC certification for CPCSC Level 1.
- Check the administration workstations separately. Canada's [dedicated workstation requirement](../controls/14-system-and-information-integrity.md#031409-dedicated-administration-workstation) covers isolation, single-purpose use, and remote connections.

## Open items

CMMC Level 1 doesn't allow a plan of action and milestones (POA&M). At Levels 2 and 3, only eligible items can remain open under conditional status, subject to the scoring rules and exclusions in [32 CFR 170.21](https://www.law.cornell.edu/cfr/text/32/170.21).

The 180-day deadline for a closeout assessment runs from the conditional status date. Check the Canadian contract and PSPC guidance before assuming any similar allowance under CPCSC.

[Compare CPCSC and CMMC on hans.study](https://hans.study/cpcsc/vs-cmmc/).
