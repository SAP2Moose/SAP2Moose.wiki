Currently *Version 2* of the extractor is developed.

The actual situation on 01 March 2017 was: ![Overview of classes](figurestemp/2017.03.01.Implement Version 2 Overview.png) 

The main entry point for the extraction is now `Z2MSE_EXTRACT_SAP2>>EXTRACT`. It receives a filter for packages calls `Z2MSE_EXTR_PACKAGES` to receive all packages to be analyzsed. 

I calls then all classes to extract containers that are grouped by packages using a method `SELECT...BY_PACKAGES`. This are currently:
- `Z2MSE_EXTR_CLASSES`
- `Z2MSE_TABLES`