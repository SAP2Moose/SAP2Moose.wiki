Specific - Elements which are initially selected are marked as specific. This is needed because some elements where added to the model, just because they belong for instance to a class. A class will be added always with all components. 
The system uses the flag specifc to decide whether a usage is to be derived.

The following is old:

Currently *Version 2* of the extractor is developed.

The actual situation on 01 March 2017 was: ![Overview of classes](figurestemp/2017.03.01.Implement%20Version%202%20Overview.png) 

The main entry point for the extraction is now `Z2MSE_EXTRACT_SAP2>>EXTRACT`. It receives a filter for packages. See the next figure for details: ![Layout: SAP Extractor Main calls](figurestemp/2017.03.01%20Layout%20SAP%20Extractor%20Main%20calls.png) 

Activities 2 March 2016
Check that classes Z2MSE_EXTR_PACKAGES, ..._CLASSES and ... WHERE_USED_SAP work as described in the picture and ABAPDoc comment:
...WHERE_USED_SAP:
- GET_COMPONENTS_WHERE_USED: Unit test, OK
- USED_BY_CLASS_COMPONENT: Unit test, OK
- ADD_USAGE_TO_MODEL: Unit test, OK

![Layout: Z2MSE_EXTR_WHERE_USED_SAP](figurestemp/2017.03.01%20Layout%20Z2MSE_EXTR_WHERE_USED_SAP.png)

Class ..._CLASSES should now also correct with working Unit Tests. It is also tested that a repetitive call is correctly handled.
![Layout: Z2MSE_EXTR_WHERE_USED_SAP](figurestemp/2017.03.03%20Layout%20Z2MSE_EXTR_CLASSES.png)

Acchieved 07.03.2017:

This are now the extractable elements:

- Recursive calling classes
- Add automatically implemented interfaces (But not yet with correct package)
- Make an invocation from the interface method to the implementing methods
- Do not connect interface attributes to the corresponding attribute of the class. There is no famix correspondence found. Maybe it is inheritance. Maybe the visualization tool needs additional logic to draw a line here.

![Overview of classes](figures/v0.2.x%20extracted%20elements.png)

Issue #44 solved a problem that exception classes contain references to standard SAP interfaces. As these are used in many exception classes, too many elements where selected. This is now per default deactivated.

Done 10.03.2017:

The new class to "harmonize" mse models in Unit tests Z2MSE_MSE_HARMONIZE is added. It converts

    ( (FAMIX.Package (id: 1 )
      (name 'Z2MSE_TEST_INITIAL_SELECTION'))
    (FAMIX.Class (id: 2 )
      (name 'Z2MSE_TEST_CL_A')
      (modifiers 'ABAPGlobalClass')
      (parentPackage (ref: 1)))
    (FAMIX.Attribute (id: 4 )
      (name 'Z2MSE_TEST_IF_A~ATTRIBUTE_A')
      (parentType (ref: 2)))
    (FAMIX.Method (id: 5 )
      (name 'Z2MSE_TEST_IF_A~METHOD_A')
      (signature 'Z2MSE_TEST_IF_A~METHOD_A')
      (parentType (ref: 2)))
    (FAMIX.Access
      (accessor (ref: 14))
      (variable (ref: 10)))

To:

    FAMIX.Package Z2MSE_TEST_INITIAL_SELECTION
    FAMIX.Class Z2MSE_TEST_CL_A modifiers ABAPGlobalClass
    FAMIX.Class Z2MSE_TEST_CL_A parentPackage Z2MSE_TEST_INITIAL_SELECTION
    FAMIX.Attribute Z2MSE_TEST_CL_A>>Z2MSE_TEST_IF_A~ATTRIBUTE_A
    FAMIX.Method Z2MSE_TEST_IF_A~METHOD_A signature Z2MSE_TEST_IF_A~METHOD_A
    FAMIX.Access accessor Z2MSE_TEST_IF_A~METHOD_A variable Z2MSE_TEST_CL_A>>Z2MSE_TEST_IF_A~ATTRIBUTE_A

It allows data to be entered in both formats. Sort and equalizes both entries so that a table is returned that can easily be compared in Unit Tests.

Done 10.03.2017
- Use new class in existing Unit tests
- Use new class to make complete integration tests using the model in package Z2MSE_TEST

To Do 11.03.2017
- Add packages for interfaces and web Dynpro ABAP where it is missed
- Add programs, functions, ...
- Implement a logic that looks for used code this requires to perform the where-used analysis in the other direction. Do this to nth iteration or without limit.
- Implement a function to compare mse files in unit tests in a way that only not equivalent files are reported.
