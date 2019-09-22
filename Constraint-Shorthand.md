Constraints are a way to shape a general model for a particular purpose. `Property`, `Value` can be constrained. Constraint targets can be be top-level or deeply nested (the latter referred to using [FHIR Shorthand paths](#FHIR Shorthand-paths)), inherited or locally-defined.

Unlike keyword declarations, constraint statements do not begin with a keyword. Most constraint statements have three parts:

* The subject of the constraint
* A reserved word or phrase indicating the type of constraint
* The constraint value being applied

Here are several examples of this pattern:

| Example | Subject | Reserved word | Value applied |
|----------|---------|---------|---------|
|`IsPrimaryTumor = true`| `IsPrimaryTumor` | `=` | `true` |
|`Specimen substitute TumorSpecimen` | `Specimen` | `substitute` | `TumorSpecimen` |
| `BodyLocation from BodyLocationVS` | `BodyLocation` | `from` | `BodyLocationVS` |
| `LanguageUsed 0..1` | `LanguageUsed` | _none_ | `0..1`

Here is a summary of supported constraints:

| To do this.. | Use this Keyword or Pattern | Applies to |
|----------|---------|---------|
| [Narrow cardinality](#cardinality-constraint) | `{min}..{max}` | `Property` |
| [Assign a fixed value](#fixed-value-constraint) | `=`| `Property` or <code>Value[<i>choice</i>]</code> |
| [Append a fixed value to an array](#append-constraint) | `+=` | Array `Property` |
| [Narrow a data type](#substitute-constraint) | `substitute` | `Property` or <code>Value[<i>choice</i>]</code> |
| [Bind a value set](#value-set-binding-constraint) | `from` | `Property` or <code>Value[<i>choice</i>]</code> |
| [Slice an array](#includes-constraint) | `includes` | Array `Property` |
| [Narrow choices for a value](#only-constraint) | `only` | `Value` |

### Cardinality Constraint

Cardinality defines the number of repeats that can exist for a `Property`. Cardinality is specified using FHIR syntax, {min}..{max}, where the first integer indicates the minimum repeats (0 implying optional), and the second digit expresses the upper bound on the number of repeats. To express no upper bound, an asterisk _*_ is used. When constraining cardinality, you can only narrow the previously declared cardinality. The cardinality constraint only applies to `Property`.

| Declaration | Constraint | Subsequent Constraint |
|----------|----------|----------|
| `Property: LanguageUsed 0..*` | `LanguageUsed  0..1` | `LanguageUsed  0..0` |
| `Property: GovernmentIssuedID  0..*` | `GovernmentIssuedID 1..*` | `GovernmentIssuedID 1..1` |
| `Property: Status 1..1`| <del>`Status 0..1`</del> | _invalid_|

>**Note:** By constraining a `Property` to 0..0, you effectively remove the `Property`. Use 0..0 with caution, because if an instance _does_ include that `Property`, the instance will fail validation and may be rejected.

### Fixed Value Constraint

The `=` operator fixes an `Element`'s value to a specific concept, boolean, string, integer, decimal, or URL. The fixed value must be consistent with the defined data type, and is always a primitive.

| To do this... | Example |
|----------|---------|
| Fix a code to an `Element` | `ObservationCode = LNC#82810-3` |
| Fix a boolean value to an `Element` | `IsPrimaryTumor = true` |
| Fix a string to an `Element`'s `Value` | `Value: string = "hello world"` |
| Fix a code to an `Element`'s `Value` where `concept` is one of the available data types | `Value[concept] = SCT#233613009 "Pneumonia"` |
| Fix the units associated with a `Quantity` data type choice within an Element | `Value[Quantity].Units = UCUM#cm` |
| Fix the units associated with a `Quantity` data type choice within an Entry or Group | `MyPropertyName[Quantity].Units = UCUM#cm` |

>**Notes:**
>
>1. [Bracket notation](#bracket-notation-for-value-choices) must always be used when applying a constraint to a `Value`, if that `Value` has a choice of data types. This makes it clear which of the choices is being constrained.
>1. FHIR Shorthand allows fixed concept values to be overridden in child classes. Although this seems to violate the notion that constraints should get progressively tighter in subclasses, it is necessary when narrowing the meaning of a class characterized by a concept code. For example, the class `Pneumonia`, with fixed code, `SCT#233604007`, may have a child, `Fungal Pneumonia`, with fixed code `SCT#233613009`, the latter overriding the former. FHIR Shorthand will assume, without checking, that the code describing the child class has more constrained semantics than the code it replaces.
>1. If you only need to fix a code in one particular mapping (one version of FHIR, for example), do so using the [`fix`](#fix) keyword in the Map file and not as a constraint in the Class file.

### Append Constraint

-- PROBABLY NEED TO REVISIT THIS

The append `+=` operator is similar to the fixed value (`=`) operator, but it applies to a repeating `Property` (upper cardinality >1). The `Property` must be an `Element` whose data type is `concept`. The operator appends a fixed `concept` to the array `Property`.  You can use the `+=` operation repeatedly on the same `Property`, only limited by the upper cardinality.

Example: Insert two values into an array of categories:

```
Property:  Category 0..*
...

Category += LNC#54511-1 "Behavior"
Category += OBSCAT#social-history "Social History"
```

>**Note:** Appending other data types is not supported.

### Substitute Constraint

The `substitute` keyword constrains the data type of an `Element`. The new data type that is substituted for the original _must_ be a subclass of the original data type.

| Example | Interpretation |
|----------|---------|
| `Specimen substitute TumorSpecimen` | Constrain `Specimen` to be a `TumorSpecimen` |
| `Value[Quantity] substitute SimpleQuantity`| Constrain a `Value`'s `Quantity` data type to `SimpleQuantity` |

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
<!-- note to reviewers - context = FHIR Shorthand, reserved words are ticked not bolded  -->
* If no binding strength is specified, the binding is assumed to be `required`.
* When further constraining an existing binding, the binding strength can stay the same or be made tighter (e.g., replacing a `preferred` binding with an `extensible` or `required` binding), but never loosened.
* Constraining may leave the binding strength the same and change the value set instead. However, certain changes permitted in FHIR Shorthand may violate [FHIR profiling principles](http://hl7.org/fhir/R4/profiling.html#binding-strength). In particular, FHIR will permit a `required` value set to be replaced by another `required` value set only if the codes in the new value set are a subset of the codes in the original value set. For `extensible` bindings, the new value set can contain codes not in the existing value set, but additional codes _should not_ have the same meaning as existing codes in the base value set.

The syntax for binding is different depending on whether the binding is in an `Element` or another class (`Abstract`, `Entry`, or `Group`).

#### Value Set Binding - Element

The following syntax is allowable when binding an `Element` to a value set:

<pre>
Value from <i>valueset</i>

Value from <i>valueset</i> (<i>binding strength</i>)

Value[<i>data type</i>] from <i>valueset</i> (<i>binding strength</i>)
</pre>

For example:

```
Value from TerminationReasonVS

Value from http://hl7.org/fhir/ValueSet/condition-clinical (preferred)

Value[AgeGroup] from AgeGroupVS (extensible)
```

>**Note:** You _must_ specify which data type the binding applies to if the `Value` has multiple choices (the third pattern, above).

#### Value Set Binding - Entry, Abstract, or Group

The following syntax is allowable when binding a value set to Entry, Abstract, or Group:

<pre>
<i>Path</i> from <i>valueset</i>

<i>Path</i> from <i>valueset</i> (<i>binding strength</i>)
</pre>

where the _Path_ must end at an `Element` whose `Value` includes a `concept` data type.
For example:

```
ClinicalStatus from http://hl7.org/fhir/ValueSet/condition-clinical

ReasonCode from ReasonCodeVS (extensible)

BodyLocation.Code from BloodPressureBodyLocationVS (extensible)
```

### Includes Constraint

The `includes` constraint is used to specify that a repeating `Property` (array) should contain a certain class or classes. FHIR refers to this as [**slicing**](https://www.hl7.org/fhir/profiling.html#slicing). In FHIR Shorthand, [slicing](#slicing) is accomplished by declaring that an array `includes` certain types of components.

The `includes` statement has several requirements:
<!--  Carmela - something not quite right in 2nd bullet -->
* The classes included in the array must conform to the data type of the array. For example, if the array is `Identifier 0..*`, the classes included in the array must inherit from `Identifier`.
* Cardinality of each inclusion must be specified, and must fit the cardinality of the array. For example, if the array `Property` has a finite maximum cardinality, you cannot include an `Element` with cardinality 0..*.
* The keyword `includes` is repeated for each item the array should contain.
* The `includes` constraint does not apply to `Element Value`.

Here is an example:

```
Property: Measurement 0..*  // the array property
...

Measurement
includes TumorLength 1..1
includes TumorWidth 0..1
includes TumorDepth 0..1
```

>**Note:** `TumorLength`, `TumorWidth`, and `TumorDepth` all must inherit from `Measurement`, because the members of the `Measurement` array must be `Measurements`.

>**Note:** When using `includes`, special mapping syntax is required. See [Slicing](#slicing).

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