## Introduction

This document states the leadership team's objectives for ASVS 5.0.

We want to publish this publicly so that our direction is clear. All changes/issues to be handled for 5.0 should be mapped to one of these objectives.

Our driving philosophy for 5.0 is to increase usability and lower the barrier to entry.

## Timescales

We are now in the final countdown to ASVS 5.0. 

We are finishing the rework of existing chapters over the next couple of weeks culminating in an intensive effort to finalize requirement content during the OWASP Project Summit 4-8th November,

We will then work on finishing the other content with a view to releasing by the end of the year.

### What will be finalised during the Project Summit

* Requirement wording
* Requirement location (chapter and section)
* Chapter text
* Level definitions. See the discussions [here](https://github.com/OWASP/ASVS/discussions/1839).

### What will remain afterwards

* Renumbering (including chapter numbering)
* Setting levels.
* Changing the [current change tagging](https://github.com/OWASP/ASVS/blob/master/CONTRIBUTING.md#standard-for-changes) into a separate change log.
* Mapping to OWASP CRE.
* Introductory text separate to the chapters 
* The appendix sections.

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
* Where requirements are too detailed, we should abstract them and refer to relevant cheat-sheets or other materials in the explanatory text.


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

- [![GitHub issue custom search](https://img.shields.io/github/issues-search?query=repo%3Aowasp%2Fasvs%20is%3Aopen%20is%3Aissue%20-label%3A%224b%20Major-rework%22%20label%3A%22_5.0%20-%20prep%22&style=flat&label=Prep%20issues%20to%20action%20before%205.0%20rework&color=brightgreen)](https://github.com/OWASP/ASVS/issues?q=is%3Aopen+is%3Aissue+-label%3A%224b+Major-rework%22+label%3A%22_5.0+-+prep%22)
- [![GitHub issue custom search](https://img.shields.io/github/issues-search?query=repo%3Aowasp%2Fasvs%20is%3Aopen%20is%3Aissue%20label%3A%224b%20Major-rework%22%20label%3A%22_5.0%20-%20prep%22&style=flat&label=Prep%20issues%20for%20the%205.0%20rework%20stage&color=brightgreen)](https://github.com/OWASP/ASVS/issues?q=is%3Aopen+is%3Aissue+label%3A%224b+Major-rework%22+label%3A%22_5.0+-+prep%22)
- [![GitHub issue custom search](https://img.shields.io/github/issues-search?query=repo%3Aowasp%2Fasvs%20is%3Aissue%20is%3Aopen%20label%3A%22_5.0%20-%20draft%22%20&style=flat&label=Issues%20for%20the%205.0%20draft%20stage&color=brightgreen)](https://github.com/OWASP/ASVS/issues?q=is%3Aissue+is%3Aopen+label%3A%22_5.0+-+draft%22+)
- [![GitHub issue custom search](https://img.shields.io/github/issues-search?query=repo%3Aowasp%2Fasvs%20is%3Aissue%20is%3Aopen%20label%3A%22_5.0%20-%20Not%20blocker%22%20&style=flat&label=Issues%20which%20are%20non-blocking%20for%205.0&color=brightgreen)](https://github.com/OWASP/ASVS/issues?q=is%3Aissue+is%3Aopen+label%3A%22_5.0+-+Not+blocker%22)
- [![GitHub issue custom search](https://img.shields.io/github/issues-search?query=repo%3Aowasp%2Fasvs%20is%3Aopen%20is%3Aissue&style=flat&label=All%20open%20issues&color=brightgreen)](https://github.com/OWASP/ASVS/issues?q=is%3Aopen+is%3Aissue)

### Chapter progress

| Chapter | Open Issues | Status | 
| --- | --- | :--- |
| V1 | [![GitHub issue custom search](https://img.shields.io/github/issues-search?query=repo%3AOWASP%2FASVS%20is%3Aopen%20is%3Aissue%20label%3A%22_5.0%20-%20prep%22%20label%3AV1&style=flat&label=Open%20V1%20issues&color=brightgreen)](https://github.com/OWASP/ASVS/issues?q=is%3Aopen+label%3AV1+label%3A%22_5.0+-+prep%22) |  |
| V2 | [![GitHub issue custom search](https://img.shields.io/github/issues-search?query=repo%3AOWASP%2FASVS%20is%3Aopen%20is%3Aissue%20label%3A%22_5.0%20-%20prep%22%20label%3AV2&style=flat&label=Open%20V2%20issues&color=brightgreen)](https://github.com/OWASP/ASVS/issues?q=is%3Aopen+label%3AV2+label%3A%22_5.0+-+prep%22) | Assigned to Josh |
| V3 | [![GitHub issue custom search](https://img.shields.io/github/issues-search?query=repo%3AOWASP%2FASVS%20is%3Aopen%20is%3Aissue%20label%3A%22_5.0%20-%20prep%22%20label%3AV3&style=flat&label=Open%20V3%20issues&color=brightgreen)](https://github.com/OWASP/ASVS/issues?q=is%3Aopen+label%3AV3+label%3A%22_5.0+-+prep%22) | Assigned to Ryan |
| V4 | [![GitHub issue custom search](https://img.shields.io/github/issues-search?query=repo%3AOWASP%2FASVS%20is%3Aopen%20is%3Aissue%20label%3A%22_5.0%20-%20prep%22%20label%3AV4&style=flat&label=Open%20V4%20issues&color=brightgreen)](https://github.com/OWASP/ASVS/issues?q=is%3Aopen+label%3AV4+label%3A%22_5.0+-+prep%22) | Assigned to Shanni |
| V5 | [![GitHub issue custom search](https://img.shields.io/github/issues-search?query=repo%3AOWASP%2FASVS%20is%3Aopen%20is%3Aissue%20label%3A%22_5.0%20-%20prep%22%20label%3AV5&style=flat&label=Open%20V5%20issues&color=brightgreen)](https://github.com/OWASP/ASVS/issues?q=is%3Aopen+label%3AV5+label%3A%22_5.0+-+prep%22) | Rework / Refresh already done |
| V6 | [![GitHub issue custom search](https://img.shields.io/github/issues-search?query=repo%3AOWASP%2FASVS%20is%3Aopen%20is%3Aissue%20label%3A%22_5.0%20-%20prep%22%20label%3AV6&style=flat&label=Open%20V6%20issues&color=brightgreen)](https://github.com/OWASP/ASVS/issues?q=is%3Aopen+label%3AV6+label%3A%22_5.0+-+prep%22) | Assigned to Daniel |
| V7 | [![GitHub issue custom search](https://img.shields.io/github/issues-search?query=repo%3AOWASP%2FASVS%20is%3Aopen%20is%3Aissue%20label%3A%22_5.0%20-%20prep%22%20label%3AV7&style=flat&label=Open%20V7%20issues&color=brightgreen)](https://github.com/OWASP/ASVS/issues?q=is%3Aopen+label%3AV7+label%3A%22_5.0+-+prep%22) | Rework / Refresh already done, Eden reviewing |
| V8 | [![GitHub issue custom search](https://img.shields.io/github/issues-search?query=repo%3AOWASP%2FASVS%20is%3Aopen%20is%3Aissue%20label%3A%22_5.0%20-%20prep%22%20label%3AV8&style=flat&label=Open%20V8%20issues&color=brightgreen)](https://github.com/OWASP/ASVS/issues?q=is%3Aopen+label%3AV8+label%3A%22_5.0+-+prep%22) |  |
| V9 | [![GitHub issue custom search](https://img.shields.io/github/issues-search?query=repo%3AOWASP%2FASVS%20is%3Aopen%20is%3Aissue%20label%3A%22_5.0%20-%20prep%22%20label%3AV9&style=flat&label=Open%20V9%20issues&color=brightgreen)](https://github.com/OWASP/ASVS/issues?q=is%3Aopen+label%3AV9+label%3A%22_5.0+-+prep%22) | Rework / Refresh already done |
| V10 | [![GitHub issue custom search](https://img.shields.io/github/issues-search?query=repo%3AOWASP%2FASVS%20is%3Aopen%20is%3Aissue%20label%3A%22_5.0%20-%20prep%22%20label%3AV10&style=flat&label=Open%20V10%20issues&color=brightgreen)](https://github.com/OWASP/ASVS/issues?q=is%3Aopen+label%3AV10+label%3A%22_5.0+-+prep%22) | Assigned to Iman, done for now? |
| V11 | [![GitHub issue custom search](https://img.shields.io/github/issues-search?query=repo%3AOWASP%2FASVS%20is%3Aopen%20is%3Aissue%20label%3A%22_5.0%20-%20prep%22%20label%3AV11&style=flat&label=Open%20V11%20issues&color=brightgreen)](https://github.com/OWASP/ASVS/issues?q=is%3Aopen+label%3AV11+label%3A%22_5.0+-+prep%22) | Completed by Jim |
| V12 | [![GitHub issue custom search](https://img.shields.io/github/issues-search?query=repo%3AOWASP%2FASVS%20is%3Aopen%20is%3Aissue%20label%3A%22_5.0%20-%20prep%22%20label%3AV12&style=flat&label=Open%20V12%20issues&color=brightgreen)](https://github.com/OWASP/ASVS/issues?q=is%3Aopen+label%3AV12+label%3A%22_5.0+-+prep%22) | Assigned to Jim |
| V13 | [![GitHub issue custom search](https://img.shields.io/github/issues-search?query=repo%3AOWASP%2FASVS%20is%3Aopen%20is%3Aissue%20label%3A%22_5.0%20-%20prep%22%20label%3AV13&style=flat&label=Open%20V13%20issues&color=brightgreen)](https://github.com/OWASP/ASVS/issues?q=is%3Aopen+label%3AV13+label%3A%22_5.0+-+prep%22) | Rework / Refresh already done, Assigned to Iman |
| V14 | [![GitHub issue custom search](https://img.shields.io/github/issues-search?query=repo%3AOWASP%2FASVS%20is%3Aopen%20is%3Aissue%20label%3A%22_5.0%20-%20prep%22%20label%3AV14&style=flat&label=Open%20V14%20issues&color=brightgreen)](https://github.com/OWASP/ASVS/issues?q=is%3Aopen+label%3AV14+label%3A%22_5.0+-+prep%22) | Assigned to Meghan (Daniel might also take a look) |
| V50 | [![GitHub issue custom search](https://img.shields.io/github/issues-search?query=repo%3AOWASP%2FASVS%20is%3Aopen%20is%3Aissue%20label%3A%22_5.0%20-%20prep%22%20label%3AV50&style=flat&label=Open%20V50%20issues&color=brightgreen)](https://github.com/OWASP/ASVS/issues?q=is%3Aopen+label%3AV50+label%3A%22_5.0+-+prep%22) | Assigned to Elar |
| V51 | [![GitHub issue custom search](https://img.shields.io/github/issues-search?query=repo%3AOWASP%2FASVS%20is%3Aopen%20is%3Aissue%20label%3A%22_5.0%20-%20prep%22%20label%3AV51&style=flat&label=Open%20V51%20issues&color=brightgreen)](https://github.com/OWASP/ASVS/issues?q=is%3Aopen+label%3AV51+label%3A%22_5.0+-+prep%22) | Assigned to Tobias|
| V53 | [![GitHub issue custom search](https://img.shields.io/github/issues-search?query=repo%3AOWASP%2FASVS%20is%3Aopen%20is%3Aissue%20label%3A%22_5.0%20-%20prep%22%20label%3AV53&style=flat&label=Open%20V51%20issues&color=brightgreen)](https://github.com/OWASP/ASVS/issues?q=is%3Aopen+label%3AV53+label%3A%22_5.0+-+prep%22) | Assigned to Sandro|
