## Requirements

* The Configuration file provides a place for parameters and directives to SUSHI that define an IG
* Should list profiles, extensions, value sets, examples, search parameters, and operations that are to be included in an IG produced by SUSHI
* Should list dependencies to other IGs that are parents and/or mixins for profiles in the current IG
* Should include a target language that the IG will be rendered in
  * Consider generating multi-lingual structure definitions using the standard language extension on string.
* Includes a target FHIR version (not sure -- perhaps the version at the .fsh file level?)
* IG Configuration should contain the following IG identifiers: 

| Name | Type | Purpose|
|-------|--------|--------|
|`projectFullName`        |`string`|The full, official name of the project, for example "HL7 FHIR Implementation Guide: minimal Common Oncology Data Elements (mCODE) Release 1 - US Realm, STU Ballot 1"  |
|`projectShortName`   |`string`|A shorthand name for the project, such as "mcode". |
|`projectURL`         |`string`|The primary URL for the project, such as "http://hl7.org/fhir/us/mcode/" |
|`fhirURL`            |`string`|The FHIR IG URL for the project, often the same as the projectURL. **(TO DO: clarify the difference between projectURL, fhirURL, and entryTypeURL)**  |

## Approach

The configuration file could be JSON, YAML, or have a special shorthand.


## Discussion

* CM: The FHIR `package.json` file already supports most of this, so I'd prefer we use that rather than inventing another config. See: [FHIR NPM Package Spec](https://wiki.hl7.org/index.php?title=FHIR_NPM_Package_Spec#Format) and [NPM Package.json](https://docs.npmjs.com/files/package.json).
* CM: Regarding "list profiles, extensions, value sets, examples, search parameters, and operations that are to be included in an IG produced by SUSHI", I think we need a default mode that if nothing is listed, it automatically includes all FSH files in the directory structure (however that is defined).