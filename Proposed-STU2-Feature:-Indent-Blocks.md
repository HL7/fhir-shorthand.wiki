# WORK IN PROGRESS -- CURRENTLY INCOMPLETE AND INCONSISTENT

# Overview

Sometimes FHIR Shorthand is anything but _short_. In FHIR Shorthand STU1, paths must always be specified fully, often resulting in repeated portions of paths.  As a simple example, consider this profile on Patient:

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

Note that all of the child paths of `name` repeat the `name.` prefix, and all of the child paths of `name.period` repeat the `name.period.` prefix. _Indent blocks_ allow rules to define paths using indentation to represent path structure. An indented rule's path is defined in the context of its _parent_ rule's path (where "parent rule" is defined as the most recently appearing rule with a lesser indent level).

Like YAML, only spaces are allowed (no tabs) and the number of spaces used is up to the author (although 2 spaces are recommended). _(NOTE: This is up for discussion; should FSH require 2 spaces and or single-tabs?)_ Using this approach, the previous definition becomes:

```
Profile: MyNamedPatient
Parent: Patient
* name 1..*
  * given 1..*
  * family 1..1
  * period 1..1
    * start 1..1
    * end 1..1
```

This gives FSH rules the appearance of a bulleted markdown list, and as previously implied, also aligns more closely with YAML. Indentation level is only counted on lines for which the first non-space character is a `*`. This allows authors to wrap long rules over multiple lines without affecting rule paths and structure.

Indent blocks can be used in Profiles, Extensions, Instances, and RuleSets (as long as they are used in Profiles, Extensions, and Instances). Approaches to using indent blocks in ValueSets and CodeSystems has not yet been defined, but we hope to introduce a similar capability for these FSH items in the near future.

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

This is how that same set of rules would look with _indent blocks_.  Note that this example also makes use of _path rules_. Path rules are FSH rules that contain only a path with no other directives or keywords. They exist only to provide the path structure for subsequent rules.

```
* rest.resource
  * type = #Organization
  * supportedProfile = "http://hl7.org.nz/healthalliance/HpiOrganization"
  * documentation = "Organization query"
  * interaction[0]
    * code = #read
    * documentation = "Used to retrieve an Organization resource by Id."
  * interaction[1]
    * code = #search-type
    * documentation = ""
  * searchParam[0]
    * name = "active"
    * type = #token
    * documentation = "Will only return active organizations"
// ...
```

# Indent Blocks and Soft Indexing

Indent blocks can be combined with soft indexing. When a "parent" rule contains a soft index, the indented rules below it are in the context of the actual path the soft index represents. In other words, indented rules never increment the index of a parent rule's path. Consider the following table of paths from a Questionnaire as an example:

| Path w/ Indent Blocks | Full Path                   | Actual Path                 |
| --------------------- | --------------------------- | --------------------------- |
| `* item[+]`           | `* item[+]`                 | `* item[0]`                 |
| `  * item[+]`         | `* item[0].item[+]`         | `* item[0].item[0]`         |
| `  * item[+]`         | `* item[0].item[+]`         | `* item[0].item[1]`         |
| `    * item[+]`       | `* item[0].item[1].item[+]` | `* item[0].item[1].item[0]` |
| `* item[+]`           | `* item[+]`                 | `* item[1]`                 |
| `  * item[+]`         | `* item[1].item[+]`         | `* item[1].item[0]`         |

# Indent Blocks and RuleSets / Insert Rules

When RuleSets are inserted within an indent block, all rules in the RuleSet are evaluated in the context of the parent rule's path. This means that RuleSets can now be applied to nested paths. For example, consider this RuleSet that could be used with a Questionnaire (inspired by the [OpenHIE Care Reporting IG's ExampleQuestionnaire](https://github.com/openhie/case-reporting/blob/master/input/fsh/ExampleQuestionnaire.fsh):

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
  * insert Question(title, HIV Case Report, display, false)
  * item[+]
    * insert Question(unique_arv_number, Patient ARV identification number, string, false)
  * item[+]
    * insert Question(personal_info, Patient Personal information, group, false)
```
In this example, the first question is applied to `item[0]`, the second to `item[0].item[0]`, and the third to `item[0].item[1]`.  It's important to note that the applicable parent rule path is the most recent one seen in _this definition_. Rules in the applied RuleSet are never consider "parent rules" for rules outside of the RuleSet. We believe this is the behavior most authors would expect.

To allow for more natural authoring, FSH STU2 will also allow Questionnaires to be inserted at explicit paths (not just indent blocks). This means that the above example could be written even more simply as:
```
* item[+] insert Question(title, HIV Case Report, display, false)
  * item[+] insert Question(unique_arv_number, Patient ARV identification number, string, false)
  * item[+] insert Question(personal_info, Patient Personal information, group, false)
```

_NOTE: In order to keep things simple, the first rule in a RuleSet must be left-justified. RuleSets cannot start with an indent block._



# EDITS NEEDED AFTER THIS POINT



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
