Welcome to the Moose-FAMIX-SAP-Extractor wiki!

The solution consist of three parts:

ABAP Include Z_MSE - An Include with classes to build an export a FAMIX model in Moose mse format.

ABAP Include Z_FAMIX - An Include with classes to build a FAMIX model. Requires Include Z_MSE to be included in the using program.

ABAP Report Z_MOOSE_EXTRACTOR - Requires both includes to work. Contains an example of an extraction coding focused on ABAP Coding.

Putting the logic for the model (FAMIX) and the format to store the model (mse) in separate includes help to organize the logic.
