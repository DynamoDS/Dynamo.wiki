This document explains how to build Dynamo system tests that are compatible with the Revit Test Framework (RTF). If you need more information about RTF, it has [its own repository](https://github.com/DynamoDS/RevitTestFramework). This document documents an example setup project which, when applied to your project, will make it easy to create libraries of system tests for Dynamo.

###The Properties File
If you are not already using a `.props` file for your project, you will need to create one. The properties file will be used to set environment variables that will help to configure your project environment when the project is loaded in Visual Studio. An example properties file looks like this:

### NEED PROPERTIES FILE EXAMPLE

