Version 1 is the initial version of the extractor. It is available since spring 2016 and was successfully used since then. It is currently replaced with version 2 because:

- No unit tests could be implemented for the main class to handle the where-used-logic `Z2MSE_EXTRACT_SAP`

- `Z2MSE_EXTRACT_SAP` contained many methods and it is not possible to extract this into smaller classes

Here is a dependency graph for this class (with the old prefix YRW1_MC): ![Dependency class for the old class Z2MSE_EXTRACT_SAP](figurestemp/2017.03.01 class YRW1_MCEXTRACT_SAP.png)
