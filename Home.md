# Welcome to the Dynamo wiki!

## Goal of this Project

### Definitions
### Terminology

## How to Get Started

### Tutorials

[Development Tutorial](https://github.com/ikeough/Dynamo/wiki/Getting-Started-with-Dynamo-Development)

### Node Documentation

* [Analysis Nodes](wiki/CategoryAnalysis)
* [Boolean Nodes](wiki/CategoryBoolean)
* [List Nodes](wiki/CategoryList)
* [Logic Nodes](wiki/CategoryLogic)
* [Miscellaneous Nodes](wiki/CategoryMiscellaneous)
* [Measurement Nodes](wiki/CategoryMeasurement)
* [Primitive Nodes](wiki/CategoryPrimitives)
* [Revit Nodes](https://github.com/ikeough/Dynamo/blob/master/docs/distrib/nodes/CategoryRevit.md)

### Sample Files

## How to Install a (relatively) Stable Version From Source

###Manually###

Upon building the solution, all binaries are copied to {reporoot}/bin.  These binaries will work for Vasari Beta 2 or Revit 2013.  You can put these wherever you'd like, just remember where you've put them.  

Like all Revit or Vasari plug-ins, a .addin must be provided to the application such that it can find the plug-in .dll at startup.  A template for such a .addin file is found at {reporoot}/src/DynamoRevit/DynamoForRevit.addin.  You can edit this document to match where you've placed your binaries (including DynamoRevit.dll).

Finally, place your .addin file where Revit or Vasari can find it.  For Revit, place the .addin file in:

    C:\Users\%username%\AppData\Roaming\Autodesk\Revit\Addins\2013

For Vasari, place the .addin file in:

    C:\Users\%username%\AppData\Roaming\Autodesk\Vasari\2013

###By Auto-generating an Installer###

If you're feeling adventurous, you can also auto-generate an installer.  This is done by first building the source (Release or Debug) version using Visual Studio.  This will copy all of the binaries (and pdbs, etc) into {reporoot}/bin.  Upon doing this, navigate to {reporoot}/scripts/install.  Inside, you will find .bat files that will generate the installers for you.  

If the script has succeeded, you will find the installers in:

    {reporoot}/scripts/install/Installers

## Building Dynamo with SharpDevelop
### [Building with SharpDevelop](https://github.com/ikeough/Dynamo/wiki/Building-Dynamo-with-SharpDevelop)