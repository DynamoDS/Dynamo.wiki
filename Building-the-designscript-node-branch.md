1. After checking out the designscript-node branch, copy the contents of `{reporoot}/extern/DesignScript/Release` into `{reporoot}/bin/Release/`

2. The DesignScript node project requires Revit 2014 installed. Install this if you haven't already.

3. Copy the DesignScriptForDynamoForRevit addin file from `{reporoot}/src/DynamoDesignScript/DesignScriptForDynamoForRevit.addin` to the Revit 2014 addin directory (`C:\Users\{USER_NAME}\AppData\Roaming\Autodesk\Revit\Addins\2014`)

4. Compile DynamoDesignScript project in Release, and the DesignScript node should be available inside of Dynamo.

Note: the debug binaries have not been included in the DesignScript repo in an effort to reduce repo size. If you would like to produce a debug build of the DesignScript node, contact Patrick Tiereny: patrick.tierney@autodesk.com.