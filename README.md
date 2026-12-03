# SASD-Configuration-Diff
A specialized tool for comparing, analyzing, and evaluating configuration files and configuration directories in system administration.

## Initial version (0.1.0)

The first version is a small Linux command-line utility for comparing two local configuration files without modifying either input.

It should:

- Read two local regular text files and compare their contents line by line.
- Identify unchanged, modified, additional and missing lines according to a documented comparison strategy.
- Display differences and a concise comparison summary.
- Treat comments, whitespace and capitalization as significant.
- Handle empty files, missing or unreadable files, invalid arguments and unsupported or unsafe input file types.
- Provide help, version information and meaningful documented exit codes.
- Preserve both input files without modification.

## Technical environment

- C++20
- Linux
- GCC-compatible implementation
- Command-line interface

The initial executable name is proposed as `cdiff`. The architecture, source organization, build system, comparison algorithm and testing approach are open to the developer. Prefer simple, maintainable solutions and avoid unnecessary dependencies.

## Scope

The initial version does not include comment filtering, whitespace normalization, semantic comparison, format-specific parsers, directory comparison, structured report exports, snapshots, security policy evaluation or a graphical interface.

## Delivery expectations

Provide a buildable implementation, automated tests for normal operation, relevant boundary cases and failure conditions, and documentation of build and usage instructions, supported behavior and known limitations. Use synthetic, non-sensitive test files only; do not use live system configurations or production systems.

Report actual build and test results, including unresolved issues.

## Project status

Initial development has not yet started. No executable, supported release or test results are currently available.
