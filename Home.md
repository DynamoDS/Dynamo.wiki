# Welcome to the Dynamo wiki!

## Goal of this Project

Dynamo is a visual programming environment originally built for Building Information Modeling (BIM), but you can use it for most anything.  Dynamo extends and enhances the capabilities of Revit with the abstracted data and logic of a graphical algorithm editor.

Dynamo is an open source project - allowing developers and designers to become actively involved in improving or extending the tools.  

### Getting Started

[Download Dynamo](http://dynamobim.org/download/)  
[Learn Dynamo](http://dynamobim.org/learn/)

### Develop Dynamo

[Development Tutorial](https://github.com/ikeough/Dynamo/wiki/Getting-Started-with-Dynamo-Development)  
[Signing Installers](https://github.com/DynamoDS/Dynamo/wiki/Signing-and-Uploading-Installers)  
[Revit Test Framework (RTF)](https://github.com/DynamoDS/Dynamo/wiki/Revit-Test-Framework-(RTF))  
[Coding standards](https://github.com/ikeough/Dynamo/wiki/Coding-Standards)  
[Library development with ZeroTouch](https://github.com/DynamoDS/Dynamo/wiki/Zero-Touch-Plugin-Development)  
[How to integrate Dynamo with another host](https://github.com/DynamoDS/Dynamo/wiki/Integration-Guide)


### How to Install a (relatively) Stable Version

Upon building the solution, all binaries are copied to {reporoot}/bin.  These binaries will work for Vasari Beta 2, Revit 2013, and 2014.  You can put these wherever you'd like, just remember where you've put them!  

Like all Revit or Vasari plug-ins, a .addin must be provided to the application such that it can find the plug-in assembly at startup.  A template for such a .addin file is found at {reporoot}/src/DynamoRevit/addins/DynamoForRevit.addin.  You can edit this document to match where you've placed your binaries (including DynamoRevitDS.dll).

Finally, place your .addin file where Revit or Vasari can find it.  For Revit, place the .addin file in:

    C:\Users\%username%\AppData\Roaming\Autodesk\Revit\Addins\201[3/4]

For Vasari, place the .addin file in:

    C:\Users\%username%\AppData\Roaming\Autodesk\Vasari\2013