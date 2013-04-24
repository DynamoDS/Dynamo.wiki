# Welcome to the Dynamo wiki!

## Goal of this Project

The goal of Dynamo is to provide a powerful visual programming environment for Revit and Vasari.  These tools are already parametric as such, but the aim of the project is to make work with that parametricism while also providing the kind of constructs and data manipulation capabilities seen in tools like Autodesk Maya or McNeel's Grasshopper.  

Further, this project aims to be as open as possible - allowing active developers to become involved in improving or extending the tool.

## How to Get Started

### Tutorials

[Development Tutorial](https://github.com/ikeough/Dynamo/wiki/Getting-Started-with-Dynamo-Development)

### Coding standards

[Coding standards](https://github.com/ikeough/Dynamo/wiki/Coding-Standards)

### Node Documentation

* [All Nodes](https://github.com/ikeough/Dynamo/tree/master/doc/distrib/nodes)
* [Analysis Nodes](https://github.com/ikeough/Dynamo/tree/master/doc/distrib/nodes/CategoryAnalysis.md)
* [Boolean Nodes](https://github.com/ikeough/Dynamo/tree/master/doc/distrib/nodes/CategoryBoolean.md)
* [List Nodes](https://github.com/ikeough/Dynamo/tree/master/doc/distrib/nodes/CategoryList.md)
* [Logic Nodes](https://github.com/ikeough/Dynamo/tree/master/doc/distrib/nodes/CategoryLogic.md)
* [Miscellaneous Nodes](https://github.com/ikeough/Dynamo/tree/master/doc/distrib/nodes/CategoryMiscellaneous.md)
* [Measurement Nodes](https://github.com/ikeough/Dynamo/tree/master/doc/distrib/nodes/CategoryMeasurement.md)
* [Primitive Nodes](https://github.com/ikeough/Dynamo/tree/master/doc/distrib/nodes/CategoryPrimitives.md)
* [Revit Nodes](https://github.com/ikeough/Dynamo/tree/master/doc/distrib/nodes/CategoryRevit.md)
* [DesignScript Node](https://github.com/ikeough/Dynamo/wiki/Designscript-node)

## How to Install a (relatively) Stable Version

###Manually###

Upon building the solution, all binaries are copied to {reporoot}/bin.  These binaries will work for Vasari Beta 2 or Revit 2013.  You can put these wherever you'd like, just remember where you've put them.  

Like all Revit or Vasari plug-ins, a .addin must be provided to the application such that it can find the plug-in .dll at startup.  A template for such a .addin file is found at {reporoot}/src/DynamoRevit/DynamoForRevit.addin.  You can edit this document to match where you've placed your binaries (including DynamoRevit.dll).

Finally, place your .addin file where Revit or Vasari can find it.  For Revit, place the .addin file in:

    C:\Users\%username%\AppData\Roaming\Autodesk\Revit\Addins\2013

For Vasari, place the .addin file in:

    C:\Users\%username%\AppData\Roaming\Autodesk\Vasari\2013

###By Auto-generating an Installer###

If you're feeling adventurous, you can also generate an installer.  This is done by first building the source (Release or Debug) version using Visual Studio.  This will copy all of the binaries (and pdbs, etc) into {reporoot}/bin.  Upon doing this, navigate to {reporoot}/scripts/install.  Inside, you will find .bat files that will generate the installers for you.  

If the script has succeeded, you will find the installers in:

    {reporoot}/scripts/install/Installers

## Building Dynamo with SharpDevelop
### [Building with SharpDevelop](https://github.com/ikeough/Dynamo/wiki/Building-Dynamo-with-SharpDevelop)