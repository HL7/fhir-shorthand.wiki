# Overview

Sometimes FHIR _Short_hand is anything but _short_. In FHIR Shorthand STU1, paths must always be specified fully, often resulting in repeated portions of paths.  As a simple example, consider this profile on Patient:

```
Profile: MyNamedPatient
Parent: Patient
* name 1..*
* name.given 1..*
* name.family 1..1
* name.period 1..1
* name.period.start 1..1
* name.period.end 1..1
```

Note that all of the child paths of `name` repeat the `name.` prefix, and all of the child paths of `name.period` repeat the `name.period.` prefix. _Context paths_ allow a rule to define its path in the context of a previously declared path, meaning it will prepend that previous path to its own path.

Rules indicate that their path is defined in the context of a previous path by using an additional `*`.  For example, a rule starting with `**` indicates that its path is defined in the context of the path from the most recent single-`*` rule. Similarly, a rule starting with `***` indicates that its path is defined in the context of the path from the most recent `**` rule. Using this approach, the example above becomes:

```
Profile: MyNamedPatient
Parent: Patient
* name 1..*
** given 1..*
** family 1..1
** period 1..1
*** start 1..1
*** end 1..1
```

Since FSH is (mostly) whitespace insensitive, authors may choose to accentuate the nesting by using additional spaces between the `*` symbols. For example:

```
Profile: MyNamedPatient
Parent: Patient
* name 1..*
* * given 1..*
* * family 1..1
* * period 1..1
* * * start 1..1
* * * end 1..1
```

Context paths can be used in Profiles, Extensions, Instances, and RuleSets (used in Profiles, Extensions, and Instances). Approaches to using context paths in ValueSets and CodeSystems has not yet been defined, but we hope to introduce a similar capability for these FSH items in the near future.

_NOTE: The number of `*`s must increment serially. It is an error to have a rule with `*` followed by a rule with `***`, as the meaning of `***` is unclear._

# Instance Example 

