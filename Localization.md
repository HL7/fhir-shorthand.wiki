## Requirements

* Ability to add "outboard" translations to local languages without affecting the bulk of Shorthand definitions
* One file per language per namespace containing all localizations
* Flag or directive in a configuration file to indicate to SUSHI the desired IG language... SUSHI does the rest
* Assume narratives are written in English unless a language keyword is present in declarations.

## Approach

* Specify language using "Language" keyword in `.fsh` files (one language for entire file)
* Create a file containing translated strings, anchored by the full name of the associated element 

## Example
 
This example assumes the carat (^) is the escape symbol that indicates a field in the corresponding StructureDefinition

```
Namespace: vitals
Language: LA  // latin
Version: 0.5.0

VitalSignParent^title = "Excepteur sint occaecat"
VitalSignParent^description = "Exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat."
BodyWeight^title = "Quam viverra orci"
BodyWeight^description = "Quam viverra orci sagittis eu."
```





## Discussion

> Please add your comments here

GG: I think all translatable strings should be in a separate section such that translation to another language is simple by adding an alternative section in another file. Language translation is a high priority for me in the next 2 cycles based in implementer feedback



