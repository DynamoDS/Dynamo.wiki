![Splash](http://buildz.info/downloads/wikiHelp/2013-04-04_1456.png)
Dynamo is a visual programming environment for Building Information Modeling.  While Revit and Vasari are already parametric, Dynamo extends and enhances the capabilities of these BIM tools with the abstracted data and logic environment of a graphical algorithm editor, and allows users to share their work with others less inclined to write code themselves.
<div>Dynamo is an open-source project and anyone with a programming background can download the source, build, extend and contribute back to the community. To learn more about the code, download the latest source, or contribute back, visit the [Dynamo site on gitHub](https://github.com/ikeough/dynamo "https://github.com/ikeough/dynamo"). The current version runs on top of Revit 2013 and Vasari Beta 2 and 3.

### Download Current Build:  [ver 0.4.0, released 5/28/13](http://labs-download.autodesk.com/us/labs/stream_worldwide/sandbox/beta/DynamoWIP_0.4.0.zip "http://labs-download.autodesk.com/us/labs/stream_worldwide/sandbox/beta/DynamoWIP_0.4.0.zip")

<div>Download Previous Build: 
[ver 0.3.4, released 4/29/13](http://labs-download.autodesk.com/us/labs/stream_worldwide/sandbox/beta/DynamoWIP_0.3.0.zip "http://labs-download.autodesk.com/us/labs/stream_worldwide/sandbox/beta/DynamoWIP_0.3.0.zip")
[ver 0.2.0 for ](http://labs-download.autodesk.com/us/labs/stream_worldwide/sandbox/beta/Revit_2013_WIP_Dynamo_Add-In_20121130.exe "http://labs-download.autodesk.com/us/labs/stream_worldwide/sandbox/beta/Revit_2013_WIP_Dynamo_Add-In_20121130.exe")[Revit 2103](http://labs-download.autodesk.com/us/labs/stream_worldwide/sandbox/beta/Revit_2013_WIP_Dynamo_Add-In_20121130.exe "http://labs-download.autodesk.com/us/labs/stream_worldwide/sandbox/beta/Revit_2013_WIP_Dynamo_Add-In_20121130.exe"), [ver 0.2.0 for ](http://labs-download.autodesk.com/us/labs/stream_worldwide/sandbox/beta/Vasari_Beta1-0_WIP_Dynamo_Add-In_20121130.exe "http://labs-download.autodesk.com/us/labs/stream_worldwide/sandbox/beta/Vasari_Beta1-0_WIP_Dynamo_Add-In_20121130.exe")[Vasari Beta 2 and 3](http://labs-download.autodesk.com/us/labs/stream_worldwide/sandbox/beta/Vasari_Beta1-0_WIP_Dynamo_Add-In_20121130.exe "http://labs-download.autodesk.com/us/labs/stream_worldwide/sandbox/beta/Vasari_Beta1-0_WIP_Dynamo_Add-In_20121130.exe"), released 12/3/2012

### [Learning Dynamo](https://github.com/ikeough/Dynamo/wiki/Learning-Dynamo)


### New Features in April 2013 Release 0.3.0:
#### New and Updated Nodes
May2013

Known Issues
- Cannot run Python scripts from disk location (embedded is fine)
- Delauny Tesselation node is always passing an empty list
- Preview 3d geometry in the view background is not consistently refreshing
- Formula node crashes when copy pasting when running in auto


Fixes
- Dynamo now works alongside Revit Python Shell and other conflicting addins
- Solar Radiation example works
- More stability


New and Updated Nodes
- Adaptive Components
- Formulas using N-Calc syntax
- Compute Face Derivatives
- Project Points on Curves and Faces
- Extract Solids, Faces, and Edges from elements
- Evaluation of Curves and Edges
- Selection of Imports, Host objects, Edges, Faces and Solids from Element
- Watch3d improvements
- Python node Autocomplete (in progress and only in Revit)

Functionality and UI
- Appearance Cleanup
- Preview geometry in Dynamo Background 
- Category and Node Browsing Improvements
- Ability to pass lists into nodes (Lacing and auto-mapping of lists)
- New Node appearance
- Graph retains memory and parametric control of elements created in previous sessions
 

Engineering
- MVVM standardization

Samples
- Adaptive Component Placement
- Face Extraction from Solids
- Formulas
- Create Point Sequence
- Some existing sample cleanup