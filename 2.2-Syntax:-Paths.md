## Requirements

* Ability to be explicit about what choice is referred to, such as value[x] or a particular slice (diastolic versus systolic observation component), or for a value like reference(Observation | Condition)

## Approach

Path grammar that allows you to refer to any part of a logical model, resource, or profile, regardless of nesting. This section outlines FSH path grammar, used to specify constraints and more.

### Dot Notation

Dot notation is used to denote nested properties. The path lists the properties in order, separated by a dot (.) For example, if `Patient` has a `contactPoint` property, and `contactPoint` has a `priority` property, then the path is `Patient.contactPoint.priority`.


### Value[x]
```
value[x].Quantity - ugh
valueQuantity - consistent with serialization format of FHIR
value[Quantity]
```
```
THIS ONE!
valueQuantity only imaginaryNumber or radians
valueQuantity[imaginaryNumber] = i
```
```
value[Quantity] only imaginaryNumber or radians
value[imaginaryNumber] = i
```
```
onsetAge 
onsetDate
onsetBoolean
```


(value as Quantity).comparator
value[Quantity].comparator

performer[Practitioner] 

performer only NGO or GO

performer[NGO] only USNGO


### References End Paths

A resource or profile that is represented as a _Reference_ can appear in a path only as its _final component_.

For example, if `Procedure` has a `subject`, and `subject` is a `Reference` to a `Patient` which has a `gender` property, then `Procedure.subject` is a valid path, but `Procedure.subject.gender` is not, because it crosses into the Patient reference.

### Bracket Notation for Value Choices

An element can offer a choice of data types. Bracket notation is used to refer to a particular value choice. 

Example:

```
Profile: TransferProcedure
Parent: Procedure
priority[CodeableConcept] = SCT#394849002 "High Priority" // not Value[concept]
```

### Slice path notation

See: [Slice Path Syntax](https://github.com/HL7/fhir-shorthand/wiki/Syntax:-Slicing#slice-path-syntax)


## Discussion
