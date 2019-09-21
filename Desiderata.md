1.	The FHIR community needs scalable, fast, and user-friendly tools for IG creation and maintenance. Profiling projects are difficult and slow, and the resulting IG quality is inconsistent.
2.	As a user-facing format, SDs are complex and unwieldy.
3.	Available tools (Forge, Trifolia-on-FHIR, Excel spreadsheets) improve this situation. These tools share certain characteristics:
  * Although the tools provide a friendlier interface, the user must still understand many SD details.
  * The tools are not particularly agile when it comes to refactoring. Cross-cutting revisions happen all the time in non-trivial profiling projects.
  * Source code control system (SCCS) features such as differentials and merging changes are not well supported. Excel files cannot be effectively diff’ed, and the other tools can be managed in SCCS only as SDs.
4.	It can be difficult make sense of the Profile pages in IGs (see this example fr¬om the September 2019 ballot). FSH compiles to SD, but FSH itself is clearer and more compact and could represent the snapshot and differential. 
5.	Many years of experience has proven that creating and maintaining complex software projects is best approached with textual languages. As a DSL designed for the job of profiling, FSH is concise, understandable, and aligned to user intentions. 
6.	FSH is ideal for SCCS, with meaningful differentials, support for merging and conflict resolution, and refactoring through global search/replace operations. These features allow FSH to scale in ways that visual editors and spreadsheets cannot.

## Benefits
* Agile -- rapid refactoring and revision cycles 
* Readable and easy to understand
* Makes the author’s intent clear
* Reduces implementation errors
* Enforces consistency in SDs (compiling FSH into SD using consistent patterns)
* Provides meaningful differentials in SCCS
* Enables merging at the statement/line-level in SCCS
* Supports distributed development under SCCS
* Any text editor can be used to modify an FSH file, but editing environments can provide text colorization, look-ahead syntax, go-to-definition, etc.

