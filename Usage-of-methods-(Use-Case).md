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

![Usage of Methods](https://lh3.googleusercontent.com/wkBAwegsqCTfRECrOifopnrK8D9rvyO0lXnNMoENGWvPnUKwKk9j8georbFNlcFQL5foDIMjt_kmLTNqQA-PNoqoZdar0r9OfAQgTKeDzyJg-zWqkEBw9IVNO0FiYkMzRyUgqxU3wtZaDS1jwJGra2O7AZdkJoDIjVilUyyVy1Qj4hfv6UFEsoHUJuN_z42g5S13igQY3pBUawYZnEchZ4aosNOuO-3j7vWzbjuY3HXcHvpP3wOr0vJwBhzj1e_U1uElvsCqNzirI5J-L6apcHCW-krB6r0PSki1gz-ErtCjxgvBIRLUUJYgJ8gSI1WsdQWdGdzUUIjLR8wlHyh9sHSdRTfiSDdiOu9P9_yZp9n8ChMk7k2NqGdoI4-9BHtVRmrtUUx1yeSoq21tgXxqMUQvRY3RN34lr_SAPkNSBdwHhNW87XNRIrwPY2OYEX-go3SgqFL6ugwaT4gSIs8cnR33VLiXM1g_Z49nFcXI3ybolRAJNeZ1hjHLWJKIOMCL68ZNtLtBpQ95a1gzWOAF0jV0kVOgDcs_7Eft8xE7NKpKiZKXHkbnM8MbjnYhNv-F1QVP=w1682-h911-no)

You can click on the picture and draw the objects to a place where you want to have them.