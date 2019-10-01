## Requirements

* Provide an "escape" syntax that allows access to any element in StructureDefinition
  * The core syntax of FSH should cover 80% of what IG developers want to do
  * Escape syntax provided for the last 20% of things that people might want to do
* Escape syntax keeps FSH simple and limits the number language constructs
* Escape syntax enables anti-SUSHI (SD importer) import SDs even when there is not special syntax in FSH things in the SD

## Approach

* The guideline users should follow is that things that can be expressed without escaping should be expressed in the core language
* When FSH developers see escaping being used quite often for the same need, FSH can be extended to cover that need in the core language

### Escape Character

* The carat (^) is proposed as the escape character. This represents "pop up" from the elements section of an SD to the SD itself.
* Syntax of setting values in the SD is the same as in regular FSH (= for fixed value, etc.)

## Discussion