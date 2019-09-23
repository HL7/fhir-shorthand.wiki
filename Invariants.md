## Requirements

* Add invariants at the profile and element level

## Approach

* `obeys` constraint operator
* Declare the invariant using the `Invariant` keyword

## Example

```
* name obeys USCoreNameInvariant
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