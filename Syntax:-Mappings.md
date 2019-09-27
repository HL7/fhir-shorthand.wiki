## Requirements
* Specify mappings to other representations and standards, following current FHIR mapping semantics
* For readability, separate mappings from other definitions

#### Relevant properties from [StructureDefinition](http://hl7.org/fhir/R4/structuredefinition.html):
* **mapping (BackboneElement 0..*)**: External specification that the content is mapped to
  * **identity (id 1..1)**: Internal id when this mapping is used
  * **uri (uri 0..1)**: Identifies what this mapping refers to
  * **name (string 0..1)**: Names what this mapping refers to
  * **comment (string 0..1)**: Versions, Issues, Scope limitations, etc.

#### Relevant properties from [ElementDefinition]():
* **mapping (Element 0..*)**: Map element to another set of definitions
  * **identity (id 1..1)**: Reference to mapping declaration
  * **language (code 0..1)**: Computable language of mapping
  * **map (string 1..1)**: Details of the mapping
  * **comment (string 0..1)**: Comments about the mapping or its use

## Approach



## Examples
```
Alias: ARGO1 = http://unknown.org/Argonaut-DQ-DSTU2   // this is optional

Profile:    USCorePatientProfileMappingOptionE
// Snipping out metadata irrelevant to this discussion
* extension[USCoreRaceExtension] MS 0..1
* extension[USCoreEthnicityExtension] MS 0..1
* extension[USCoreBirthSexExtension] MS 0..1
* identifier MS 1..*
* identifier.system MS 1..1
* identifier.value MS 1..1

Mapping:  USCorePatientToArgonaut
Source:   USCorePatientMappingOptionE
Target:   ARGO1  
* $this -> Patient
* extension[USCoreRaceExtension] -> "extension[http://fhir.org/guides/argonaut/StructureDefinition/argo-race]"
* extension[USCoreEthnicityExtension] -> "extension[http://fhir.org/guides/argonaut/StructureDefinition/argo-ethnicity]"
* extension[USCoreBirthSexExtension] -> "extension[http://fhir.org/guides/argonaut/StructureDefinition/argo-birthsex]"
* identifier -> "identifier"
* identifier.system -> "identifier.system"
* identifier.value -> "identifier.value"
```

## Discussion


Captured some discussion from Zulip:

CM:
Option A: mapping statements adjacent to constraint statements

```
Profile:    USCorePatientProfileMappingOptionA (us-core-patient-a)
// Snipping out metadata irrelevant to this discussion
Mapping: argonaut-dq-dstu2 [Argonaut-DQ-DSTU2](http://unknown.org/Argonaut-DQ-DSTU2)
* $root maps to argonaut-dq-dstu2 Patient
* extension(USCoreRaceExtension) MS 0..1
* extension(USCoreRaceExtension) maps to argonaut-dq-dstu2 Patient.extension
* extension(USCoreEthnicityExtension) MS 0..1
* extension(USCoreEthnicityExtension) maps to argonaut-dq-dstu2 Patient.extension
* extension(USCoreBirthSexExtension) MS 0..1
* extension(USCoreBirthSexExtension) maps to argonaut-dq-dstu2 Patient.extension
* identifier MS 1..*
* identifier maps to argonaut-dq-dstu2 Patient.identifier
* identifier.system MS 1..1
* identifier.sytem maps to argonaut-dq-dstu2 Patient.system
* identifier.value MS 1..1
* identifier.value maps to argonaut-dq-dstu2 Patient.value
```

Option B: same as option A, but + indicates it pertains to last element:
```
Profile:    USCorePatientProfileMappingOptionB (us-core-patient-b)
// Snipping out metadata irrelevant to this discussion
Mapping: argonaut-dq-dstu2 [Argonaut-DQ-DSTU2](http://unknown.org/Argonaut-DQ-DSTU2)
* $root maps to argonaut-dq-dstu2 Patient
* extension(USCoreRaceExtension) MS 0..1
  + maps to argonaut-dq-dstu2 Patient.extension
* extension(USCoreEthnicityExtension) MS 0..1
  + maps to argonaut-dq-dstu2 Patient.extension
* extension(USCoreBirthSexExtension) MS 0..1
  + maps to argonaut-dq-dstu2 Patient.extension
* identifier MS 1..*
  + maps to argonaut-dq-dstu2 Patient.identifier
* identifier.system MS 1..1
  + maps to argonaut-dq-dstu2 Patient.system
* identifier.value MS 1..1
  + maps to argonaut-dq-dstu2 Patient.value
```

