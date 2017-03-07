#Requirements
##1	Extract SAP Objects
###1.1	Extract ABAP Objects
####1.1.1	Selection of Objects
SAP_2_FAMIX_3		Select all components in a package and the sub packages of this package

SAP_2_FAMIX_44		Allow to select only specific objects and all using objects

SAP_2_FAMIX_46		Allow to select only specific objects and all used objects

SAP_2_FAMIX_48		Allow to select all using objects

SAP_2_FAMIX_47		If no dummy class is specified in case a using class is not in the initial selection, analyze this classes also

####1.1.2	Extract Classes from Dictionary	
#####1.1.2.1	ABAP Classes, methods and parameters	
SAP_2_FAMIX_1		Extract classes from Dictionary	

SAP_2_FAMIX_6		Map ABAP classes to FAMIX.Class	

SAP_2_FAMIX_59		Mark the FAMIX Class with the attribute modifiers = 'ABAPGlobalClass'	

SAP_2_FAMIX_39		Map all inheritances between classes in selected packages to FAMIX.Inheritance	

SAP_2_FAMIX_40		Map all interface implementations of interfaces in selected packages by classes of selected packages by FAMIX.Inheritance
	
SAP_2_FAMIX_9		Extract methods of classes
	
SAP_2_FAMIX_15		Map methods of classes to FAMIX.Method
	
SAP_2_FAMIX_41		Fill the attribut signature of FAMIX.METHOD with the name of the method (So that the name is displayed in diagrams like System Attraction)

SAP_2_FAMIX_11		Extract attributes of classes	

SAP_2_FAMIX_13		Mapp attributes of classes to FAMIX.Attribute	
		Interfaces	
SAP_2_FAMIX_64		Methods that implement an interface are used by the interface method	
	
SAP_2_FAMIX_65		Provide option to exclude usage of all interfaces that are in SAP namespace. Thus classname starts with neither 'Y', 'Z', '/' (This prevents selecting too much if the selection contains an exception class)
		
####1.1.3	Common logic in case objects are used by classes	
SAP_2_FAMIX_21		If a component is used by a class that is not selected, add this class to the model
	
SAP_2_FAMIX_35		Add a usage to a single dummy class OTHER_SAP_CLASS with parent package OTHER_SAP_PACKAGE if required by a parameter for usage by every kind of object
	
SAP_2_FAMIX_63		Add a usage to a single dummy class OTHER_SAP_CLASS if required by a parameter
	
SAP_2_FAMIX_22		Do not assign classes that included due to usage to a package	

SAP_2_FAMIX_23		If a component is used by a class that is not selected, add the using methods to the model (Therefore some methods may not be included in the model)

SAP_2_FAMIX_36		Add a usage to a single dummy method OTHER_SAP_METHOD if required by a parameter	
			
####1.1.4	Usage of ABAP Classes	
SAP_2_FAMIX_17		Determine usage of class methods by programs and classes
	
SAP_2_FAMIX_24		Map usage of ABAP class methods by methods of classes to FAMIX.Invocation	

SAP_2_FAMIX_19		Determine usage of class attributes by programs and classes	

SAP_2_FAMIX_26		Map usage of ABAP class attributes by methods of classes to FAMIX.Invocation	
			
			
			
#####1.1.4.1	ABAP Interfaces, methods and parameters	
SAP_2_FAMIX_2		Extract interfaces
	
SAP_2_FAMIX_7		Map ABAP Interfaces to FAMIX.Class
	
SAP_2_FAMIX_60		Mark the FAMIX Class with the attribute modifiers = 'ABAPGlobalInterface'
	
			
SAP_2_FAMIX_8		Set the attribute isInterface in case of ABAP Interfaces
	
SAP_2_FAMIX_10		Extract methods of interfaces	

SAP_2_FAMIX_16		Map methods of interfaces to FAMIX.Method	

SAP_2_FAMIX_42		Fill the attribut signature of FAMIX.METHOD with the name of the method	

SAP_2_FAMIX_12		Extract attributes of interfaces
	
SAP_2_FAMIX_14		Mapp attributes of interfaces to FAMIX.Attribute	
			
####1.1.5	Usage of Interfaces	
SAP_2_FAMIX_18		Determine usage of interface methods by programs and classes
	
SAP_2_FAMIX_25		Map usage of ABAP interface methods by methods of classes to FAMIX.Invocation
	
SAP_2_FAMIX_20		Determine usage of interface attributes by programs and classes	

SAP_2_FAMIX_27		Map usage of ABAP interface attributes by methods of classes to FAMIX.Invocation	
			
			
####1.1.6	Database tables	
SAP_2_FAMIX_53		Extract database tables	

SAP_2_FAMIX_54		Map database tables to FAMIX Class
	
SAP_2_FAMIX_58		Mark the FAMIX Class with the attribute modifiers = 'DBTable'	

SAP_2_FAMIX_56		Add a dummy attribute with the name of the table	

SAP_2_FAMIX_55		Determine Usages of database tables by class methods	

SAP_2_FAMIX_57		Model usages of database tables by a an access to the dummy attribute of the modelled FAMIX Class	
			
			
			
			
####1.1.7	ABAP Programs	
SAP_2_FAMIX_4		Extract programs
	
SAP_2_FAMIX_5		Map program to FAMIX.Module
	
			
#####1.1.7.1	Class and Interfaces in Programs	
			
SAP_2_FAMIX_28		Determine local classes in programs
	
SAP_2_FAMIX_30		Map local classes of programs to FAMIX.Class	

SAP_2_FAMIX_61		Mark the FAMIX Class with the attribute modifiers = 'ABAPLocalClass'	

SAP_2_FAMIX_31		Assign local classes to a container of type FAMIX.Module with the name of the program	
			
			
			
SAP_2_FAMIX_29		Determine local class methods in programs	

SAP_2_FAMIX_32		Map local methods to the FAMIX.Method	

SAP_2_FAMIX_33		Set the attribute parentType of FAMIX.Method for local methods to the name of the local class	

SAP_2_FAMIX_43		Fill the attribut signature of FAMIX.METHOD with the name of the method	

SAP_2_FAMIX_37		Determine local inheritances of classes	

SAP_2_FAMIX_38		Map local inheritances of classes to FAMIX.Inheritance	
			
##2	Model	
SAP_2_FAMIX_52		Do not add attributes twice if they are added with identical attributes	
			
			
			
			
			
##3	Checks	
			
SAP_2_FAMIX_49		Return a message if the attribute parent package occurs more than once	
			
SAP_2_FAMIX_50		Return a message if the attribute name occurs more than once	

SAP_2_FAMIX_51		Return a message if the attribute name is empty	

SAP_2_FAMIX_62		Return a message if a class has no parent package assigned	

