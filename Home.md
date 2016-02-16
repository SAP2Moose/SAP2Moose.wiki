Welcome to the Moose-FAMIX-SAP-Extractor wiki!

Please visit http://www.moosetechnology.org/ for an overview what can be done using an extracted FAMIX mse model.

An example: A simple system attraction diagram contains global and local classes, methods and attributes that I created on a test system. Some belong to the Moose FAMIX extractor. In Moose the name of the components are displayed if the mouse is moved over them.


![A simple system attraction diagram contains global and local classes, methods and attributes that I created on a test system. Some belong to the Moose FAMIX extractor.](https://lh3.googleusercontent.com/lt_SoKkFMxUzTAOPR-8vWKpFpN9enXfzs0k8grlyMSd70230jwzC_yQeeit7d9eOe3dPSPmb9WkFIDX6Kp9g1ihY-jISyPHZjgJJlS0M4DzKYkF9zlUHbGVgbFw3TwpUkGsSFGUPJXkrjvOKSMnFSFwthyA6Oaqc3JLEqcQ9PC4NdlzOZ73n0d41UDTZh3NneCf_Yekw9AZ2_YrRoHohA35215oT7sf3QJ7Uz4quGIbOAo87psw7cVJ9qpxP9umctkTrhBZ__XMY99pLk1PFrqjjz7tKLga27keX3IiB0sYt-IZ_HmzpzSuP9gt85NJkVD3cvMyDexi5zbxSZs084cxlRkrL5ovZJEMZdIvXNou9_qEqE_sNI6B1LiS7ep8bI-NmfMRKLldPbIOkA9xUOa5B4kqubWsc2aEBpeKIo8q-CKAHRpDthGAhvt9WxzNuydnXtcStNHM1L35LC48_x2G3Mg_zJMKBzNtuKRJreZXQIBO1gIlv9QdcWRqU4SxQjhj6lSvcay51LjoyuVkgDhgPI1UDq5OpuBjN4guU5JDNlwtAhTcYHThz4sowlPuOJOI2=w569-h523-no)

The solution consist of four parts:

ABAP Include Z_MSE - An Include with classes to build an export a FAMIX model in Moose mse format.

ABAP Include Z_FAMIX - An Include with classes to build a FAMIX model. Requires Include Z_MSE to be included in the using program.

ABAP Include Z_SAP_2_FAMIX - An Include with classes to map SAP components to the FAMIX model. Requires Z_FAMIX and Z_MSE to be included in the using program

ABAP Report Z_MOOSE_EXTRACTOR - Requires both includes to work. Contains an example of an extraction coding focused on ABAP Coding. Shall not use Z_FAMIX but objects from Z_SAP_2_FAMIX when analysing components.

During the early development phase the includes Z_MSE, Z_FAMIX and Z_SAp_2_FAMIX are not stored separately in the moment, but only marked as such in the coding. This simplifies development.

The coding is developed using ABAP 7.40 syntax. An adoption to older ABAP relases should be possible with some efforts. As ABAP 7.40 has many powerfull new statements, developing for older ABAP releases would significantly slow down the development.

