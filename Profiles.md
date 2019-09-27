## Requirements

* Access and set StructureDefinition properties
* Provide shortcut for slicing, extensions, constraining elements

## Approach

* Keyword to create new profile
* Escape for setting SD metadata properties
* Shorthand for common constraints see [Constraint Shorthand](constraint-shorthand)

## Examples

  ```
Profile:    VitalSignParent
Id:         vital-sign-parent
Parent:     Observation  // corresponds to SD baseDefinition and/or type
// metadata
^ title ="Parent for all vital sign profiles."
^ description = "Sets minimum expectations to record vital signs."
^ contact[0].name = "Mark Kramer"
^ contact[0].telecom[0].system = #phone
^ contact[0].telecom[0].value = "555-555-5555"
^ contact[0].telecom[1].system = #pager
^ contact[0].telecom[1].value = "555-666-7777"
// constraints:
* value[x] only Quantity
* category 1..1
* category = #vital-signs
* hasMember 0..0
// extension:
+ PreconditionCode 0..*  // Add extension with + sign

// Alternate (more explicit) syntax that might work better w/ nested elements:
* extension[PreconditionCode] 0..*
```

Sectional Sofa Approach:

```
Profile:    VitalSignParent
Id:         vital-sign-parent
Parent:     Observation  // corresponds to SD baseDefinition and/or type
Metadata:
* title ="Parent for all vital sign profiles."
* description = "Sets minimum expectations to record vital signs."
* contact[0].name = "Mark Kramer"
* contact[0].telecom[0].system = #phone
* contact[0].telecom[0].value = "555-555-5555"
* contact[0].telecom[1].system = #pager
* contact[0].telecom[1].value = "555-666-7777"
Constraints:
* value[x] only Quantity
* category 1..1
* category = #vital-signs
* hasMember 0..0
Extensions:
* PreconditionCode 0..*  // Add extension with + sign


```






Example 2: Simple inheritance
  ```
Profile:    BodyWeight
Parent:     VitalSignParent
^title = "Body Weight Vital Sign"
^description = "The mass or heaviness of the individual."
* code = LNC#29463-7 "Body weight"
* valueQuantity units from http://example.com/VS/kg-lb-stone-VS(required)
* method from BodyWeightMethodVS (extensible) 
* PreconditionCode from BodyWeightPreconditionVS (extensible)
* bodySite 0..0
* component 0..0
```




## Discussion

> Add comments and suggestions here
