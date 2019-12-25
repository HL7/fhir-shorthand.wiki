Welcome to the fhir-shorthand wiki!

**NOTE: This wiki contains design proposals and discussions from the early days of FHIR Shorthand and is NOT kept up to date. If you are looking for up-to-date FHIR Shorthand documentation, [go here](http://build.fhir.org/ig/HL7/fhir-shorthand/).**

## Overview

FHIR Shorthand (FSH) is a specially-designed language for defining the content of FHIR Implementation Guides (IG). It is simple and compact, with tools to produce [Fast Healthcare Interoperability Resources (FHIR)](https://www.hl7.org/fhir/overview.html) profiles, extensions and implementation guides (IG). Because it is a _language_, written in text statements, FHIR Shorthand encourages distributed, team-based development using conventional source code control tools such as Github.

SUSHI ("SUSHI Unshortens Short Hand Inputs") is a command-line interpreter/compiler for FHIR Shorthand.

_Hatchery_ is the importer that converts StructureDefinitions to FSH.

_Ginzu_ is the "smart slicing" methodology used in FSH.

## Purpose

This document describes the components and syntax of FHIR Shorthand, and how to produce an IG using SUSHI.

## Intended Audience

The FHIR Shorthand is targeted to developers of FHIR IGs, or involved with creating or reviewing models expressed in FHIR Shorthand. FSH should support both novice, intermediate, and power users

## Document Conventions

| Style | Explanation | Example |
|:----------|:---------|:---------|
| **Bold**  | A FHIR item or type | **StructureDefinition** |
| `Code` | Shorthand term, phrase, example, or command | `Alias: LNC = http://loinc.org` |
| Curly braces inside a code block | Indicates an item that should be substituted | `Value only {xyz datatype}`|
| _Italics_ | A file name (also used for general emphasis in text) | _myfile.fsh_ |
| _Italics with curly braces_ | Indicates a substring in the file name that should be substituted | _ig-{myigname}-config.json_ |

## Desiderata

1.	The FHIR community needs scalable, fast, and user-friendly tools for IG creation and maintenance. Profiling projects are difficult and slow, and the resulting IG quality is inconsistent.
2.	As a user-facing format, SDs are complex and unwieldy.
3.	Available tools (Forge, Trifolia-on-FHIR, Excel spreadsheets) improve this situation. These tools share certain characteristics:
    1. Although the tools provide a friendlier interface, the user must still understand many SD details.
    2. The tools are not particularly agile when it comes to refactoring. Cross-cutting revisions happen all the time in non-trivial profiling projects.
    3. Source code control system (SCCS) features such as differentials and merging changes are not well supported. Excel files cannot be effectively diff’ed, and the other tools can be managed in SCCS only as SDs.
4.	It can be difficult make sense of the Profile pages in IGs [see this example from the September 2019 ballot](http://hl7.org/fhir/us/breast-radiology/2019Sep/StructureDefinition-breastrad-BreastRadiologyDocument.html). FSH compiles to SD, but FSH itself is clearer and more compact and could represent the snapshot and differential. 
5.	Many years of experience has proven that creating and maintaining complex software projects is best approached with textual languages. As a DSL designed for the job of profiling, FSH is concise, understandable, and aligned to user intentions. 
6.	FSH is ideal for SCCS, with meaningful differentials, support for merging and conflict resolution, and refactoring through global search/replace operations. These features allow FSH to scale in ways that visual editors and spreadsheets cannot.

## Benefits of FHIR Shorthand

* Agile -- rapid refactoring and revision cycles 
* Readable and easy to understand
* Makes the author’s intent clear
* Reduces implementation errors
* Enforces consistency in SDs (compiling FSH into SD using consistent patterns)
* Provides meaningful differentials in SCCS
* Enables merging at the statement/line-level in SCCS
* Supports distributed development under SCCS
* Any text editor can be used to modify an FSH file, but editing environments such as VS Code and Notepad++ can provide text colorization, look-ahead syntax, go-to-definition, etc.



## Discussion

> Please add your comments here
