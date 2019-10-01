## Requirements

* Define separately from resource/logical model
* reusable

### FHIR Element Definition

From: http://hl7.org/fhir/R4/defining-extensions.html#ed

* Extension root element:
  * Cardinality
  * Short, Definition, Comments
  * IsModifier
  * MustSupport (is used on invocation of the extension)
  * Conditions & Constraints. These SHOULD never be on url/value[x]
  * Mappings. these SHALL never be on url/value[x]
* Extension.url:
  * Cardinality = 1...1 (fixed)
  * value = canonical URL (fixed)
  * Extension.value[x]:
  * Type
  * Cardinality for Simple extensions (not nested): 1..1. Use 0..0 if nested. Note that the actual extension cardinality is defined by the root element
  * Binding
  * MaxLength, DefaultValue, Pattern, Example, MinValue, MaxValue
* Extension.extension:
  * Cardinality for Complex extensions (nested): 0..*, though at least one nested extension must be present. Use 0..0 if a simple (non-nested extension)
  * .extension is automatically sliced by url
  * nested extensions can be defined in-line (as children elements of Extension.extension), or by reference (using .type.profile)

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