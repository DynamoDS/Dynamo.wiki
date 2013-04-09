1. After checking out the designscript-node branch, copy the contents of `{reporoot}/extern/DesignScript/Release` into `{reporoot}/bin/Release/`

2. The DesignScript node project requires Revit 2014 installed. Install this if you haven't already.

3. Compile DynamoDesignScript project in Release, and the DesignScript node should be available inside of Dynamo.

Note: the debug binaries (135MB in size) have not been included in the DesignScript repo in an effort to reduce repo size. If you would like to produce a debug build of the DesignScript node, contact Patrick Tiereny: patrick.tierney@autodesk.com.