## Requirements


## Approach

The `includes` constraint is used to specify that an array element should contain a certain class or classes. FHIR refers to this as [**slicing**](https://www.hl7.org/fhir/profiling.html#slicing). In FHIR Shorthand, [slicing](#slicing) is accomplished by declaring that an array `includes` certain types of components.

The `includes` statement has several requirements:
* The classes included in the array must conform to the data type of the array. For example:
  * If the array is `Identifier 0..*`, the classes included in the array must inherit from `Identifier`.
  * If the array is a backbone element, the included classes must fit the pattern of the backbone element
* Cardinality of each inclusion must be specified, and must fit the cardinality of the array. For example, if the array `Property` has a finite maximum cardinality, you cannot include an `Element` with cardinality 0..*.
* The keyword `includes` is repeated for each item the array should contain.
* The `includes` constraint does not apply to `Element Value`.

Here is an example:

```
Property: Measurement 0..*  // the array property
...

Measurement
includes TumorLength 1..1
includes TumorWidth 0..1
includes TumorDepth 0..1
```

>**Note:** `TumorLength`, `TumorWidth`, and `TumorDepth` all must inherit from `Measurement`, because the members of the `Measurement` array must be `Measurements`.

>**Note:** When using `includes`, special mapping syntax is required. See [Slicing](#slicing).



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