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

## Examples

```
Element: identifier
Description: "External Ids for this condition"
Definition: "Business identifiers assigned to this condition by the performer or other systems which remain constant as the resource is updated and propagates from server to server."
Datatype: Identifier
Requirements: "Allows identification of the condition as it is known by various participating systems and in a way that remains consistent across servers."
Comments: "This is a business identifier, not a resource identifier (see discussion). It is best practice for the identifier to only appear on a single resource instance, however business practices may occasionally dictate that multiple resource instances with the same identifier can exist - possibly even with different resource types. For example, multiple Patient and a Person resource instance might share the same social insurance number."

Element: clinicalStatus
Description: "active | recurrence | relapse | inactive | remission | resolved"
Definition: "The clinical status of the condition (which is a travesty of a definition)"
Datatype: CodeableConcept
Comments: "The data type is CodeableConcept because clinicalStatus has some clinical judgment involved, such that there might need to be more specificity than the required FHIR value set allows. For example, a SNOMED coding might allow for additional specificity."

Element: onset
Description: "Estimated or actual date, date-time, or age"
Definition: "Estimated or actual date or date-time the condition began, in the opinion of the clinician."
Datatype: dateTime or Age or Period or Range or String
Comments: "Age is generally used when the patient reports an age at which the Condition began to occur."

// Code[onsetDateTime]: SCT#298059007 "Date of onset (observable entity)"
// Code[onsetAge]: SCT#445518008 "Age of onset of clinical finding (observable entity)"  <-- no code representing age or date of onset



## Discussion