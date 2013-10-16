The Dynamo Test Framework is designed to allow the running of NUnit test cases. It uses a python script to automatically generate Revit journal files. When run, these journal files handle opening a specified model, instigating the testing plugin, and running the test. This document outlines the components of the Dynamo Test Framework and provides examples of how to run NUnit tests against Revit from the command line.


## The Python Script

RunRevitTests.py is a python script which handles the parsing of the input file, the creation of journal files, and the running of Revit using those journal files. To run the script from the command line you can call:

    >python RunRevitTests.py -i MyTestInput.xml -r MyTestResults.xml

## The Journal



## The Input File

Here's an example input file:

    <?xml version="1.0" encoding="utf-8"?>
    <tests pluginClass='Dynamo.Tests.DynamoTestFramework' pluginGUID='487f9ff0-5b34-4e7e-97bf-70fbff69194f'>
	<testAssemblies>
		<testAssembly name="DynamoRevitTester.dll">
			<testFixture name="MeasureTests">
				<test name="GetSurfaceDomain" runDynamo="True" modelPath=".\GetSurfaceDomain.rvt"/>
			</testFixture>
		</testAssembly>
	</testAssemblies>
    </tests>
## The Tests