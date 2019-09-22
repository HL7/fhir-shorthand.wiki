## Requirements

* Keywords are used to make various declarations at the file or entry level
* Keywords always appear at the beginning of a line and are followed by a colon.

** ROUGH AND EVOLVING **

### File-Level Keywords

| Keyword | Purpose | Data Type |
|----------|---------|---------|
| [`Alias`](#alias) | Defines an alias for a URL or OID | uri, url, or oid  |
| [`FHIRVersion`](#sushi) | The target version of FHIR | version string |
| [`Language`](#language) | Declares the language for the definitions and narrative parts of the file | code |
| [`Namespace`](#namespace) | Associate a `.fsh` file with a namespace | namespace name |
| [`Version`](#sushi) | The minimum version of SUSHI for processing the file | version string |
| [`Uses`](#uses) | Import namespace(s) | namespace name |

### Profile and Extension Keywords

| Keyword | Purpose | Type |
|----------|---------|---------|
| [`MeaningCode`](#meaning-code) | Links the meaning of a profile or extension to an external terminology, and is very useful for searching and indexing. | Coding 0..* |
| [`Description`](#description) | Provides a human-readable description of the instance, profile, or extension | string, markdown, or file name |
| [`Extension`](#extension) | Declare a new extension | name |
| [`Implements`](#implements) | Declare a mix-in | name |
| [`Profile`](#profile) | Declare a new profile | name |
| [`Parent`](#parent) | Specify the base profile for the profile | name |
| [`Title`](#title) | Human-friendly name for an instance, profile, or extension | string |

### ValueSet Keywords

| Keyword | Purpose | Type |
|----------|---------|---------|
| [`Description`](#description) | Provides a human-readable description of the instance, profile, or extension | string, markdown, or file name |
| [`Title`](#title) | Human-friendly name for the value set | string |
| [`ValueSet`](#valueset) | Declares a new value set |


### Instance Keywords

| Keyword | Purpose | Type |
|----------|---------|---------|
| [`Description`](#description) | Provides a human-readable description of the instance, profile, or extension | string, markdown, or file name |
| [`Instance`](#instance) | Declare a new instance of a resource or profile | 
| [`InstanceOf`](#instance) | The profile or resource the instance instantiates | profile name |
| [`Title`](#title) | Human-friendly name for the value set | string |





## Discussion

> Comments here