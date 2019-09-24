## Requirements

## Approach

## Example

## Requirements

* Explore the possibility of maintaining Resources in FSH
* Possibly easier for Work Groups to manage their Resources

## Approach

Very similar to CIMPL, replacing some keywords:
Group -> Backbone
Value -> Datatype (makes it more clear what is being declared)

## Example

```
Model: MyClass
Parent: MyParent  // optional
Description: "A logical model class."
Property: foo 0..1
Property: bar 0..*

Element: foo
Description: "An element"
Datatype: string or CodeableConcept

Backbone: bar
Description: "A backbone element"
Element: baz 0..1
Element: qux 0..*

Element: baz
Description: "Element in the backbone"
Datatype: Patient or Provider

Element: qux
Description: "Another element in the backbone"
Datatype: Quantity

```

## Discussion

> Comments and critiques

## Comments

> Discussion here