The previous example was fairly simple and contrived. The following example is inspired by (but not exactly like) the Organization endpoint from the [New Zealand HPI IG's CapabilityStatement](https://github.com/HL7NZ/hpi/blob/master/input/fsh/definitional/capstmt.fsh). First, we'll look at the definition defined in terms of FSH STU1:

```
* rest.resource.type = #Organization
* rest.resource.supportedProfile = "http://hl7.org.nz/healthalliance/HpiOrganization"
* rest.resource.documentation = "Organization query"
* rest.resource.interaction[0].code = #read
* rest.resource.interaction[0].documentation = "Used to retrieve an Organization resource by Id."
* rest.resource.interaction[1].code = #search-type
* rest.resource.interaction[1].documentation = ""
* rest.resource.searchParam[0].name = "active"
* rest.resource.searchParam[0].type = #token
* rest.resource.searchParam[0].documentation = "Will only return active organizations"
// ...
```

This is how that same set of rules would look with _context paths_ applied.  Note that this example also makes use of _context rules_. Context rules are FSH rules that contain only a path with no other directives or keywords. They exist only to provide a context for subsequent rules.

```
* rest
** rest.resource
*** type = #Organization
*** supportedProfile = "http://hl7.org.nz/healthalliance/HpiOrganization"
*** documentation = "Organization query"
*** interaction[0]
**** code = #read
**** documentation = "Used to retrieve an Organization resource by Id."
*** interaction[1]
**** code = #search-type
**** documentation = ""
*** searchParam[0]
**** name = "active"
**** type = #token
**** documentation = "Will only return active organizations"
// ...
```

# Context Paths and Soft Indexing

Context paths can be combined with soft indexing.  When soft indexing is used in context paths, the path that is prepended is prepended with its evaluated index (i.e., any `[+]` or `[=]` in the implied path is converted to a numeric index before being prepended to the current path). This means that using a context path can never increment its parent path. Consider the following table of paths from a Questionnaire as an example:

| Context Path  | Full Path                   | Evaluated Path              |
| ------------- | --------------------------- | --------------------------- |
| `* item[+]`   | `* item[+]`                 | `* item[0]`                 |
| `** item[+]`  | `* item[0].item[+]`         | `* item[0].item[0]`         |
| `** item[+]`  | `* item[0].item[+]`         | `* item[0].item[1]`         |
| `*** item[+]` | `* item[0].item[1].item[+]` | `* item[0].item[1].item[0]` |
| `* item[+]`   | `* item[+]`                 | `* item[1]`                 |
| `** item[+]`  | `* item[1].item[+]`         | `* item[1].item[0]`         |

# Context Paths and RuleSets / Insert Rules

When RuleSets are inserted in a rule that starts with `**`, all rules in the RuleSet are evaluated in that context. This allows RuleSets to be applied in nested paths. For example, consider this RuleSet that could be used with a Questionnaire (inspired by the [OpenHIE Care Reporting IG's ExampleQuestionnaire](https://github.com/openhie/case-reporting/blob/master/input/fsh/ExampleQuestionnaire.fsh):

```
RuleSet: Question(linkId, text, type, repeats)
* linkId = "{linkId}"
* text = "{text}"
* type = #{type}
* repeats = {repeats}
```

This RuleSet is intended to be applied on an `item` path, as all of its rules are relative to an `item` in a Questionnaire. Since it is written in terms of `item`, we can apply it to any path as long as that path references an `item`.  For example:
```
* item[+]
** insert Question(title, HIV Case Report, display, false)
** item[+]
*** insert Question(unique_arv_number, Patient ARV identification number, string, false)
** item[+]
*** insert Question(personal_info, Patient Personal information, group, false)
```
In this example, the first question is applied to `item[0]`, the second to `item[0].item[0]`, and the third to `item[0].item[1]`.  It's important to note that when evaluating what path to prefix when we see `**`, we look at the previous `*` path in the current definition. We do _not_ consider any rules _within the inserted RuleSet itself_. We believe this is the behavior most authors would expect.

To allow for more natural authoring, FSH STU2 will also allow Questionnaires to be inserted at explicit paths (not just context paths). This means that the above example could be written even more simply as:
```
* item[+] insert Question(title, HIV Case Report, display, false)
** item[+] insert Question(unique_arv_number, Patient ARV identification number, string, false)
** item[+] insert Question(personal_info, Patient Personal information, group, false)
```

_NOTE: In order to keep things simple, the first rule in a RuleSet must start with `*`, otherwise the meaning of the first `**` can be unclear in some circumstances._

# Context Paths and Caret Rules

Context paths always refer to the previous element path and never refer to caret (`^`) paths.  For example:
```
* name ^short = "The patient's name"
** given ^short = "The patient's first name"
```
The `**` in the second rule refers to the path `name`, _not_ the path `name ^short`. This allows authors to more easily define multiple caret rules at the same path.  For example:

```
* name ^short = "The patient's name"
** ^definition = "The phrase by which the patient is known to friends and family, often assigned at or near birth."
```

# Open Questions

## Should we allow additional keywords in context rules?

In past discussions, some authors have suggested using keywords like `with` or key symbols like `:`, for example:
```
* with rest
** with rest.resource
*** type = #Organization
```
or
```
* rest:
** rest.resource:
*** type = #Organization
```

## Should we allow `**` rules to do things without establishing a new child path?

Insert rules and caret rules do not require authors to introduce a sub-path in the rule itself. Should we allow this for other rules? For example:
```
* code 1..1
** = LOINC#1234-5
```
There are two concerns to consider here: (1) Does it negatively impact human-readability? (2) Does it negatively impact language parsing? We would need to experiment, but I do suspect that making the path token optional in these rules could result in some difficulty parsing the grammar. One way we could mitigate this is by redefining the `.` path to mean "the current context". Then the above would be written as:
```
* code 1..1
** . = LOINC#1234-5
```
This, however, would imply that when we use context paths with insert or caret rules, perhaps the `.` should also be used...

## Ambiguous Context Paths

There are a few cases where the meaning of a context path is ambiguous.  For example:
```
* ^status = #draft
** short = "Short description"
```
To what does the `**` refer? Should it result in an error?

This becomes more confusing when other prior rules are in the mix:
```
* code from MyValueSet (preferred)
* ^status = #draft
** short = "Short description"
```
Since `* ^status` has _no path_, does the `**` refer to the most recent valid path (e.g., `code`)?

And of course, this is also ambiguous:
```
* code and value[x] MS
** short = "Short description"
```
