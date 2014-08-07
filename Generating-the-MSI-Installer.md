Dynamo's installer (as of August, 8th, 2014) is a self-contained executable. We have recently added another installer project to the Dynamo repository which allows you to generate an .msi to install Dynamo. The msi installer is created using the WIX Toolset[http://wixtoolset.org/]. You must install this in order to build the installer project.

The project will only harvest files from the main "Release" directory. So the build order for the project should be as follows

1. Dynamo.All.2012.sln - Master (to get assets for Revit 2014)
2. Dynamo.All.2012.sln - Revit2015 (to get assets for Revit 2015)
3. Install.sln 

In order to build the Install project would will need to define the following environment variables:

DYNAMO_BASE - This is the path to the Dynamo repository on your machine.
DYNAMO_HARVEST_PATH - This is a folder where the installation files will be staged prior to building the installer.
DYNAMO_MIGRATION_NODES_PATH - This is a path to the directory which contains the common custom nodes used for migrations.
DYNAMO_SAMPLES_PATH - This is a path to the samples to be included with the installer.
DYNAMO_REVIT_SIGN_TOOLS - This is the path to a folder which contains the signing tools used to generate a signature file for verifying Dynamo as a Revit internal addin.

