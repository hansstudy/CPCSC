<div align="center">

<img src="assets/banner.svg" alt="CPCSC and ITSP.10.171, a resource hub for Canadian defence suppliers by Hans Study" width="100%">

[![CI](https://img.shields.io/github/actions/workflow/status/hansstudy/CPCSC/ci.yml?branch=main&label=ci&labelColor=121519&color=df7a1e)](https://github.com/hansstudy/CPCSC/actions/workflows/ci.yml)
[![Verified](https://img.shields.io/badge/verified-2026--12--20-9aa056?labelColor=121519)](https://www.canada.ca/en/public-services-procurement/services/industrial-security/security-requirements-contracting/cyber-security-certification-defence-suppliers-canada/additional-information-support.html)
[![Docs: CC BY 4.0](https://img.shields.io/badge/docs-CC%20BY%204.0-df7a1e?labelColor=121519)](LICENSE-CONTENT.md)
[![Scripts: MIT](https://img.shields.io/badge/scripts-MIT-df7a1e?labelColor=121519)](LICENSE)
[![hans.study](https://img.shields.io/badge/hans.study-cpcsc-eaf0f5?labelColor=121519)](https://hans.study/cpcsc/)

</div>

If a Canadian defence solicitation names the Canadian Program for Cyber Security Certification (CPCSC), start with the level, the information you'll handle, and the date you need to show compliance.

This repository covers all 98 ITSP.10.171 requirements in plain language. It includes a Level 1 checklist, Windows audit scripts, a gap register, and links to government sources.

It's the working companion to [The Study Guide to CPCSC Readiness](https://hans.study/cpcsc_book/), a free book, and it's open: [add a resource](#add-a-resource) if you've found something that belongs here.

> Not affiliated with Public Services and Procurement Canada (PSPC), the Canadian Centre for Cyber Security, NIST, or the CMMC program. Nothing here is an attestation, a certification, or legal advice. CPCSC is still being developed, so check the [updates log](https://hans.study/cpcsc/updates/) and the contract in front of you.

## Start here

| Folder | What's in it |
|---|---|
| [`controls/`](controls/) | All 98 requirements by family: a plain-language reading, the evidence to keep, the values you set, and links to the standard. Plus the [Level 1 checklist](controls/level-1-checklist.md) and [crosswalk](controls/level-1-crosswalk.md). |
| [`scripts/`](scripts/) | Windows checks covering parts of 18 requirements, including manual reviews. The scripts write reports for individual machines and a fleet summary without changing system settings. |
| [`resources/`](resources/) | Government sources, standards, CMMC, hans.study material, tools and baselines, and a glossary |
| [`templates/`](templates/) | A [gap register](templates/gap-register.csv) with a row per requirement |
| [`data/`](data/) | All 98 requirements in JSON and CSV, plus the Level 1 crosswalk in CSV |

## On hans.study

Use these guides alongside the checklist and the contract you're reviewing.

| Page | What it answers |
|---|---|
| [Does it apply to you?](https://hans.study/cpcsc/does-it-apply/) | Whether your contracts and data bring you into the program |
| [Level 1](https://hans.study/cpcsc/level-1/) and [Level 2](https://hans.study/cpcsc/level-2/) | What each level asks, who assesses it, and when |
| [The 98 requirements](https://hans.study/cpcsc/requirements/) | Every ITSP.10.171 requirement by family, with a plain reading |
| [CPCSC vs CMMC](https://hans.study/cpcsc/vs-cmmc/) | How the two programs differ and where they overlap |
| [For MSPs and integrators](https://hans.study/cpcsc/msps-and-integrators/) | Responsibility, evidence, and remote access when a third party runs the systems |
| [Glossary](https://hans.study/cpcsc/glossary/) and [FAQ](https://hans.study/cpcsc/faq/) | Terms and common questions |

## Where the program stands

Checked December 20, 2026 against the [PSPC program overview](https://www.canada.ca/en/public-services-procurement/services/industrial-security/security-requirements-contracting/cyber-security-certification-defence-suppliers-canada/program-overview.html) and [supplier guidance](https://www.canada.ca/en/public-services-procurement/services/industrial-security/security-requirements-contracting/cyber-security-certification-defence-suppliers-canada/additional-information-support.html).

| Level | Status | What it is |
|---|---|---|
| 1 | In use | Annual self-assessment against 13 requirements. Confirm the result and expiry date in your CanadaBuys supplier profile. |
| 2 | In development | An external assessment of 98 requirements by a certification body accredited by the Standards Council of Canada, with an annual affirmation. |
| 3 | In development | National Defence assesses 130 or more controls. Suppliers also provide an annual affirmation. |

PSPC plans to phase Level 2 or 3 certification into select defence contracts from spring 2027 to spring 2028. Check the date in your solicitation.

Recognition between programs is limited. PSPC may accept a valid CMMC certification case by case at Level 1, after confirming its scope covers the Canadian contract data. Nothing is announced for Levels 2 and 3.

The [updates log](https://hans.study/cpcsc/updates/) tracks changes to the program and links to the announcements.

## What CPCSC is

Public Services and Procurement Canada (PSPC) runs CPCSC. For contracts that require Level 1, PSPC checks your CanadaBuys declaration before award.

[PSPC's filing instructions](https://www.canada.ca/en/public-services-procurement/services/industrial-security/security-requirements-contracting/cyber-security-certification-defence-suppliers-canada/meet-level1-certification-requirements.html) also call for proof of self-attestation and the expiry date when you submit a bid. Check the solicitation for the submission instructions.

The contract identifies the sensitive, unclassified government information you must protect. Map where that Specified Information goes, including any subcontractor who will see it.

Before granting access, put the applicable requirements in the subcontract and verify that the subcontractor's current declaration or certification covers the work. Keep a record of each decision, including cases where the subcontractor won't have access.

## Level 1: the 13 requirements

Define the scope first. Include the people, facilities, activities, systems, and services involved in handling or protecting Specified Information.

| ITSP.10.171 | Requirement |
|---|---|
| [`03.01.01`](controls/01-access-control.md#030101-account-management-level-1) | Account management |
| [`03.01.02`](controls/01-access-control.md#030102-access-enforcement-level-1) | Access enforcement |
| [`03.01.20`](controls/01-access-control.md#030120-use-of-external-systems-level-1) | Use of external systems |
| [`03.01.22`](controls/01-access-control.md#030122-publicly-accessible-content-level-1) | Publicly accessible content |
| [`03.05.01`](controls/05-identification-and-authentication.md#030501-user-identification-authentication-and-re-authentication-level-1) | User identification, authentication, and re-authentication |
| [`03.05.02`](controls/05-identification-and-authentication.md#030502-device-identification-and-authentication-level-1) | Device identification and authentication |
| [`03.05.03`](controls/05-identification-and-authentication.md#030503-multi-factor-authentication-level-1) | Multi-factor authentication |
| [`03.08.03`](controls/08-media-protection.md#030803-media-sanitization-level-1) | Media sanitization |
| [`03.10.01`](controls/10-physical-protection.md#031001-physical-access-authorizations-level-1) | Physical access authorizations |
| [`03.10.07`](controls/10-physical-protection.md#031007-physical-access-control-level-1) | Physical access control |
| [`03.13.01`](controls/13-system-and-communications-protection.md#031301-boundary-protection-level-1) | Boundary protection |
| [`03.14.01`](controls/14-system-and-information-integrity.md#031401-flaw-remediation-level-1) | Flaw remediation |
| [`03.14.02`](controls/14-system-and-information-integrity.md#031402-malicious-code-protection-level-1) | Malicious code protection |

The [Level 1 criteria](https://www.canada.ca/en/public-services-procurement/services/industrial-security/security-requirements-contracting/cyber-security-certification-defence-suppliers-canada/cyber-security-certification-level1.html) for `03.05.03` test strong multi-factor authentication for both privileged and non-privileged user accounts in scope. CMMC Level 1 has no equivalent requirement.

Use the [Level 1 checklist](controls/level-1-checklist.md) to record evidence, check subcontractor status, and prepare for a PSPC oversight review.

## The standard: ITSP.10.171

ITSP.10.171 is the Cyber Centre's Canadian version of NIST SP 800-171 Revision 3: 98 requirements in 17 families, each with discussion text. Identifiers match NIST's, the ones NIST withdrew stay in the numbering as "not allocated," and Canada added one requirement of its own, `03.14.09`, the dedicated administration workstation. The second release, the current one, is dated October 28, 2025.

| Code | Family | Requirements | At Level 1 |
|---|---|---|---|
| 01 | [Access control](controls/01-access-control.md) | 16 | 4 |
| 02 | [Awareness and training](controls/02-awareness-and-training.md) | 2 |  |
| 03 | [Audit and accountability](controls/03-audit-and-accountability.md) | 8 |  |
| 04 | [Configuration management](controls/04-configuration-management.md) | 10 |  |
| 05 | [Identification and authentication](controls/05-identification-and-authentication.md) | 8 | 3 |
| 06 | [Incident response](controls/06-incident-response.md) | 5 |  |
| 07 | [Maintenance](controls/07-maintenance.md) | 3 |  |
| 08 | [Media protection](controls/08-media-protection.md) | 7 | 1 |
| 09 | [Personnel security](controls/09-personnel-security.md) | 2 |  |
| 10 | [Physical protection](controls/10-physical-protection.md) | 5 | 2 |
| 11 | [Risk assessment](controls/11-risk-assessment.md) | 3 |  |
| 12 | [Security assessment and monitoring](controls/12-security-assessment-and-monitoring.md) | 4 |  |
| 13 | [System and communications protection](controls/13-system-and-communications-protection.md) | 10 | 1 |
| 14 | [System and information integrity](controls/14-system-and-information-integrity.md) | 6 | 2 |
| 15 | [Planning](controls/15-planning.md) | 3 |  |
| 16 | [System and services acquisition](controls/16-system-and-services-acquisition.md) | 3 |  |
| 17 | [Supply chain risk management](controls/17-supply-chain-risk-management.md) | 3 |  |

Some requirements ask you to define a value, such as how long an account can sit idle before you disable it. Check the contract and applicable government direction first, then document the values you use in your system security plan.

## CPCSC and CMMC

Check which assessment the contract calls for. The US [Phase II suspension](https://www.war.gov/News/Releases/Release/Article/4542329/forging-the-arsenal-of-freedom-department-of-war-suspends-cmmc-phase-ii-require/) left Phase I self-assessment requirements in place.

| | CPCSC (Canada) | CMMC (United States) |
|---|---|---|
| Program lead | PSPC | US Department of War |
| Level 2 standard | ITSP.10.171, adapted from NIST SP 800-171 Rev 3 | NIST SP 800-171 Rev 2 |
| Level 1 | 13 requirements, MFA included | 15 requirements (FAR 52.204-21), no MFA |
| Level 2 | 98 requirements, external assessment | 110 requirements, self-assessment or C3PAO assessment under the rule |
| Level 3 | 130 or more controls, assessed by National Defence | Level 2 plus 24 requirements from NIST SP 800-172, assessed by DCMA DIBCAC |
| Level 1 declaration | CanadaBuys | SPRS |

The full comparison is in [CMMC and the US program](resources/cmmc-and-us.md).

## Timeline

| Date | What happened |
|---|---|
| Fall 2023 | Treasury Board approved CPCSC. Budget 2023 set aside $25 million for design and implementation through 2025 to 2026 |
| March 2025 | The government announced Phase 1 of CPCSC |
| April 2, 2025 | ITSP.10.171 first release took effect |
| October 28, 2025 | ITSP.10.171 second release, the current version |
| April 1, 2026 | Level 1 self-assessment opened through CanadaBuys |
| April 14, 2026 | PSPC formally announced Level 1 |
| Summer 2026 | Level 1 requirements began appearing in select defence contracts |
| September 29, 2026 | PSPC revised its program overview and restated Level 3 as 130-plus controls |
| November 25, 2026 | PSPC updated its supplier guidance on oversight, subcontractors, and the rollout of Levels 2 and 3 |
| Spring 2027 to spring 2028 | PSPC plans to introduce Level 2 or 3 certification in select defence contracts |

## Where to start

1. Check the solicitation for the level, deadline, and proof required.
2. Trace Specified Information through your business and your subcontractors.
3. Use the [Level 1 criteria](https://www.canada.ca/en/public-services-procurement/services/industrial-security/security-requirements-contracting/cyber-security-certification-defence-suppliers-canada/cyber-security-certification-level1.html) to check each part of the 13 requirements against that scope.
4. Keep dated records showing how each part is met.
5. Close gaps before you attest.
6. Save your results and confirm the declaration and expiry date in CanadaBuys.
7. Review the declaration after material changes and renew it before expiry.

To check the technical side of a Windows machine, run the [audit script](scripts/README.md). To apply Windows hardening baselines for CMMC and CPCSC readiness, use [`CMMC-CPCSC-ITSP10171.ps1`](https://github.com/hansstudy/windows-hardening-scripts/blob/main/CMMC-CPCSC-ITSP10171.ps1) in the [windows-hardening-scripts](https://github.com/hansstudy/windows-hardening-scripts) repo.

## The book

*The Study Guide to CPCSC Readiness: A Field Reference for Canadian Defense Suppliers* is book 3 in The Study Guide series by Hans Study. The free PDF is the first edition, revision 1.3, published in October 2026 under CC BY-ND 4.0.

Zenodo lists the same PDF as deposit version 1.3.2. Use the DOI below to cite the book across versions.

[Site copy](https://hans.study/cpcsc_book/) · [Zenodo deposit v1.3.2](https://zenodo.org/records/23171055) · DOI [10.5281/zenodo.23145960](https://doi.org/10.5281/zenodo.23145960) · [Internet Archive](https://archive.org/details/the-study-guide-to-cpcsc-readiness-hans-study) · [Wikidata Q141648473](https://www.wikidata.org/wiki/Q141648473)

Also: [Download the PDF](https://hans.study/cpcsc_book/hans-study-the-study-guide-to-cpcsc-readiness.pdf) · [Sampler PDF](https://hans.study/cpcsc_book/cpcsc-readiness-sampler.pdf) · [Templates](https://hans.study/cpcsc/templates/) · [Policy builder](https://hans.study/tools/policy-builder/)

## Primary sources

| Source | Why it matters |
|---|---|
| [PSPC program overview](https://www.canada.ca/en/public-services-procurement/services/industrial-security/security-requirements-contracting/cyber-security-certification-defence-suppliers-canada/program-overview.html) | The federal bodies, the outcomes, and the level definitions |
| [Supplier guidance](https://www.canada.ca/en/public-services-procurement/services/industrial-security/security-requirements-contracting/cyber-security-certification-defence-suppliers-canada/additional-information-support.html) | Rollout dates, oversight reviews, and contractor and subcontractor duties |
| [Level 1 assessment criteria](https://www.canada.ca/en/public-services-procurement/services/industrial-security/security-requirements-contracting/cyber-security-certification-defence-suppliers-canada/cyber-security-certification-level1.html) | What to check for each part of the 13 requirements |
| [How to meet Level 1 requirements](https://www.canada.ca/en/public-services-procurement/services/industrial-security/security-requirements-contracting/cyber-security-certification-defence-suppliers-canada/meet-level1-certification-requirements.html) | How to complete and file the self-assessment |
| [CPCSC Level 1 self-assessment tool](https://cyberpostureassessments.ops.cyber.gc.ca/cpcsc-pccc) | Where the annual self-assessment is completed |
| [ITSP.10.171](https://www.cyber.gc.ca/en/guidance/protecting-specified-information-non-government-canada-systems-and-organizations-itsp10171) | The Cyber Centre standard, with discussion text for every requirement |
| [NIST SP 800-171 Rev 3](https://csrc.nist.gov/pubs/sp/800/171/r3/final) | The US document ITSP.10.171 adapts |
| [Standards Council of Canada, CPCSC](https://scc-ccn.ca/accreditation-scheme/inspection-bodies/canadian-program-cyber-security-certification) | Accreditation of the Level 2 certification bodies |
| [CanadaBuys](https://canadabuys.canada.ca/en) | Where results are recorded in your supplier profile |

Everything else, with notes, is in [`resources/`](resources/).

## Add a resource

Found something that belongs here? Any of these works:

- Email [contact@hans.study](mailto:contact@hans.study) with the link and a line on why it's useful.
- Open an issue with the [suggest a resource](https://github.com/hansstudy/CPCSC/issues/new?template=suggest-a-resource.yml) form.
- Fork the repo, add a row to the right page in [`resources/`](resources/), and open a pull request.

Keep it to primary sources, free tools, and material a small supplier can use. Details are in [`resources/README.md`](resources/README.md). Spotted a mistake in a control? Open an issue or a pull request with a link to the source. Security problems go privately to [bugs@hans.study](mailto:bugs@hans.study), as described in [SECURITY.md](SECURITY.md).

## Work with Hans Study

I'm Hans Study, an independent IT/OT infrastructure and security consultant in Ontario, Canada. I review Level 1 evidence with suppliers, document gaps, and help with CMMC and NIST SP 800-171 readiness.

See [CMMC and CPCSC consulting](https://hans.study/defence-cmmc/) or write to [contact@hans.study](mailto:contact@hans.study).

Elsewhere: [LinkedIn](https://www.linkedin.com/in/hans-study) · [YouTube](https://www.youtube.com/@studybyt3s) · [ORCID](https://orcid.org/0009-0000-5322-5033) · [Wikidata](https://www.wikidata.org/wiki/Q141043781) · [Amazon author page](https://www.amazon.com/author/hans-study) · [DEV Community](https://dev.to/hansstudy)

## Licence and citation

- Scripts in `scripts/` are [MIT](LICENSE).
- Documentation, controls, resources, templates, and data are [CC BY 4.0](LICENSE-CONTENT.md). Keep the credit "Hans Study, hans.study" and the licence with every copy, including copies an MSP makes for a client.
- The book is CC BY-ND 4.0 and isn't part of this repo.

To cite this work, use the book's DOI or the metadata in [`CITATION.cff`](CITATION.cff).

<div align="center">

Maintained by Hans Study, independent IT/OT infrastructure and security consultant, Ontario, Canada · [hans.study](https://hans.study)

</div>
