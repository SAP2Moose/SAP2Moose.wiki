Welcome to the Moose-FAMIX-SAP-Extractor wiki!

Please visit http://www.moosetechnology.org/ for an overview what can be done using an extracted FAMIX mse model.

A list of use cases on how to use this extractor with SAP applications is given [Use Cases for the extractor](https://github.com/RainerWinkler/Moose-FAMIX-SAP-Extractor/wiki/Use-Cases-for-the-extractor).

This wikis is open for editing by everyone with a github account.

An example: A simple system attraction diagram contains global and local classes, methods and attributes that I created on a test system. Black are classes, red methods, blue attributes. Shown are inheritances between classes and invocations and accesses by model. This is more detailed than an UML class diagram. Some components in the picture belong to the Moose FAMIX extractor. In Moose the name of the components are displayed if the mouse is moved over them, this is shown here for one local class.


![A simple system attraction diagram contains global and local classes, methods and attributes that I created on a test system. Some belong to the Moose FAMIX extractor.](https://lh3.googleusercontent.com/qpqKH906y_wWjwBwqnK2REaFcOMclSmMHAnQaaByt0Qbgl78Sj6h_ZdH0p556SBHEPDC-I_2Vq_MW3OPPvPKDsTcUV_RPm6YYoefpOWAHONJGMI5LM5bvpEgm-tPoeH0qfVMSyKkZ-CpGfDSutjfK0esupVcLRzq5y9AzB2Mr1HETZIHZwTsSL7nwpbNEksXEGOo5FyBh1LzfiPzPTeu45BXgKJ0UbiGGj_eSTdRkGvdLV8F0c2AfThjbudiLiJq71hvhHw8ihI_YkcpAcK4srmZMkUnGeh9Rr3bBXknvtWr7GhfTrVWT2XabmyXEcglKJ8SzgzbN12jKRX3RDAGbK_cq8CnmAX7ByICDXbc5z7uEH2EPLGzUoQxVRiwN9eK_f7vB3_cT4I6k53V-hACnhxNEsNkkjFeBBWL1pmqkPDlpYxEk_rQKddcbkXP084h2Ws64R3xu0rW3qPSxJAUYOdvuXAuuXCAVkQg3wqwVXbRSsl4MhlcTFrmwHZAXLN8zIBAQIeRNSTU-neQA8t5QF4Mn9ZLyTAFgaZaxLTbFxo9-5qccI2aNSrbWf_yLuHetq6X=w577-h529-no)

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