1. Using SharpDevelop IDE 4.2.
 
2. Install  Microsoft F# CTP 2.0.0.0, which is a F# interactive with .Net 4.
 
3. Install IronPython.
 
4. Copy these three files to Dynamo\bin\Debug: in \packages dir: helix3d, kinect and miconvexhull 
 
5. Ensure all the necessarily references are correct, e.g. RevitAPI.dll, RevitAPIUI.dll, IronPython.dll and Microsoft.Scripting.dll.
 
6. Build the solution in SharpDevelop. There might be error while the 1st build, read the error massage to see any file is missing. My message was some files couldn't be copied, so I manually copy those file to the directory mentioned in the error massage. (you can find those file in the Package Folder)
 
7.Click Build again in the SharpDevelop, after copied those missed files to the directory. It should compile the code without error but still having some warnings, ignore those warnings)  
 
8. Pick up those files in Dynamo\bin\Debug and those file in DynamoRevit\bin\Debug together into a folder named as Dynamo(My directory is C:\VasariWIP\Revit_2013\Dynamo). 
 

![file list](http://api.ning.com/files/PAEnmAhjOZxuTYzNHSLPVQyyNzWHWkq6PX1aCK7xrI9gI2J2dxx0vuSBRM8fwYbx*NdVl9b5MMtViK8Rs7y8OSxDoauB2gdz/ListofFiles.JPG)

9. Ensure the .addin file points to the directory of the Dynamo folder, you can find the .addin file in C:\ProgramData\Autodesk\REVIT\Addins\2013. The content of the .addin file should look like this:
 
![addin](http://api.ning.com/files/PAEnmAhjOZwyCBy-iRGnSFAVtg7-gNeDQw-jtazLD1MZjz5iJpd1008HAdxrmAG9Wi8HFcI-X4BWxo*LsUXKo4jnDztg3Qjh/ContentinAddinfile.JPG)

you can use NotePad to edit and change the file extension to .addin later on after save.
 
10. Start Revit, Dynamo should able to load. 

Thanks to Mike Chan for Documenting the process!
