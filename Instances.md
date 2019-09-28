## Requirements

* Be able to create instances for examples
* Examples should inherit structures and values from their StructureDefinition (i.e. fixed codes, extensions)
* Search parameters and operation definitions are instances, too... Consider if these should be handled the same way ("Instance" keyword), or have separate "Example" "SearchParameter" and "OperationDefinition" keywords)

## Approach

* Instance specifications are introduced using the `Instance` and `InstanceOf` keywords. 
* The value of the "InstanceOf" can be a _name_ of a profile defined in FSH, or a canonical URL if defined externally.


Example 1:
  ```
Instance:   EveAnyperson
InstanceOf: http://hl7.org/fhir/us/mcode/StructureDefinition/obf-Patient
Title:      "Eve Anyperson"
* name[0].family = "Anyperson"
* name[0].given[0] = "Eve"
* name[0].given[1] = "Steve"
* birthDate = 1960-04-25
* us-core-race.ombCategory.valueCoding = RACE#2106-3 "White"
* us-core-ethnicity.ombCategory.valueCoding = RACE#21865 "Non Hispanic or Latino"
```

Array index zero [0] is optional:

```
Instance:   EveAnyperson
InstanceOf: http://hl7.org/fhir/us/mcode/StructureDefinition/obf-Patient
Title:      "Eve Anyperson"
* name.given = "Eve"
* name.given[1] = "Steve"
* name.family = "Anyperson"
* birthDate = 1960-04-25
* us-core-race.ombCategory.valueCoding = RACE#2106-3 "White"
* us-core-ethnicity.ombCategory.valueCoding = RACE#21865 "Non Hispanic or Latino"
```

```
Instance:   EveAnyperson
InstanceOf: http://hl7.org/fhir/us/mcode/StructureDefinition/obf-Patient
Title:      "Eve Anyperson"
* name.given = "Eve", "Adam", "Steve"
* name.family = "Anyperson"
* birthDate = 1960-04-25
* us-core-race.ombCategory.valueCoding = RACE#2106-3 "White"
* us-core-ethnicity.ombCategory.valueCoding = RACE#21865 "Non Hispanic or Latino"
```


Example 2: Showing assignment operator within a named slice
  ```
Instance:   DrDavidAnydoc
InstanceOf: http://hl7.org/fhir/us/core/StructureDefinition/us-core-practitioner
Title:      "Dr. David Anydoc"
* name[0].family = Anydoc
* name[0].given[0] = David
* name[0].suffix[0] = MD
* identifier[npislice].value = 8274017284
```

Example 3: Showing reference to another instance (EveAnyperson)

  ```
Instance:   PrimaryCancerDiagnosis
InstanceOf: http://hl7.org/fhir/us/mcode/StructureDefinition/onco-core-PrimaryCancerCondition
Title:      "Primary Cancer Diagnosis"
* subject = EveAnyperson
* clinicalStatus = #active
* verificationStatus = #confirmed
* category = CCAT#problem-list-item
* asserter = DrDavidAnydoc
* condition-assertedDate.valueDateTime = 2019-09-13T12:30:00.0Z
* onco-core-HistologyMorphologyBehavior-extension.valueCodeableConcept = SCT#35917007 "Adenocarcinoma, no subtype"
* code = SCT#93864006 "Primary malignant neoplasm of lower lobe of left lung"
```

## Discussion

> Add comments and suggestions here