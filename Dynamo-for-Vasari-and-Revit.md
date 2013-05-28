![Splash](http://buildz.info/downloads/wikiHelp/2013-04-04_1456.png)
Dynamo is a visual programming environment for Building Information Modeling.  While Revit and Vasari are already parametric, Dynamo extends and enhances the capabilities of these BIM tools with the abstracted data and logic environment of a graphical algorithm editor, and allows users to share their work with others less inclined to write code themselves.
<div>Dynamo is an open-source project and anyone with a programming background can download the source, build, extend and contribute back to the community. To learn more about the code, download the latest source, or contribute back, visit the [Dynamo site on gitHub](https://github.com/ikeough/dynamo "https://github.com/ikeough/dynamo"). The current version runs on top of Revit 2013 and Vasari Beta 2 and 3.

### Download Current Build:  [ver 0.3.4, released 5/28/13](http://labs-download.autodesk.com/us/labs/stream_worldwide/sandbox/beta/DynamoWIP_0.3.4.zip "http://labs-download.autodesk.com/us/labs/stream_worldwide/sandbox/beta/DynamoWIP_0.3.4.zip")

<div>Download Previous Build: 
[ver 0.3.4, released 4/29/13](http://labs-download.autodesk.com/us/labs/stream_worldwide/sandbox/beta/DynamoWIP_0.3.0.zip "http://labs-download.autodesk.com/us/labs/stream_worldwide/sandbox/beta/DynamoWIP_0.3.0.zip")
[ver 0.2.0 for ](http://labs-download.autodesk.com/us/labs/stream_worldwide/sandbox/beta/Revit_2013_WIP_Dynamo_Add-In_20121130.exe "http://labs-download.autodesk.com/us/labs/stream_worldwide/sandbox/beta/Revit_2013_WIP_Dynamo_Add-In_20121130.exe")[Revit 2103](http://labs-download.autodesk.com/us/labs/stream_worldwide/sandbox/beta/Revit_2013_WIP_Dynamo_Add-In_20121130.exe "http://labs-download.autodesk.com/us/labs/stream_worldwide/sandbox/beta/Revit_2013_WIP_Dynamo_Add-In_20121130.exe"), [ver 0.2.0 for ](http://labs-download.autodesk.com/us/labs/stream_worldwide/sandbox/beta/Vasari_Beta1-0_WIP_Dynamo_Add-In_20121130.exe "http://labs-download.autodesk.com/us/labs/stream_worldwide/sandbox/beta/Vasari_Beta1-0_WIP_Dynamo_Add-In_20121130.exe")[Vasari Beta 2 and 3](http://labs-download.autodesk.com/us/labs/stream_worldwide/sandbox/beta/Vasari_Beta1-0_WIP_Dynamo_Add-In_20121130.exe "http://labs-download.autodesk.com/us/labs/stream_worldwide/sandbox/beta/Vasari_Beta1-0_WIP_Dynamo_Add-In_20121130.exe"), released 12/3/2012

### [Learning Dynamo](https://github.com/ikeough/Dynamo/wiki/Learning-Dynamo)


### New Features in April 2013 Release 0.3.0:
#### New and Updated Nodes

*   Watch 3d geometry preview
*   Expanded Curve drawing nodes
*   Transforms
*   Vectors
*   More Analysis capabilities
*   Delaunay Tessellation
*   Dynamic Relaxation
*   Leap Motion interface
*   Drafting view
*   Syntax coloring for Python Node Editor
*   Random Number generator
*   Simplex Fields
*   Read Image from File node
*   Arduino node is more robust
*   UDP node for responding to input over network
*   UV Grids
*   Surface Domain nodes
*   More math nodes (modulo and exponent)
*   Height node
*   Dynamic Relaxation improvments</div><div id="section_4"><span id="UI"></span>

#### UI

*   Custom Node creation from Selection
*   Multiple Outputs from custom nodes
*   Cut and Paste
*   Box and Multi Select
*   Search/Browse: Scalable browsing, more robust search
*   Lacing: Data Matching for Lists
*   Application Menu standardization
*   Spline or Polyline Connector option
*   More legible and compact node display</div><div id="section_5"><span id="Engineering"></span>

#### Engineering

*   Code Cleanup
*   Expanded code Documentation
*   Code Separation (Disentangle UI, Engine, Revit code)
*   API reflection: Ability to automatically generate nodes from the API
*   Automated testing for improved stability</div><div id="section_6"><span id="Samples"></span>

#### Samples

*   Dynamic Relaxation
*   Curves
*   Arduino
*   CSV driving point creation
*   Tesselation
*   Transforms

#### Known Issues

*   Dynamo cannot start with Revit Python Shell Installed.
*   Dynamo continues regenerating revit elements after closing when "Run Automatically" is checked
*   Face selection of loaded families move origin to Revit 0,0,0
*   Solar Radiation Optimization Sample may lock CSV file and stop running