Option C: puts all the mapping statements at the end of the definition:
```
Profile:    USCorePatientProfileMappingOptionC (us-core-patient-c)
// Snipping out metadata irrelevant to this discussion
Mapping: argonaut-dq-dstu2 [Argonaut-DQ-DSTU2](http://unknown.org/Argonaut-DQ-DSTU2)
* extension(USCoreRaceExtension) MS 0..1
* extension(USCoreEthnicityExtension) MS 0..1
* extension(USCoreBirthSexExtension) MS 0..1
* identifier MS 1..*
* identifier.system MS 1..1
* identifier.value MS 1..1
* $root maps to argonaut-dq-dstu2 Patient
* extension(USCoreRaceExtension) maps to argonaut-dq-dstu2 Patient.extension
* extension(USCoreEthnicityExtension) maps to argonaut-dq-dstu2 Patient.extension
* extension(USCoreBirthSexExtension) maps to argonaut-dq-dstu2 Patient.extension
* identifier maps to argonaut-dq-dstu2 Patient.identifier
* identifier.sytem maps to argonaut-dq-dstu2 Patient.system
* identifier.value maps to argonaut-dq-dstu2 Patient.value
```

Option D: same as C but new syntax to cut a lot of the repetition:
```
Profile:    USCorePatientProfileMappingOptionD (us-core-patient-c)
// Snipping out metadata irrelevant to this discussion
* extension(USCoreRaceExtension) MS 0..1
* extension(USCoreEthnicityExtension) MS 0..1
* extension(USCoreBirthSexExtension) MS 0..1
* identifier MS 1..*
* identifier.system MS 1..1
* identifier.value MS 1..1
* maps to argonaut-dq-dstu2 [Argonaut-DQ-DSTU2](http://unknown.org/Argonaut-DQ-DSTU2)
  - $root -> Patient
  - extension(USCoreRaceExtension) -> Patient.extension
  - extension(USCoreEthnicityExtension) -> Patient.extension
  - extension(USCoreBirthSexExtension) -> Patient.extension
  - identifier -> Patient.identifier
  - identifier.sytem -> Patient.system
  - identifier.value -> Patient.value
```

Option E: similar to D but with mapping as a separate entity:
```
Profile:    USCorePatientProfileMappingOptionE (us-core-patient-c)
// Snipping out metadata irrelevant to this discussion
* extension(USCoreRaceExtension) MS 0..1
* extension(USCoreEthnicityExtension) MS 0..1
* extension(USCoreBirthSexExtension) MS 0..1
* identifier MS 1..*
* identifier.system MS 1..1
* identifier.value MS 1..1

Mapping:  USCorePatientToArgonaut
Source:   USCorePatientMappingOptionE
Target:   argonaut-dq-dstu2 [Argonaut-DQ-DSTU2](http://unknown.org/Argonaut-DQ-DSTU2)
* $root -> Patient
* extension(USCoreRaceExtension) -> "Patient.extension"
* extension(USCoreEthnicityExtension) -> "Patient.extension"
* extension(USCoreBirthSexExtension) -> "Patient.extension"
* identifier -> "Patient.identifier"
* identifier.sytem -> "Patient.system"
* identifier.value -> "Patient.value"
```

## Discussion

> Please add your comments here

CM: Now that I've written them all out, I kind of like E. Or something like it. Fully separating out mapping from structure/constraints makes it much cleaner.

GG: yes I like E best.

LM: E is good for mappings but I like B for adding documentation

MK: I like bracket syntax because it can indicate choice in multiple contexts:
* value[Quantity] // type choice
* component[SystolicBP] // slice choice
* CodeableConcept.Coding[1] // array choice

CM: That approach would also follow on to extensions (when referencing a locally defined one or an external one):
* extension[USCoreRaceExtension]
* extension[http://hl7.org/fhir/StructureDefinition/bodySite]

MK: Taking a closer look at Option E, isn't this more accurate? I removed the "Patient" from the target mapping since that's defined in the root.
```
Alias: ARGO1 = http://unknown.org/Argonaut-DQ-DSTU2   // this is optional

Profile:    USCorePatientProfileMappingOptionE
// Snipping out metadata irrelevant to this discussion
* extension[USCoreRaceExtension] MS 0..1
* extension[USCoreEthnicityExtension] MS 0..1
* extension[USCoreBirthSexExtension] MS 0..1
* identifier MS 1..*
* identifier.system MS 1..1
* identifier.value MS 1..1

Mapping:  USCorePatientToArgonaut
Source:   USCorePatientMappingOptionE
Target:   ARGO1  
* $root -> Patient
* extension[USCoreRaceExtension] -> extension[http://fhir.org/guides/argonaut/StructureDefinition/argo-race]
* extension[USCoreEthnicityExtension] -> extension[http://fhir.org/guides/argonaut/StructureDefinition/argo-ethnicity]
* extension[USCoreBirthSexExtension] -> extension[http://fhir.org/guides/argonaut/StructureDefinition/argo-birthsex]
* identifier -> identifier
* identifier.system -> identifier.system
* identifier.value -> identifier.value
```


