## Requirements

FSH needs to serve two different audiences in regard to slicing:
1. Advanced profile authors: may need full control over all aspects of slicing
2. Novice profile authors: desire a user-friendly (semi-automatic) slicing solution

FHIR allows authors to:
1. Define new slice groups and slices (likely our primary use case)
2. Add new discriminators to inherited slice groups
3. Add new slices to inherited slice groups
4. Constrain slices in inherited slice groups
5. Reslice (i.e., slices in slices)

### [FHIR R4 Slicing Documentation](http://hl7.org/fhir/R4/profiling.html#slicing)

#### Relevant properties from [ElementDefinition](http://hl7.org/fhir/R4/elementdefinition.html#ElementDefinition):

Starting a new slice group:
* **slicing (Element 0..1)**: This element is sliced - slices follow. + Rule: If there are no discriminators, there must be a definition
  * **discriminator (Element 0..*)**: Element values that are used to distinguish the slices
    * **type (code 1..1)**: value | exists | pattern | type | profile
    * **path (string 1..1)**: Path to element value
  * **description (string 0..1)**: Text description for how slicing works (or not)
  * **ordered (boolean 0..1)**: If elements must be in same order as slices
  * **rules (code 1..1)**: closed | open | openAtEnd

Adding/constraining a slice in a group:
* **sliceName (string 0..1)**: Name for this particular element (in a set of slices)
* **sliceIsConstraining (boolean 0..1)**: If this slice definition constrains an inherited slice definition (or not)

## Approach

### Syntax for Advanced Authors (full control)

#### Starting a new slice group

Advanced Syntax #1:
```
* component is sliced by ${type} at ${path} and ${path} and by...
* component slices are ${ordered} and ${rules} // optional
* component slicing description: '${description}'
```
Advanced Syntax #1 Example:
```
* component is sliced by value at code.coding.code and code.coding.system
* component slices are ordered and open
* component slicing description: 'Roll a d10 polyhedral die and assign slices accordingly' 
```

Advanced Syntax #2 (using escaping) Example:
```
* component ^discriminator[0].type = #value
* component ^discriminator[0].path = 'code.coding.code'
* component ^discriminator[1].type = #value
* component ^discriminator[1].path = 'code.coding.system'
* component ^ordered = true
* component ^rules = #open
* component ^description = 'Roll a d10 polyhedral die and assign slices accordingly'
```

QUESTION: Should we technically require `component[0]` or do we assume slice group starts at 0 unless otherwise indicated?

// TO BE CONTINUED

* component.slice[SystolicBP] 1..1
* component.slice[DiastolicBP] 1..1
// If we can intuit the discriminator from the slices since they both are
// fixed to unique codes? Then you need only the slice statements...
* component includes SystolicBP 1..1
* component includes DiastolicBP 1..1

Slice:      SystolicBP
Slices:     Observation.component
Definition: "The blood pressure during left ventricle contraction." 
* code = LNC#8480-6 "Systolic blood pressure"
* value[x] only Quantity
* valueQuantity units = UCUM#mm[Hg] "mmHg"


The `includes` constraint is used to specify that an array element should contain a certain class or classes. FHIR refers to this as [**slicing**](https://www.hl7.org/fhir/profiling.html#slicing). In FHIR Shorthand, [slicing](#slicing) is accomplished by declaring that an array `includes` certain types of components.

The `includes` statement has several requirements:
* The classes included in the array must conform to the data type of the array. For example:
  * If the array is `Identifier 0..*`, the classes included in the array must inherit from `Identifier`.
  * If the array is a backbone element, the included classes must fit the pattern of the backbone element
* Cardinality of each inclusion must be specified, and must fit the cardinality of the array. For example, if the array `Property` has a finite maximum cardinality, you cannot include an `Element` with cardinality 0..*.
* The keyword `includes` is repeated for each item the array should contain.
* The `includes` constraint does not apply to `Element Value`.

Here is an example, using TumorSize observation

```
* component.value[x] only Quantity
* component.slice[0] =  TumorLength 1..1
* component.slice[1] =  TumorWidth 0..1
* component.slice[2] =  TumorDepth 0..1
```
requires the following slice definitions:

```
Slice:  TumorLength
Slices: TumorSize.component
* code = LNC# " " // CodeableConcept
* 




Example:
```
Profile:    BloodPressure
Parent:     VitalSign
Definition: "Records blood pressure measurements."
* code = LNC#85354-9 "Blood pressure panel with all children optional"
* value 0..0
* method from BloodPressureMethodVS (extensible)
* bodySite from http://example.com/VS/bp-body-location (extensible)
* PreconditionCode from CardiopulmonaryPreconditionVS (extensible)

* component discriminates by value at code.coding.code and code.coding.system
* component.slice[SystolicBP] 1..1
* component.slice[DiastolicBP] 1..1
// If we can intuit the discriminator from the slices since they both are
// fixed to unique codes? Then you need only the slice statements...
* component includes SystolicBP 1..1
* component includes DiastolicBP 1..1

Slice:      SystolicBP
Slices:     Observation.component
Definition: "The blood pressure during left ventricle contraction." 
* code = LNC#8480-6 "Systolic blood pressure"
* value[x] only Quantity
* valueQuantity units = UCUM#mm[Hg] "mmHg"
```

## Comments

> Comments and discussion here 