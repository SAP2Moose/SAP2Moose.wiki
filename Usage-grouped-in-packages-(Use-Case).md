Alexandre Bergel made us a script to display usages of methods and accesses to attributes:

![Packages with invocations of methods and accesses to attributes](https://github.com/RainerWinkler/Moose-FAMIX-SAP-Extractor/blob/master/wiki_pictures/Packages_with_classes_and_usages.png?raw=true)

In this example all attributes where the name begins with STRUCTKIND* are colored green. All methods with CREATE* are colored yellow.

Load the model to the moose panel, select classes to be analyzed and add this script to the folder Evaluator. Do not forget to select the complete script and perform "Do it and go".

You can load the coding for the following script also from Smalltalkhub on http://www.smalltalkhub.com/#!/~RainerWinkler/RW-Moose-Diagram/
    	" Thanks to Andre Bergel for the first version with Accesses to attributes
  Grouping into packages by Rainer Winkler "

	"Version from 20.05.2016
    Handles the modifies DBTable to color database tables differently
    	Version 23.05.2016 solve issue with missed lines
    "
    
    
    	| b lb |
    	b := RTMondrian new.
    	b shape rectangle
    		withTextAbove: #name;
    		fillColor: Color white;
    		borderColor: Color black.
    	b
    		nodes: self allModelPackages
    		forEach: [ :pack | 
    			b shape box
    				withTextBelow: #name;
    				fillColor: Color gray;
    				borderColor: Color black.
    			b
    				nodes: (pack classes select: [ :each | (each modifiers includesAnyOf: #(#ABAPGlobalClass #ABAPGlobalInterface #ABAPLocalClass)) or: each modifiers isEmpty ])
				forEach: [ :cls | 
					b shape box
						noBorder;
						fillColor: Color transparent.	"blue "
					b
						node: 'attributes'
						forIt: [ b shape box color: Color blue.
							b shape rectangle fillColor: Color blue.
							b shape rectangle
								if: [ :m | '*' match: m name ] fillColor: Color blue;
								"Color certain attributes in green"
									if: [ :m | 'STRUCTKIND*' match: m name ] fillColor: Color green.
							b nodes: cls attributes.
							b layout grid ].
					b shape box
						noBorder;
						fillColor: Color transparent.
					b
						node: 'methods'
						forIt: [ b shape box color: Color red.
							b shape rectangle
								if: [ :m | '*' match: m name ] fillColor: Color red;
								"Color certain methods in yellow"
									if: [ :m | 'CREATE*' match: m name ] fillColor: Color yellow.
							b nodes: cls methods.
							b layout grid ].
					b layout verticalLine	"End" ].

			"For the database tables"
			b shape box
				withTextBelow: #name;
				fillColor: Color white;
				borderColor: Color black.
			b
				nodes: (pack classes select: [ :each | each modifiers includes: 'DBTable' ])
				forEach: [ :cls | 
					b shape box
						noBorder;
						fillColor: Color transparent.	"blue "
					b
						node: 'attributes'
						forIt: [ b shape box color: Color blue.
							b shape rectangle fillColor: Color blue.
							b shape rectangle
								if: [ :m | '*' match: m name ] fillColor: Color blue;
								"Color certain attributes in green"
									if: [ :m | 'STRUCTKIND*' match: m name ] fillColor: Color green.
							b nodes: cls attributes.
							b layout grid ].
					b shape box
						noBorder;
						fillColor: Color transparent.
					b
						node: 'methods'
						forIt: [ b shape box color: Color red.
							b shape rectangle
								if: [ :m | '*' match: m name ] fillColor: Color red;
								"Color certain methods in yellow"
									if: [ :m | 'CREATE*' match: m name ] fillColor: Color yellow.
							b nodes: cls methods.
							b layout grid ].
					b layout verticalLine	"End" ].
			b layout grid ].
	b layout grid.
	"Now assign the arrows after all nodes are calculated"
	self allModelPackages
		do: [ :pack | 
			b shape arrowedLine color: Color red trans.
			b shape head color: Color black.
			b edges
				objects: self allMethods;
				connectToAll: [ :m | m queryAllOutgoingInvocations atMethodScope ].
			b shape line color: Color blue trans.
			b edges
				elements: b view elements;
				"Use if allAccesses returns something: 
    source: self allAccesses connectFrom: #from to: #variable."
    					"Use if allAccesses is not working:"
    					source: (pack classes flatCollect: [ :c | c incomingAccesses ]) connectFrom: #from     to: #variable ].	"Draw arrows"
    	"b layout grid."
    	"For the classes"
    	b build.
    	lb := RTLegendBuilder new.
    	lb view: b view.
    	lb addText: 'Visualization of classes extracted from an SAP/ABAP application'.
	lb addColor: Color gray text: 'Class'.
	lb addColor: Color white text: 'Database table'.
	lb addColor: Color blue text: 'Class attribute or Dummy Attribute for DataBase Table (Other color if colored by name)'.
	lb addColor: Color red text: 'Class method (Other color if colored by name)'.
	lb addLineColor: Color blue text: 'Access to attribute'.
	lb addLineColor: Color black text: 'Invocation between methods'.
	lb build.
	b inspect