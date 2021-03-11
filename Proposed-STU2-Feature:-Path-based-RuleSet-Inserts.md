# Overview

Currently, FSH only allows RuleSets to be inserted at the root level of a Profile / Instance / StructureDefinition. This means that the RuleSet must contain fully defined paths that are valid for whatever structure the RuleSet is inserted into. For example, consider this RuleSet that could be used with a Questionnaire (inspired by the [OpenHIE Care Reporting IG's ExampleQuestionnaire](https://github.com/openhie/case-reporting/blob/master/input/fsh/ExampleQuestionnaire.fsh)):
```
RuleSet: Question(linkId, text, type, repeats)
* item[+].linkId = "{linkId}"
* item[=].text = "{text}"
* item[=].type = #{type}
* item[=].repeats = {repeats}
```

This could then be applied via a standard Insert Rule:
```
* insert Question(title, HIV Case Report, display, false)
```

If you wanted to use this RuleSet for nested items, however, you would either need to create another RuleSet (with nested paths) or employ creative approaches to passing in path prefixes as arguments.

In FSH STU2, we propose that authors should be able to insert RuleSets at any valid path within a definition. This would be done by specifying a path before the `insert` keyword. For example, the `Question` RuleSet above could be rewritten to assume it will be inserted in the context of a specific `item` path:
```
RuleSet: Question(linkId, text, type, repeats)
* linkId = "{linkId}"
* text = "{text}"
* type = #{type}
* repeats = {repeats}
```

This could then be inserted on a top-level item (as before), but could also be inserted on nested items.  For example:
```
* item[+] insert Question(title, HIV Case Report, display, false)
* item[=].item[+] insert Question(unique_arv_number, Patient ARV identification number, string, false)
* item[=].item[+] insert Question(personal_info, Patient Personal information, group, false)
```

This provides consistency with other path-based rule types and allows for better re-use of RuleSets.

# RuleSets and Indent Blocks

This new approach can (of course) be combined with the proposed "indent blocks" feature to improve readability even further. For example:
```
* item[+] insert Question(title, HIV Case Report, display, false)
  * item[+] insert Question(unique_arv_number, Patient ARV identification number, string, false)
  * item[+] insert Question(personal_info, Patient Personal information, group, false)
```

# Open Questions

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
_NOTE: In order to keep things simple, the first rule in a RuleSet must be left-justified. RuleSets cannot start with an indent block._