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

# Context Paths and RuleSets

When RuleSets are inserted in a rule that starts with `**`, all rules in the RuleSet are evaluated in that context. This allows RuleSets to be applied in nested paths. For example, consider this RuleSet that could be used with a Questionnaire:

_TO BE CONTINUED_