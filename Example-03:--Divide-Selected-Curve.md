**Goal:** Learn how to connect Dynamo to Revit elements that already exist. Use those elements to control Dynamo and have it respond to changes you make

1.  If you have Dynamo running, shut down the add-in using the X in the upper right corner of the window.
2.  From Vasari, Click ![File:Vasari/enu/Community/Works_In_Progress/Dynamo_for_Vasari/Example_3:_Divide_Selected_Curve/V.png](http://buildz.info/downloads/wikiHelp/V-72236.png) > ![File:Vasari/enu/Community/Works_In_Progress/Dynamo_for_Vasari/Example_3:_Divide_Selected_Curve/filefolder.png](http://buildz.info/downloads/wikiHelp/filefolder-72237.png) (Open).3.  Navigate to  **your install directory\Samples**
4.  Open **Mass with 2 Curves.rfa **from the **Samples** directory
5.  Go to Add-ins tab and launch Dynamo
6.  From the Dynamo File Menu, go to **Help/Samples/ 3. Divide Selected Curve. **You should see this workspace appear:
    [![ex3-1.png](http://buildz.info/downloads/wikiHelp/ex3-1-72238.png)](http://buildz.info/downloads/wikiHelp/ex3-1-72238.png "ex3-1.png")

7.  Here we see **Curve By Selection**, a new type of node that allows you to select existing Revit Elements. Interesting, the possibilities abound. I wonder what it will do?
8.  You will receive and error if you try to **Run** the workspace as-is and the **Curve by Selection** node will turn red because it needs input in order to be well-formed.
9.  Press the “Select Curve‿ button and then select one of the existing spline curves in the graphics view. You will see a banned cursor when blank space and an arrow over a curve element.
10.  Once you have made a valid selection, Dynamo will show you which curve you selected in the **Curve by Selection** node:
    [![ex3-2.png](http://buildz.info/downloads/wikiHelp/ex3-2-72239.png)](http://buildz.info/downloads/wikiHelp/ex3-2-72239.png "ex3-2.png")

11.  Hit **Run **and you will see that Dynamo has created a series of **Reference Points** along the curve. The node **XYZ Array Along Curve** creates a basic collection of **XYZs** in a manner similar to the **XYZ Grid.  **The Reference Point node takes that list of XYZs and creates a list of Reference Points, one for each XYZ.
    [![ex3-3.png](http://buildz.info/downloads/wikiHelp/ex3-3-72240.png)](http://buildz.info/downloads/wikiHelp/ex3-3-72240.png "ex3-3.png")

12.  Select **Run Automatically** and  try editing the control polygon of spline curve. Notice the Reference Points update their position to stay along the curve. This node just creates a set number of XYZs by dividing the curve based on its internal parameterization, other options that keep a fixed distance may also be implemented.
13.  You can also add a **Number Slider** and connect it instead of the **Number** input. Experiment with updating the slider and watch the number of Referent Points expand and contract.
