## Requirements

* Ability to list profiles, extensions, value sets, examples, search parameters, and operations to be included in an IG
* Use case templates -- if considered distinct from profiles -- could be included
* Includes a language target
* Includes a target FHIR version (not sure -- perhaps the version at the .fsh file level?)
* IG Configuration should contain the identifiers of the IG: 

| Name | Type | Purpose|
|-------|--------|--------|
|`projectFullName`        |`string`|The full, official name of the project, for example "HL7 FHIR Implementation Guide: minimal Common Oncology Data Elements (mCODE) Release 1 - US Realm, STU Ballot 1"  |
|`projectShortName`   |`string`|A shorthand name for the project, such as "mcode". |
|`projectURL`         |`string`|The primary URL for the project, such as "http://hl7.org/fhir/us/mcode/" |
|`fhirURL`            |`string`|The FHIR IG URL for the project, often the same as the projectURL. **(TO DO: clarify the difference between projectURL, fhirURL, and entryTypeURL)**  |

## Approach

The configuration file could be JSON, YAML, or have a special shorthand.


## Discussion

> Comments here