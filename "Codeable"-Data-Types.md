## Requirements

* Codeable types include code, Coding, CodeableConcept
* Need a way to set all properties of CodeableConcept
* Quantity is also a codeable type, and the coding applies implicitly to the units of measure

## Approach

### code

Primitive codes are denoted with # sign. The code system is implicit. The shorthand is:

`{code type} = #{code}`

Example:

  `verificationStatus = #confirmed`

### Coding

The shorthand for coding system, code, and display text is:

`{Coding type} = {system}#{code} "{Display Text}"`

Examples:

  `SCT#363346000 "Malignant neoplastic disease (disorder)"`

  `http://snomed.info/sct#363346000 "Malignant neoplastic disease (disorder)"`

  `ICD10CM#C004  "Malignant neoplasm of lower lip, inner aspect"`

`SYSTEM` is a URL or OID, or an alias for a canonical URI that represents a code system. Aliases must be declared in the file header using the Alias keyword.

To set the less-common properties of a coding:

  `myCoding.version = "2019 International"`

  `myCoding.userSelected = true`

### CodeableConcept

The shorthand:

`{CodeableConcept type} = SCT#363346000 "Malignant neoplastic disease (disorder)"`

which is interpreted as the first Coding in the CodeableConcept.Coding array:

`{CodeableConcept type}.coding[0] = SCT#363346000 "Malignant neoplastic disease (disorder)"`

To fix the text of a CodeableConcept:

`{CodeableConcept type}.text = "example string"`

To specify alternative Codings:

`{CodeableConcept type}.coding[1] = ICD10#C80.1 "Malignant (primary) neoplasm, unspecified"`

> **Note:** Arrays are zero-based.

## Quantity

Quantity can be bound to a value set or set to a fixed codes. The value set or CodeableConcept is interpreted as the units of the Quantity. It is counter-intuitive to bind a Quantity or set a Quantity to a coded value, but because this is common, the following special grammar with `units` operator is introduced:

`{Quantity type} units = 'lb_av'  // UCUM is implicit when single quotes are used`

`{Quantity type} units from {value set}`

`{Quantity type} units = UCUM#mm "millimeters"`  // UCUM is alias for http://unitsofmeasure.org


## Discussion

> Add your comments and suggestions here

