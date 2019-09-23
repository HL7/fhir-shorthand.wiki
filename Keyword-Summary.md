## Requirements

* Keywords are used to make various declarations at the file or entry level
* Keywords always appear at the beginning of a line and are followed by a colon.

** ROUGH AND EVOLVING **

### File-Level Keywords

| Keyword | Purpose | Value |
|----------|---------|---------|
| [`Alias`](#alias) | Defines an alias for a URL or OID | uri, url, or oid  |
| [`FHIRVersion`](#sushi) | The target version of FHIR | version string |
| [`Language`](#language) | Declares the language for the definitions and narrative parts of the file | language ISO code |
| [`Namespace`](#namespace) | Associate a `.fsh` file with a namespace | namespace name |
| [`Version`](#sushi) | The minimum version of SUSHI for processing the file | version string |
| [`Uses`](#uses) | Import namespace(s) | namespace name |

### Profile and Extension Keywords

| Keyword | Purpose | Type |
|----------|---------|---------|
| `MeaningCode` | Links the meaning of a profile or extension to an external terminology, and is very useful for searching and indexing. | Coding 0..* |
| `Description` | Provides a human-readable description of the instance, profile, or extension | string, markdown, or file name |
| `Extension` | Declares a new extension | name |
| `Id` | Defines an identifier | 
| `Implements` | Declares a mix-in | name |
| `Invariant` | Declares a new invariant | name |
| `Profile` | Declares a new profile | name |
| `Parent` | Specifies the base profile for the profile | name |
| `Title` | Gives a human-friendly name for an instance, profile, or extension | string |


Invariant:  USCoreNameInvariant
Id:         us-core-8
Definition: "Patient.name.given  or Patient.name.family or both SHALL be present"
Expression: "family.exists() or given.exists()"
XPath:      "f:given or f:family"


### ValueSet Keywords

| Keyword | Purpose | Type |
|----------|---------|---------|
| `Description` | Provides a human-readable description of the value set | string, markdown, or file name |
| `Title` | Human-friendly name for the value set | string |
| `ValueSet` | Declares a new value set | item name |


### Instance Keywords

| Keyword | Purpose | Type |
|----------|---------|---------|
| `Description` | Provides a human-readable description of the instance, profile, or extension | string, markdown, or file name |
| `Instance` | Declare a new instance of a resource or profile | 
| `InstanceOf` | The profile or resource the instance instantiates | profile name |
| `Title` | Human-friendly name for the value set | string |



## Discussion

> Comments here