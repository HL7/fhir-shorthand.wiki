## Requirements

* Define separately from resource/logical model
* reusable

### FHIR Element Definition

Divide into two camps, those that SUSHI will determine for the user, and the set that the user must/can explicitly specify.

SUSHI will determine:
* path
* representation
* sliceName, slicing

User must or can define:
* parent (base) (how to fill in min/max cardinality?)
* label (Name for element to display with or prompt for element)
* short (Concise definition for space-constrained presentation)
* code (meaning codes in terminologies)
* definition (Full formal definition as narrative text)
* comment (Comments about the use of this element)
* requirements (Why this element has been created)
* alias (other names)
* contentReference (Uri Reference to definition of content for the element)

When applied as a property:
* cardinality
* default value (?)
* min value 
* max value


## Approach


## Discussion