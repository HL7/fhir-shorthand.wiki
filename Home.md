Welcome to the fhir-shorthand wiki!

**The document is under development.**

## Introduction

FHIR Shorthand (FSH) is a specially-designed language for defining the content of FHIR Implementation Guides (IG). It is simple and compact, with tools to produce [Fast Healthcare Interoperability Resources (FHIR)](https://www.hl7.org/fhir/overview.html) profiles, extensions and implementation guides (IG). Because it is a _language_, written in text statements, FHIR Shorthand encourages distributed, team-based development using conventional source code control tools such as Github. FHIR Shorthand provides tooling that enables you to define a model once, and publish that model to multiple versions of FHIR.

### Purpose

This document describes the components and syntax of FHIR Shorthand. For a description of the SUSHI compiler, see [SUSHI User's Guide](SUSHI-Users-Guide).

### Intended Audience

The FHIR Shorthand Language Reference is targeted to developers of FHIR IGs, or involved with reviewing models expressed in FHIR Shorthand.

### Prerequisite

This guide assumes you have:

* Installed the latest version of the SUSHI software as documented in [FHIR Shorthand Setup and Installation](FHIR ShorthandInstall.md) (preferably installed in the `~/fsh/sushi` directory).
* A text editor to create your FHIR Shorthand files (preferably VSCode with the _vs-code-language-fhir-shorthand_ extension, but not required).
* Reviewed the [Shorthand Tutorial](FHIR-Shorthand-Tutorial).


### Document Conventions

| Style | Explanation | Example |
|:----------|:---------|:---------|
| **Bold**  | A FHIR item or type | **StructureDefinition** |
| `Code` | Shorthand term, phrase, example, or command | `Alias: LNC = http://loinc.org` |
| Square brackets inside a code block | Indicates an item that should be substituted | `Value only [datatype]`|
| _Italics_ | A file name (also used for general emphasis in text) | _myfile.fsh_ |
| _Italics with **bold** highlight_ | Indicates a substring in the file name that should be substituted | _ig-**myigname**-config.json_ |


