## Requirements

FSH needs to serve two different audiences in regard to slicing:
* Novice and typical profile authors
* Advanced profile authors who need full control over all aspects of slicing

FHIR allows authors to:
1. Define new slice groups and slices (our primary use case)
2. Constrain slices in inherited slice groups (secondary use case -- see paths and constraints)
3. Add new discriminators to inherited slice groups
4. Add new slices to inherited slice groups
5. Reslice (i.e., slices in slices)
### [FHIR R4 Slicing Documentation](http://hl7.org/fhir/R4/profiling.html#slicing)

#### Relevant properties from [ElementDefinition](http://hl7.org/fhir/R4/elementdefinition.html#ElementDefinition):

Starting a new slice group:
* **slicing (Element 0..1)**: This element is sliced - slices follow. + Rule: If there are no discriminators, there must be a definition [sic] (ed: description)
  * **discriminator (Element 0..*)**: Element values that are used to distinguish the slices
    * **type (code 1..1)**: value | exists | pattern | type | profile
    * **path (string 1..1)**: Path to element value
  * **description (string 0..1)**: Text description for how slicing works (or not)
  * **ordered (boolean 0..1)**: If elements must be in same order as slices
  * **rules (code 1..1)**: closed | open | openAtEnd

Adding/constraining a slice in a group:
* **sliceName (string 0..1)**: Name for this particular element (in a set of slices)
* **sliceIsConstraining (boolean 0..1)**: If this slice definition constrains an inherited slice definition (or not)


## Approach

* FSH will provide "automagical" slicing for novice profile authors
  * SUSHI will determine the best discriminator, given a set of slices
  * SUSHI will return an error or warning message if no discriminator can be determined
* Escape syntax is available for advanced profile authors who need full control over all aspects of slicing


### Starting a new slice group

**Slice Group Syntax #1** takes a human-readable approach. It's not possible to cover all the options in a single phrase, so they are split up into multiple statements.

```
* component is sliced by {type} at {path} and by...
* component slices are {ordered} and {rules} // optional
* component slicing description: '{description}'
```
Example:
```
* component is sliced by pattern at code // and by exists at myNullableAttribute ... and by ....
* component slices are ordered and open
* component slicing description: "Roll a d10 polyhedral die and assign slices accordingly"
```

_QUESTION: Is it OK to assume that the slice group starts at 0 (unless otherwise indicated) or should we require the author to identify it as `component[0]`?_

**Slice Group Syntax #2** uses the proposed escape syntax (`^`).  The author identifies an element from the _profiled resource_ and then traverses the _structure definition_ at that point.

Example:
```
* component[0] ^discriminator[0].type = #pattern
* component[0] ^discriminator[0].path = "code"
* component[0] ^ordered = true
* component[0] ^rules = #open
* component[0] ^description = "Roll a d10 polyhedral die and assign slices accordingly"
```

**Slice Group Syntax #3** is a trick. There is no syntax for it. It represents the possibility that novice authors might not have to specify slice group details at all in certain circumstances. This needs to be fleshed out, but there may be cases where an algorithm can be followed to intuit the slice group details (including discriminator) based on the slices that are applied.

For example, if the author does not specify any slice group criteria, but specifies two slices on `component` (`SystolicBP` and `DiastolicBP`), SUSHI can determine that each of those uses a `pattern[x]` on the `code` and that the patterns are unique.  It can then intuit that the discriminator should slice by `pattern` at `code`. If it cannot intuit a slice group, then an error is issued and the author must use one of the defined syntaxes.

If this approach is employed, the algorithms must be documented in the specification so that implementation does not vary.

### Adding/constraining a slice in a group:

#### Slice Path Syntax

