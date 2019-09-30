## Requirements

* Explore the possibility of maintaining Resources in FSH
* Possibly easier for Work Groups to manage their Resources
* Ability to localize (internationalize) definitions into non-English languages

## Approach

* Keywords:
  * `Resource` to introduce the resource
  * `Parent` to declare inheritance
  * `Metadata` to declare metadata appearing the StructureDefinition
  * `Property` to declare an element or backbone element
    * Cardinality and flags are declared on the same line (0..1 ?! SU)
  * Elements and BackboneElements are declared separately:
    * `Element` declares a simple element
    * `Type` to declare the data type of the element
    * `Backbone` to declare a "group" element
* References are implicit


## Example

```
Resource: Condition
Parent: DomainResource
Description: "Detailed information about conditions, problems or diagnoses."
* obeys con-3, con-4, con-5
Property: identifier 0..* SU 
Property: clinicalStatus 0..1 ?! SU
* clinicalStatus from http://hl7.org/fhir/ValueSet/condition-clinical (required)
Property: verificationStatus 0..1 ?! SU
* verificationStatus from http://hl7.org/fhir/ValueSet/condition-ver-status (required)
// skip some 
Property: onset 0..1 SU
// skip some 
Property: stage
* stage obeys con-1
* stage from http://hl7.org/fhir/ValueSet/condition-stage (example)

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

Backbone: stage
Description: "Stage/grade, usually assessed formally"
Property: summary 0..1
Property: assessment 0..*
Property: type 0..1   // common name like "type" brings up a scoping issue

Element: summary
Description: "Simple summary (disease specific)"
Definition: "A simple summary of the stage such as "Stage 3". The determination of the stage is disease-specific."
Datatype: CodeableConcept


// --------- Invariants ---------------
Invariant: con-1
Type: Rule
Description: "Stage SHALL have summary or assessment"
Expression: "summary.exists() or assessment.exists()"

Invariant: con-3
Type: Guideline  // Guideline or Rule
Description: "Condition.clinicalStatus SHALL be present if verificationStatus is not entered-in-error and category is problem-list-item"
Comments: "This is (only) a best practice guideline because: Most systems will expect a clinicalStatus to be valued for problem-list-items that are managed over time, but might not need a clinicalStatus for point in time encounter-diagnosis."
Expression: "clinicalStatus.exists() or verificationStatus='entered-in-error' or category.select($this='problem-list-item').empty()"

Invariant: con-4
Type: Rule
Description: "If condition is abated, then clinicalStatus must be either inactive, resolved, or remission"
Expression: "abatement.empty() or clinicalStatus.coding.where(system='http://terminology.hl7.org/CodeSystem/condition-clinical' and (code='resolved' or code='remission' or code='inactive')).exists()"

Invariant: con-5
Type: Rule
Description: "Condition.clinicalStatus SHALL NOT be present if verification Status is entered-in-error"
Expression: "verificationStatus.coding.where(system='http://terminology.hl7.org/CodeSystem/condition-ver-status' and code='entered-in-error').empty() or clinicalStatus.empty()"

```

## Discussion

> Comments and critiques