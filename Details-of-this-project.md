## Parts of the coding

ABAP Include Z_MSE - An Include with classes to build an export a FAMIX model in Moose mse format.

ABAP Include Z_FAMIX - An Include with classes to build a FAMIX model. Requires Include Z_MSE to be included in the using program.

ABAP Include Z_SAP_2_FAMIX - An Include with classes to map SAP components to the FAMIX model. Requires Z_FAMIX and Z_MSE to be included in the using program

ABAP Report Z_MOOSE_EXTRACTOR - Requires both includes to work. Contains an example of an extraction coding focused on ABAP Coding. Shall not use Z_FAMIX but objects from Z_SAP_2_FAMIX when analysing components.

During the early development phase the includes Z_MSE, Z_FAMIX and Z_SAP_2_FAMIX are not stored separately in the moment, but only marked as such in the coding. This simplifies development.

## ABAP Version

The coding is developed using ABAP 7.31 syntax. A program to convert between versions is included in the repository but currently not used.

## How to install

See [Use cases](https://github.com/RainerWinkler/Moose-FAMIX-SAP-Extractor/wiki/Use-Cases-for-the-extractor)

## Status

The program is currently in an early development phases. Not all diagrams in the Moose panel may work. Many attributes are yet not filled by the extractor.

Definitively working should be:

The system attraction diagram accessible after selecting classes and choosing Visualize -> System Attraction

Probably working:

Select classes and choose Visualize -> Bluepring complexity (But not yet tested for completeness)

[Dependency Graph Solution RW-Moose-Diagram](http://www.smalltalkhub.com/#!/~RainerWinkler/RW-Moose-Diagram)

[How to use and change](https://github.com/RainerWinkler/Moose-FAMIX-SAP-Extractor/wiki/How-to-use-and-change)