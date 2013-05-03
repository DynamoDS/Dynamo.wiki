![Splash](http://buildz.info/downloads/wikiHelp/2013-04-04_1456.png)
Dynamo is a visual programming environment for Building Information Modeling.  While Revit and Vasari are already parametric, Dynamo extends and enhances the capabilities of these BIM tools with the abstracted data and logic environment of a graphical algorithm editor, and allows users to share their work with others less inclined to write code themselves.
<div>Dynamo is an open-source project and anyone with a programming background can download the source, build, extend and contribute back to the community. To learn more about the code, download the latest source, or contribute back, visit the [Dynamo site on gitHub](https://github.com/ikeough/dynamo "https://github.com/ikeough/dynamo"). The current version runs on top of Revit 2013 and Vasari Beta 2 and 3.</div><div><div id="section_1"><span id="Download_Current_Build.3a_.c2.a0ver_0.3.0.2c_released_4.2f29.2f13"></span>

#### Download Current Build:  [ver 0.3.0, released 4/29/13](http://labs-download.autodesk.com/us/labs/stream_worldwide/sandbox/beta/DynamoWIP_0.3.0.zip "http://labs-download.autodesk.com/us/labs/stream_worldwide/sandbox/beta/DynamoWIP_0.3.0.zip")
<div>Download Previous Build:  [ver 0.2.0 for ](http://labs-download.autodesk.com/us/labs/stream_worldwide/sandbox/beta/Revit_2013_WIP_Dynamo_Add-In_20121130.exe "http://labs-download.autodesk.com/us/labs/stream_worldwide/sandbox/beta/Revit_2013_WIP_Dynamo_Add-In_20121130.exe")[Revit 2103](http://labs-download.autodesk.com/us/labs/stream_worldwide/sandbox/beta/Revit_2013_WIP_Dynamo_Add-In_20121130.exe "http://labs-download.autodesk.com/us/labs/stream_worldwide/sandbox/beta/Revit_2013_WIP_Dynamo_Add-In_20121130.exe"), [ver 0.2.0 for ](http://labs-download.autodesk.com/us/labs/stream_worldwide/sandbox/beta/Vasari_Beta1-0_WIP_Dynamo_Add-In_20121130.exe "http://labs-download.autodesk.com/us/labs/stream_worldwide/sandbox/beta/Vasari_Beta1-0_WIP_Dynamo_Add-In_20121130.exe")[Vasari Beta 2 and 3](http://labs-download.autodesk.com/us/labs/stream_worldwide/sandbox/beta/Vasari_Beta1-0_WIP_Dynamo_Add-In_20121130.exe "http://labs-download.autodesk.com/us/labs/stream_worldwide/sandbox/beta/Vasari_Beta1-0_WIP_Dynamo_Add-In_20121130.exe"), released 12/3/2012 </div></div></div><div><div id="section_2"><span id="New_Features_in_April_2013_Release_0.3.0.3a"></span>

### New Features in April 2013 Release 0.3.0:
</div></div><div id="section_3"><span id="New_and_Updated_Nodes"></span>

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
*   Transforms<div><div id="section_7"><span id="Known_Issues"></span>

#### Known Issues

*   Dynamo cannot start with Revit Python Shell Installed.
*   Dynamo continues regenerating revit elements after closing when "Run Automatically" is checked
*   Face selection of loaded families move origin to Revit 0,0,0
*   Solar Radiation Optimization Sample may lock CSV file and stop running<div id="section_8"><span id="Learning_Dynamo"></span>

### Learning Dynamo

We have provided some example workflows which you can find below.  Please keep in mind that these examples are very early stage proof of concepts and are subject to the fragility and limited range of Alpha level software. 
</div></div></div><div id="section_9"><span id="Installation_and_Getting_Started"></span>

#### [Installation and Getting Started](https://github.com/ikeough/Dynamo/wiki/Installation-and-Getting-Started)

#### [Dynamo User Interface](https://github.com/ikeough/Dynamo/wiki/Dynamo-User-Interface)

#### [Concepts, Definitions and Terminology](https://github.com/ikeough/Dynamo/wiki/Concepts,-Definitions-and-Terminology)

#### [Example 1: Create Point](https://github.com/ikeough/Dynamo/wiki/Example-01:-Create-Point)

#### [Example 2: Create XYZ Grid](https://github.com/ikeough/Dynamo/wiki/Example-02:--Reference-Grid-Sliders)

#### [Example 3: Divide Selected Curve](https://github.com/ikeough/Dynamo/wiki/Example-03:--Divide-Selected-Curve)

#### [Example 4: Form From Curve Selection](https://github.com/ikeough/Dynamo/wiki/Example-04:--Form-from-Curve-Selection)

#### [Example 5: Creating Nodes - Graph Function and Connect Points](https://github.com/ikeough/Dynamo/wiki/Example-05:--Creating-Nodes---Graph-Function-and-Connect-Points)

#### [Example 6a: Using Python - Create Sine Wave From Selected Elements](https://github.com/ikeough/Dynamo/wiki/Example-06a--Using-Python---Create-Sine-Wave-From-Selected-Elements)

#### [Example 6b: Connect Two Point Arrays with Python](https://github.com/ikeough/Dynamo/wiki/Example-06b:-Connect-Two-Point-Arrays-with-Python)

#### [Example 7: Using Solar Radiation Analysis to Drive the Model](https://github.com/ikeough/Dynamo/wiki/Example-07:--Using-Solar-Radiation-Analysis-to-Drive-the-Model)

#### [Example 8: Get Set Family Params](https://github.com/ikeough/Dynamo/wiki/Example-08:--Get-Set-Family-Parameters)

#### [Example 9: Dynamic Python Editing](https://github.com/ikeough/Dynamo/wiki/Example-09:--Dynamic-Python-Editing)

#### [Example 10: Parametric Tower](https://github.com/ikeough/Dynamo/wiki/Example-10:--Parametric-Tower)

#### [Example 11: Indexed Family Instances](https://github.com/ikeough/Dynamo/wiki/Example-11:--Indexed-Family-Instances)