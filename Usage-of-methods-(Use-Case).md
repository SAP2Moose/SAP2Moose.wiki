## Install the extractor in your SAP system
* Create a new ABAP report with any name that fits to the specific naming conventions
* Change the name after the REPORT keyword to your report name
* Insert the coding of the file "z_moose_extractor.abap" into the source of the report
* Use the file "z_moose_extractor_texts.txt" to create proper Selection Texts and Documentation for the report

## Run the report to extract a model
* Run the report
* Insert SABP_RTTI into the field Package to be analyzed. That is the package of the Runtime Type Services (RTTS) Make shure that Download model to file is selected
* Choose "Usage outside package grouped". This prevents that all classes that use the RTTS are also extracted.
* Run the report
* Save the file to the disk (The extension mse should be added automatically). mse is the container format used to store the model information (It resembles XML). The model itself is in FAMIX.

## Download and install Pharo 5
* Go to [http://pharo.org/download](http://pharo.org/download) to download the virtual machine for your system. Currently you should download Pharo 5
* Unzip to a folder on your computer
* You do not need the Pharo 5 image, you will instead need the Moose 6 image
* You will probably not need the Pharo 4.0 sources as Pharo 5 is meanwhile released and Moose 6 nearto. In case you need then, extract them into the same folder where the Pharo 5 virtual machine is placed

## Download Moose 6
* Go to [http://www.moosetechnology.org/](http://www.moosetechnology.org/) and download an image for Moose 6.
* Unzip to a folder on your computer. If the image is placed in the same folder as the Pharo virtual machine it will be used whenever the machine is started. As it is common to have many images it is advisable to save the image in another folder. In that case a dialogue is shown after starting Pharo to choose the correct image.

You may also install the latest Pharo Image (Development) and download the development version of Moose as described at [http://www.smalltalkhub.com/#!/~Moose/Moose](http://www.smalltalkhub.com/#!/~Moose/Moose).

## Start Moose 6
* Go to the folder with the Pharo virtual machine and execute the file Pharo.exe
* Choose the image for Moose you want to use
* Click with the left mouse button on the desktop and choose Moose -> Moose Panel

## Import a mse file to Moose.
* Click on the upper right corner on the icon where MSE is written above
* Pharo 5 is still a development version. So dumps may occur quite often. You may safe a actual image by clicking with the left mouse button on the desktop and choosing save. So you will use less work in that case.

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

Select all coding ! Only the selected part of the coding will be executed.

Choose right mouse button "Do it and go".

You should see something like:

![Classes with names and method usages SABP_RTTI](https://github.com/RainerWinkler/Moose-FAMIX-SAP-Extractor/blob/master/wiki_pictures/Classes_with_names_and_method_usages_SABP_RTTI.png)

You can click on the picture and draw the objects to a place where you want to have them.

![Classes with names and method usages SABP RTTI adapted](https://github.com/RainerWinkler/Moose-FAMIX-SAP-Extractor/blob/master/wiki_pictures/Classes_with_names_and_method_usages_SABP_RTTI_adapted.png)

The name of the method will be displayed when you move the mouse over one of the small boxes.