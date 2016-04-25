## Complete use case

This is a complete description on how to install and use the extractor to display a diagram with usages of methods:

[Usage of methods (Use Case)](https://github.com/RainerWinkler/Moose-FAMIX-SAP-Extractor/wiki/Usage-of-methods-(Use-Case))

### Further use cases 

A diagram with usages of methods and accesses to attributes:

[Usage of methods and attributes (Use Case)](https://github.com/RainerWinkler/Moose-FAMIX-SAP-Extractor/wiki/Usage-of-methods-and-attributes-(Use-case))

A diagram where the classes are grouped by packages and usages of methods and accesses to attributes are shown:

[Usage grouped by packages (Use Case)](https://github.com/RainerWinkler/Moose-FAMIX-SAP-Extractor/wiki/Usage-grouped-in-packages-(Use-Case))

### Add this diagrams to the context menu in Moose
Either follow the guideline on http://agilevisualization.com/ in the Book outline Part III - Applications 4. Analyzing Software using Moose 7. Reusing visualization.

Or download the scripts from this page from Smalltalk Hub by entering this script to the playground and perform Do it and Go (after selecting it completely):

    Gofer new
        smalltalkhubUser: 'RainerWinkler' project: 'RW_Test_Visualizations_1';
        package: 'Famix-Extensions';
        load.

Select Classes, make right click Visualize -> Dependencies 1 and Dependencies 2 ... Some coloring is hard coded there so you may open the system browser, find the class "FAMIXClassGroup" and adapt for instance the method "view_Method_Usage_2".