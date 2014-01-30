The Dynamo Revit Testing Framework is designed to allow the running of NUnit test cases on Revit. It uses a python script to automatically generate Revit journal files. When run, these journal files handle opening a specified model, instigating the testing plugin, and running the specified test. This document outlines the components of the Dynamo Revit Test Framework and provides examples of how to run NUnit tests against Revit from the command line.

##Setup
In order for the test framework to run, you'll need both python and revit in your system's PATH. The python script responsible for running the tests starts Revit as a subprocess by simple calling "Revit someJournal.txt".

## Python Script

RunRevitTests.py is a python script which handles the parsing of the input file, the creation of journal files, and the running of Revit using those journal files. To run the script from the command line you can call:

    python RunRevitTests.py -i MyTestInput.xml -r MyTestResults.xml

## Input File

The input file is used to specify parameters for one or several tests. The inputs specified in this file will become replacements in a template journal file that is used to start Revit.

Here's an example input file:

```xml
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
```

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

## Journal File

In order to isolate tests from one another, the python script executes each test as a separate shell process. For each test run, the python script automatically generates a journal file to run Revit. The template for the journal file which is located in Dynamo\src\DynamoTestFramework looks like this:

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
3. Send a dictionary of data to the external command.
4. When the external command is done executing, quit the application and select "No" on the save dialogue.

The automatically generated journal file and the journal files generated during the test run are cleaned up when the test completes.

## Tests

The tests are written like any NUnit test, but because we are running on top of Revit there are some additional considerations. The only assumption that you can make at test start is that the model you specified in the input file has been opened, and if you chose to run the test with Dynamo, that Dynamo has started. If your testing logic requires a transaction, and you are not running on top of Dynamo, you must handle the opening, committing, and rollback of the transaction within the test. The following example shows a test which simply creates a reference point and verifies that the point was successfully created in the document:

```csharp
[Test]
public void CanCreateAndDeleteAReferencePoint()
{
    // Notice the use of the RevitData class which has two static properties 
    // which store references to the application and to the document.
    using (var trans = new Transaction(RevitData.Document.Document, "CreateAndDeleteAreReferencePoint"))
    {
       trans.Start();

        var fails = trans.GetFailureHandlingOptions();
        fails.SetClearAfterRollback(true);
        trans.SetFailureHandlingOptions(fails);

        var rp = dynRevitSettings.Doc.Document.FamilyCreate.NewReferencePoint(new XYZ());

        var ef = new ElementClassFilter(typeof(ReferencePoint));
        var fec = new FilteredElementCollector(dynRevitSettings.Doc.Document);
        fec.WherePasses(ef);
        Assert.AreEqual(1, fec.ToElements().Count());

        RevitData.Document.Document.Delete(rp);
        trans.Commit();
    }
}
```
## Results

The results from individual test cases are aggregated into the nunit results xml file specified on the command line. This results file is a proper nunit results file and should be able to be parsed as such by continuous integration systems like Jenkins, etc. CAUTION: The python script will delete any existing results file of the same name before starting the test runs, so if you want to save the results of a previous test run, rename or move the results file.

## Addin File
In our source, you'll see that the Dynamo\test\revit folder contains an addin file called DynamoTestFramework.addin. In order that tests can be isolated with journaling, Revit will only load addins that are in the same file as the journal file launching Revit. If the addin isn't there, you'll get an exception when the journal attempts to run saying something to the effect of "Journal can not be run to completion." This is because the journal file is specifying to initiate a plugin which hasn't been loaded. You will also see the DynamoStarter.addin file. This addin will initialize the DynamoStarter plugin which is an entry point to the test framework, providing dynamic loading of assemblies such that reload is not required. The DynamoStarter plugin will pass through the data supplied in your journal file to the DynamoRevit plugin.

## Visual Studio Integration
One significant drawback to unit testing on Revit is that, even with a kick-ass framework like the Dynamo Revit Test Framework, you are not able to launch tests directly from visual studio as you would be able to using ReSharper. With a couple of batch files, two Visual Studio External commands and some hot keys, we can come pretty close though. Located in the Dynamo Revit Test Framework folder are two batch files:

    RunSingleTestByName.bat
    RunFixtureByName.bat

As their names suggest, one if for running a single test by name, and the other is for running an entire fixture of tests by name. Both batch files take an input argument, the name, which will be supplied by the VS external command.

These instructions show you how to register an external command in visual studio, setup a hotkey to use the command, and connect with the Dynamo Test Framework to run tests right from visual studio. The following procedure will need to be repeated for both batch files in order to have commands for running both fixtures and individual tests.

1. Register an External Command in Visual Studio by selecting Tools -> External Tools.
2. Select Add and give your tool a name like "Run Revit Test By Name".
3. Fill in the fields as follows:

    Command: 
    This is the path to the batch file. Change this path the location of this batch file in your local repo. Here's what mine looks like:

        C:\Users\Ian\Documents\Dynamo\test\revit\RunSingleTestByName.bat

    Arguments:
    There is one command line argument to the batch file and it's a VS parameter which takes the currently selected text.

        $(CurText)

    Initial Directory:
    Change this out with the location of the folder containing your tests input file - mine looks like this:

        C:\Users\Ian\Documents\Dynamo\test\revit\

4. Select "Use Output window"
5. Select Ok.

To setup a hotkey for your external command:

1. Go to Tools -> Customize -> Keyboard
2. Find your external command by using the "Show commands containing:" box. External commands are called "Tools.ExternalCommandXXX" where XXX is the number of your tool in the list of commands. Select your command in the list.
3. Assign a hot key. I use Ctrl+Alt+Shift+T to run single tests and Ctrl+Alt+Shift+F to run a fixture.
4. Select Ok.
5. To run your command, double click on the name of revit test or the fixture to select the name and hit the hotkey representing the test to run.

When testing is complete, the generated test result file will open in whichever application is set to handle xml files. By setting VS to handle xml file viewing, you can have a seamless experience with test launching from VS and the results being viewable there as well.