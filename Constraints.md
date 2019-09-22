## Requirements

* Grammar for constraining arbitrary parts of the model (elements, slices, choices, etc.)
* Dependent on path grammar (see ....)

## Overview

All constraints have the following elements: 
1) Begin with an asterisk followed by a space (`* `)
2) Shorthand path, the subject of the constraint
3) Reserved word or phrase indicating the type of constraint (except cardinality and flags)
4) The value of the constraint

Here is a summary of supported constraint operators:

| Operator | Purpose | Value  |
|----------|---------|---------|
| `=` | Assign a fixed value | Any value compatible with the declared data type |
| `substitute` | Narrow a data type |  Any compatible data type |  // not sure if this is needed
|`from` | Bind a value set | Value set name |
| `includes` | Slice an array element | Any type-compatible element |
| `only` | Narrow choices for an element | List of allowed data types, separated by `or` |
| `obeys` | Specify an invariant | The name of an invariant |
| _none_  | Narrow cardinality | `{min}..{max}` | 
| _none_ | Assign flags  | ?!, MS, SU (_see below_) |

Cardinality and flags can be combined (see examples)

The following flags are available:

* ?!: This element is a modifying element - see Modifier Elements
* MS: This element is an element that must be supported - see MustSupport Elements
* SU: This element is an element that is part of the summary set - see Summary Searches

## Examples

`* isPrimaryTumor = true`

`* specimen only TumorSpecimen`

`* bodySite from BodyLocationVS`

`* bodySite 1..1`

`* bodySite MS SU`

`* bodySite 1..1 MS SU`

### Fixed Value Constraint

The `=` operator fixes an `Element`'s value to a specific concept, boolean, string, integer, decimal, or URL. The fixed value must be consistent with the defined data type, and is always a primitive.

| To do this... | Example |
|----------|---------|
| Fix a code to an `Element` | `* ObservationCode = LNC#82810-3` |
| Fix a value | `* IsPrimaryTumor = true` |
| Fix a string | `* MyString = "hello world"` |
| Fix the units associated with a `Quantity` data type choice within an Element | `* MyQuantity units = UCUM#cm` |
| Fix a value choice | `* value[Quantity].value = 1.2345` |
| Fix an array element | `* category[0] = #lab`<br>`* category[1] = #genomic-test` |

>**Notes:**
>
>1. Bracket notation must always be used when applying a constraint to a choice element (sliced, value[x], or choice of data types)
>1. FHIR Shorthand allows fixed concept values to be overridden in child classes. Although this seems to violate the notion that constraints should get progressively tighter in subclasses, it is necessary when narrowing the meaning of a class characterized by a concept code. For example, the class `Pneumonia`, with fixed code, `SCT#233604007`, may have a child, `Fungal Pneumonia`, with fixed code `SCT#233613009`, the latter overriding the former. FHIR Shorthand will assume, without checking, that the code describing the child class has more constrained semantics than the code it replaces.

### Value Set Binding Constraint

Binding is the process of associating an `Element` with a set of possible values.

Binding uses the keyword `from`. The object of a binding must be an `Element` whose `Value` is `concept`. The value set that is being bound can be a value set defined in a FHIR Shorthand Value Set file, or a canonical URL external to FHIR Shorthand.

FHIR Shorthand uses the [binding strengths defined in FHIR](https://www.hl7.org/fhir/valueset-binding-strength.html), namely:
<!-- note to reviewers - context = FHIR, reserved words are bolded not ticked -->

* **required** (strongest) indicates that the code must come from the specified value set.
* **extensible** indicates that the code must come from the specified set _if the value set contains a relevant code_; otherwise a code outside the value set may be chosen.
* **preferred** indicates that the code should ideally come from the specified value set, but codes outside the value set may also be chosen.
* **example** (weakest) indicates that the code may come from anywhere; the specified value set is for example purposes only.

The following rules apply to binding in FHIR Shorthand:

* If no binding strength is specified, the binding is assumed to be `required`.
* When further constraining an existing binding, the binding strength can stay the same or be made tighter (e.g., replacing a `preferred` binding with an `extensible` or `required` binding), but never loosened.
* Constraining may leave the binding strength the same and change the value set instead. However, certain changes permitted in FHIR Shorthand may violate [FHIR profiling principles](http://hl7.org/fhir/R4/profiling.html#binding-strength). In particular, FHIR will permit a `required` value set to be replaced by another `required` value set only if the codes in the new value set are a subset of the codes in the original value set. For `extensible` bindings, the new value set can contain codes not in the existing value set, but additional codes _should not_ have the same meaning as existing codes in the base value set.

The syntax for binding is different depending on whether the binding is in an `Element` or another class (`Abstract`, `Entry`, or `Group`).

### Includes Constraint

(See [slicing](slicing))

### Only Constraint

`Element Value` can have multiple data types. Use the `only` constraint in an `Element` to narrow the choice of data types. The `only` constraint can be applied to a `Value` that has multiple choices. The grammar of `only` constraints varies depending on whether the constraint appears in an `Element`, or another class type.
<!-- Carmela - figure out what happened to the <datatype> info -->
| In the class... | Use the grammar... |
|----------|---------|
| `Element` | <code>Value only <i>datatype</i></code>  |
| `Element` | <code>Value only <i>datatype1</i> or <i>datatype2</i> or <i>datatype3</i></code> etc.  |
| `Entry` or `Group` | <code><i>Property</i> only <i>datatype</i></code> |

>**Note**: The <code><i>Property</i> only <i>datatype</i></code> syntax is allowed only for a single data type; to constrain to multiple choices, use the `substitute` constraint (see Example 2, below)

**Example 1:** Multiple data types narrowed to a single data type

```
Element: Priority
Value: integer or concept

Element: IntegerPriority
Parent: Priority
Value only integer

// Both of the following are legal and have the same effect:

Group:  Alarm-One
Property: Priority
Priority only integer

Group:  Alarm-Two
Property: Priority
Priority substitute IntegerPriority
```

**Example 2:** Multiple data types narrowed to a smaller number of choices
<!-- Carmela fix the last comment -->
```
Element:  Answer
Description:  "A potential answer with many different allowed data types."
Value:  integer or date or time or string or concept // example of many choices

Element: TemporalAnswer
Parent:  Answer
Description: "An answer that's either a date or time"
Value only date or time   // valid example

Group: QuestionAndAnswer
Property: Question // definition not included in example
Property: Answer

Group: QuestionWithTemporalAnswer
Parent: QuestionAndAnswer
Description: "A question whose answer is a date or a time"
Answer substitute TemporalAnswer  
// Do not use one of these patterns: "Answer only date or time" or "Answer only TemporalAnswer"
```