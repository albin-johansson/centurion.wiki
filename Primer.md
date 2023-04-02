This page discusses important core concepts for the Centurion API.

## Implementation Details

All implementation details in the library are located in the `cen::detail` namespace.
**Do not explicitly use anything from this namespace.**
Implementation details are subject to change and/or removal often and without notice.

## Owners and Handles

An important concept in the library is the notion of _owners_ and _handles_.
Essentially, some types come in two flavors, that differ in ownership of the underlying resources.
