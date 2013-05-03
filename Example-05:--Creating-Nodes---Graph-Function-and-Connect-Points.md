**Goal:** Build a basic graphic calculator using Dynamo. Learn about user-created nodes / components in Dynamo and how to work with List and Logic nodes. Learn how to pass information into user-created nodes via input parameters.

1.  We will create a new Mass family to create this example.
2.  Shut down Dynamo using the ‘X’ or File/Close.
3.  Click ![File:Vasari/enu/Community/Works_In_Progress/Dynamo_for_Vasari/Example_5:_Creating_Nodes_-_Graph_Function_and_Connect_Points/V.png](http://buildz.info/downloads/wikiHelp/V-72246.png) > ![File:Vasari/enu/Community/Works_In_Progress/Dynamo_for_Vasari/Example_5:_Creating_Nodes_-_Graph_Function_and_Connect_Points/filefolder.png](http://buildz.info/downloads/wikiHelp/filefolder-72247.png) (New) > (Family) Mass.rft
4.  Go to the Add-ins tab and launch Dynamo
5.  From the Dynamo File Menu, go to **Help/Samples/****5. Graph Function. **You should see this workspace appear:
    [![ex5-1.png](http://buildz.info/downloads/wikiHelp/ex5-1-72245.png)](http://buildz.info/downloads/wikiHelp/ex5-1-72245.png "ex5-1.png")

_Notice this interesting user-created node called GraphFunction_

1.  Select the node called GraphFunction. This node is interesting because it was created by an end-user, not coded in the application. Notice the input ports. We will investigate their significance in a few steps.
2.  You can create new nodes by selecting **New Node** next to the **Search Bar**. Give the node a name and a category (selecting from the pulldown or by entering a new name. Notice the background color gets lighter when you are editing a user-created node.
3.  User-created nodes appear in the **Node List** like the other nodes we have been using so far. You can also switch to edit these nodes at any time by selecting their name from the View menu pulldown.
4.  You can share nodes you create with other colleagues by using the Save-as command under Menu.  They can open the .dyn file you give them and Dynamo will import the node into the local definitions directory.
5.  From the View menu, select Home to return to the Home workspace
6.  Double-click on **GraphFunction** to edit see what is inside that node:
    [![ex5-2.png](http://buildz.info/downloads/wikiHelp/ex5-2-72248.png)](http://buildz.info/downloads/wikiHelp/ex5-2-72248.png "ex5-2.png")

_            Nodes inside GraphFunction_

1.  Let’s walk through what **GraphFunction** does in more detail:
2.  From the View menu, select **Home** to return to the Home workspace
3.  **Run **the Workspace and inspect the results:
    [![ex5-3.png](http://buildz.info/downloads/wikiHelp/ex5-3-72249.png)](http://buildz.info/downloads/wikiHelp/ex5-3-72249.png "ex5-3.png")

            Result of running the nested GraphFunction user-created node

1.  Notice the plotted sine wave is rather small, we can create a larger version by scaling up the plotted values.
2.  From the Dynamo File Menu, go to **Help/Samples/****5.2 scalable graph function**.
3.  This sample simply has some Slider nodes and some math nodes to scale the points up. If you run this sample you will see something like this:
    [![ex5-4.png](http://buildz.info/downloads/wikiHelp/ex5-4-72250.png)](http://buildz.info/downloads/wikiHelp/ex5-4-72250.png "ex5-4.png")

1.  Use Sliders to change the input parameters to the graph function  (results may be slightly slugish in updating)