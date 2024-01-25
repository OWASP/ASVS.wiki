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

Breakdown of issues as at 2024-01-25 (not automatically updated):
- 27 [prep issues to action before 5.0 rework](https://github.com/OWASP/ASVS/issues?q=is%3Aopen+is%3Aissue+-label%3A%224b+Major-rework%22+label%3A%22_5.0+-+prep%22)
- 70 [prep issues for the 5.0 rework stage](https://github.com/OWASP/ASVS/issues?q=is%3Aopen+is%3Aissue+label%3A%224b+Major-rework%22+label%3A%22_5.0+-+prep%22)
- 7 [issues for the 5.0 draft stage](https://github.com/OWASP/ASVS/issues?q=is%3Aissue+is%3Aopen+label%3A%22_5.0+-+draft%22+)
- 15 [issues which are non-blocking for 5.0](https://github.com/OWASP/ASVS/issues?q=is%3Aissue+is%3Aopen+label%3A%22_5.0+-+Not+blocker%22)
- 119 [all open issues](https://github.com/OWASP/ASVS/issues?q=is%3Aopen+is%3Aissue)