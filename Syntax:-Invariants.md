## Requirements

* Add invariants at the profile and element level

#### Relevant fields from [ElementDefinition](http://hl7.org/fhir/R4/elementdefinition.html#ElementDefinition):
* **constraint (Element 0..*)**: Condition that must evaluate to true
  * **key (id 1..1)**: Target of of 'condition' reference above
  * **requirements (string 0..1)**: Why this constraint is necessary or appropriate
  * **severity (code 1..1)**: error | warning
  * **human (string 1..1)**: Human description of constraint
  * **expression (string 0..1)**: FHIRPath expression of constraint
  * **xpath (string 0..1)**: Xpath expression of constraint
  * **source (canonical(StructureDefinition) 0..1)**: Reference to original source of constraint

## Approach

* `obeys` constraint operator
* Declare the invariant using the `Invariant` keyword

## Example



```
* $this obeys USCoreNameInvariant
* name obeys USCoreNameInvariant

* name constrained by USCoreNameInvariant

```

```
Invariant:  USCoreNameInvariant
Id:         us-core-8
Definition: "Patient.name.given  or Patient.name.family or both SHALL be present"
Expression: "family.exists() or given.exists()"
XPath:      "f:given or f:family"
```

## Discussion

MK: Here we are bumping into the keyword versus escape syntax problem. Alternatively, this could be done as follows:

```
Invariant:  USCoreNameInvariant
Description: "Patient.name.given  or Patient.name.family or both SHALL be present"
^id = us-core-8
^expression = "family.exists() or given.exists()"
^xPath = "f:given or f:family"
```

...and maybe even the description/definition should be an escape rather than a keyword. Feedback, please!

CM: Is it worth introducing a new keyword `obeys` that is rarely used in the FHIR community?  Should we use something closer to the actual keyword used in the SD: "constraint"?