Currently *Version 2* of the extractor is developed.

The actual situation on 01 March 2017 was: ![Overview of classes](figurestemp/2017.03.01.Implement Version 2 Overview.png) 

The main entry point for the extraction is now `Z2MSE_EXTRACT_SAP2>>EXTRACT`. It receives a filter for packages. See the next figure for details: ![Layout: SAP Extractor Main calls](figurestemp/2017.03.01 Layout SAP Extractor Main calls.png) 

Activities 2 March 2016
Check that classes Z2MSE_EXTR_PACKAGES, ..._CLASSES and ... WHERE_USED_SAP work as described in the picture and ABAPDoc comment:
...WHERE_USED_SAP:
- GET_COMPONENTS_WHERE_USED: Unit test, OK
- USED_BY_CLASS_COMPONENT: Unit test, OK
- ADD_USAGE_TO_MODEL: Unit test, OK

![Layout: Z2MSE_EXTR_WHERE_USED_SAP](figurestemp/2017.03.01 Layout Z2MSE_EXTR_WHERE_USED_SAP.png)

Class ..._CLASSES should now also correct with working Unit Tests. It is also tested that a repetitive call is correctly handled.
![Layout: Z2MSE_EXTR_WHERE_USED_SAP](figurestemp/2017.03.03 Layout Z2MSE_EXTR_CLASSES.png)

Todo:
- Check methods to collect packages that they behave as described and build unit test if needed 
- Implement then the recursion so that using code is found up to nth iteration or without limit. Make sure that for each element a where used analysis is performed only once. So deleting G_CLASS_COMPONENTES_WHERE_USED after calling GET_COMPONENTS_WHERE_USED might be a too simple solution.
- Implement the a logic look for used code this requires to perform the where-used analysis in the other direction. Do this to nth iteration or without limit.
- Add tables when it fits
- Add Web Dynpro when it fits
- Add programs, functions, ...
