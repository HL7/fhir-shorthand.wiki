## Requirements

* Explore the possibility of maintaining Resources in FSH
* Possibly easier for Work Groups to manage their Resources

## Approach

Very similar to CIMPL, replacing some keywords:
Group -> Backbone
Value -> Datatype (makes it more clear what is being declared)

## Example

```
Resource: Condition
Parent: DomainResource
Description: "Detailed information about conditions, problems or diagnoses."
Property: identifier 0..* SU 
Property: clinicalStatus 0..1 ?! SU
Property: verificationStatus 0..1 ?! SU
* clinicalStatus obeys con-5

Element: identifier
Description: "External Ids for this condition"
Datatype: Identifier

etc...
```

## Discussion

> Comments and critiques