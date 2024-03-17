## Introduction

This document states the leadership team's objectives for ASVS 5.0.

Note that the original planned timescales were not possible and we are currently looking at sponsorship options to accelerate progress.

We want to publish this publicly so that our direction is clear. All changes/issues to be handled for 5.0 should be mapped to one of these objectives.

Our driving philosophy for 5.0 is to increase usability and lower the barrier to entry.

## Key Objectives

The following sections will highlight our key objectives together with basic actions for each.

### Basic/Standard objectives

* Deduplicate existing requirements
* Clarify or correct existing requirements
* Add new requirements but only if we specifically feel they are important or someone in the community is prepared to provide us with a good draft.

### Clearer levels 

* Make level rationale clearer (maybe use AAL as inspiration) and focus this on risk rather than testability.
* Move level 1 items into level 2 to make a lower barrier to entry.
* Be clear that level 1 does not prove compliance, only level 2 and 3.
* Have an export option and an export artefact for “ASVS lite”

### Mappings

* Move all mappings including CWE and NIST to a separate location.
* Make clear that we do not maintain mappings other than CWE and NIST and any others are community contributed/maintained.
* We should make sure this is clearly documented in ASVS and in the README?

### Streamlined document:
* Move explanatory text to the end of the document.
* Remove or reduce as much explanatory text as possible from around the requirements in the individual chapters as we don’t think anyone is reading it. References we should keep.


## Notes for the road to 5.0

### Uncategorized Issues

All issues should be marked with one of the following labels:

* [_5.0 - prep](https://github.com/OWASP/ASVS/labels/_5.0%20-%20prep)
* [_5.0 - draft](https://github.com/OWASP/ASVS/labels/_5.0%20-%20draft)
* [_5.0 - Not blocker](https://github.com/OWASP/ASVS/labels/_5.0%20-%20Not%20blocker)

The following link should therefore show no issues:

https://github.com/OWASP/ASVS/issues?q=is%3Aopen+is%3Aissue+-label%3A%22_5.0+-+draft%22+-label%3A%22_5.0+-+Not+blocker%22+-label%3A%22_5.0+-+prep%22 

### Move to rework stage

The aim is to move all "[_5.0 - prep](https://github.com/OWASP/ASVS/labels/_5.0%20-%20prep)" issues to be either closed or to have the "[4b Major-rework](https://github.com/OWASP/ASVS/labels/4b%20Major-rework)" status. All items with the "[4b Major-rework](https://github.com/OWASP/ASVS/labels/4b%20Major-rework)" status should also have a section label applied to them.

As such, the list of issues to focus on is:
https://github.com/OWASP/ASVS/issues?q=is%3Aopen+is%3Aissue+-label%3A%224b+Major-rework%22+label%3A%22_5.0+-+prep%22
(Need to continue from #1420)

Breakdown of issues:
- ![GitHub issue custom search](https://img.shields.io/github/issues-search?query=repo%3Aowasp%2Fasvs%20is%3Aopen%20is%3Aissue%20-label%3A%224b%20Major-rework%22%20label%3A%22_5.0%20-%20prep%22&style=flat&label=Prep%20issues%20to%20action%20before%205.0%20rework&color=brightgreen&link=https%3A%2F%2Fgithub.com%2FOWASP%2FASVS%2Fissues%3Fq%3Dis%253Aopen%2Bis%253Aissue%2B-label%253A%25224b%2BMajor-rework%2522%2Blabel%253A%2522_5.0%2B-%2Bprep%2522)
- ![GitHub issue custom search](https://img.shields.io/github/issues-search?query=repo%3Aowasp%2Fasvs%20is%3Aopen%20is%3Aissue%20label%3A%224b%20Major-rework%22%20label%3A%22_5.0%20-%20prep%22&style=flat&label=Prep%20issues%20for%20the%205.0%20rework%20stage&color=brightgreen&link=https%3A%2F%2Fgithub.com%2FOWASP%2FASVS%2Fissues%3Fq%3Dis%253Aopen%2Bis%253Aissue%2Blabel%253A%25224b%2BMajor-rework%2522%2Blabel%253A%2522_5.0%2B-%2Bprep%2522)
- ![GitHub issue custom search](https://img.shields.io/github/issues-search?query=repo%3Aowasp%2Fasvs%20is%3Aissue%20is%3Aopen%20label%3A%22_5.0%20-%20draft%22%20&style=flat&label=Issues%20for%20the%205.0%20draft%20stage&color=brightgreen&link=https%3A%2F%2Fgithub.com%2FOWASP%2FASVS%2Fissues%3Fq%3Dis%253Aissue%2Bis%253Aopen%2Blabel%253A%2522_5.0%2B-%2Bdraft%2522%2B)
- ![GitHub issue custom search](https://img.shields.io/github/issues-search?query=repo%3Aowasp%2Fasvs%20is%3Aissue%20is%3Aopen%20label%3A%22_5.0%20-%20Not%20blocker%22%20&style=flat&label=Issues%20which%20are%20non-blocking%20for%205.0&color=brightgreen&link=https%3A%2F%2Fgithub.com%2FOWASP%2FASVS%2Fissues%3Fq%3Dis%253Aissue%2Bis%253Aopen%2Blabel%253A%2522_5.0%2B-%2BNot%2Bblocker%2522)
- ![GitHub issue custom search](https://img.shields.io/github/issues-search?query=repo%3Aowasp%2Fasvs%20is%3Aopen%20is%3Aissue&style=flat&label=All%20open%20issues&color=brightgreen&link=https%3A%2F%2Fgithub.com%2FOWASP%2FASVS%2Fissues%3Fq%3Dis%253Aopen%2Bis%253Aissue)

