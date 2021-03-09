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

# Code Systems

The current `CodeSystem` grammar is quite limited. It does not allow authors to easily define sub-properties of concepts (e.g., `concept.designation`) or define hierarchical code structures (e.g., `concept.concept`).  Indent blocks provide a natural approach to accessing these definitions in FSH.  In a `CodeSystem` definition, an indented block of rules takes on the context of the parent rule's concept.

The following is an incomplete example based on the [US Core Race & Ethnicity - CDC](http://www.hl7.org/fhir/us/core/CodeSystem-cdcrec.html) CodeSystem:
```
CodeSystem: RaceAndEthnicityCDC
* ^property.code = #abstract
* ^property.description = "True if an element is considered 'abstract'"
* ^property.type = #boolean
* #1000-9 "Race" "Race, Note that this is an abstract 'grouping' concept and not for use as a real concept"
  * ^property.code = #abstract
  * ^property.valueBoolean = true
  * #1002-5 "American Indian or Alaska Native" "American Indian or Alaska Native"
    * #1004-1 "American Indian" "American Indian"
    * #1735-0 "Alaska Native" "Alaska Native"
  * #2028-9 "Asian" "Asian"
    * #2029-7 "Asian Indian" "Asian Indian"
    * #2030-5 "Bangladeshi" "Bandgladeshi"
* #2133-7 "Ethnicity" "Ethnicity Note that this is an abstract 'grouping' concept and not for use as a real concept"
  * ^property.code = #abstract
  * ^property.valueBoolean = true
  * #2135-2 "Hispanic or Latino" "Hispanic or Latino"
    * #2137-8 "Spaniard" "Spaniard"
    * #2148-5 "Mexican" "Mexican"
  * #2186-5 "Not Hispanic or Latino" """
      Note that this term remains in the table for completeness, even though within HL7, the notion of 
      "not otherwise coded" term is deprecated.
      """
```

In the above example, the `^property.code` caret rule following the `#1000-9` concept rule is set on the `#1000-9` concept definition since it is in an indent block. The same approach could be used to set the `designation` (although US Core does not use `designation`).  In addition, since the `#1002-5` concept rule is also in the indent block, it is defined as a child concept of `#1000-9`.

This approach is relatively intuitive and allows much more complex `CodeSystem` definitions without needing to resort to the `Instance` syntax.

# Indent Blocks and Soft Indexing

Indent blocks can be combined with soft indexing. When a "parent" rule contains a soft index, the indented rules below it are in the context of the actual path the soft index represents. In other words, indented rules never increment the index of a parent rule's path. Consider the following table of paths from a Questionnaire as an example:

```
Indented Path     Actual Path
---------------   ---------------------------
* item[+]         * item[0]
  * item[+]       * item[0].item[0]
  * item[+]       * item[0].item[1]
    * item[+]     * item[0].item[1].item[0]
* item[+]         * item[1]
  * item[+]       * item[1].item[0]
```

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

# Indent Blocks and Caret Rules

Indent blocks always refer to the previous element path and never refer to caret (`^`) paths.  For example:
```
* name ^short = "The patient's name"
  * given ^short = "The patient's first name"
```
The second rule is in the context of the parent rule path `name`, _not_ `name ^short`. This provides a consistent approach across all rules and provides the behavior that is more commonly needed.

# Ambiguous or Nonsensical Indents

There are some cases where an indent does not make sense -- primarily when the preceding rule has no element path.  For example:

```
* ^status = #draft
  * code = #foo
```
and
```
* obeys ele-1
  * code = #foo
```

Since the intent is ambiguous, these uses are considered invalid and will result in errors.

# Open Questions

## Should we allow variable number of spaces and/or tabs?

YAML does not prescribe the number of spaces authors must use, but it disallows use of the tab character. Should FSH enforce consistency by requiring two-space rules, or should it be more flexible?

## How are pathless caret rules, pathless obeys rules, and dot-path rules interpreted when RuleSets are applied to a path?

In FSH STU1:
* caret rules with no path apply to properties at the top-level of the `StructureDefinition` (e.g., `* ^status = #draft`)
* pathless obeys rules apply to the _root element_ (e.g., `* obeys foo-1`)
* dot path (`.`) rules refer to the _root element_ (e.g., `* . ^short = "My Extension")`

These types of rules can also appear in RuleSet definitions. If we allow RuleSets to be inserted in the context of specific paths, then we must determine how these rules should be interpreted in the context of that insertion.  For example:
```
RuleSet: MyRuleSet
* obeys foo-1
* ^mapping.identity = "my-mapping"
* . ^short = "Short Description"

Profile: MyProfile
Parent: Observation
* code insert MyRuleSet
```

* Does the `foo-1` constraint apply to the StructureDefinition's root element or `code` element?
* Is `"my-mapping"` assigned to `StructureDefinition.mapping.identity` or the `code` element's `ElementDefinition.mapping.identity`?
* Is `"Short Description"` assigned to the `short` on the root element or the `code` element?
