The solution consist of four parts:

ABAP Include Z_MSE - An Include with classes to build an export a FAMIX model in Moose mse format.

ABAP Include Z_FAMIX - An Include with classes to build a FAMIX model. Requires Include Z_MSE to be included in the using program.

ABAP Include Z_SAP_2_FAMIX - An Include with classes to map SAP components to the FAMIX model. Requires Z_FAMIX and Z_MSE to be included in the using program

ABAP Report Z_MOOSE_EXTRACTOR - Requires both includes to work. Contains an example of an extraction coding focused on ABAP Coding. Shall not use Z_FAMIX but objects from Z_SAP_2_FAMIX when analysing components.

During the early development phase the includes Z_MSE, Z_FAMIX and Z_SAp_2_FAMIX are not stored separately in the moment, but only marked as such in the coding. This simplifies development.

The coding is developed using ABAP 7.40 syntax. An adoption to older ABAP relases should be possible with some efforts. As ABAP 7.40 has many powerfull new statements, developing for older ABAP releases would significantly slow down the development.

The program is currently in an early development phases. Not all diagrams in the Moose panel may work.

Definitively working should be:

The system attraction diagram accessible after selecting classes and choosing Visualize -> System Attraction

Probably working:

Select classes and choose Visualize -> Bluepring complexity (But not yet tested for completeness)

[How to use and change](https://github.com/RainerWinkler/Moose-FAMIX-SAP-Extractor/wiki/How-to-use-and-change)

[Tools that use FAMIX](https://github.com/RainerWinkler/Moose-FAMIX-SAP-Extractor/wiki/Tools-that-use-FAMIX)