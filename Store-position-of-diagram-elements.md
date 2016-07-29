The diagrams are often very complex. It is therefore often needed to move elements to get a more readable layout.

It is now possible to store this positions and to use it while displaying the diagram "RW Method Usages in Packages".

This is a beta version that is currently under development. Please give feedback. Some functions are still missed: Unwanted views have to be deleted manually in the inspector. If a new model has new classes, attributes and methods, this may cause problems. Also it is assumed, that classes have unique names, this may not be true in all models, as the SAP Extractor uses FAMIX classes also for database tables.

![](https://raw.githubusercontent.com/RainerWinkler/Moose-FAMIX-SAP-Extractor/master/wiki_pictures/ExplanationVisualization2.png)

For this the [RW-Moose-Diagram](http://smalltalkhub.com/#!/~RainerWinkler/RW-Moose-Diagram/) has to be loaded to the current Pharo image.

All required actions are described in the documentation of class RWDiagramEditor:

`Manage reading and modifying positions and other features in applications that use diagrams based on RTMondrian.`


`Data can be read and stored to different views:`
`(RWDiagramEditor uniqueInstance) view: 'MyView'.`
`To store positions call:`
`Open an inspector on the view of the inspected RTMondrian. Then perform:`
`(RWDiagramEditor uniqueInstance) rememberRTView: self`

`To create a new diagram using the stored position use:`
`(RWDiagramEditor uniqueInstance) readPositions.`
`To inactivate the logic call: `
`(RWDiagramEditor uniqueInstance) inActive.`

`For logging to Transcript you may use:`
`(RWDiagramEditor uniqueInstance) logReadToRTMondrian: true.`