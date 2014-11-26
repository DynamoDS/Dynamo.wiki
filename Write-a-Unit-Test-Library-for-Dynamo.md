This article provides all the information you need to create unit tests for your Dynamo library. Dynamo uses the [NUnit framework](http://www.nunit.org/) for all of its unit testing. Additionally, the [Revit Test Framework](https://github.com/DynamoDS/RevitTestFramework) has been developed to enable unit testing on top of Revit.

There are two types of tests that you will find in the Dynamo project, and which you might want to make for your library, unit tests and system tests. Unit tests test small "units" of code, like methods, while system tests test the entire system similar to the way in which a user would use it. System tests typically create a Dynamo session, open a Dynamo file, evaluate it, and ensure that the returned results are what you'd expect.

There are thousands of tests available in the Dynamo source if you need to see how to write a test. For example, CoreNodesTests contains unit tests for Dynamo's core node library. WorkflowTests contains unit tests for some of Dynamo's samples.

###Test Libraries
Several libraries are provided with Dynamo which contain base classes and utility methods to facilitate testing.

- TestServices - Contains the base class for Dynamo unit tests.
- SystemTestServices - Contains the base class for Dynamo system tests.

###Base Classes
Several base classes are provided to facilitate writing tests for Dynamo. Using these base classes means you don't have to worry about things like initializing Dynamo and its geometry library for units tests, or providing access to the Dynamo workspace in system tests.

- GeometricTestBase - For unit tests that can use the geometry library.
- SystemTestBase - For system tests that start Dynamo and can use .dyn files.
- RevitNodeTestBase - For unit tests, runnable on Revit through [RTF](https://github.com/DynamoDS/RevitTestFramework).
- RevitSystemTestBase - For system tests, runnable on Revit through [RTF](https://github.com/DynamoDS/RevitTestFramework).

