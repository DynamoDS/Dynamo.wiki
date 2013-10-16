The Dynamo Test Framework is designed to allow the running of NUnit test cases. It uses a python script to automatically generate Revit journal files. When run, these journal files handle opening a specified model, instigating the testing plugin, and running the test. This document outlines the components of the Dynamo Test Framework and provides examples of how to run NUnit tests against Revit from the command line.


## The Python Script

RunRevitTests.py is a python script which handles the parsing of the input file, the creation of journal files, and the running of Revit using those journal files. To run the script from the command line you can call:

    python RunRevitTests.py -i MyTestInput.xml -r MyTestResults.xml

## The Input File

The input file is used to specify parameters for one or several tests. The inputs specified in this file will become replacements in a template journal file that is used to start Revit.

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

#### tests
The root node of the input file. Use the _pluginClass_ parameter to specify the class implementing the IExternalCommand interface, and the _pluginGUID_ which uniquely identifies the plugin in the addin file.

#### testAssemblies
The root node for all test assemblies.

#### testAssembly
An individual test assembly. Creating multiple test assemblies allows you to call test cases from different .dlls. The "name" attribute is the relative path to the desired assembly.

#### testFixture
The name of a test fixture to find within the specified assembly. In NUnit, this is a class with the [TestFixture] attribute.

#### test
An NUnit test case. Use the _name_ attribute to specify the name of the test case. Use the _runDynamo_ attribute to specify whether Dynamo is required for the test. Use the _modelPath_ attribute to specify a model to be open prior to running the test.

## The Journal File

When the input file is parsed, the tests are run individually. For each test run, the python script automatically generates a journal file to run Revit. The template for the journal file looks like this:

    '
    Dim Jrn
    Set Jrn = CrsJournalScript
    Jrn.Command "StartupPage" , "Open this project , ID_FILE_MRU_FIRST"
    Jrn.Data "MRUFileName"  , "$modelName"
    Jrn.RibbonEvent "Execute external command:$pluginGUID:$pluginClass"
    Jrn.Data "APIStringStringMapJournalData", 5, "testName", "$testName", "fixtureName", "$fixtureName",      "testAssembly", "$testAssembly", "resultsPath", "$resultsPath", "runDynamo","$runDynamo"
    Jrn.Command "SystemMenu" , "Quit the application; prompts to save projects , ID_APP_EXIT"
    Jrn.Data "TaskDialogResult", "Do you want to save changes to empty.rfa?", "<unknown>", "IDNO"

Everywhere you see text like _$resultsPath_, that text will be replaced with values specified in the input file. Basically, this journal file is instructing Revit to:

1. Open a model.
2. Execute an external command.
3. Send a dictionary of data to the plugin.
4. When the plugin is done executing, quit the application and select "No" on the save dialogue.

## The Tests

## The Addin File
In our source, you'll see that the Dynamo\test\revit folder contains an addin file called DynamoTestFramework.addin. In order that tests can be isolated with journaling, Revit will only load addins that are in the same file as the journal file launching Revit. If the addin isn't there, you'll get an exception when the journal attempts to run saying something to the effect of "Journal can not be run to completion." This is because the journal file is specifying to initiate a plugin which hasn't been loaded.