Alexandre Bergel made us a script to display usages of methods and accesses to attributes:

![Packages with invocations of methods and accesses to attributes](https://github.com/RainerWinkler/Moose-FAMIX-SAP-Extractor/blob/master/wiki_pictures/Packages_with_classes_and_usages.png?raw=true)

In this example all attributes where the name begins with STRUCTKIND* are colored green. All methods with CREATE* are colored yellow.

Load the model to the moose panel, select classes to be analyzed and add this script to the folder Evaluator. Do not forget to select the complete script and perform "Do it and go".

    "Adapted by Rainer Winkler from original by Alexandre Bergel, posted on 11 April 2016 on https://www.facebook.com/ObjectProfile"
    "Add grouping to packages by Rainer Winkler"
    "Used black arrows for invocations between methods (Rainer Winkler 30 April 2016)"
    | b lb |
    b := RTMondrian new.
    b shape rectangle withTextAbove: #name; fillColor: Color white; borderColor: Color black.
    b nodes: self allModelPackages forEach:[ :pack |
    	b shape box withTextBelow: #name.
    
    	b nodes: pack classes forEach: [ :cls |
        b shape box noBorder; fillColor: Color transparent.
        b node: 'attributes' forIt: [
            b shape box color: Color blue.
            b shape rectangle fillColor: Color blue.
            b shape rectangle 
               if: [  :m | '*' match: m name ] fillColor: Color blue;
    "Color certain attributes in green"
               if: [  :m | 'STRUCTKIND*' match: m name ] fillColor: Color green.
            b nodes: cls attributes.
            b layout grid.
        ].
    
        b shape box noBorder; fillColor: Color transparent.
        b node: 'methods' forIt: [
            b shape box color: Color red.
            b shape rectangle 
              if: [ :m | '*' match: m name ] fillColor: Color red;
    "Color certain methods in yellow"
              if: [ :m | 'CREATE*' match: m name ] fillColor: Color yellow.
            b nodes: cls methods.
            b layout grid.
        ]. 
        b layout verticalLine.
    ].
    	
    
    b shape line color: Color black trans.
    b edges
        objects: self allMethods;
        connectToAll: [ :m | m queryAllOutgoingInvocations atMethodScope ].
    
    b shape arrowedLine color: Color black trans.
    
    b edges 
        elements: b view elements;
    "Use if allAccesses returns something: 
    source: self allAccesses connectFrom: #from to: #variable."
    "Use if allAccesses is not working:"
    source: ( pack classes flatCollect: [:c | c incomingAccesses  ] ) connectFrom: #from to: #variable. 
        	
    	
    	
    	
    	b layout grid.
    	].
    b layout grid.
    b build.
    
    lb := RTLegendBuilder new  .
    lb view: b view.
    lb addText: 'Visualization of classes extracted from an SAP/ABAP application'.
    lb addColor: Color blue text: 'Class attribute (Other color if colored by name)'.
    lb addColor: Color red text: 'Class method (Other color if colored by name)'.
    lb addLineColor: Color blue text: 'Access to attribute'.
    lb addLineColor: Color black text: 'Invocation between methods'.
    lb build.
    
    b inspect