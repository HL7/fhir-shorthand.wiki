## Requirements

* Create association between FSH files and compatible SUSHI versions
* Declare a FHIR version (at the individual FSH file level)
* Possibly declare versions of dependent IGs

## Approach

Each `.fsh` file must declare in its header the minimum version of SUSHI compiler it requires. For example, a file that declares SUSHI 1.2 requires major version 1, at minimum, SUSHI 1.2.0.

> **NOTE**: There is no guarantee that a FSH file declaring major version X will compile correcty on major version Y.

SUSHI follows the [semantic versioning](https://semver.org) convention (MAJOR.MINOR.PATCH).

* MAJOR: A major release has significant new functionality and potentially, grammar changes or other non-backward-compatible changes.
* MINOR: Contains new or modified features, while maintaining backwards compatibility within the major version.
* PATCH: Contains minor updates and bug fixes, while maintaining backwards compatibility within the major version.

For a full change log on FSH and SUSHI, see the [Release Notes](https://github.com/standardhealth/sushi/releases).

## Issues