There has been discussion about how to represent slice paths on Zulip [here](https://chat.fhir.org/#narrow/stream/179280-fhir.2Finfrastructure-wg/topic/FHIR.20Shorthand/near/176221264). The potential approaches are listed below.  In all cases, the slice is identified by its `sliceName`.  The slice path can be used to *create* a new slice (in which case, a cardinality must be provided) or to select an existing slice by its name.

**Slice Path Syntax #1** follows the convention established for identifying slices in element `id`s (defined [here](http://hl7.org/fhir/R4/elementdefinition.html#id)). This separates the element name and slice name using a `:` and reslices using `/`.

```
* component:{sliceName} {card}
* component:{sliceName}/{resliceName} {card} // reslice

```
Example:
```
* component:SystolicBP 1..1
* component:DiastolicBP 1..1
```

**Slice Path Syntax #2** is inspired by the FHIRPath slice function: `slice(structure : string, name : string) : collection` (defined [here](http://hl7.org/fhir/R4/fhirpath.html#variables)).  It's not exactly the same, however, as the `structure` variable doesn't make sense in this context.

```
* component.slice({sliceName}) {card}
* component.slice({sliceName}).slice({resliceName}) {card} // reslice
```
Example:
```
* component.slice(SystolicBP) 1..1
* component.slice(DiastolicBP) 1..1
```

**Slice Path Syntax #3** borrows from CIMPL and treats selecting a slice like selecting any choice in CIMPL. It uses `[` `]` to select the slice. If this construct is also used for selecting other choices (like the type in a `value[x]`), we need to ensure that no ambiguity can be introduced.

```
* component[{sliceName}] {card}
* component[{sliceName})][{resliceName}] {card} // reslice
```
Example:
```
* component[SystolicBP] 1..1   // if you misspell a name when trying to reference a slide, you end up creating a new slice
* component[DiastolicBP] 1..1
```

**Slice Path Syntax #4** also borrows from CIMPL and uses the `includes` keyword. This approach is likely only viable for _creating_ new slices, so would also require one of the other approaches above for identifying existing slices.

```
* component includes {sliceName} {card} and {sliceName2} {card2}
* component[{sliceName})] includes [{resliceName}] {card} // reslice
```
Example:
```
* component includes SystolicBP 1..1 and DiastolicBP 1..1 // alternate "contains"
```

```
* component contains
  SystolicBP 1..1 and
  DiastolicBP 1..1 and
  SuperstolicBP 0..*
```

#### Slice Definition Syntax

There are two general approaches to defining the slices themselves:
1. Define the slice details inline in the profile
2. Define the slice details in a separate Slice entity

For the purpose of these examples, we will use Slice Path Syntax #1 because providing examples with all slice path syntaxes seems unnecessary.

**Slice Definition Syntax #1** defines the slice details inline in the profile.  This allows the details to be seen in the context of the whole profile but lacks the reusability of separately defined Slice entities.

```
* component:{sliceName} {card}
* component:{sliceName}.{subpath} {constraint}
```
Example:
```
* component:SystolicBP 1..1
* component:SystolicBP.code = LNC#8480-6 "Systolic blood pressure"
* component:SystolicBP.value[x] only Quantity
* component:SystolicBP.valueQuantity units = UCUM#mm[Hg] "mmHg"
* component:DiastolicBP 1..1
* component:DiastolicBP.code = LNC#8462-4 "Diastolic blood pressure"
* component:DiastolicBP.value[x] only Quantity
* component:DiastolicBP.valueQuantity units = UCUM#mm[Hg] "mmHg"
```

**Slice Definition Syntax #2** defines the slice details as a separate Slice entity.  This allows slices to be re-used in other contexts as long as the path matches and the discriminator is compatible.

```
* component:{sliceName} {card}

// Slice entity separate from the profile
Slice:      {sliceName}
Slices:     {fullPath} // needed to validate constraints
Definition: "{definition}"
* {subpath} {constraint}
```
Example:
```
* component:SystolicBP 1..1
* component:DiastolicBP 1..1

Slice:      SystolicBP
Slices:     Observation.component
Definition: "The blood pressure during left ventricle contraction."
* code = LNC#8480-6 "Systolic blood pressure"
* value[x] only Quantity
* valueQuantity units = UCUM#mm[Hg] "mmHg"

Slice:      DiastolicBP
Slices:     Observation.component
Definition: "The blood pressure when the heart rests between beats."
* code = LNC#8462-4 "Diastolic blood pressure"
* value[x] only Quantity
* valueQuantity units = UCUM#mm[Hg] "mmHg"
```

_QUESTION 1: Can this approach be used to constrain existing slices or must syntax #1 be used in that case?_

_QUESTION 2: Does this construct for profiling an element within a resource have to be restricted to slices? Might it be generalized to `Element` in which case it can be used for other purposes as well?_

## Comments

> Comments and discussion here

Preference:
* Slicing will be inferred when possible according to a set of explicit rules
  * Look for Code/Value that are fixed across everything that is included
  * ...
* If that doesn't apply, you have to drop into escape syntax