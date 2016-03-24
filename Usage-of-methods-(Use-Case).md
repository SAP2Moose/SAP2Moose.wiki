Import a mse model to Moose.

Select all classes you want to analyze.

Click on the folder "Evaluator". Insert the following coding:

"Found on https://www.facebook.com/ObjectProfile/"  
|methods b|  
methods := self flatCollect: #methods.  
b := RTMondrian new.  
b shape rectangle withTextAbove.  
b nodes: self forEach: [ :cls |  
b nodes: cls methods.  
b layout grid.d  
].  
b shape line  
color: (Color red alpha: 0.2); width: 3.  
b edges   
objects: methods;  
connectToAll: [ :m | m queryAllIncomingInvocations atMethodScope ].  
b layout circle .  
b  

Select all coding !

Choose right mouse button "Do it and go".

You should see something like:

![Classes with names and method usages SABP_RTTI](https://github.com/RainerWinkler/Moose-FAMIX-SAP-Extractor/blob/master/wiki_pictures/Classes_with_names_and_method_usages_SABP_RTTI.png)

You can click on the picture and draw the objects to a place where you want to have them.