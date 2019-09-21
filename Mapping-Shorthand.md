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
* extension(USCoreRaceExtension) -> Patient.extension
* extension(USCoreEthnicityExtension) -> Patient.extension
* extension(USCoreBirthSexExtension) -> Patient.extension
* identifier -> Patient.identifier
* identifier.sytem -> Patient.system
* identifier.value -> Patient.value
```



