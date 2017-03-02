Currently *Version 2* of the extractor is developed.

The actual situation on 01 March 2017 was: ![Overview of classes](figurestemp/2017.03.01.Implement Version 2 Overview.png) 

The main entry point for the extraction is now `Z2MSE_EXTRACT_SAP2>>EXTRACT`. It receives a filter for packages. See the next figure for details: ![Layout: SAP Extractor Main calls](figurestemp/2017.03.01 Layout SAP Extractor Main calls.png) 

Activities 2 March 2016
Check that classes Z2MSE_EXTR_PACKAGES, ..._CLASSES and ... WHERE_USED_SAP work as described in the picture and ABAPDoc comment:
...WHERE_USED_SAP:
GET_COMPONENTS_WHERE_USED: Added unit test, now failing.

![Layout: Z2MSE_EXTR_WHERE_USED_SAP](figurestemp/2017.03.01 Layout Z2MSE_EXTR_WHERE_USED_SAP.png)
