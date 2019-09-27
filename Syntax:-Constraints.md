## Requirements

* Grammar for constraining arbitrary parts of the model (elements, slices, choices, etc.)
* Dependent on path grammar (see ....)

## Approach

All constraints have the following elements: 
1) Begin with an asterisk followed by a space (`* `)
2) Shorthand path, the subject of the constraint
3) Reserved word or phrase indicating the type of constraint (except cardinality and flags)
4) The value of the constraint

Here is a summary of supported constraint operators:

| Operator | Purpose | Value  |
|----------|---------|---------|
| `=` | Assign a fixed value | Any value compatible with the declared data type |
|`from` | Bind a value set | Value set name |
| `includes` | Slice an array element | Any type-compatible element |
| `only` | Narrow choices for an element | List of allowed data types, separated by `or` |
| `obeys` | Specify an invariant | The name of an invariant |
| _none_  | Narrow cardinality | `{min}..{max}` | 
| _none_ | Assign flags  | ?!, MS, SU (_see below_) |
| -> | Define a mapping | any |

Cardinality and flags can be combined (see examples)

The following flags are available:

* ?!: This element is a modifying element - see Modifier Elements
* MS: This element is an element that must be supported - see MustSupport Elements
* SU: This element is an element that is part of the summary set - see Summary Searches

## Examples

`* extension[isPrimaryTumor] = true`

`* specimen only TumorSpecimen`

`* bodySite from BodyLocationVS`

`* bodySite 1..1`

`* bodySite MS SU`

`* bodySite 1..1 MS SU`

### Fixed Value Constraint

[FHIR R4 Fixed[x] Documentation](http://hl7.org/fhir/R4/elementdefinition-definitions.html#ElementDefinition.fixed_x_)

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

### Value Set Binding `from` Constraint

[FHIR R4 Binding Documentation](http://hl7.org/fhir/R4/profiling.html#binding)

Relevant properties from [ElementDefinition](http://hl7.org/fhir/R4/elementdefinition.html#ElementDefinition):
* **binding (Element 0..1)**: ValueSet details if this is coded
  * **strength (code 1..1)**: required | extensible | preferred | example
  * **description (string 0..1)**: Human explanation of the value set
  * **valueSet (canonical(ValueSet) 0..1)**: Source of value set

Binding is the process of associating an `Element` with a set of possible values.

Binding uses the keyword `from`. The object of a binding must be an `Element` whose `Value` is `concept`. The value set that is being bound can be a value set defined in a FHIR Shorthand Value Set file, or a canonical URL external to FHIR Shorthand.

[FHIR R4 Binding Strength Documentation](http://hl7.org/fhir/R4/terminologies.html#strength)

FHIR Shorthand uses the binding strengths defined in FHIR, namely:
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

_QUESTION: Should we directly support the popular [maxValueSet](http://hl7.org/fhir/R4/extension-elementdefinition-maxvalueset.html) and/or [minValueSet](http://hl7.org/fhir/R4/extension-elementdefinition-minvalueset.html) extensions?

### The Slicing `includes` Constraint

The `includes` constraint 
(See [slicing](slicing))

### Data Type Restriction `only` Constraint

An element can have multiple data type choices. The `only` constraint is used to narrow the choice of data types. The general pattern of an `only` constraint is:

`{choice element} only {data type 1} or {data type 2} or ...`

The data types must be consistent with the specified data types of the choice element. The restriction list may be a subset of the declared types, or a profile that inherits from one of the declared types.

Examples:
```
Profile: LaboratoryObservation
Parent:  Observation
* performer only Practitioner
```

```
Extension: cqf-initiatingNonPractitionerPerson
Parent:    http://hl7.org/fhir/StructureDefinition/cqf-initiatingPerson
* valueReference only Person or Patient or RelatedPerson
```

# Comments

* CM: Some of these already have dedicated syntax pages while others do not. I think we should consider breaking them all out into their own pages to make them easier to find and follow.
* CM: Should flags more closely follow the flags defined [here](http://hl7.org/fhir/R4/formats.html#table)? For example, should we use `S` to indicate _Must Support_ since that is how it shows up in the published tables?
* CM: Should we introduce a syntax for declaring pattern values (which are similar to but different from fixed values)?
* CM: The note says bracket notation *must* be used, but this is a construct that has not been fully agreed on in all cases (for example, in slicing).
* CM: The note says that FSH supports fixing a code to a different code in a child profile, but does FHIR support this?  I'm not so sure.  We could do it in CIMPL because we flattened the whole type hierarchy *before* representing it in FHIR.  But if profile B is really based on profile A in FHIR, I'm not sure we can re-fix a code that was fixed in profile A.