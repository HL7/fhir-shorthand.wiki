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
^title ="Parent for all vital sign profiles."
^description = "Sets minimum expectations to record vital signs."
^contact[0].name = "Mark Kramer"
^contact[0].telecom[0].system = #phone
^contact[0].telecom[0].value = "555-555-5555"
^contact[0].telecom[1].system = #pager
^contact[0].telecom[1].value = "555-666-7777"
// constraints:
* value[x] only Quantity
* category 1..1
* category = #vital-signs
* hasMember 0..0
+ PreconditionCode 0..*  // No precondition **code** in observation
// Alternate (more explicit) syntax that might work better w/ nested elements:
* extension[PreconditionCode] 0..*
```


## Discussion

> Add comments and suggestions here
