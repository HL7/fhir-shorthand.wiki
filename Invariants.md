## Requirements

* Add invariants at the profile and element level

## Approach

* `constrained by` keyword
* define invariant using `Invariant` keyword

## Example

```
* name constrained by USCoreNameInvariant
```

```
Invariant:  USCoreNameInvariant
Id:         us-core-8
Definition: "Patient.name.given  or Patient.name.family or both SHALL be present"
Expression: "family.exists() or given.exists()"
XPath:      "f:given or f:family"
```