## Requirements
* Allow for both a display and definition

## Approach
* Borrow a subset of the syntax described in http://hl7.org/fhir/ValueSet/filter-operator for intensional value sets

## Examples

Extensional Value Set:
```
ValueSet:    BodyWeightPreconditionVS
Title:       "Body weight preconditions."
Definition:  "Circumstances for body weight measurement."
SCT#971000205103 "Wearing street clothes with shoes"    
SCT#961000205106 "Wearing street clothes, no shoes" "Patient is normally dressed but removes shoes"
SCT#951000205108 "Wearing underwear or less" "Use this code if patient is in a johnny"
```

Intensional Value set:
```
ValueSet:       PrimaryCancerDisorderVS
Description:    "Types of primary malignant neoplastic disease." 
SCT#363346000  "Malignant neoplastic disease (disorder)"
* include descendent-of SCT#363346000 "Malignant neoplastic disease (disorder)" 
* exclude descendent-of SCT#128462008 "Secondary malignant neoplastic disease"
```

## Discussion

