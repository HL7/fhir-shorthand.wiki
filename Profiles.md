## Requirements

* Access and set StructureDefinition properties
* Provide shortcut for slicing, extensions, constraining elements

## Approach

* Involves the keywords:
  * `Profile` to create new profile
  * `Parent` to inherit the basic structure and constraints
  * `Mixin` to get additional constraints and extensions from additional classes
  * `Metadata` to specify metadata properties of the StructureDefinition (listed [here](http://www.hl7.org/fhir/structuredefinition.html#metadata))
  * `Rules` for constraints and extensions
* Escape for setting SD metadata properties
* Shorthand for common constraints, see [Constraint Shorthand](constraint-shorthand)

## Examples

```
Profile:    VitalSignParent
Parent:     Observation  // corresponds to SD baseDefinition and/or type
Metadata:  // Keyword
* title ="Parent for all vital sign profiles."
* id = "vital-sign-parent"
* description = "Sets minimum expectations to record vital signs."
* contact[0].name = "Mark Kramer"
* contact[0].telecom[0].system = #phone
* contact[0].telecom[0].value = "555-555-5555"
* contact[0].telecom[1].system = #pager
* contact[0].telecom[1].value = "555-666-7777"
Rules:
* value[x] only Quantity
* category 1..1
* device MS
* category = #vital-signs
* hasMember 0..0
* referenceRange.extension[http://us/core/race] 0..1  
// or * referenceRange.extension contains http://hl7.org/fhir/us/core/race 0..1
// "slicing" style
* extension contains preconditionCode 0..*
* extension[preconditionCode] from preconditionVS (required)
* extension[preconditionCode] MS
* extension[preconditionCode].value[CodeableConcept] MS


Extension:  PreconditionCode
Metadata:
* description = "A code representing a precondition."
* title = "Precondition Code"
* id = "precondition-code"
Rules:
* value[x] only CodeableConcept

```

Example 2: Simple inheritance
  ```
Profile:    BodyWeight
Parent:     VitalSignParent
Metadata:
* title = "Body Weight Vital Sign"
* description = "The mass or heaviness of the individual."
Rules:
* code = LNC#29463-7 "Body weight"
* valueQuantity units from http://example.com/VS/kg-lb-stone-VS(required)
* method from BodyWeightMethodVS (extensible) 
* PreconditionCode from BodyWeightPreconditionVS (extensible)
* bodySite 0..0
* component 0..0
```

## Discussion

> Add comments and suggestions here

### Saved from design discussions

```
Profile:    VitalSignParent
Id:         vital-sign-parent
Parent:     Observation  // corresponds to SD baseDefinition and/or type
// Escape syntax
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
