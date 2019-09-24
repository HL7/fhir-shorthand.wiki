## Requirements

* Explore the possibility of maintaining Resources in FSH
* Possibly easier for Work Groups to manage their Resources

## Approach

## Example

```
Model: MyClass
Parent: MyParent
Description: "A logical model class."
Element: foo 0..1
Backbone: Bar 0..*

Element: foo
Description: "An element"
Value: string or CodeableConcept

Backbone: Bar
Description: "A backbone element"
Property: Baz 0..1
Property: qux,

```

## Discussion

> Comments and critiques